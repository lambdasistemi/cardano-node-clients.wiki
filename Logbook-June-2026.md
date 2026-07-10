# Logbook — June 2026

> **Week of Monday 8th** — Shipping the N2N adversary and aligning the project's front matter. Landed the N2N Adversary module (PV12/Dijkstra-capable) on main, then rewrote the README to a standard structure, refreshed the docs site for the current modules, and added an agent layer (AGENTS.md + repo skill) while thinning CLAUDE.md.

## Monday 8th

### N2N Adversary module (PV)

Issue: [#178][i178]

- Merged [feat(adversary): land N2N adversary module (PV12/Dijkstra-capable) #179][179] — closed [#178][i178]; landed the N2N Adversary module on main

## Friday 12th

### Docs and agent layer (PV)

- Merged [docs: align README and docs site with current code; add agent layer #180][180] — rewrote the README to a standard structure, refreshed the docs site for the current modules (and fixed the site URL), and added an agent layer (AGENTS.md + repo skill) while thinning CLAUDE.md

> **Week of Monday 22nd** — A short week — moved CI release-token minting onto the org-wide GitHub App instead of a per-repo deploy key.

## Monday 22nd

### CI release token from GitHub App (PV)

- Merged [chore(ci): mint release token from CI App instead of deploy key #181][181] — CI now mints a short-lived, scoped release token from the org CI App rather than a per-repo deploy key

[179]: https://github.com/lambdasistemi/cardano-node-clients/pull/179
[180]: https://github.com/lambdasistemi/cardano-node-clients/pull/180
[181]: https://github.com/lambdasistemi/cardano-node-clients/pull/181
[i178]: https://github.com/lambdasistemi/cardano-node-clients/issues/178
