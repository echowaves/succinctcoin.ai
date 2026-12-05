---
title: "SuccinctCoin: a chain whose block production is equal among its members"
template: brief
version: 1.1.0
description: "Why to build a product, or pitching it, in a page or two."
status: draft
created: 2026-11-28
updated: 2026-12-03
---

# SuccinctCoin: a chain whose block production is equal among its members

> **Not decision-ready.** Open questions 1 (a named person) and 3 (why anyone switches) gate the build. Every figure traces to `reward-concentration-digest.md` or `consumer-reward-digest.md`; the mechanism in full traces to `../forge-succinctcoin/forge-succinctcoin.md`.
>
> **Accepted 2026-11-28** as a group: the mechanism wording in *Solution*, the primary segment, the success thresholds (proposed by the analyst), and the v1 scope. See open question 9.

## Table of Contents

- [Executive summary](#executive-summary) — equal odds, no capital entry
- [Problem](#problem) — pool capture, entry thresholds, reward collapse
- [Who it serves](#who-it-serves) — low-capital operators, community counts
- [Solution](#solution) — rotating producer, capped recency weight, lineage share
- [What makes it different](#what-makes-it-different) — a right, not a stipend; the graveyard
- [Success criteria](#success-criteria) — concentration caps, Sybil uplift, stop-number
- [Scope](#scope) — testnet only; issuance deferred
- [Open questions and assumptions](#open-questions-and-assumptions) — switch motive, economics, capture risk

## Executive summary

SuccinctCoin allocates block production so that nobody earns more reward by buying better hardware, staking more capital, or running more machines. Entering production costs nothing and cannot be multiplied at will; receiving funds requires nothing of the recipient — no account, sponsor, or permission.

Its first segment is **low-capital infrastructure-reward operators**: people already running an extension, idle box or cheap station for bandwidth, storage, compute or testnet rewards (Grass ≈425k Discord members, plus io.net, Helium, Bittensor, GEODNET, Akash, Mysterium). They contribute hardware they already own for a few dollars a month; wallet farms capture their rewards; the reward tokens have fallen 98–99.95% from highs. What none of those networks offer is a *right*: a share of block production rather than a stipend a company can cut. `[ASSUMPTION — highest-risk claim: that conserved lineage share resists the wallet-farm capture described later in this brief — and resists it better than delegated election does. Unproven in production.]`

**Why now:** one loop keeps repeating — free rewards draw a cohort, fleets farm the cohort, the token collapses — and the loop is mid-cycle again this quarter (PI delisting 2026-12-24, SWEAT Wallet closing 2026-12-30, bandwidth pay capped in November, Grass claims expiring ~2027-01-20). `[EVIDENCE: trade press only; nobody in those communities has yet been shown leaving.]`

## Problem

The founder's statement of it: entering existing solutions "does not generate any financial reward, unless the user can invest funds into it," while existing solutions "unfairly reward a few who have more resources available."

**Capture is measured.** Bitcoin's top three pools produced **63.0%** of blocks and the top five **79.5%** over the seven days to 2026-11-28 (mempool.space API). Proof-of-stake networks run a liveness Nakamoto coefficient of 4–18 and stake Gini of 0.40–0.83 across ten chains, with one liquid-staking protocol holding ≈32.7% of Ethereum's validators (*IEEE TNSM* 2025 / arXiv:2312.13938). A home mining rig grosses **$0.09/year** against roughly 1,314 kWh of electricity consumed, and commodity mining needs power **under $0.14/kWh since June 2018** (*PLOS ONE* 2023): earning from home stopped depending on effort and started depending on cheap power or capital.

An informed reader will raise one correction: per-validator Ethereum PoS income is *relatively equal* (Gini < 0.2, *Scientific Data* 2025). The problem this brief addresses is therefore **entity- and pool-level capture plus entry thresholds that exclude ordinary machines** — not unequal income per node.

**The low-capital reward category has the same shape.** Capital-free earning exists but pays cents to a few dollars a month (Honeygain **$17.61 net over 49 days**; EarnApp capped near **$10/month per US IP**; Grass's network under ~$6/user/year gross; a Pi validator "under two dollars" for ~481 tasks), while anything approaching income again needs capital — a $400–795 GEODNET station, GPU hosting, or staking. The same capture repeats inside it: the median 2026 airdrop paid its top 1% **34%** of value and its top 10% **73%**; one group took **87%** of a drop through 11,204 wallets; sybils were ≈12% of 193,701 addresses (IEEE ICBC 2025). Tokens: Pi −98.3%, HMSTR −98.4%, SWEAT −99.95%.

**Still assumed:** someone in this population treats capture and collapse as grounds to *switch* rather than bad-but-tolerable income; no first-hand account from a future user exists here. `[ASSUMPTION]` Open question 1 asks for one named person.

## Who it serves

**Low-capital infrastructure-reward operators.** People already running an extension, idle box or cheap station for bandwidth, storage, compute or testnet participation. Countable, not imagined: Grass ≈425k Discord members, io.net ≈382k, Helium ≈127k, Bittensor ≈50k, GEODNET ≈33k, Akash ≈25k, Mysterium ≈16k (Discord invite API, 2026-11-28). *Low-capital rather than capital-free:* io.net requires staking, GEODNET needs a $400–795 station, and Akash needs GPUs — the segment is defined by operating hardware they already own for reward, not by paying nothing.

They know what they tolerate: a few dollars a month, $20 payout thresholds, expiring claim windows, gas costing more than the allocation, dilution by wallet farms, and tokens down 98–99.95%. The founder's phrasing — "fair distribution of reward, without having to worry about not having enough resources to enter the game" — now reads as the **value this segment buys**, not the segment.

**Unknown:** no retention or churn series exists in the category, so we can count arrivals and not survivors; "73% sold within a day" suggests arrivals leave fast, which is why arrival counts overstate loyalty. Secondary audience, not yet validated: hobbyist auditors wanting a chain they can read end to end, and recipients whom banks or custodial rails refuse.

## Solution

A chain where producing a block is a turn that circulates rather than an asset that accumulates. Full mechanism: `../forge-succinctcoin/forge-succinctcoin.md`.

- **Being paid requires nothing.** Any address can receive funds; no membership, sponsor or approval. `[LOCKED]`
- **Producing blocks is a rotating right, not a purchasable one.** Members take turns by a recency-weighted draw — the longer since you produced, the better your odds — with **accrual capped** and weight requiring an *active* member, so idle identities cannot bank maximum weight for a coordinated activation. The chosen producer stays **hidden until it reveals its block**; being unreachable triggers a redraw and costs a turn's wait, never standing. `[LOCKED]`
- **Running more machines buys nothing within a lineage.** All nodes that descend from one lineage root share a single budget, so extra hardware adds no reward. Cross-lineage aggregation is the known unclosed gap (see *What makes it different*). `[LOCKED]`
- **You can join without money; independence is earned or vouched for.** A node joins inside an existing member's grant; grants are non-transferable and inviting pays no issuance. Independence — your own budget — comes from endorsement by members risking a capped, slashable bond on your behaviour, or over years from broad honest trading with many unrelated lineages. Endorsements expire after 90 days with decay, can be revoked for cause by a two-thirds root vote after a challenge and appeal process, and cap at five concurrent per root; migrated descendants reset with a cooldown. `[LOCKED]`

For the person described above: an ordinary computer, honestly run, has a real and non-purchasable chance to earn from the network.

## What makes it different

| Alternative | Why someone stays | Why they might leave for this |
|---|---|---|
| The next points-and-airdrop grind | Free to join, pays immediately | Pays cents, gets farmed by fleets (87% of one drop), and collapses; here, share is a right, not a promotion |
| Proof-of-work chain | Liquidity; mining profits if you buy hardware | Reward there is a hardware race |
| Proof-of-stake chain | Yield scales with capital held | More capital buys no additional production share |
| Consortium / permissioned chain | Known members, compliance comfort | Those gate *receipt*; here receipt is unconditional `[ASSUMPTION: their users care]` |

**Fairness alone is not the differentiator** — capital-free options exist and millions have tried them. Nor is hardware-friendliness: the only quantitative audit of such claims ranks correctly-parameterised proof-of-stake at ≈−3e-7 on its egalitarianism metric, better than every hardware scheme measured (Bitcoin −0.0345, Ethereum −0.0069, Monero −0.0022, Litecoin −0.00027; Karakostas et al., arXiv:1907.02434, 2019-07-04 — preprint). The defensible claim is therefore **purchase-invariance: neither a hardware purchase nor a capital purchase increases your production share.** Whether the token holds value, this brief does not answer (open question 4).

**The graveyard, because it is the first objection a serious reader raises.** Rotating-producer systems have been captured: DPoS's top 5% of voters hold >95% of stake (arXiv:2201.06187), and $7.47M of converted voting power seized Steem's committee "within one hour" (ACM CCS 2023). Trust-graph federations centralise too — Stellar ran **31 active validators, 83.9% affiliated** (arXiv:1904.13302) — paying nothing to validate. The answer here is weight conserved per lineage rather than bought with votes, and payment for producing. **Neither has run in production**, and the endorsement layer is where the DPoS and Steem failures happened. Weak points the forge left open: root **ossification** (expiry and revocation mitigate it but do not remove it), **cross-lineage aggregation** ("not fully closed"), and **delegation-as-a-service** ("unstoppable" — a root running nodes for others inside its own budget).

## Success criteria

Each criterion is measurable from chain data over a stated window, against the baselines in *Problem*.

- **Production is not concentrated:** no lineage above **5%** of blocks, top three under **20%**, rolling 30 days. Baseline: Bitcoin top three at 63.0%.
- **Extra machines buy nothing:** a ten-node lineage produces within **5%** of a control cohort matched on membership age and uptime, same window. Measure the result as Sybil uplift against the wallet-farm case (87% of one drop).
- **Dormancy cannot be banked:** identities idle for the full maximum accrual window that activate within one 24-hour period hold less than **10%** of that week's blocks in total — the coordinated-activation attack capped weight exists to price out.
- **Ordinary connectivity is not penalised:** members classified residential by reachability behaviour (no successful inbound dial) hold block share within **±20% relative** of their membership share, rolling 90 days.
- **Exclusion attacks fail:** with producers hidden until reveal, a 72-hour denial-of-service attack on member endpoints reduces a lineage's 90-day block share only by what its downtime explains, and costs it no standing.
- **The segment shows up:** **100 distinct lineages** — not nodes, checked so one operator cannot satisfy it — produce at least one testnet block without buying hardware.
- **Stop-number:** top-three lineage concentration above **50%** over 90 days, or Sybil uplift above **2×**, means the mechanism failed and this stops being a currency attempt.

## Scope

v1 is a public testnet: one JavaScript reference client, the rotating-producer mechanism with capped recency weight and hidden producer, conserved lineage share, unconditional receipt, a published genesis member set, and continuous measurement of the criteria above. Everything that makes it a *currency* — issuance policy, fee market, exchanges, polished wallets, liquidity — waits.

Deliberately unresolved and pushed to architecture:

- Which verifiable-randomness construction replaces seed grinding.
- Whether the node runtime is headless Node with Electron as wallet shell only.
- Integer minor units versus a configured decimal library.
- Bootstrap without a hardcoded peer list.
- How readable the code is for an ordinary developer — a goal the chosen mechanism currently undermines.

## Open questions and assumptions

Gates the build: 1 and 3. Blocks calling this a currency: 4. Blocks the design: 8.

1. **A named person.** Segment accepted; still wanted: one individual in it, where you found them, what staying costs them.
2. **Why now** — accepted as premise: the recurring free-rewards→farms→collapse loop, currently mid-cycle (dates listed under *Why now* in §Executive summary). Trade press only; first-hand departure evidence would upgrade it.
3. **Why would anyone switch?** No evidence yet that anyone will pay gas to be somewhere with fairer block production. `[ASSUMPTION: fairness of allocation is a purchase reason, not a designer's preference.]`
4. **What does producing a block earn?** Still unanswered, but now informed: four retrieved digests are synthesized in `../research-block-emission-design/research-block-emission-design.md`. What the evidence supports: a positive subsidy is unavoidable (Bitcoin's fee share of miner revenue is 0.63% and falling — no chain has shown fees absorbing a decaying subsidy); **allocation shape matters more than rate** (Cosmos cut inflation 20%→10% and bonding fell instead — Gini ≈0.79, read on-chain 2026-11-30 and not re-verified by the capture probe on 2026-12-03, so treat it as a source-cited figure awaiting re-confirmation); burning goes inert exactly when blockspace gets cheap (Ethereum burned ~13–17 ETH/day against a ~1,700 ETH/day issuance baseline, 2026-11-29); and no chain has ever shown an emission schedule buying decentralization. The decision object is therefore not a curve but the **issuance per lineage** — one number that sets both honest-operator viability and Sybil payoff, which every deployed system shows in tension (NEAR's own census: 269 of 424 validators do not cover operating costs from commission alone). Candidate shape: a two-part tariff with a capped universal share, decaying toward a floor rather than zero, held in integer minor units. No emission policy, fee market or demand source has been chosen here, so this brief still cannot explain why its token avoids the 98–99.95% collapse documented in *Problem*.
5. **Is the refusal of proof-of-personhood permanent?** It is the only known way to make *individuals*, rather than institutions, the roots of independence. *(forge open item)*
6. **Ask** (money or time, from whom) — `[DEFAULT: skipped by the analyst]`; no funder is named anywhere, so an ask would be invented. Reversible.
7. **Vision** (two–three years) — `[DEFAULT: skipped by the analyst]`; unsupported until a testnet measures the criteria above. Reversible.
8. **Carried into architecture:** both recorded failures were capture by endorsement and voting power — see *The graveyard* in §What makes it different, the exact layer on which this design anchors independence. Architecture must show conserved lineage share resists that capture, or the anchor changes. **Probed 2026-12-03**: `../research-lineage-capture-resistance/synthesis.md` — capture resistance is NOT a proven property today. Conserved budget is sound but governs only the subtree, not the root count (the capture surface); the only capital gate (the endorsement bond) is unpriced; graduation mints a full fresh root (amplification N) and must be removed or conserved; revocation must be share-neutral; cluster definition is undefined; concentration must be measured over roots as well as blocks. Five decisions listed in the synthesis gate Sofia's requirements.
9. **Bundled acceptance.** Thresholds, stop-number and v1 scope were accepted in one word rather than line by line; they stand, but the 5% lineage cap, ±20% residential band, 100-lineage target, and 50%/90-day stop-number are the four items most likely to be reopened.
10. **Membership deposit — yes or no.** With presence withdrawn, credit is the only surviving anchor, and a review (`../research-hardware-neutral-anchors/research-hardware-neutral-anchors.md`) proposes pricing a **uniform, refundable, slashable deposit per identity** that buys standing rather than share — capital gates entry, never earnings. It closes part of the ossification risk but contradicts the locked "joining costs no money," so it cannot be adopted quietly. *(blocks Solution wording; blocks requirements)*
11. **Does reputation ever touch income, or only penalties?** Five mechanism additions proposed 2026-12-03 turn on this fork; review in `../research-fair-share-additions/research-fair-share-additions.md`. Penalties only preserves "every node equal"; income-scaled reputation makes tenure earn, which is the inequality *Problem* objects to — and it monetizes the endorsement layer named in item 8. Must be settled before requirements are written, since both branches cannot be specified in one document. Related: four of the five proposals said *mining*, which contradicts the locked draw; renaming to production/producer/turn is proposed corpus-wide.
