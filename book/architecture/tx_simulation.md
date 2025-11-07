# Transaction simulation

This document maps how Kabu simulates transactions end to end. It highlights the
modules that prepare swaps, invoke the EVM, and consume simulation results both
in live components and inside the backtest runner.

## High level lifecycle

1. **Swap searchers publish a `Prepare` message** with a `SwapComposeData`
   payload (implemented in `crates/types/events/src/swap_compose.rs`). The
   payload bundles the discovered `Swap`, initial gas assumptions, post-state
   database handle and optional tip configuration.
2. **`SwapRouterComponent` enriches the request** (selects a signer, nonce and
   base gas limit) and re-emits it as an `Estimate` message on the same
   broadcast channel.
3. **`EvmEstimatorComponent` picks up the `Estimate` message**. It encodes the
   swap through the multicaller encoder, builds an `EvmEnv` + `TxEnv`, and runs a
   revm simulation to derive the access list, gas usage and profitability
   metrics. The component emits a `Ready` message when the tx can be signed.
4. **Signing / execution components** consume the `Ready` payload, sign the
   transaction bundle, and broadcast to the network or a Flashbots relay.

Each step is asynchronous and mediated through a shared
`broadcast::Sender<MessageSwapCompose<DB>>`, which keeps the components loosely
coupled while sharing the same typed messages.

## Core data structures

- `SwapComposeData` (`crates/types/events/src/swap_compose.rs`) wraps the swap
  opportunity, optional pre/post state caches, tip configuration and the nested
  `TxComposeData` (`crates/types/events/src/tx_compose.rs`).
- `TxComposeData` holds signer metadata, gas parameters, block context
  (`next_block_number`, `next_block_timestamp`, `next_block_base_fee`) and any
  "stuffing" transactions that must precede the backrun bundle.
- The datatype exposes helpers such as `gas_price()` and `gas_cost()` used during
  estimation to translate between units.

## `SwapRouterComponent`

File: `crates/core/router/src/swap_router_component.rs`

The router listens for `Prepare` messages and performs the minimal enrichment
needed before we can simulate:

- Picks a signer either explicitly (`tx_compose.eoa`) or randomly from the
  `TxSigners` registry. Signers and account state are stored in `Arc<RwLock<_>>`
  handles provided by `MevComponentChannels`.
- Reads the current nonce and ETH balance for the signer from the shared
  `AccountNonceAndBalanceState` cache.
- Derives an initial gas limit via `swap.pre_estimate_gas()` and scales it by 2
  as a conservative buffer.
- Emits a new `SwapComposeMessage::estimate` with the updated `TxComposeData`.

The router never touches the actual EVM; it only guarantees that the estimator
receives a self-contained request.

## Multicaller encoder stack

File: `crates/execution/multicaller/src/multicaller_encoder.rs`
with support code in `swap_encoder.rs`, `swapline_encoder.rs`, `swapstep_encoder.rs`
and the `pool_*_encoder` modules.

Key points:

- `MulticallerSwapEncoder` implements the shared `SwapEncoder`
  trait (see `crates/types/swap/src/lib.rs`). It holds the multicaller contract
  address plus helpers that translate abstract swap descriptions into multicall
  bytecode.
- `encode()` (in `swap_encoder.rs`) resolves the swap into a sequence of
  `SwapStep`s, generates the opcodes via protocol-specific encoders, and finally
  returns `(to, value, calldata, tips)` for the multicaller contract.
- Tips are added only when `tips_pct`, `sender_address`, and `sender_eth_balance`
  are provided. The helper `tips_and_value_for_swap_type` computes tip amounts in
  native token units and `encode_tips` injects them into the multicall script.
- The encoder exposes `make_calls()` and `encode_do_calls()` helpers that the
  estimator uses when building access lists and bundling multiple opportunities.

## Revm utilities and database integration

Files:
- `crates/evm/utils/src/evm.rs`
- `crates/evm/utils/src/evm_env.rs`
- `crates/evm/db/src`

Highlights:

- `evm_env::tx_req_to_env` converts an Alloy `TransactionRequest` into a revm
  `TxEnv`. `header_to_block_env` and `block_env_from_block_header` provide
  similar conversion utilities for block headers.
- `evm.rs` wraps raw revm entry points (`Context::mainnet().with_db(...)`) to run
  calls (`evm_call`), full transaction simulations (`evm_call_tx`) and access
  list derivation (`evm_access_list`). These helpers normalise error handling via
  the custom `EvmError` enum and produce typed results (gas used, access list,
  `EvmState`).
- The estimator uses `evm_access_list` first to validate the swap and obtain a
  minimal access list, then re-encodes the swap with the final gas cost to
  introduce pay-for-order-flow tips.
