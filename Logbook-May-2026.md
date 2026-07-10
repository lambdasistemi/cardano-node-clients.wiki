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

> **Week of Monday 4th** — Closing out the Conway transaction-building surface and beginning the move toward reusable libraries. Monday opened the WASM cage-builder issue; Tuesday landed CIP-40 collateral fields, the GHC 9.12.3 bump, and single-acquire provider query sessions; Sunday extracted TxBuild into its own sublibrary and made the flake checks execute the gates. Groundwork for the horizon-aware validity and Conway governance work that follows.

## Monday 4th

### WASM cage-builder artifact (PV)

- Opened [#123][i123] — ship wasm32-wasi bundle of TxBuild DSL + cage-protocol helpers

## Tuesday 5th

### Conway collateral fields — CIP-40 (PV)

Issue: [#124][i124]

- Merged [feat(040): emit Conway total_collateral and collateral_return #125][125] — closed [#124][i124]

### GHC 9.12.3 bump (PV)

- Merged [chore: bump GHC to 9.12.3 #127][127]

### Provider acquired query sessions (PV)

Issue: [#126][i126]

- Merged [Provider acquired query sessions #128][128] — closed [#126][i126]; single-acquire, multi-query session for atomic registry walks

## Sunday 10th

### TxBuild sublibrary extraction (PV)

- Merged [feat: extract TxBuild sublibrary #129][129] — split the TxBuild DSL into its own sublibrary; flake checks now execute the gates

> **Week of Monday 11th** — Conway governance completed and the tx-diff tool born. Tuesday landed the horizon-aware validity helper; Wednesday finished Conway stake certificates and treasury-withdrawal proposals with a DevNet rewards proof; Thursday and Friday built tx-diff end to end — Conway body traversal, Plutus-blueprint decoding, tree render modes, named collapse views, and web2+N2C input resolution — before splitting all transaction tooling out into the new cardano-tx-tools package.

## Tuesday 12th

### Horizon-aware validity helper (PV)

Issue: [#133][i133]

- Merged [feat: horizon-aware validity helper #134][134] — closed [#133][i133]; Provider.queryUpperBoundSlot derives the max safe upper-bound slot from chain state

## Wednesday 13th

### Conway stake certificates and treasury withdrawals (PV)

Issue: [#130][i130]

- Merged [feat(tx-build): Conway stake certificates and treasury-withdrawal proposals #132][132] — closed [#130][i130]
- Merged [feat(tx-build): finish Conway proposal slices #135][135] — proposal smart constructors, governance voting, typed reward-account helpers, live Conway LSQ queries
- Merged [feat(governance): prove DevNet rewards #137][137] — e2e proof of DevNet treasury-withdrawal rewards

## Thursday 14th

### Conway tx-diff (PV)

- Merged [feat(044): add Conway tx-diff #138][138] — new tx-diff executable: equality-first diff core, human-readable diff tree, exact coin rendering, full Conway body traversal, Plutus-blueprint decoding of inline datums
- Merged [feat(tx-diff): add tree render modes #140][140] — closed [#139][i139]
- Merged [tx-diff: add named YAML collapse views #144][144] — closed [#142][i142]

### Release packaging (PV)

- Merged [fix(release): avoid duplicate AppImage assets #148][148] — closed [#147][i147]
- Merged cabal release [#141][141]

## Friday 15th

### tx-diff input resolution (PV)

Issue: [#150][i150]

- Merged [Tx diff input resolution (web2 + N2C) #151][151] — closed [#150][i150]; resolver chain (local N2C + Blockfrost web2) feeds resolved inputs into the diff

### Split into cardano-tx-tools (PV)

Issue: [#152][i152]

- Merged [feat: split transaction tooling out into cardano-tx-tools #155][155] — closed [#152][i152]; staged extraction of the transaction tooling into its own package

### TxBuild Phase-1 self-validation (PV)

Issue: [#153][i153]

- Closed without merge [fix(txbuild): self-validate Conway bodies against ledger Phase-1 #154][154] — closed [#153][i153] (superseded by the cardano-tx-tools split)

> **Week of Monday 25th** — Refactoring the utxo-indexer into a reusable chain-follower library, paired with amaru-treasury-tx#242. Factored withChainSyncFollower out of runDaemon with an interest-set address filter, fixed mainnet cold-boot (Byron-era apply and start-slot config), extracted lib-block-indexer behind a multi-handler interface, and built the tx-history indexer library for treasury history with detailed lookup and inbound/outbound direction.

## Monday 25th

### withChainSyncFollower seam (PV)

Issue: [#156][i156]

- Merged [feat: factor withChainSyncFollower out of runDaemon #157][157] — closed [#156][i156]

### Interest-set address filter (PV)

Issue: [#158][i158]

- Merged [feat: interest-set address filter on withChainSyncFollower #159][159] — closed [#158][i158]

## Tuesday 26th

### utxo-indexer mainnet cold-boot (PV)

Issues: [#162][i162], [#163][i163], [#164][i164]

- Root-caused two cold-boot bugs — Byron-era apply throwing ApplyConflict at slot 0 ([#163][i163]) and withChainSyncFollower hardcoding [Origin], ignoring start-slot config ([#162][i162]); ported Byron block extraction, skipped Byron EBBs in the apply path, honored the csStartPoint cold-boot intersection, and added an opt-in mainnet cold-boot smoke ([#164][i164]). Landed the next day in [#165][165].

## Wednesday 27th

### utxo-indexer mainnet cold-boot (PV)

Issues: [#162][i162], [#163][i163], [#164][i164]

- Merged [fix(utxo-indexer): mainnet cold-boot #165][165] — closed [#162][i162], [#163][i163] and [#164][i164]

### lib-block-indexer refactor (PV)

Issue: [#166][i166]

- Merged [refactor(utxo-indexer): factor lib-block-indexer + multi-handler interface #167][167] — closed [#166][i166]; extracted the single-handler engine core into lib-block-indexer, shared readiness and lag-guard, ported live-utxo onto the handler interface

## Thursday 28th

### ChainSyncConfig handler seam (PV)

Issue: [#168][i168]

- Merged [feat: expose ChainSyncConfig handler list #169][169] — closed [#168][i168]; follow-up to #167 exposing the handler-list seam on ChainSyncConfig with fanout tests

## Friday 29th

### utxo-indexer provider modes and runner seam (PV)

- Merged [feat(utxo-indexer): add typed provider modes #170][170]
- Merged [feat(utxo-indexer): expose indexer transaction runner #171][171]

### tx-history indexer library (PV)

Issue: [#172][i172]

- Merged [feat: tx-history-indexer-lib for treasury history #173][173] — closed [#172][i172]; tenant-prefixed history storage sharing chain-sync with history indexing

### May-stack build fixes (PV)

- Merged [fix(N2C): import Data.List.foldl' for May-stack build #174][174]
- Merged [fix(N2C): qualify foldl' import for May stack #175][175]

## Saturday 30th

### tx-history detail and direction (PV)

- Merged [feat(tx-history): add detailed transaction lookup #176][176] — detailed per-transaction lookup, block hash stamped on processed summaries
- Merged [feat(tx-history): store transaction direction #177][177] — records inbound/outbound direction on stored history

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
[125]: https://github.com/lambdasistemi/cardano-node-clients/pull/125
[127]: https://github.com/lambdasistemi/cardano-node-clients/pull/127
[128]: https://github.com/lambdasistemi/cardano-node-clients/pull/128
[129]: https://github.com/lambdasistemi/cardano-node-clients/pull/129
[132]: https://github.com/lambdasistemi/cardano-node-clients/pull/132
[134]: https://github.com/lambdasistemi/cardano-node-clients/pull/134
[135]: https://github.com/lambdasistemi/cardano-node-clients/pull/135
[137]: https://github.com/lambdasistemi/cardano-node-clients/pull/137
[138]: https://github.com/lambdasistemi/cardano-node-clients/pull/138
[140]: https://github.com/lambdasistemi/cardano-node-clients/pull/140
[141]: https://github.com/lambdasistemi/cardano-node-clients/pull/141
[144]: https://github.com/lambdasistemi/cardano-node-clients/pull/144
[148]: https://github.com/lambdasistemi/cardano-node-clients/pull/148
[151]: https://github.com/lambdasistemi/cardano-node-clients/pull/151
[154]: https://github.com/lambdasistemi/cardano-node-clients/pull/154
[155]: https://github.com/lambdasistemi/cardano-node-clients/pull/155
[157]: https://github.com/lambdasistemi/cardano-node-clients/pull/157
[159]: https://github.com/lambdasistemi/cardano-node-clients/pull/159
[165]: https://github.com/lambdasistemi/cardano-node-clients/pull/165
[167]: https://github.com/lambdasistemi/cardano-node-clients/pull/167
[169]: https://github.com/lambdasistemi/cardano-node-clients/pull/169
[170]: https://github.com/lambdasistemi/cardano-node-clients/pull/170
[171]: https://github.com/lambdasistemi/cardano-node-clients/pull/171
[173]: https://github.com/lambdasistemi/cardano-node-clients/pull/173
[174]: https://github.com/lambdasistemi/cardano-node-clients/pull/174
[175]: https://github.com/lambdasistemi/cardano-node-clients/pull/175
[176]: https://github.com/lambdasistemi/cardano-node-clients/pull/176
[177]: https://github.com/lambdasistemi/cardano-node-clients/pull/177
[i84]: https://github.com/lambdasistemi/cardano-node-clients/issues/84
[i109]: https://github.com/lambdasistemi/cardano-node-clients/issues/109
[i111]: https://github.com/lambdasistemi/cardano-node-clients/issues/111
[i112]: https://github.com/lambdasistemi/cardano-node-clients/issues/112
[i119]: https://github.com/lambdasistemi/cardano-node-clients/issues/119
[i121]: https://github.com/lambdasistemi/cardano-node-clients/issues/121
[i123]: https://github.com/lambdasistemi/cardano-node-clients/issues/123
[i124]: https://github.com/lambdasistemi/cardano-node-clients/issues/124
[i126]: https://github.com/lambdasistemi/cardano-node-clients/issues/126
[i130]: https://github.com/lambdasistemi/cardano-node-clients/issues/130
[i133]: https://github.com/lambdasistemi/cardano-node-clients/issues/133
[i139]: https://github.com/lambdasistemi/cardano-node-clients/issues/139
[i142]: https://github.com/lambdasistemi/cardano-node-clients/issues/142
[i147]: https://github.com/lambdasistemi/cardano-node-clients/issues/147
[i150]: https://github.com/lambdasistemi/cardano-node-clients/issues/150
[i152]: https://github.com/lambdasistemi/cardano-node-clients/issues/152
[i153]: https://github.com/lambdasistemi/cardano-node-clients/issues/153
[i156]: https://github.com/lambdasistemi/cardano-node-clients/issues/156
[i158]: https://github.com/lambdasistemi/cardano-node-clients/issues/158
[i162]: https://github.com/lambdasistemi/cardano-node-clients/issues/162
[i163]: https://github.com/lambdasistemi/cardano-node-clients/issues/163
[i164]: https://github.com/lambdasistemi/cardano-node-clients/issues/164
[i166]: https://github.com/lambdasistemi/cardano-node-clients/issues/166
[i168]: https://github.com/lambdasistemi/cardano-node-clients/issues/168
[i172]: https://github.com/lambdasistemi/cardano-node-clients/issues/172
