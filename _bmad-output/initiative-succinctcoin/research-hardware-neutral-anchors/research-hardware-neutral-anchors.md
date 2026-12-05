---
title: "Hardware-neutral anchors for the production right"
template: design-review
version: 1.0.0
description: "Review of candidate Sybil/entry anchors after proof-of-presence was withdrawn, against two requirements: hardware-agnostic, and no payoff from buying more hardware."
status: complete
created: 2026-12-03
updated: 2026-12-03
initiative: initiative-succinctcoin
answers: "research-fair-share-additions/research-fair-share-additions.md#idea-1"
evidence:
  - "../research-fair-share-additions/digests/presence-and-attestation.md"
  - "../research-fair-share-additions/digests/dilution-and-fee-caps.md"
  - "../research-block-emission-design/research-block-emission-design.md"
---

# Hardware-neutral anchors for the production right

**Decision recorded:** proof of presence is **withdrawn by the founder on 2026-12-03**. This review takes the requirement down to its two stated conditions and asks what remains that satisfies them.

## Table of Contents

- [The requirement, formalized](#the-requirement-formalized) — R1/R2 and the squeeze inequality
- [What is actually being chosen](#what-is-actually-being-chosen) — anchors vs mechanisms
- [Candidate anchors, ranked](#candidate-anchors-ranked) — table with evidence
- [Ruled out by retrieved evidence](#ruled-out-by-retrieved-evidence)
- [The one that survives, and what it costs](#the-one-that-survives-and-what-it-costs)
- [A second option worth pricing](#a-second-option-worth-pricing) — uniform refundable deposit
- [Consequences for the brief](#consequences-for-the-brief)
- [Unconfirmed figures carried forward](#unconfirmed-figures-carried-forward)

## The requirement, formalized

The founder's two conditions:

- **R1 — hardware-agnostic:** a node's chance of producing must not depend on what machine it runs.
- **R2 — no hardware payoff:** buying more hardware must not increase expected reward. This is the stronger condition; R1 alone is nearly free (any lottery satisfies it), and R2 is what does the work.

Both are instances of one inequality, derived in the forge and unchanged: an identity's carrying cost must exceed its expected reward for an attacker and fall below it for an honest operator — `C_carry ≥ E[R]` for attackers, `< E[R]` honest. Hardware fails this because hardware is a **purchasable resource with no per-identity ceiling**: an actor can acquire arbitrarily many units, so any mechanism that meters a purchasable resource (compute, storage, bandwidth, capital, or attestation-capable devices) hands the attacker a linear scaling lever.

So the question is not "which proof of work is friendliest to home hardware" — every such attempt has been measured as a failure — but **what non-purchasable thing can gate the production right**.

## What is actually being chosen

Two layers get conflated in this discussion; separating them prevents re-litigating dead ideas:

- **The anchor** decides *who counts as one*. It answers Sybil resistance. Candidates are: capital (rejected), hardware (rejected by R1/R2), attested presence (withdrawn today), elapsed time (rejected), social/economic graph structure (locked), and identity registries (declined).
- **The mechanism** decides *when your turn is*, given who counts. Recency-weighted draw with capped accrual, hidden producer, redraw-on-unreachable are locked here. Mechanism choice cannot rescue a bad anchor: an inverse-participation reward rule applied to a purchasable resource just re-prices the purchase.

## Candidate anchors, ranked

Ranked against R1 and R2 only — not against implementation cost or capture resistance, which are reported alongside.

| Anchor | R1 hardware-agnostic | R2 no hardware payoff | What it actually meters | Evidence status |
|---|---|---|---|---|
| **Conserved lineage weight** (locked) | Yes | **Yes — structurally.** Extra nodes add zero weight; amplification factor exactly 1 | Credit: what endorsers are willing to lose on your behaviour. Credit does not scale with hardware purchases | Unproven in production. Its failure cousins are measured: DPoS voting-power capture (top 5% of voters >95% of stake, arXiv:2201.06187), Steem's $7.47M committee seizure "within one hour" (ACM CCS 2023) |
| **Uniform refundable deposit per identity** (new option, see below) | Yes | Yes — a fixed deposit buys standing, not share | Solvency: a forfeitable sum. Capped and equal, so it cannot be multiplied into advantage | Nearest measured relative is stake-weighted PoS with *equal weight per validator* (Ethereum's 32-ETH floor) — the best-measured egalitarianism score in the corpus, with its own concentration problems |
| **Earned graduation from relationship breadth** (locked as second route) | Yes | Yes | Distinct counterparties across lineages. Bounded by how many unrelated parties you can honestly transact with | Unproven here; the closest measured analogue went badly — Gitcoin's contribution-gated matching ran 23–36% flagged Sybil across GR11–GR15 (FDD "GR15 Fraud Report", 2022-10-05) |
| **Equal-weight PoS with a uniform floor** | Yes | Yes, per validator — weight does not scale with stake | Capital again, but *capped* per identity rather than proportional | Best measured egalitarianism in the only quantitative audit: correctly-parameterised PoS ≈ −3e-7 vs Bitcoin −0.0345, Ethereum −0.0069, Monero −0.0022, Litecoin −0.00027 (Karakostas et al., arXiv:1907.02434, 2019-07-04 — **preprint**). But entity-level capture is real: stake Gini 0.40–0.83 across ten chains, one liquid-staking protocol ≈32.7% of Ethereum's validators (*IEEE TNSM* 2025 / arXiv:2312.13938) |
| **Presence / attestation** | Nominally | No — attestation-capable devices and cloud tenancy are purchasable, and vendor silicon gates enrolment | Withdrawn 2026-12-03 | Killed by evidence anyway: Intel deprecated SGX from client CPUs in its 2021 pivot; *TEE.Fail* (IEEE S&P 2026) broke server TEEs at the DDR5 bus; Spain ordered World to halt biometric collection 2024-03-06 and Thailand ordered deletion of 1.2M people's iris data in Nov 2025 |
| **Memory-hard / ASIC-resistant PoW** | No | No | Compute, with a slower curve | ProgPoW (EIP-1057, EIP-1485) never adopted, both Stagnant; Ethash ASICs arrived anyway. Memory-hardness is documented as *delaying* device advantage, not removing it (Biryukov & Khovratovich, 2016-06-11 — preprint). Chia's storage-based claim produced an HDD + NVMe/SSD arms race with purpose-built motherboards and cloud-provider bans |

## Ruled out by retrieved evidence

- **Presence, uptime, elapsed time.** Withdrawn; and independently damning — clustered operators show 1.8×–4.5× excess correlated attestation failures, Ethereum's inactivity leak is itself exploitable (first leak May 2023), and Helium retired Proof-of-Coverage outright (HIP-149, approved 2026-07-06) because it *"pays for existing rather than for serving subscribers."*
- **Inverse-participation reward rules as a stabilizer.** Measured to ring, not settle: Bitcoin's retarget produced four separate down→up sign-flip pairs in 2025–2026 — on **2026-02-07 → 2026-02-19** a −11.15% retarget was immediately followed by +14.72%, ending *above* the pre-drop level (block-level difficulty at heights 933,408 / 935,424 / 937,440, mempool.space API, accessed 2026-12-03), and the ±4× clamp essentially never binds (largest modern move is 14.7% of a 300% ceiling). Ethereum's difficulty bomb is the pure case: a deliberately armed inverse-participation feedback **overridden five times in ~4.8 years** and still armed at the Merge, ~7,079 blocks from predicted firing.
- **Square-root / quadratic convexity.** Retracted by its own proposer here (I floated it as a repair last turn). Its authors published the reason: a fully Sybil-resistant quadratic-funding mechanism degenerates into plain donation with zero matching. The only multi-round measured Sybil rates for any live quadratic deployment are Gitcoin's — 5.14% → 29.71% → 12.44% → 35.93% → 23.08% (GR11–GR15) — and after countermeasures, measurement itself was abolished (squelching off from GG19; the fraud-detection workstream dissolved April 2023), so no clean post-countermeasure number exists anywhere. √-convexity inherits the distinct-identities assumption and loses to split identities anyway.
- **Spending money for standing** (burn-to-earn, fee-weighted inclusion). Money is purchasable; this is stake-weighting by another name, and it contradicts the locked rejection of *"stake-weighted advantage… any scarce valuable entry right gets priced off-chain."*

## The one that survives, and what it costs

**Conserved lineage weight remains the only anchor in which extra hardware is worth exactly zero by construction rather than by tuning.** All descendants of one root share a single budget subdivided by grant, so the attacker's lever — more machines — has no purchase, and neither does the honest actor's. It also satisfies R1 trivially: the draw inspects nothing about the device.

What it costs, honestly stated:

1. **It meters credit, and credit is administered.** k=5 endorsements across ≥3 clusters means admission is a human decision by a small group — which is why ossification has *"no cryptographic fix"* and only social mitigations (published admission statistics, cheap migration, the right to fork a competing root set).
2. **Its failure mode is measured in cousins.** Both recorded collapses of rotating-producer systems were capture through the endorsement/voting layer. Conserved weight changes what is conserved, not who holds the gate — so brief open question 8 (must show conserved lineage share resists capture where DPoS delegate voting did not) stays the design's highest-risk claim.
3. **Two holes stay open and neither hardware policy closes them:** cross-lineage aggregation (*"Not fully closed"*) and delegation-as-a-service (*"I'll run your node for a fee" is unstoppable*). R2 holds per lineage; it says nothing about one operator *operating* many lineages, which is an ops-labour advantage rather than a hardware one.
4. **Hardware-agnosticism is not the differentiator it appears to be.** The only quantitative audit of the claim ranks correctly-parameterised PoS as more egalitarian than every hardware scheme measured (Karakostas et al., 2019). An informed reader will raise this, so *Problem* and *What makes it different* must rest on "no purchase — of hardware **or** capital — increases your production share," not on hardware friendliness alone.

## A second option worth pricing

**A uniform, refundable, slashable deposit per identity, with equal weight.** Not stake-weighting: the deposit buys *standing*, never *share*, and it is capped and identical for everyone, so buying more of it buys nothing beyond one slot. It meters solvency rather than creditworthiness-judgement-by-others, which removes the endorsement gate's ossification surface; the bond funds slashing, consistent with the locked rule that slashing burns or funds an external pool and never reassigns upward.

- **Against R1/R2:** clean. A deposit is not hardware, and a fixed one cannot be scaled into extra weight.
- **The objection that matters for this segment:** a deposit is still an entry fee, and *Problem* is precisely about chains whose entry costs money. If the deposit is large enough to deter attack it may be large enough to exclude the target user — which is why the design's existing cap ("≈ one year of that lineage's expected issuance") exists for bonds already.
- **Why it is not free either:** capital-rich actors can still fund many deposits, so it needs the same per-identity and lineage-conservation accounting to stop duplication; it reduces the *social* gate without eliminating the *accounting* one.
- **Verdict:** worth pricing as a complement (endorsement for independence, deposit for basic membership) rather than a replacement — but that changes the brief's "joining costs no money" claim, so it is the founder's call, not mine.

## Consequences for the brief

1. *What makes it different* should stop leaning on hardware-friendliness as the headline and lead with the purchase-invariance claim (neither hardware nor capital buys production share) — the audit evidence makes the weaker framing attackable.
2. Open question 8 (endorsement-layer capture) becomes more load-bearing, not less: with presence withdrawn, credit is the only anchor left, so its capture resistance *is* the product's safety property.
3. The locked dormancy defence ("cap accrual and require presence") needs re-reading: "presence" there means **answering a challenge in the current window**, not proof-of-presence as an anchor. Saying both things with one word will confuse whoever builds it — propose renaming the guard to **active-in-window**.
4. Delegation-as-a-service should move from "surviving weak point" to a first-class design target, since it is now the main route by which operational scale converts into influence.

## Unconfirmed figures carried forward

Recorded so nobody promotes them into requirements as settled fact:

- **Filecoin small-provider economics** (~$1.76/TiB-year against its own $30/TiB-year price card; provider counts −87%) could not be re-verified in this run — every endpoint returned 429 or DNS failure. Carried forward **unconfirmed** from the emission digests.
- **Chia "GPU plotting"** has zero dated sources; the evidenced arms race is HDD + NVMe/SSD plus purpose-built motherboards and cloud bans. The corpus says storage-class hardware, not GPUs.
- **Nano's "~35M spam transactions"** figure and its 2018 vintage are unverified (likely wrong decade); the documented countermeasure was PoW plus balance buckets, not a fee introduction.