- `kabu_evm_db::KabuDB` provides a layered revm-compatible database. It can be
  hydrated with a forked state via `AlloyDB::new(provider, BlockId)` so that
  simulations operate on up-to-date chain state while still supporting local
  diffs and commits.

## `EvmEstimatorComponent`

File: `crates/execution/estimator/src/evm.rs`

The estimator is the heart of transaction simulation. Important functions:

- `estimator_worker` subscribes to the swap compose channel, filters for
  `Estimate` messages, and spawns `estimator_task` per request.
- `estimator_task` performs the detailed workflow:
  - Clone the `SwapComposeData`, obtain the signer, and build a `TransactionRequest`
    (type-2, chain id 1) with the optimistic gas limit from the router.
  - Acquire the `poststate` database snapshot. When a live JSON-RPC provider is
    configured, the task wraps it with `AlloyDB` and attaches it via
    `db.with_ext_db(ext_db)` to access canonical state as an overlay.
  - Build the revm `EvmEnv` (timestamp, block number, basefee, blob fields) and
    translate the tx into a `TxEnv` using `tx_req_to_env`.
  - Call `evm_access_list(&db, &evm_env, tx_env)` to execute the swap once. On
    success, record gas usage and the generated access list; on failure emit
    `HealthEvent::SwapLineEstimationError` so the health monitor can score the
    pool.
  - Validate `gas_used` (must exceed 60k) and compute the expected gas cost.
  - Re-run the multicaller encoder, this time injecting the measured gas cost to
    calculate accurate tips. Assemble a new `TransactionRequest` with
    `(gas_used * 1.5)` headroom, attach the access list, and package stuffing
    transactions (`TxEnvelope::from(...)`) as `TxState::ReadyForBroadcastStuffing`.
  - Emit `MessageSwapCompose::ready` with the updated `SwapComposeData`, keeping
    the post-state database so that signing / execution components can perform
    further checks or reuse the state.
- Successful simulations log latency metrics to InfluxDB (guarded by an optional
  channel) and aggregate per-pool stats.

Configuration touch points:

- Priority fee and base fee come from `TxComposeData` (populated by upstream
  components) and are combined to derive `gas_price`.
- Tip percentage `tips_pct` is propagated from the swap discovery logic.
- `stuffing_txs` and `stuffing_txs_hashes` enable bundle simulations where Kabu
  backruns behind a pre-filled block template.

## Backtest runner simulation path

File: `testing/backtest-runner/src/main.rs`

The backtest runner bootstraps a miniature Kabu environment against an Anvil
fork:

- Spawns an `AnvilDebugProviderFactory` on the target historical block and
  derives a signer private key that mirrors the forked account.
- Deploys the multicaller contract via `MulticallerDeployer::set_code` and uses
  its address to instantiate `MulticallerSwapEncoder`.
- Builds a `KabuDB` backed by `AlloyDB::new(client, BlockNumber)` so simulations
  see live state pulled from the forked node.
- Manually populates market tokens and pools (UniswapV2/V3) and applies required
  storage slots to the market state DB using
  `RequiredStateReader::fetch_calls_and_slots`.
- Constructs a `KabuContext`, reuses `MevComponentChannels::<KabuDB>` and launches
  the standard component set (including the router and estimator) through
  `NodeBuilder`.
- Re-broadcasts historical transactions into the test mempool and publishes
  block header/state events so components perceive a realistic chain timeline.
- Listens to `SwapComposeMessage::Ready` events to record successful simulations
  and executes optional assertions on `swaps_ok`, `best_profit_eth`, etc.

Because the runner exercises the real estimator, any swap opportunity discovered
by strategy components is simulated via revm exactly as it would be in
production, using the forked post-state snapshot.

## Flashbots simulation support

File: `testing/backtest-runner/src/flashbots_mock.rs`

When the test configuration enables the `flashbots` module, the backtest runner:

- Starts a Wiremock HTTP server that mimics the Flashbots relay API. Requests to
  `/` respond with a canned JSON payload containing a `bundle_hash`.
- Records every bundle submission so the test harness can assert on the number
  of bundles, target blocks, and transactions after the run finishes.
- Delays shutdown (`flashbots_wait`) to allow asynchronous tasks to flush their
  bundle submissions.

This mock sits behind the regular broadcast components, so any `Ready` message
that results in a signed bundle will pass through the estimator’s state and be
submitted to the mock relay, closely mirroring production behaviour without
paying real network costs.

## Summary

Transaction simulation in Kabu is orchestrated through typed broadcast channels
and built on revm with a layered `KabuDB` database. `SwapRouterComponent`
transforms discovery events into estimator-ready payloads, the multicaller
encoder translates swaps into executable bytecode, and `EvmEstimatorComponent`
performs the full revm run (access list, gas usage, tips). The same pipeline is
reused inside the backtest runner, which forks historical chain state and can
optionally route signed bundles to a Flashbots mock for end-to-end validation.
