---
topic: coin-mechanism
type: technical
shape: explore
decision: Which minting/consensus mechanism for succinctcoin achieves hardware- and capital-agnostic fair rewards (every node equal, uptime-only advantage), how demand-dynamic emission and invitation-graph Sybil defense shape reward allocation, and whether the JS/libp2p/big.js/Electron stack supports it under test-first design
preset: standard
subagents: normal (3)
max_sources_per_round: 8
max_depth: 2
validation: normal
red_team: off
mode: run
created: 2026-12-13
status: complete
---

# Research brief — coin-mechanism

## Decision this research serves

Which minting/consensus mechanism for succinctcoin achieves hardware- and
capital-agnostic fair rewards (every node equal, uptime-only advantage), how
demand-dynamic emission and invitation-graph Sybil defense shape reward
allocation, and whether the JS/libp2p/big.js/Electron stack supports it under
test-first design.

## Approved plan (plan gate, approved in conversation 2026-12-13)

Run natively (web fan-out), technical/explore shape, breadth-first topology,
standard preset (3 subagents, 8 sources/dimension/round, depth 2, validation
normal, red team off). User approved "Run here now" + "All four dimensions".

### Dimensions

- **D1 — Hardware/capital-agnostic fairness mechanisms (deepest).** What exists
  and why each falls short of purchase-invariance: ASIC-resistant PoW,
  PoSpace/PoST, PoET, VRF lotteries, Proof-of-Personhood, contribution
  minting; failure-mode map; creative candidate mechanisms; attack analysis.
- **D2 — Invitation-graph Sybil defense.** SybilGuard/SybilLimit lineage,
  invitation-only/referral-anchored rewards, quadratic mechanisms, mutual-invite
  ring attacks, traceability vs privacy, design improvements.
- **D3 — Demand-dynamic emission.** Elastic supply, fee-market demand signals
  (EIP-1559 family), demand-indexed rewards, honest demand measurement,
  oscillation/hoarding/gaming failure modes, coupling with D2.
- **D4 — JS implementation reality.** libp2p vs the discovery spec (no hardcoded
  bootstrap, dial-by-address, relays, ranked neighbor lists), big.js pitfalls,
  Electron-as-node trade-offs, pure-function/clean-architecture mapping to
  Vitest red/green TDD.

### Standing rules

Every claim cited (publisher, date, access date); no training-data-only
conclusions; project context shapes queries only, never evidence; thin data
reported as thin.

## Outputs

- `research-coin-mechanism.md` — the report (main deliverable)
- `digests/d{1,2d3,4}-r{1,2}-1.md` — six round digests (research memory)
- `claims.md` — claims ledger (decision/source/claim/event entries)
- `research-briefing.html` — regenerable briefing face (output_format: auto, interactive run)

## Run log

- 2026-12-13: run bound; plan approved; round-1 fan-out (3 subagents).
- 2026-12-13: round-1 digests landed (d1, d2d3, d4); ledger opened.
- 2026-12-13: round-2 fan-out on leads; digests landed; depth cap reached.
- 2026-12-13: verification pass (normal): 8 load-bearing claims spot-checked
  against independent sources — 6 verified, 2 partially verified (VoteTrust
  sub-details; Viswanath "inversion" phrasing); report corrected accordingly.
- 2026-12-13: report assembled; mechanical citation check passed (70/70);
  structure-lens polish applied (exec-summary condense, D1 table, cross-dimension
  merge, rec-4 checklist, reading path); prose-lens polish applied (D3 dangling
  modifier, demand-indexed terminology unification, exec-summary agreement fix);
  semantic citation check + prose review by fresh-context reviewers; HTML briefing
  rendered (research-briefing.html, self-contained, 70 source rows, 82 badges).
- 2026-12-13: semantic citation check resolved — 16 priority citations verified
  against sources; 1 hard defect fixed ([3] misattributed EtHash quote), 2
  overstatements softened ([10] "explicitly punt", [36] Ampleforth causality),
  2 understated hedges strengthened ([22] inversion confirmed in paper text,
  [21] dataset figures confirmed); report + appendix corrected, ledger updated,
  citations re-checked (70/70 ok), briefing rebuilt. Run complete.