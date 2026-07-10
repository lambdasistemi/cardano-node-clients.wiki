# Logbook — July 2026

> **Week of Monday 6th** — A LocalStateQuery liveness fix. Root-caused a stuck-response hang where a silently-lost LSQ response wedged every subsequent query, then bounded stalled responses and added connection-scope liveness monitoring, backed by a live-node e2e regression added to the gate.

## Friday 10th

### Bounded LocalStateQuery responses (PV)

Issues: [#182][i182], [#183][i183]

- Merged [fix: bound stalled LocalStateQuery responses #184][184] — closed [#182][i182] and [#183][i183]; bound stalled LSQ responses and monitor LSQ liveness at connection scope so a silently-lost query response no longer wedges every subsequent query; added a live-node e2e regression to the gate

[184]: https://github.com/lambdasistemi/cardano-node-clients/pull/184
[i182]: https://github.com/lambdasistemi/cardano-node-clients/issues/182
[i183]: https://github.com/lambdasistemi/cardano-node-clients/issues/183
