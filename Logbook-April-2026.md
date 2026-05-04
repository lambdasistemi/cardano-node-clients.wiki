# Logbook — April 2026

## Wednesday 1st

### E2E testing (PV)

Replaced the RocksDB backend with an in-memory store in the E2E suite — tests now run
without disk fixtures. Also landed the chain-sync phase-transition test
[#25][25] [#26][26].

## Thursday 2nd

### CI (PV)

Bumped GitHub Actions runners to Node.js 24.

## Friday 3rd

### Chain population (PV)

Opened ChainPopulator: a deterministic ChainSync client that submits transactions at
specified slots, so downstream tests can stand up reproducible chain states without a real
node ticking [#29][29].

## Saturday 4th

### Chain population (PV)

ChainPopulator merged.

## Monday 6th

### killDuring crash-recovery harness (PV)

Generic crash-recovery test harness: `killDuring` interrupts the system mid-operation and
asserts it recovers cleanly on restart. Adopted immediately by mpfs-offchain and
cardano-utxo-csmt [#31][31].

## Tuesday 7th

### posixMsToSlot (PV)

Added `posixMsToSlot`/`posixMsCeilSlot` to the Provider via the LSQ EpochInfo query, so
callers can convert wallclock times to slots without a separate chain query
[#33][33].

## Friday 10th

### Generic tx balancing helpers (PV)

Extracted the balancer that mpfs-offchain and other consumers had been re-implementing into
a shared library. Sets up the TxBuild DSL landing [#35][35].

## Saturday 11th

### TxBuild DSL — first land (PV)

The Transaction Builder DSL ships as Slices 1-6: an operational free monad over a
strongly-typed instruction set (Inputs, Outputs, Mints, Withdrawals, Metadata, Fee). Splits
the "what to build" from the "how to balance/sign/submit" so callers compose specs
declaratively and the runtime drives convergence [#38][38].

## Sunday 12th

### TxBuild hardening (PV)

Convergent fee balancing fix [#42][42], Withdraw + SetMetadata instructions [#44][44], and
Conway-era golden vectors [#45][45] [#47][47]. Twelve mainnet transactions across ten
protocol families now hold as conformance tests so future refactors can't silently break
existing builders.

## Monday 13th

### Fee estimation fix (PV)

Replaced the manual VKey-witness padding hack with `estimateMinFeeTx` — the cardano-ledger
function that gets witness sizes right by construction. Bumped the devnet to protocol 10
[#48][48].

## Tuesday 14th

### TxBuild stability day (PV)

Five fixes landed: inject eval-budget ExUnits before script evaluation [#52][52], surface
terminal eval failures instead of looping [#57][57], replace partial fee-loop failures with
typed errors [#58][58], make build convergence depend on Peek convergence [#59][59], and
make change output explicit via `BalanceResult` [#60][60]. Closes a swath of "builder hangs
silently" bug reports.

## Wednesday 15th

### Zero-fee path (PV)

Skip Peek convergence and re-iteration when the fee is zero — no point looping when there's
nothing to converge on [#61][61] [#62][62].

## Thursday 16th

### Preview 10.7.0 alignment (PV)

Tested N2C and N2N against Preview node 10.7.0 and aligned the dependency tree. Kept the
local cluster healthy through the bump [#64][64].

## Saturday 18th

### Ed25519 surface (PV)

Re-exported Ed25519 verify, signing, and raw-serialise primitives from `E2E.Setup` so
downstream test suites don't have to depend on the underlying crypto package directly
[#65][65] [#66][66] [#67][67].

## Thursday 23rd

### WASM tx inspector spike (PV)

Opened the WASM Conway tx inspector — vendored the cardano-ledger Nix module for WASM and
stood up a MkDocs live demo so anyone can paste a tx and see the parsed Conway body in the
browser [#69][69].

## Friday 24th

### WASM build DevX (PV)

Split `mkCardanoLedgerWasm` into a coarse base layer plus a fast top layer — per-edit cycle
went from 24 minutes down to 11 seconds [#71][71].

## Saturday 25th

### Ref-script fee fix + ledger functional API (PV)

`build()` was under-estimating the fee whenever a reference input carried a ref-script —
fixed by accounting for the script bytes [#75][75]. Started a typed "ledger functional
API envelope" experiment to expose ledger ops with a typed surface (later closed without
merge while we settled on the WASM approach).

## Sunday 26th

### Balancer + ExUnits ergonomics (PV)

Folded residual mint and multi-asset values into the change output instead of asking
callers to reconcile [#77][77]. Bumped `evalBudgetExUnits` to mainnet Conway `maxTxExUnits`
so big scripts don't get short-changed during evaluation, and made the safety margin
opt-in via `BuildOptions`.

## Monday 27th

### utxo-indexer daemon (PV)

Big lift: a minimal address→UTxO indexer daemon. Typed-column GADT, in-memory backend with
`applyOps` / `snapshotAt`, slot-tagged inverse-op rollback log, era-polymorphic chain-sync
block extraction, NDJSON Unix-socket server with `utxos_at` + `ready` + `await` primitives,
and a Daemon entry point that wires it all together. Devnet E2E proves it syncs and serves
[#79][79].

## Tuesday 28th

### utxo-indexer hardening + tx-generator scaffold (PV)

Five PRs in one day. utxo-indexer: rollback-log finality sweep that culls past tip − k
[#83][83], RocksDB backend for durable storage [#87][87], refactor onto chain-follower's
Rollbacks library [#89][89], restart recoverability via `getResumePoints`
(Fibonacci-thinned newest-first chain-sync candidates) and saved checkpoints [#90][90].

In parallel: scaffolded **cardano-tx-generator**, the Antithesis-driven fan-out daemon
(spec/plan/tasks 034 + 18 task commits). N2C runner combining ChainSync+LSQ+LTxS, atomic
hd-index persistence, deterministic key derivation, NDJSON server skeleton, refill+transact
arms, snapshot percentile aggregation, restart resilience and endurance scenarios
[#94][94].

## Wednesday 29th

### Flake outputs, GHCR images, reconnect (PV)

Exposed cardano-tx-generator and utxo-indexer as flake packages and apps, built docker
images with the full Nix closure, and stubbed the publish-images workflow so GHCR has a
package landing zone [#96][96]. Started the auto-reconnect work on utxo-indexer after #97
came in: the daemon was crashing with "bearer closed" on N2C peer disconnects.

## Thursday 30th

### Reconnect + adversary daemon (PV)

Two parallel streams. **utxo-indexer reconnect** (PR #98 + #100 regression): extracted
Probe / Reconnect / Trace modules, replaced the 1-second post-spawn grace with an LSQ
readiness probe, supervised the N2C connection on top of `Control.Retry`, extended
`ReadyStatus` with upstream tracking, and wired stderr structured events. Tx-generator
inherits the supervisor via `N2C.Reconnect` [#105][105].

**cardano-adversary daemon** scaffold (PR B [#103][103] + PR C [#106][106]): NDJSON
Unix-socket dispatcher, RandomSource typeclass with Antithesis impl, real CLI, signal
handling, Nix flake outputs and GHCR docker. PR C ports `chain_sync_flap` from the
antithesis suite — first real adversary endpoint.

[25]: https://github.com/lambdasistemi/cardano-node-clients/pull/25
[26]: https://github.com/lambdasistemi/cardano-node-clients/pull/26
[29]: https://github.com/lambdasistemi/cardano-node-clients/pull/29
[31]: https://github.com/lambdasistemi/cardano-node-clients/pull/31
[33]: https://github.com/lambdasistemi/cardano-node-clients/pull/33
[35]: https://github.com/lambdasistemi/cardano-node-clients/pull/35
[38]: https://github.com/lambdasistemi/cardano-node-clients/pull/38
[42]: https://github.com/lambdasistemi/cardano-node-clients/pull/42
[44]: https://github.com/lambdasistemi/cardano-node-clients/pull/44
[45]: https://github.com/lambdasistemi/cardano-node-clients/pull/45
[47]: https://github.com/lambdasistemi/cardano-node-clients/pull/47
[48]: https://github.com/lambdasistemi/cardano-node-clients/pull/48
[52]: https://github.com/lambdasistemi/cardano-node-clients/pull/52
[57]: https://github.com/lambdasistemi/cardano-node-clients/pull/57
[58]: https://github.com/lambdasistemi/cardano-node-clients/pull/58
[59]: https://github.com/lambdasistemi/cardano-node-clients/pull/59
[60]: https://github.com/lambdasistemi/cardano-node-clients/pull/60
[61]: https://github.com/lambdasistemi/cardano-node-clients/pull/61
[62]: https://github.com/lambdasistemi/cardano-node-clients/pull/62
[64]: https://github.com/lambdasistemi/cardano-node-clients/pull/64
[65]: https://github.com/lambdasistemi/cardano-node-clients/pull/65
[66]: https://github.com/lambdasistemi/cardano-node-clients/pull/66
[67]: https://github.com/lambdasistemi/cardano-node-clients/pull/67
[69]: https://github.com/lambdasistemi/cardano-node-clients/pull/69
[71]: https://github.com/lambdasistemi/cardano-node-clients/pull/71
[75]: https://github.com/lambdasistemi/cardano-node-clients/pull/75
[77]: https://github.com/lambdasistemi/cardano-node-clients/pull/77
[79]: https://github.com/lambdasistemi/cardano-node-clients/pull/79
[83]: https://github.com/lambdasistemi/cardano-node-clients/pull/83
[87]: https://github.com/lambdasistemi/cardano-node-clients/pull/87
[89]: https://github.com/lambdasistemi/cardano-node-clients/pull/89
[90]: https://github.com/lambdasistemi/cardano-node-clients/pull/90
[94]: https://github.com/lambdasistemi/cardano-node-clients/pull/94
[96]: https://github.com/lambdasistemi/cardano-node-clients/pull/96
[103]: https://github.com/lambdasistemi/cardano-node-clients/pull/103
[105]: https://github.com/lambdasistemi/cardano-node-clients/pull/105
[106]: https://github.com/lambdasistemi/cardano-node-clients/pull/106
