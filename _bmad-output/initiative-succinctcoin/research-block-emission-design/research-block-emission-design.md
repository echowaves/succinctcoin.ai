---
title: "Which emission schedules actually work — and what a fair-share chain can use"
template: research-run
version: 1.0.0
description: "Synthesis of four retrieved digests on block emission design, for the SuccinctCoin brief's open question 4."
status: complete
created: 2026-11-29
updated: 2026-11-30
initiative: initiative-succinctcoin
answers: "brief-succinctcoin/brief-succinctcoin.md#open-question-4"
digests:
  - digests/emission-theory.md
  - digests/fixed-and-decaying-supply.md
  - digests/activity-linked-and-burn.md
  - digests/inflation-funded-participation.md
---

# Which emission schedules actually work — and what a fair-share chain can use

Four digests, retrieved 2026-11-29/30, each claim carrying publisher, publication date and access date; preprints labelled. Read the digests for numbers and citations — this file is the decision-grade summary, not the evidence store.

## Table of Contents

- [Verdict](#verdict) — no schedule buys decentralization; shape beats level
- [What has been demonstrated](#what-has-been-demonstrated) — five findings with sources
- [Ranking against SuccinctCoin's three constraints](#ranking-against-succinctcoins-three-constraints) — A income, B Sybil, C security budget
- [Design consequences](#design-consequences) — two-part tariff, per-lineage floor, no burn reliance, reproducible curve
- [Thin or missing](#thin-or-missing) — where no evidence exists

## Verdict

**No chain has demonstrated that an emission schedule buys decentralization, price stability, or value retention.** What the retrieved evidence supports is narrower and more useful: a positive, predictable subsidy is required; **how it is allocated moves outcomes far more than how much there is**; and changing the *rate* reliably changes operator margins while almost never changing participation. For a chain that allocates production equally among members, the binding constraint is not picking a curve — it is the per-identity subsidy floor, which is exactly where Sybil economics and honest-operator viability collide on the same lever.

## What has been demonstrated

**1. Zero or fee-only security fails, and fees are not growing into the job.** Bitcoin's fee share of miner revenue measured two independent ways on 2026-11-29: **0.705%** (mempool.space, blocks 977,961–978,104) and a trailing-365-day mean of **0.63%**, down from 9.42% in Jan-2024; Dogecoin's is 0.015–0.089%. No chain has shown fees absorbing a decaying subsidy. Modelling agrees: with the block reward removed, deviation from honest mining becomes privately optimal at a very small fraction of fees, and stability returns only with a base fee **plus a fee floor** plus an adaptive block-size rule (*Bitcoin After Block Rewards*, arXiv:2606.05503 / SSRN 6796958, 2026-06-03 — preprint).

**2. Allocation shape beats level.** Stake-proportional payout provably compounds wealth even under fully honest play (*A novel approach to alleviate wealth compounding in PoS*, Springer P2P, online 2024-02-22 — peer-reviewed); a two-part tariff (large producer share + small universal share) reduces concentration without collapsing participation, while the maximally equitable allocation destroys participation incentives. Peer-reviewed DSN 2020 modelling of Algorand-style participation shows a *small* number of under-rewarded nodes defecting can halt block production entirely — equal-per-block is not automatically safe.

**3. Rate changes move margins, not participation.** Cosmos Hub's Prop 848 cut the inflation ceiling 20%→10% at a 65.7% bonded ratio (passed 2023-11-25); three years later bonding is **lower** at 63.8%, the validator set is pinned at its administrative cap of 180, one validator holds **19.0%** of bonded stake, Gini ≈0.79 — and a stale `blocks_per_year` means the chain has actually been paying ≈**12.7%**, not 10%. Injective (~46% bonded across a 5× ceiling cut), Avalanche (601→612 validators in ten weeks post-Helicon) and NEAR (342→413 through a halving) reproduce the stickiness. Where validator counts moved sharply it was administrative (Injective 60→45; Polkadot 600→320), not economic.

**4. Subsidy buys bodies, not weight.** Algorand paid validators for the first time on 2025-01-23: **+179%** nodes within a month and Foundation stake down 63%→21% — yet the only academic measurement covering it ranks its consensus power the most concentrated in a cross-chain sample.

**5. There is an entry-threshold band, and inside it issuance funds concentration by construction.** The small operator's zero-real-yield crossing sits strictly below the large operator's (≈70M vs ≈90M ETH staked; 28.3M vs 28.7M under a capped curve), so as aggregate stake grows, honest small operators go broke first. Chain-side censuses agree: NEAR's HSP-029 published the only per-pool break-even census any chain has produced — *"At today's 2.5% and spot price, 269 of those 424 do not cover opex from commission alone. At 1.6% that number is 302"* (vote closed 2026-11-02 at 99.96% veNEAR); Avalanche prices a viable validator at $330/month income against $150 cost with **52.8%** of validators holding zero delegations; Filecoin pays ~$1.76/TiB-year against its own $30/TiB-year price card while provider counts fell **−87%**. Helium is the terminal case: **1.60 HNT minted for every 1.00 reaching an operator**, an earnings floor set by the company rather than the market, and Proof-of-Coverage retired outright in mid-2026.

**6. Activity-linked burning is a supplement that goes inert exactly where success looks best.** Measured 2026-11-29: Ethereum's base-fee burn ≈**13–17 ETH/day** (own `eth_feeHistory` sample vs Blockchair's 24h figure) against a post-Merge issuance baseline of ~1,700 ETH/day, with base fees ~0.1 gwei and blob space clearing at ≈$0.0075/blob at 10–38% of target usage — a price collapse, not a usage collapse. Celestia's governance says blob fees are too "marginal" to offset "systemic dilution from the native inflation schedule" (2026-11-07) and has commissioned revenue-responsive issuance research. Polkadot hard-capped at 2.1B DOT and cut annual issuance ~54% (Ref #1710, executed 2025-09-15) — then follow-on allocation changes swung validator rewards **+~85%/day** and nominators **−~70%** by 2026-07-09.

**7. Predictability buys execution, not value.** Scheduled halvings have shrinking price and volatility effects (JRFM, 2025-05-01), and a perfectly certain supply schedule makes prices *pure* demand shocks rather than damping them (Baur & Dimpfl, JIMF, 2019-10). The April 2024 halving produced no miner capitulation (638 EH/s in the week after → ~1,003 EH/s by late 2026) — security budgets are sticky, which says nothing about long-run affordability.

## Ranking against SuccinctCoin's three constraints

The brief needs an emission rule that simultaneously (A) pays a residential operator something real, (B) pays too little per identity to make wallet farms worth running, and (C) survives cheap fees. Ranked by how much retrieved evidence supports each family on all three:

| Schedule | A: honest income | B: anti-Sybil | C: survives cheap fees | Evidence verdict |
|---|---|---|---|---|
| **Two-part tariff** (large producer share + small capped universal share) | Best supported — keeps participation incentives that equal-per-block can destroy | Only family with theory behind a *bounded* per-identity share | Neutral | Supported in theory (peer-reviewed + preprint); **no production deployment measured** |
| **Fixed supply / halving decay** (BTC, LTC) | Fails as aggregate stake/capital grows; small operators break even first | Poor — subsidy attaches to capital or hash, not identity | Worst — 0.63% fee share means the cliff is real and growing | Curve buys auditability, not decentralization or value |
| **Constant additive inflation** (DOGE) | Executes exactly as designed; no study shows income durability | Poor | Weak — 0.015–0.089% fee share | No evidence it produced a self-sustaining fee economy |
| **Tail emission** (XMR) | Unknown — zero peer-reviewed work found | Untested | Only implemented answer to the cliff, adopted pre-emptively rather than on evidence | Unevidenced but structurally honest |
| **Activity-linked burn** (ETH, and L2 sequencer revenue) | Scales with demand, so it starves exactly when blockspace is cheap | Poor | Fails by construction when fees are cheap | Supplement only; do not build the security budget on it |
| **Dynamic target inflation** (ATOM, DOT-style) | Margins move, participation does not | Poor — allocation redesigns re-cut income violently (DOT +85%/−70%) | Neutral | Demonstrated to move margins and concentration without buying decentralization |

## Design consequences

1. **The per-lineage subsidy floor is the design object, not the curve.** Conserved lineage share already caps how many shares exist; emission must therefore be sized as *issuance per lineage*, and that single number decides both honest viability (A) and Sybil payoff (B). The retrieved evidence says these two are on a collision course in every deployed system: NEAR's census shows most operators already living on capital rather than subsidy.
2. **Prefer a bounded universal share plus a producer share** over equal-per-block, because DSN 2020 shows under-rewarded roles defect and halt; but keep the universal share small enough that identity multiplication cannot earn it back.
3. **Do not rely on burning.** Ethereum's burn is currently ~1% of its issuance baseline; a chain that succeeds at cheap blockspace disables its own security funding.
4. **Expect no monetary benefit from the shape of the curve.** Choose the schedule for security-budget reasons only. Halvings are theatre with shrinking effects.
5. **The emission rule must be reproducible from the specification, indexed to height or time, and unit-tested as a pure function.** Kaspa's realised supply (27.83B KAS) exceeds the cap implied by its own published formula (~20.8B), and its curve was rewritten twice within two months of launch — in a chain whose selling point is that any developer can read the code, an emission function that disagrees with its spec is a fork waiting to happen. This lands directly on the brief's deferred "integer minor units versus configured decimal library" question: minor-unit integers are the only defensible answer once issuance is consensus-critical arithmetic.
6. **Decay toward a floor, not zero.** Zero issuance is unsupported; Monero's permanent tail is the only implemented precedent, adopted pre-emptively and never studied.

## Thin or missing

- **Filecoin small-provider economics could not be re-verified** on 2026-12-03 (every endpoint returned 429 or DNS failure). The ~$1.76/TiB-year figure, the $30/TiB-year price card and the −87% provider decline in *What has been demonstrated* §5 are therefore **carried forward unconfirmed** — treat as indicative of direction, not as a citable number.
- **Zero** peer-reviewed work on Monero's tail emission (OpenAlex title+abstract search, 2026-11-29), none on Kaspa's curve, and **none linking any issuance rule to holder concentration** — the question this run most needed is unanswered in the literature.
- No rigorous cross-model comparison study (burn vs fixed vs dynamic) exists in the reachable corpus.
- Ethereum current gross issuance and 2024–26 deflation-day counts, Polkadot on-chain issuance reconciliation, and L2 sequencer net-income series: thin or unretrievable.
- The single most on-point quantitative study (SSRN DOI 10.2139/ssrn.6816419, 2026-01-01; attack cost <36% of security budget, −47% hash rate in its adverse scenario) is a **preprint with zero citations**.
- No measured case exists of an emission schedule designed against a Sybil-capped share allocation — which is precisely SuccinctCoin's proposal. It remains unproven territory, and should be claimed as such.
