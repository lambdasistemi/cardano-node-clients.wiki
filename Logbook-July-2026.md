# Logbook — July 2026

> **Week of Monday 6th** — A LocalStateQuery liveness fix. Root-caused a stuck-response hang where a silently-lost LSQ response wedged every subsequent query, then bounded stalled responses and added connection-scope liveness monitoring, backed by a live-node e2e regression added to the gate. Saturday closed the loop on the reopened recovery path so LSQ callers recover from a dropped connection instead of failing permanently.

## Friday 10th

### Bounded LocalStateQuery responses (PV)

Issues: [#182][i182], [#183][i183]

- Merged [fix: bound stalled LocalStateQuery responses #184][184] — closed [#182][i182] and [#183][i183]; bound stalled LSQ responses and monitor LSQ liveness at connection scope so a silently-lost query response no longer wedges every subsequent query; added a live-node e2e regression to the gate

## Saturday 11th

### LSQ connection-loss recovery (PV)

- Merged [fix(n2c): recover LSQ callers from connection loss #185][185] — recover LSQ callers after a lost connection so a dropped node connection no longer strands in-flight callers (reopened connection-recovery follow-up to #184)

[184]: https://github.com/lambdasistemi/cardano-node-clients/pull/184
[185]: https://github.com/lambdasistemi/cardano-node-clients/pull/185
[i182]: https://github.com/lambdasistemi/cardano-node-clients/issues/182
[i183]: https://github.com/lambdasistemi/cardano-node-clients/issues/183
