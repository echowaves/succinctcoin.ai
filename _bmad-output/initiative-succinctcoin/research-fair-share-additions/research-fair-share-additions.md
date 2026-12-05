---
title: "Design review: five proposed additions to the fair-share mechanism"
template: design-review
version: 1.0.0
description: "Pressure-test of five founder-proposed mechanisms against the forge's locked decisions and the retrieved emission evidence."
status: complete
created: 2026-12-03
updated: 2026-12-03
initiative: initiative-succinctcoin
reviews: "forge-succinctcoin/forge-succinctcoin.md"
evidence:
  - "../research-block-emission-design/research-block-emission-design.md"
  - "digests/presence-and-attestation.md (pending)"
  - "digests/dilution-and-fee-caps.md (pending)"
---

# Design review: five proposed additions to the fair-share mechanism

Five ideas were proposed on 2026-12-03. Each is taken seriously here: what it gets right, what breaks it, and whether it conflicts with a decision already locked in the forge (`../forge-succinctcoin/forge-succinctcoin.md`) or contradicted by retrieved evidence (`../research-block-emission-design/`). Nothing below is accepted; the founder decides.

**Status 2026-12-03 (later same day):** idea 1 was **withdrawn by the founder**; both research digests landed, and their findings are folded in below. Two consequences changed my own recommendations: the square-root convexity repair proposed for idea 2 is **retracted** (evidence below), and the anchor question opened by withdrawing presence is answered separately in `../research-hardware-neutral-anchors/research-hardware-neutral-anchors.md`. This document stays as the review of record for ideas 2–5.

## Table of Contents

