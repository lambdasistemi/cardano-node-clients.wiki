# Logbook — May 2026

## Friday 1st

### TxBuild balance-aware ExUnits (PV)

Issue: [#112][i112]

- Merged [Fix balance-aware ExUnits convergence #113][113] — closed [#112][i112]

### TxGenerator indexer-fresh gate (PV)

Issue: [#109][i109]

- Merged [gate refill/transact arms on indexer freshness post-reconnect #110][110] — closed [#109][i109]

### TxGenerator pre-submit chain-tip probe (PV)

Issue: [#111][i111]

- Merged [pre-submit chain-tip UTxO probe to prevent duplicate-submit-after-reconnect #114][114] — closed [#111][i111]

## Saturday 2nd

### TxGenerator refill recovery (PV)

- Merged [refill recovery on duplicate-submit / ConnectionLost mid-submit #115][115]
- Merged [align refill recovery-await timeout with the configured await window #116][116]
- Merged [refill recovery-await timeout → IndexNotReady #117][117]
- Merged [mirror refill duplicate-submit recovery in transact arm #118][118]

### utxo-indexer rsReady on reconnect (PV)

Issues: [#119][i119], [#121][i121]

- Merged [re-derive rsReady on reconnect + unit-tests in CI + conservation regression #120][120] — closed [#119][i119] and [#121][i121]

### Cleanup (PV)

- Closed [#84][i84] — superseded by tx-generator daemon work

## Sunday 3rd

### Adversary daemon retirement (PV)

- Merged [chore(adversary): retire daemon #122][122] — superseded by CLI-per-tick in cardano-foundation/cardano-node-antithesis#110
- Closed without merge [spec(037-cardano-adversary-thrash): Tier 1.2 spec #108][108] — superseded by daemon retirement

## Monday 4th

### WASM cage-builder artifact (PV)

- Opened [#123][i123] — ship wasm32-wasi bundle of TxBuild DSL + cage-protocol helpers

[108]: https://github.com/lambdasistemi/cardano-node-clients/pull/108
[110]: https://github.com/lambdasistemi/cardano-node-clients/pull/110
[113]: https://github.com/lambdasistemi/cardano-node-clients/pull/113
[114]: https://github.com/lambdasistemi/cardano-node-clients/pull/114
[115]: https://github.com/lambdasistemi/cardano-node-clients/pull/115
[116]: https://github.com/lambdasistemi/cardano-node-clients/pull/116
[117]: https://github.com/lambdasistemi/cardano-node-clients/pull/117
[118]: https://github.com/lambdasistemi/cardano-node-clients/pull/118
[120]: https://github.com/lambdasistemi/cardano-node-clients/pull/120
[122]: https://github.com/lambdasistemi/cardano-node-clients/pull/122
[i84]: https://github.com/lambdasistemi/cardano-node-clients/issues/84
[i109]: https://github.com/lambdasistemi/cardano-node-clients/issues/109
[i111]: https://github.com/lambdasistemi/cardano-node-clients/issues/111
[i112]: https://github.com/lambdasistemi/cardano-node-clients/issues/112
[i119]: https://github.com/lambdasistemi/cardano-node-clients/issues/119
[i121]: https://github.com/lambdasistemi/cardano-node-clients/issues/121
[i123]: https://github.com/lambdasistemi/cardano-node-clients/issues/123