- [Verdict table](#verdict-table) — five ideas, one line each
- [Terminology: there is no mining here](#terminology-there-is-no-mining-here) — why the word matters
- [Idea 1 — proof of presence, hardware-free](#idea-1--proof-of-presence-hardware-free)
- [Idea 2 — reward inversely proportional to queue length](#idea-2--reward-inversely-proportional-to-queue-length)
- [Idea 3 — reputation-gated individual rate, capped](#idea-3--reputation-gated-individual-rate-capped)
- [Idea 4 — supply/demand emission targeting healthy inflation](#idea-4--supplydemand-emission-targeting-healthy-inflation)
- [Idea 5 — fees from supply/demand, capped at 1% per transaction](#idea-5--fees-from-supplydemand-capped-at-1-percent-per-transaction)
- [The one decision that decides the product](#the-one-decision-that-decides-the-product)
- [What survives, as a proposal](#what-survives-as-a-proposal)

## Verdict table

| # | Idea | Verdict | Primary reason |
|---|---|---|---|
| 1 | Proof of presence, hardware-free | **Withdrawn by the founder 2026-12-03** | Analysis retained for the record; alternatives reviewed in `../research-hardware-neutral-anchors/research-hardware-neutral-anchors.md` |
| 2 | Reward ∝ 1/queue length | **Right invariant, wrong lever** | Delivers a participation-invariant total issuance (useful for open question 4) but dilutes honest operators first, oscillates under slow human actuators, and does not close cross-lineage aggregation |
| 3 | Reputation-gated rate | **Breaks the founding value** | Replaces capital-plutocracy with history-plutocracy; entrenches the genesis cohort (a rejected mechanism in new clothes) and concentrates new power on the endorsement layer, where both recorded failures happened |
| 4 | Supply/demand emission | **Least evidenced family available** | Dynamic target inflation demonstrably moves margins and not participation (Cosmos, Polkadot), and adds a governance-capture surface plus a demand oracle to attack |
| 5 | Fee capped at 1% per transaction | **Fixes the wrong variable** | A fee cap disables price rationing; under congestion allocation falls to non-price rules — priority by identity or queue position — which is the exact regression this design exists to prevent |

## Terminology: there is no mining here

Four of the five ideas say *mining*. The design has no mining: production is a lottery turn that circulates (lock: "recency-weighted probabilistic draw over members"). The word is not pedantry — "mining" carries an implicit per-unit-of-work reward rule, which is precisely the allocation property this chain exists to abolish. Every sentence written with "mining" in it will be implemented as work-proportional payout by whoever builds it. Vocabulary fix proposed: **production**, **producer**, **turn**.

## Idea 1 — proof of presence, hardware-free

**What it gets right.** Presence is already load-bearing here, in the safe role. The lock that defeats dormancy farming reads "cap accrual and require *presence*" — so an idle identity cannot bank maximum weight. Hardware-agnosticism is likewise already guaranteed structurally: a lottery draw gives a Raspberry Pi the same odds as a rack, which no proof-of-work variant ever managed (measured: a home rig grosses $0.09/year against roughly 1,314 kWh; commodity mining needs power under $0.14/kWh since June 2018 — *PLOS ONE* 2023).

**What breaks it.** Two things, and both were decided once already.

*The squeeze inequality.* Carrying an identity must cost an attacker more than the expected reward (and less for honest operators) or Sybil entry is profitable. Presence costs the attacker and the honest operator **the same** — one running process on one box — so it cannot produce that asymmetry. This is the derivation that killed every "just be online" proposal in the forge, and it applies unchanged.

*Attestation resolves to hardware — and the retrieved evidence says so flatly.* "Prove you are this one live device" has a short list of implementations: TEEs (SGX/TrustZone/Secure Enclave), attested boot, SIM/eSIM, geolocation, or an identity registry operator. The forge rejected both branches: *"An enclave is specialised hardware whose vendor can enrol identities by the million — it reinstates exactly the gatekeeper the design exists to abolish"*, and proof-of-personhood was declined because it needs a permanent registry and excludes everyone without documents. Retrieved evidence (`digests/presence-and-attestation.md`) turns that from principle into fact:

- **Every deployed "one live device" proof runs on vendor silicon or a vendor-built device**, so an attestable-presence coin silently becomes a cloud-VM coin. Intel deprecated SGX from client CPUs in its 2021 pivot, and *TEE.Fail* (IEEE S&P 2026) broke server-grade TEEs at the DDR5 bus while noting most deployments assume stronger guarantees than they actually get.
- **Presence proofs are state-switchable.** Spain ordered World to halt biometric collection on 2024-03-06; Thailand ordered a halt plus deletion of 1.2 million people's iris data in Nov 2025. A chain whose earning right depends on such a proof inherits someone else's regulator.
- **The one quantitative audit of "hardware-agnostic" claims found them mostly false** — and, awkwardly for us, found correctly-parameterised PoS *more* egalitarian than every hardware scheme measured (Karakostas et al., 2019). An informed reader will cite this; the answer is that equal-weight draw is not capital-weighted PoS, but the brief must stop leaning on "hardware-agnostic" alone as the differentiator.
- **Presence works only as a bounded rate-limiter**, which is where the design already uses it: Encointer's one-meetup-per-ceremony with five-ceremony reputation decay, and RLN's membership-weighted rate limiting. No system found rewards raw uptime *and* avoids genesis entrenchment or idle-node gaming, and **no presence-attestation system publishes any measured Sybil outcome** — we would be first-movers on the measurement, not the design.
- **Uptime as a reward basis is worse than presence.** Clustered operators show 1.8×–4.5× excess correlated attestation failures; Ethereum's inactivity leak — the standard remedy — is itself exploitable (first leak May 2023); residential/NAT'd reachability failures are common enough to have spawned a commercial diagnostic product, which is exactly why the lock says *"never a demotion for a miss, because unreachable measures NAT type and transit links, not honesty."*
- **Helium is the terminal case study.** HIP-149 (start-date 2026-06-02, approved 2026-07-06) retired Proof-of-Coverage on both Mobile and IoT, PoC emissions bucket → 0, with the stated reason that PoC *"pays for existing rather than for serving subscribers"* — rewardable bytes rose ≈24K→≈97K GB/day (June 2025→April 2026) while HNT more than halved in price, and Nova unilaterally cut the payer-rate reference from $0.50/GB to ≈$0.10/GB before the vote. A presence-rewarded network at scale did not survive contact with its own economics.

**Repair.** Keep presence where it already sits — as a **guard on weight accrual**, not as the source of weight. Weight stays conserved per lineage (lock), which is hardware-agnostic by construction and needs no attestation primitive at all. If the founder wants presence *strengthened*, the honest version is reachability-challenged-but-not-penalised: a member must answer a challenge to accrue weight in that window, and failing costs only that window's accrual, never standing — consistent with the existing "never a demotion for a miss" rule.

## Idea 2 — reward inversely proportional to queue length

**What it gets right, and it is genuinely valuable.** If total issuance is fixed and split across N producers, then **issuance per lineage is invariant to participation**: doubling the operators halves the rate each, so adding nodes cannot increase anyone's slice. That is exactly the property open question 4 needs — the research verdict was that the design object is *issuance per lineage*, one number setting both honest viability and Sybil payoff. And it makes duplicate nodes pointless for the reason the founder wants.

**What breaks it.** Four problems, in order of severity.

1. **It prices out the honest operator first.** Per-node dilution is a tragedy of the commons: each added identity is individually profitable until marginal reward falls below cost, and by then N has already grown past honest break-even. The retrieved evidence shows what that endgame looks like when it happens by market pressure instead — NEAR's own census: *"At today's 2.5% and spot price, 269 of those 424 do not cover opex from commission alone"* (HSP-029, vote closed 2026-11-02); Filecoin pays ~$1.76/TiB-year against its own $30/TiB-year price card with provider counts down **−87%**. Inverse-N hands the same outcome to any actor willing to run more identities, and it hurts the segment named in *Who it serves* before it hurts anyone.
2. **Negative feedback with slow actuators oscillates rather than settles — measured.** Reward falls as N rises; operators leave when reward < cost; N falls; reward rises; they return. Difficulty adjustment is the deployed instance of this loop, and its ringing is documented: Bitcoin produced four separate down→up sign-flip pairs across 2025–2026, including **−11.15% on 2026-02-07 immediately followed by +14.72% on 2026-02-19**, ending *above* the pre-drop level (block-level difficulty at heights 933,408 / 935,424 / 937,440, mempool.space API, accessed 2026-12-03). The protocol's ±4× clamp essentially never binds — the largest modern move is 14.7% of a 300% ceiling — so the instability lives comfortably inside the allowed band rather than being prevented by it. Ethereum's difficulty bomb is the pure case: an intentionally armed inverse-participation feedback **overridden five times in ~4.8 years** and still armed at the Merge, ~7,079 blocks from predicted firing (`digests/dilution-and-fee-caps.md`). A chain whose whole promise is a dependable turn for an ordinary home operator cannot ship a reward that saw-tooths like this.
3. **It solves the wrong Sybil gap.** Conserved lineage weight already makes extra nodes worth zero *inside* a lineage — amplification factor exactly 1, which is strictly stronger than dilution. What remains unclosed is **cross-lineage aggregation** (a root accumulating slices across many lineages), and inverse-N does nothing there: identities under separate roots still add share.
4. **It taxes honesty to subsidise attack.** Under public dilution, an attacker adding 10,000 identities imposes cost on every honest operator at once. Honest actors pay for the attacker's choice — a self-inflicted eclipse of income with no counterparty to blame and no rule to enforce against.

**Repair.** Keep the *invariant*, drop the *mechanism*: fix **issuance per lineage** by construction (a per-lineage budget that decays toward a floor, total issuance derived from lineage count rather than node count), so adding nodes under your own root changes nothing and adding roots is the only way to earn more — which is exactly what the endorsement gate controls. Then diminishing marginal reward for duplicate identities comes from conserved weight, not from a public signal that everyone pays for. **And a retraction.** My earlier suggestion that square-root convexity (√k reward for k identities) could replace 1/N does not survive the evidence and is withdrawn. Its own authors published why: a fully Sybil-resistant quadratic-funding mechanism degenerates into plain donation with zero matching. The only multi-round measured Sybil rates for any live quadratic deployment are Gitcoin's — **5.14% → 29.71% → 12.44% → 35.93% → 23.08%** across GR11–GR15 (FDD "GR15 Fraud Report", 2022-10-05, verified against the primary forum post) — and after countermeasures were introduced, measurement itself was abolished (squelching off from GG19; fraud-detection workstream dissolved April 2023), so no clean post-countermeasure figure exists anywhere. √-convexity inherits the distinct-identities assumption and provably loses to split identities. Conserved lineage weight remains the only lever that makes duplication worth zero rather than merely smaller.

## Idea 3 — reputation-gated individual rate, capped

**What it gets right.** "Easy to lose, difficult to gain" is the correct asymmetry for a penalty surface, and the design already implements it: slashable bonds forfeited on misbehaviour, endorsers losing weight under the negligence clause, reputation decayed over time, revocation for cause with challenge and appeal. Also correct: a **cap** on any individual rate.

**What breaks it.** Making reputation a multiplier on *income* rather than a gate on *penalties*:

1. **It is the rejected mechanism wearing a different hat.** The forge rejected *"Reputation from uptime or elapsed time alone. A time-integral cannot be caught up, only started earlier — it entrenches whoever ran racks first."* Reputation that compounds with tenure and gates income has the identical structure: whoever arrived first earns more forever, which is precisely the "genesis cohort" objection raised against this design at the very start of the project.
2. **It replaces one plutocracy with another.** The brief's whole grievance section is that reward tracks resources rather than contribution. Reputation-weighted income does not remove that mapping; it swaps capital for accumulated social/operational history, which is also unevenly distributed, also hoarded by incumbents, and — unlike capital — **not verifiable off a public ledger without trusting the very graph under attack**.
3. **It puts new power on the weakest link.** Both recorded failures of rotating-producer systems were capture through the endorsement/voting layer (DPoS: top 5% of voters hold >95% of stake, arXiv:2201.06187; Steem: $7.47M of converted voting power seized the committee "within one hour", ACM CCS 2023). Reputation-gated income makes that layer directly monetizable, which strengthens exactly the attack the brief already flags as its highest-risk claim (open question 8).
4. **It re-opens the market the forge closed.** The rejection of stake-weighted advantage notes *"any scarce valuable entry right gets priced off-chain."* An income multiplier is such a right: high-reputation identities get rented or sold, which resurrects delegation-as-a-service — already listed as an unclosed weak point ("unstoppable") — with a new economic engine behind it.
5. **It contradicts the locked reputation input.** The lock specifies reputation is measured as *breadth of settled value across distinct other lineages, decayed, volume ignored on purpose*, and it exists to let an honest node graduate into independence — not to scale payouts.
6. **The one measured case of contribution/reputation-gated payout went badly.** GitcoinDAO's fraud investigation (FDD "GR15 Fraud Report", 2022-10-05) is the only hard Sybil outcome published for a reputation-gated reward scheme: **23% of contributors** (9,176 of 39,758) and **33.46% of contributions** (155,683 of 465,267) were flagged Sybil, $285k of matching was squelched, and Sybil donation value ran 17.5% ($225k of $1.3m). Reputation gating did not deter duplication there; it priced it. *(Source: `digests/presence-and-attestation.md`.)*

**Repair.** Keep reputation where it is: a **gate** (graduation into independence) and a **penalty surface** (bond forfeiture, weight loss on negligence). If the founder wants tenure recognised in income at all, the only version consistent with "every node equal" is recency — which the draw already uses — never cumulative history.

## Idea 4 — supply/demand emission targeting healthy inflation

**What it gets right.** It correctly identifies that issuance must respond to something, and "healthy inflation" is a legitimate target to state. The retrieved verdict supports one part of it: a **positive, predictable subsidy is unavoidable** — Bitcoin's fee share of miner revenue is 0.63% on a trailing-year mean (down from 9.42% in Jan-2024) and Dogecoin's is 0.015–0.089%, so no chain has demonstrated fees absorbing the subsidy; modelling says removing the reward makes deviation rational at a very small fee share unless a base fee **plus a fee floor** exists (arXiv:2606.05503, June 2026, preprint).

**What breaks it.** Dynamic target inflation is the *least evidenced* family in the corpus, and what evidence exists is negative on the property you'd want:

- **Cosmos Hub Prop 848** cut the inflation ceiling 20%→10% at 65.7% bonding (passed 2023-11-25). Three years later bonding is **lower** (63.8%), the validator set sits pinned at its administrative cap of 180, one validator holds **19.0%** of bonded stake, Gini ≈0.79 — and a stale `blocks_per_year` means the chain has actually been paying ≈12.7%, not 10%. Rate changes moved margins, not participation.
- **Polkadot** hard-capped at 2.1B DOT and cut annual issuance ~54% (Ref #1710, executed 2025-09-15); follow-on allocation changes then swung validator rewards **+~85%/day** and nominators **−~70%** by 2026-07-09, with treasury burns reported suspended. Allocation design re-cut income violently while the "supply/demand" schedule sat unchanged.
- Two new attack surfaces arrive free: a **demand oracle** (what signal sets the rate, and who can inflate that signal?) and **governance capture of the rate** — the exact layer where DPoS and Steem were taken.

**Repair.** State inflation as a *constraint*, not a controller: **fixed issuance per lineage, decaying on a published curve toward a permanent floor**, with no feedback loop in v1. Predictability is what schedules demonstrably buy (auditability, reproducibility); they buy nothing monetary, so do not claim that — the retrieved finding is that scheduled halvings have shrinking price and volatility effects (JRFM, 2025-05-01) and a perfectly certain schedule makes prices *pure* demand shocks rather than damping them (Baur & Dimpfl, JIMF, 2019). If a feedback loop is ever added, it must be bounded, slow, and unit-tested as a pure function.

## Idea 5 — fees from supply/demand, capped at 1% per transaction

**What it gets right.** Two-sided pricing (base fee responding to demand) is the well-understood part of EIP-1559 and worth adopting in shape. Capping *volatility* protects ordinary users from fee lottery draws.

**What breaks it — a cap on level, not volatility.**

1. **It disables price rationing, and something else must allocate blockspace — documented in every deployment where price was removed.** The substitutes are worse for a fair-share design, and each is a real system rather than a hypothesis: **Nano** replaced fees with a *balance-weighted* 63-bucket round-robin scheduler plus LRU prioritisation within buckets (Nano Docs, "Protocol Design – Spam"; bucket structure from V27 source) — capital rationing, silently; **XRPL** queues transactions and gives zero-cost `SetRegularKey` key-resets top priority (XRPL Docs, "Transaction Cost"); **Ethereum's** post-1559 block space is sold by an end-of-block builder bid documented in Flashbots' own MEV-Boost spec, i.e. inclusion bought outside the protocol-set fee entirely; **Solana's** 5000-lamport base fee is explicitly not the rationing layer, and its live work (SIMD-0553) raises *resource* pricing while leaving priority fees untouched. Across the corpus, chains under spam pressure move toward pricing resources better — never toward capping the fee level; **Algorand has never raised its minimum fee in source**. So a 1% ceiling does not remove rationing by wealth or status; it guarantees that rationing happens off-ledger and out of view. That is the precise regression this chain exists to prevent — and under idea 3 it would mean rich-reputation nodes jumping the queue.
2. **1% of value inverts fairness.** Making the fee proportional to transferred value taxes large sends more in absolute terms and makes dust near-free: a $5 send pays $0.05, a $5M send pays the cap, and a spammer sending 10 million satoshis pays effectively nothing. A spam floor needs a *minimum* fee, not a maximum one.
3. **It forecloses the only remaining security funding.** The retrieved evidence is that activity-linked burning goes inert exactly when blockspace is cheap — Ethereum burned ≈13–17 ETH/day on 2026-11-29 against a post-Merge issuance baseline of ~1,700 ETH/day, with blob space clearing at ≈$0.0075/blob at 10–38% of target usage (a price collapse, not a usage collapse) — and Celestia's governance now calls blob fees too "marginal" to offset dilution (2026-11-07). A protocol that caps its own fee ceiling guarantees fees can never grow into the security role, so permanent subsidy dependence is written in at launch. That is acceptable **only if stated as such** — which argues for the floor-and-decay schedule in idea 4's repair rather than against it.
4. **The cap needs a definition before it can be evaluated.** 1% of what — transferred value, or fee relative to a network base unit? Per-transaction or per-byte? *(Field evidence on capped-fee and free-transaction chains, dust economics, and measured non-price rationing is being gathered in `digests/dilution-and-fee-caps.md`, pending.)*

**Repair.** Cap **adjustment speed**, not level — and this is not an invention: it is what EIP-1559 actually specifies (authors, 2019-04-13; accessed 2026-12-03). The protocol holds a base fee that "moves up or down each block according to a function of gas used in parent block and gas target," so that "the maximum difference in base fee from block to block is predictable" and wallets can set fees reliably — while a separate **priority fee** carries the congestion bidding, and a user's `max_fee` bounds their own total cost. That gives users exactly the predictability idea 5 wants without forbidding price from clearing the market. Add a small absolute minimum fee so spam has a floor to pay. If the founder wants a headline guarantee, express it as "median fee stays within a stated band under normal load" — measurable, and it does not break congestion control.

**Corroboration worth quoting in the brief.** EIP-1559's own motivation section warns against the fee-only future this idea would entrench: *"In the long run, blockchains where there is no issuance (including Bitcoin and Zcash) at present intend to switch to rewarding miners entirely through transaction fees. However, there are known issues with this that likely leads to a lot of instability, incentivizing mining 'sister blocks' that steal transaction fees, opening up much stronger selfish mining attack vectors, and more. There is at present no good mitigation for this."* A protocol-enforced fee ceiling makes that unmitigated dependence permanent by construction.

## The one decision that decides the product

**Does reputation ever touch income, or only penalties?**

- **Penalties only** keeps the founding claim intact: every member has an equal, non-purchasable chance, tenure earns nothing, and the endorsement layer stays a gate rather than a market.
- **Income-scaled reputation** is a coherent product too — but it is a different product: a meritocratic oligarchy where early, well-connected operators earn more, which is exactly the grievance the brief's *Problem* section documents about everyone else. It also raises the risk on the layer already flagged as this design's highest-risk unproven claim.

This fork should be settled before Sofia writes requirements; both branches cannot be specified in one document.

## What survives, as a proposal

None of it is accepted — these are proposals for the founder to weigh:

1. **Rename mining → production / producer / turn** throughout the corpus, before anything gets built on the wrong reward rule.
2. **Keep presence as a guard** (challenge-response gates that window's accrual; failure costs accrual only), never as the weight source, and never via attestation hardware.
3. **Adopt idea 2's invariant, not its mechanism**: issuance fixed *per lineage*, decaying toward a permanent floor; total issuance derived from lineage count, not node count. This is the strongest contribution in the set and it directly answers open question 4.
4. **Reputation stays a gate and a penalty surface**, with the existing "easy to lose, hard to gain" asymmetry — as locked. Cap any individual rate; do not multiply income by tenure or history.
5. **Inflation as a published curve with a floor**, no demand feedback in v1, no oracle, no governance knob on the rate.
6. **Fees: bounded adjustment speed + absolute minimum fee**, maximum left open; drop the 1% ceiling. State plainly that fees are not expected to fund security, so the floor matters.
7. **Both research digests landed** (`digests/presence-and-attestation.md`, `digests/dilution-and-fee-caps.md`) and their findings are folded into the sections above. Two of them overturned things I had proposed: square-root convexity (retracted — Gitcoin's quadratic mechanism measured 23–36% Sybil across five rounds, and its own authors showed a fully Sybil-resistant version degenerates to plain donation), and the framing of idea 1 as merely risky rather than uneconomic (Helium retired Proof-of-Coverage outright for paying "for existing rather than for serving subscribers"). One claim in this review was softened by evidence: Chia's arms race is evidenced in **storage hardware** — HDD, NVMe/SSD, purpose-built motherboards, cloud-provider bans — with zero dated sources for GPU plotting, so the corpus says storage-class, not GPUs.
