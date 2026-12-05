---
topic: 'dilution and fee caps: participation-feedback oscillation, non-price rationing under capped fees, quadratic allocation vs identity duplication'
template: research-digest
initiative: initiative-succinctcoin
parent: research-fair-share-additions.md
created: 2026-12-03T15:12-05:00
access_date_all_sources: 2026-12-03
status: complete-with-documented-gaps
---

# Dilution and fee caps

Three questions, scoped narrow. Every claim carries publisher + publication date + access date
(all accessed 2026-12-03). Preprints are labelled. Where the record is empty this says so.

**Environment caveat that shapes confidence:** general search engines (DuckDuckGo HTML/lite, Bing,
Google, Brave, Mojeek) were captcha-blocked for the whole run, and arXiv API + arxiv.org search
returned persistent HTTP 429 across ~6 attempts with cooldowns. Most quantitative findings below
therefore come from primary sources fetched by URL (protocol source code, EIP text, explorer APIs,
governance forums) — which is the better evidence class anyway — but it means **news-mediated
measurement (spam percentages, hashprice indices, MEV/Jito revenue shares) is systematically thin**,
not absent in the world. Treat "thin" below as "thin for us", and read the follow-up list at the end
as where the numbers actually live.

---

## Verdict 1 — Inverse-participation reward loops do oscillate, but the failure mode is over-correction with a lag, not runaway

**Verdict.** Measured, and the shape is consistent: a participation-coupled reward adjusts on a
lagging window, overshoots, and reverses. Bitcoin's retarget produced four separate
down→up sign-flip pairs in 2025–2026 with the largest pair over-correcting *past* its starting
level; Ethereum's difficulty bomb is the pure case of a deliberately-armed inverse-participation
feedback that governance had to override five times in ~4.8 years and was still armed at the Merge;
Chia is the hardware-race case, where the "anyone with a laptop" promise produced an exabyte arms
race in under two months and a documented shortage. The cap does not prevent this — Bitcoin's ±4×
clamp essentially never binds (largest modern move 14.7% of a 300% ceiling), so the oscillation
lives inside the allowed band, which is exactly the regime where a slow actuator rings.

**The strongest single piece of evidence.** Bitcoin mainnet retarget pair, independently verified by
us against block-level difficulty rather than any news report:

| Date | Block | Difficulty | Realized Δ |
|---|---|---|---|
| 2026-01-22 | 933,408 | 1.416681e14 | — |
| **2026-02-07** | 935,424 | 1.258646e14 | **−11.15%** (largest down in the 2023–2026 window) |
| **2026-02-19** | 937,440 | 1.443984e14 | **+14.72%** (largest up; net level now *above* the pre-drop value) |

Source: mempool.space block API (`/api/block-height/{h}`, `/api/block/{hash}`), data as of
2026-12-03, https://mempool.space/api/ — our own computation, not a quoted figure. The overshoot is
the point: the network did not return to equilibrium, it crossed it within one adjustment interval.

### Supporting measurements

**Bitcoin retarget rule and cap.** `CalculateNextWorkRequired` clamps measured timespan to
`[target/4, target×4]`, so any single retarget is bounded at +300% / −75%; interval is 2016 blocks
≈ 14 days. Verified in source: `bitcoin/bitcoin:src/pow.cpp:55-62` ("Limit adjustment step") and
`bitcoin/bitcoin:src/consensus/params.h:124-130` (`DifficultyAdjustmentInterval()`) — Bitcoin Core
master, accessed 2026-12-03, https://github.com/bitcoin/bitcoin/blob/master/src/pow.cpp

**Full-history cap check.** Blockchain.com difficulty chart API at daily resolution shows exactly
**one** event sitting on the clamp in Bitcoin's entire history: **2010-07-17, +300.0% (×4)**, i.e.
the cap has bound once, in year one. Approximate at daily sampling. Blockchain.com — "Difficulty"
chart, `api/blockchain.info/charts/difficulty?timespan=all&span=1d` — accessed 2026-12-03,
https://api.blockchain.info/charts/difficulty

**Other measured retargets, 2023–2026** (same mempool.space computation; all our own figures):
−7.48% (2025-06-29) → **+7.96%** (2025-07-12); −10.09% (2026-06-14) → **+7.15%** (2026-06-27);
−9.13% (2026-11-14) → **+7.61%** (2026-11-27), with the live in-progress epoch estimated at −5.58%
on 2026-12-03 — alternation still running. Post-halving sequence: +3.92% (2024-04-10) → +1.99%
(2024-04-24; halving block 840,000 ≈ 2024-04-20) → **−5.62%** (2024-05-09) → −5.00% (2024-07-05) →
**+10.50%** (2024-07-31). Sustained squeeze: difficulty fell 1.5597e14 (2025-10-29) → 1.2493e14
(2026-06-14), **−20% in ~7.5 months**, delivered as a staircase of −3.3/−11.2/−7.8/−2.4/−2.3/−10.1%.

**Theory framing (preprints, labelled).** arXiv:1907.00302 — "Bonded Mining: Difficulty Adjustment
by Miner Commitment" — submitted 2019-06-30 — *preprint* — states the mechanism directly:
"Conventional DAAs are essentially feedback controllers, and as such, they are inherently reactive…
often causes them to either under- or over-correct." https://arxiv.org/abs/1907.00302 ·
arXiv:2411.11702 — "Bitcoin under Volatile Block Rewards" — 2024-11-18 — *preprint* —
https://arxiv.org/abs/2411.11702 · arXiv:2308.15312 — "Longest-chain Attacks: Difficulty Adjustment
and Timestamp Verifiability" — 2023-08-29 — *preprint* — https://arxiv.org/abs/2308.15312

**Ethereum difficulty bomb — the pure case.** Designed as exponential in block number
(`diff = base + 2^((block − frontier)//100_000 − 2)`); every delay EIP works by substituting
`fake_block_number = max(0, block.number − DELAY)`. It was overridden **five times** and never
resolved through its own feedback:

| EIP | Created | Delay offset | Measured / predicted effect | Fork mined |
|---|---|---|---|---|
| EIP-649 (Byzantium) | 2017-06-21 | 3,000,000 blocks | "average block times are increasing due to the difficulty bomb (the 'ice age')" | blk 4,370,000 (not re-verified) |
| EIP-2384 (Muir Glacier) | 2019-11-20 | 9,000,000 (+4M incremental ≈ 611 days) | **MEASURED:** bomb "noticeable again on October 5th 2019 at block 8,600,000. Block times have been around **13.1s** … now as of block 8,900,000 are around **14.3s**"; predicted 20s by end-Dec 2019 | blk 9,200,096 → **2020-01-02T08:53:35Z** |
| EIP-3554 (London) | 2021-05-06 | 9,700,000 | ".1 second delay to blocktime the first week of december and a 1 second delay by the end of the month" | blk 12,965,000 → **2021-08-05T12:33:42Z** |
| EIP-4345 (Arrow Glacier) | 2021-10-05 | 10,700,000 | "~0.1 second delay to block time by June 2022 and ~0.5 second by July 2022" | blk 13,773,000 → Blockscout timestamps **2021-12-09T19:55Z** (⚠ conflicts with widely-reported early-2022 date; unresolved) |
| EIP-5133 (Gray Glacier) | 2022-06-01 | 11,400,000 | predicts bomb fires at **block 15,530,314**, "around mid-September" 2022 | blk 15,050,000 → **2022-06-30T10:54:04Z** |
| Merge (EIP-3675) | — | difficulty → 0 | terminal PoW block **15,537,393 → 2022-09-15T06:42:42Z**, only **~7,079 blocks** after the predicted firing block | — |

Sources: Ethereum EIPs repo (all Final), accessed 2026-12-03,
https://github.com/ethereum/EIPs/blob/master/EIPS/eip-649.md · Blockscout Ethereum mainnet
`/api/v2/blocks/{height}`, accessed 2026-12-03, https://eth.blockscout.com/api/v2/blocks/15537393

**Chia — the hardware-friendly claim that produced a hardware race.** This is the case study that
maps most directly onto idea 1 of the five proposals. Note the correction below: the arms race we
can evidence with dates is **HDD + NVMe/SSD**, not GPU.

- The promise: TechCrunch — "BitTorrent inventor announces eco-friendly bitcoin competitor Chia" —
  **2017-11-08** — https://techcrunch.com/2017/11/08/chia-network-cryptocurrency
- Growth rate, measured: Tom's Hardware — "Chia Currency Has Already Used 1 Exabyte of Storage" —
  **2021-04-29** — *"In about a month's time storage space allocated to Chia network increased from
  **120 PB all the way to 1143 PB, or 1.14 Exabytes**. 1.14 EB equals 1,140,000 TB, or **63,333 20TB
  hard drives**."* ≈9.5× network space in ~1 month pre-launch.
  https://www.tomshardware.com/news/chia-network-now-uses-more-than-1-exabyte-for-storage
- The race and the contradiction: The Guardian — "New cryptocurrency Chia blamed for hard drive
  shortages" — **2021-05-26** — shortages of large HDDs *and* NVMe SSDs; David Gerard: Chia *"chews
  through SSDs at a fantastic rate, and also has thoroughly wrecked the market for big HDs"*; Bram
  Cohen on the front-running incentive: *"At the moment there's a huge premium on plotting quickly …
  the work difficulty is going up so quickly that the same amount of space now is worth a lot more
  than it will be in the future."* And the documented hypocrisy — Cohen said consumer hardware
  shouldn't be used *"while the site's own guidance suggests it can be done by 'anyone with a mobile
  phone [or] laptop'."* Draws the explicit parallel to the Ethereum GPU shortage.
  https://www.theguardian.com/technology/2021/may/26/new-cryptocurrency-chia-blamed-for-hard-drive-shortages
- Purpose-built hardware = arms race: ExtremeTech — "New Motherboard for Chia Mining Includes 32
  SATA Ports" — **2021-04-30** — https://www.extremetech.com/computing/322365-new-chia-mining-motherboard-includes-32-sata-ports
- Cloud ejection: Scaleway — "Scaleway announces measures against abusive Chia plotting and
  farming" — **2021-05-20** — https://blog.scaleway.com/scaleway-and-chia/ ; warranty voiding:
  Guru3D — **2021-05-01** — https://www.guru3d.com/news-story/ssd-makers-start-waring-that-mining-products-like-chia-coin-will-void-warranty.html
- Aftermath and decay: Tom's Hardware — "Chia Coin Miners Are Reselling Used SSDs as New" —
  **2021-09-06** ; Tom's Hardware — Seagate counterfeit-drive raid — **2025-08-16** — *"these farms
  were reportedly closed because Chia mining was no longer profitable"*
  https://www.tomshardware.com/pc-components/hdds/seagate-spins-up-a-raid-on-a-counterfeit-hard-drive-workshop-authorities-read-criminals-writes-while-they-spill-the-beans
- Aggregated dated citations (SCMP 2021-04-23 China shortages; New Scientist 2021-05-10 Vietnam +
  Seagate "strong orders"; PC Gamer 2021-05-17 "can wreck a 512GB SSD in as little as 6 weeks";
  Chia president Gene Hoffman admitting in May 2021 that they had damaged the short-term market —
  quote truncated in extraction, verify wording) appear in Wikipedia — "Chia Network" — live
  article accessed 2026-12-03 — https://en.wikipedia.org/wiki/Chia_Network

**Filecoin small-provider economics: could not be re-verified this pass.** See Thin section. The
carried figures (~USD 1.76/TiB-year vs the project's own ~$30/TiB card; providers down ~87%) remain
as sourced in `research-block-emission-design` digests and are **not independently confirmed here**.

### Design implication for idea 1 (inverse-queue reward)

The measured record says: with a lagging actuator, an inverse-participation reward does not settle —
it rings. Bitcoin's ring amplitude is ±7–15% at a two-week actuator; Ethereum's was exponential and
required five political overrides. Nothing we found shows a participation-coupled loop that damped
on its own. This supports the earlier design-review ruling that the *invariant* wanted (issuance per
lineage invariant to participation) should be enforced arithmetically rather than reached through a
feedback loop.

---

## Verdict 2 — A capped or near-zero fee does not remove rationing, it relocates it off-price; the one well-designed alternative is bounded adjustment speed plus an absolute floor, which is what EIP-1559 actually specifies

**Verdict.** Confirmed in mechanism and partly in measurement. Where price cannot clear, inclusion
is bought some other way and that other way is worse for a fair-share design: Ethereum's post-1559
block space is sold by an end-of-block builder bid documented in Flashbots' own spec; Nano replaced
fees with a **balance-weighted** 63-bucket round-robin queue (capital, not price); XRPL runs explicit
non-price queues plus zero-cost-but-top-priority transactions. Chains under spam pressure have moved
toward *pricing resources better*, never toward capping the fee: Solana's only live proposal
(SIMD-0553, **Draft**, 2026-06-03) raises resource pricing while leaving priority fees untouched;
Algorand has never raised its minimum fee in source. EIP-1559 is the counter-example to a cap and
should be cited as such — it bounds the **rate** of change (`BASE_FEE_MAX_CHANGE_DENOMINATOR = 8`,
`ELASTICITY_MULTIPLIER = 2`), never the level, and pairs that with a floor via the priority-fee path.

**The strongest single piece of evidence.** EIP-1559's own constants, read from the specification
source rather than commentary: `BASE_FEE_MAX_CHANGE_DENOMINATOR = 8` and `ELASTICITY_MULTIPLIER = 2`,
with base fee moving by at most `base_fee × (gas_used − gas_target)/gas_target / 8` per block and a
floor of `max(..., 1)` wei. This is a constraint on adjustment **speed**, not a ceiling on the fee —
the exact repair shape proposed for succinctcoin's fee design. Ethereum EIPs — "EIP-1559: Fee market
change for ETH 1.0 chain" — **2019-04-13**, Final — accessed 2026-12-03,
https://eips.ethereum.org/EIPS/eip-1559 and
https://raw.githubusercontent.com/ethereum/EIPs/master/EIPS/eip-1559.md

EIP-1559's stated motivation is also directly on point for the fee-cap proposal: it names
"Instability of blockchains with no block reward" — chains that intend to rely on fees face "known
issues with this that likely leads to a lot of instability, incentivizing mining 'sister blocks'…
opening up much stronger selfish mining attack vectors", and its burn exists partly to *reduce* risks
"associated with miner extractable value (MEV)". A 1% per-transaction fee cap sits on the bad side of
that argument.

### Non-price rationing, measured/documented

**Ethereum — inclusion is bought outside the protocol-set fee.** Flashbots Docs — "MEV-Boost Block
Builders" — live page, undated — accessed 2026-12-03 — https://docs.flashbots.net/flashbots-mev-boost/block-builders:
builders run *"First Come First Serve, First Price Auctions"* over orderflow and *"then bid for and
buy the validators' blockspace"*; payment is a transaction paying the proposer's feeRecipient *"at the
end of their proposed block"*, scored by balance delta. That is primary documentation that post-1559
priority is an out-of-protocol side payment, not the burned base fee.

**Solana — the 5000-lamport base fee is explicitly not the rationing layer.** SIMD-0553
`proposals/0553-resource-fee-burn.md` — created **2026-06-03**, category Standard/Core, **status
Draft** — states "**Priority fees are unchanged (100% to the leader, as per SIMD-0096)**" while the
static fee is split. Congestion was otherwise met by raising capacity, not price: SIMD-0207 (50M),
0256 (60M), 0286/0698 (100M block-limit raises). Solana Improvement Documents repo via GitHub API —
accessed 2026-12-03 —
https://raw.githubusercontent.com/solana-foundation/solana-improvement-documents/main/proposals/0553-resource-fee-burn.md

SIMD-0553's own motivation is the cleanest available statement of what a too-low fixed fee costs: *"At
the current ~3000 TPS the network burns on the order of ~648 SOL/day from signature fees… several
orders of magnitude below daily inflation (~60,000 SOL/day). The current base fee does not price
resources."* Old → new: 5000 lamports/signature (2500 burn + 2500 leader) → 2500-lamport base
inclusion fee to leader **plus** a dynamic burned resource fee at 1/10 → 1/4 → 1/2 lamports per cost
unit. Unadopted, so there is no before/after spam outcome.

**XRPL — the best-documented deployed non-price rule set.** XRP Ledger Docs — "Transaction Cost" —
page marked "Last updated 4 months ago" — accessed 2026-12-03 —
https://xrpl.org/docs/concepts/transactions/transaction-cost : minimum cost **10 drops (0.00001
XRP)**, and *"the transaction cost is not paid to any party: the XRP is irrevocably destroyed"* (pure
burn, cannot subsidise priority); two-tier rationing — below load-based cost a server "ignores the
transaction completely", below open-ledger cost it *"queues the transaction for a later ledger"*;
above a soft limit the open-ledger cost *"increases exponentially for each transaction included"*.
The explicit non-price override is the sharpest fact here: a `SetRegularKey` key-reset transaction can
cost **zero** and "xrpld **prioritizes key reset transactions above other transactions** even though
the nominal transaction cost of zero." Reserves (https://xrpl.org/docs/concepts/accounts/reserves)
add a standing capital-lock layer: **base reserve 1 XRP, owner reserve 0.2 XRP**, retuned by validator
vote via `SetFee`/XRPFees amendment (ID
`93E516234E35E08CA689FA33A6D38E103881F8DCB53023F728C307AA89D515A7`, per "Known Amendments",
https://xrpl.org/resources/known-amendments).

**Nano — a balance-weighted scheduler as the fee replacement.** Nano Docs — "Protocol Design – Spam,
Work, & Prioritization" (Living Whitepaper) — accessed 2026-12-03 —
https://docs.nano.org/protocol-design/spam-work-and-prioritization/ : per-block PoW makes spam cost
scale *"linearly with the number of spam transactions"*, and prioritization uses a *"round-robin
balance-bucket system, combined with least-recently-used (LRU) prioritization within those buckets"*.
Documented structure: **63 balance buckets** derived from V27 source — bucket 0 = `0–2^79` raw
(0–0.0000006044629 NANO), then powers of 2 up to `2^100–2^104`; default `bandwidth_limit` 10 MB/s.
This is the exact failure mode a fair-share chain should worry about: when price is removed, the
scheduler silently becomes **capital-weighted**.

**Algorand — negative result.** `algorand/go-algorand` `config/consensus.go` (master, accessed
2026-12-03, https://github.com/algorand/go-algorand/blob/master/config/consensus.go) shows
`MinTxnFee: 1000` µALGO (= 0.001 ALGO) as the **single literal assignment** across the current params
table — no protocol version ever raised it, and we found no documented Algorand spam episode.

### Minimum-fee changes adopted to stop spam — thin

We could establish only two dated cases with verified current values, and neither is a clean
"raised the fee, spam dropped" measurement: **Solana SIMD-0553** (Draft, above) and **XRPL's
consensus re-tuning of cost/reserves** (current 10 drops / 1 XRP / 0.2 XRP verified; the commonly
cited 2024 step-down 10→1 XRP base and 2→0.2 XRP owner is consistent with today's values but we could
not extract the prior numbers or effective date from primary text — treat as approximate). Nano's
countermeasure was non-price (PoW + balance buckets), not a fee introduction. This sub-question is
genuinely under-evidenced for us; see Thin section.

---

## Verdict 3 — No. Quadratic allocation does not resist identity duplication in the field, and its own authors have published the reason it cannot

**Verdict.** The only published measured sybil rates for a live quadratic mechanism are Gitcoin's,
and they show failure at scale: **5.14% → 29.71% → 12.44% → 35.93% → 23.08%** of donors flagged across
GR11–GR15 (late 2021 – Sep 2022), peaking at **33.46% of contributions**. After the countermeasures,
measurement itself stopped — Gitcoin abolished squelching from GG19 onward and its fraud-detection
workstream dissolved in April 2023, so there is **no clean post-countermeasure sybil rate anywhere**.
Formally, Gitcoin's own mechanism lead showed that a fully sybil-resistant quadratic mechanism
degenerates into plain donation with zero matching, and a 2026 preprint proves concave power rules
restore ~linear influence under optimal sybiling. Square-root allocation is not an identity-duplication
defence; it is a defence that assumes identities are already distinct.

**The strongest single piece of evidence.** Gitcoin DAO Governance Forum — "GR15 Fraud Report" (Fraud
Detection & Defense workstream) — **2022-10-05** — accessed 2026-12-03 —
https://gov.gitcoin.co/t/gr15-fraud-report/11609 . Verbatim TL;DR: *"Contributor Fraud (Sybil
Donations): Prevented Fraud Tax (Squelched) = $285k; Contributors = 23% (9,176 / 39,758);
Contributions = 33.46% (155,683 / 465,267); $ Value of Sybil Donations = 17.5% ($225k / $1.3m)"* —
the detailed table in the same post gives **17.25%, $225,380 of $1,306,724**. The same post carries
the full GR11–GR15 series, which is **the only multi-round measured sybil series that exists for any
quadratic deployment**:

| Round | Date | Sybil donors | % donors | Sybil donations | % donations | $ value from sybils |
|---|---|---|---|---|---|---|
| GR11 | late 2021 | 853 / 16,597 | 5.14% | 29,300 / 441,644 | 6.63% | — |
| GR12 | Dec 2021 | 8,100 / 27,260 | **29.71%** | 115,000 / 482,293 | 23.84% | 22.09% ($710,139 / $3,214,587) |
| GR13 | Mar 2022 | 2,071 / 16,651 | 12.44% | 23,951 / 306,898 | 7.80% | 4.65% ($68,060 / $1,462,659) |
| GR14 | Jun 2022 | 16,073 / 44,736 | **35.93%** | 167,988 / 600,869 | 27.96% | 19.43% ($337,143 / $1,735,349) |
| GR15 | Sep 2022 | 9,176 / 39,758 | 23.08% | 155,683 / 465,267 | **33.46%** | 17.25% ($225,380 / $1,306,724) |

Not a one-off: three consecutive rounds at 23–36% of donors. The post also flags grant-side fraud
("GO Sybil Ring = 33 Grants / 250k $ in total matching") and a "New QF attack vulnerability".

### Countermeasures, and what happened to measurement

- **Passport gate + cluster-matching, GG18 (Aug 2023).** Gitcoin DAO Governance Forum — "[Proposal]
  Ratify the Results of GG18…" — **2023-09-22** — https://gov.gitcoin.co/t/proposal-ratify-the-results-of-gg18-and-formally-request-the-community-multisig-holders-to-payout-matching-allocations/16553 :
  *"In GG18, we move to a variant of QF that uses cluster-matching to introduce sybil and collusion
  resistance natively… This means **$150k was reduced from projects that saw sybil or collusive
  activity and given to other projects**"*; *"73.2% of wallets that donated reached a score of 20 or
  higher."*
- **Squelching abolished.** Gitcoin DAO Governance Forum — "[PASSED] GG20 Program Round Matching
  Results" — **2024-05-16** — https://gov.gitcoin.co/t/passed-gg20-program-round-matching-results/18816 :
  *"We did not do any closed-source silencing of sybils/donors. Instead, we're solely relying on our
  mechanism [COCM] and Gitcoin Passport."* GG20: $1.647M matching pool, 35,109 donors — **no sybil
  rate given**. Donor-level sybil rates stopped being measured by design.
- **The measurers shut down.** Gitcoin DAO Governance Forum — "FDD Workstream Dissolution Details" —
  **2023-04-06** — https://gov.gitcoin.co/t/fdd-workstream-dissolution-details/13852 : *"We stopped
  over $3 million in fraud… We learned that the reason sybil is an unsolved problem is because all
  known solutions involve trade-offs."* Also: **GR16 was never held** — "[S17 Proposal] INTEGRATED FDD
  Budget Request" — **2023-01-31** — https://gov.gitcoin.co/t/s17-proposal-integrated-fdd-budget-request/12738 :
  *"the decision not to host GR16 in December [2022]… the decision by GCP/PGF that sybil defense
  services wouldn't be needed during UNICEF/Fantom/Alpha rounds, and subsequent findings that these did
  indeed need services."* No GR16/GR19/GR20/GG2x fraud report exists.
- **Gitcoin paid attackers to break it.** "[GCP-015] Sybil Attacker QF Round" — **2023-09-15** —
  https://gov.gitcoin.co/t/gcp-015-sybil-attacker-qf-round/16525 — a $5k bounty asking attackers to
  demonstrate breaches, an explicit admission of missing attacker-side knowledge.

### Formal limits (peer-reviewed where noted; preprints labelled)

1. **Founding definition.** Buterin, Hitzig & Weyl — "Liberal Radicalism: Formal Rules for a Society
   Neutral Among Communities" — SSRN 3243656 — **2018** — https://doi.org/10.2139/ssrn.3243656 . QF
   matching = square of summed square roots; the guarantees presuppose contributors are distinct
   persons, which is precisely what duplication breaks. *(Buterin's separate 2018-07 ethresear.ch post
   "Quadratic Proportionality and Quadratic Funding" could not be verified — topic /t/591 returned 404;
   cite with caution.)*
2. **The √k attack, stated formally by Gitcoin's own mechanism lead.** Ethereum Research (Joel Miller)
   — "Collusion Resistance and Plurality in Quadratic Mechanisms (Paper Summary)" — **2023-01-04** —
   https://ethresear.ch/t/collusion-resistance-and-plurality-in-quadratic-mechanisms-paper-summary/14545
   : individual contribution x earns O(√x) matching, *"But that's exactly what can happen in vanilla QF
   if we imagine that agents can coordinate in groups: a group can contribute x collectively and get
   matching funds that grow **linearly in x or faster**."* Pairwise Discounting, Cluster Match and Offset
   Match each fail at least one diminishing-returns criterion *even with perfect knowledge of group
   membership*. Underlying paper (preprint): "Beyond Collusion Resistance: Leveraging Social Information
   for Plural Funding and Voting" — SSRN 4311507 — **2022-01-01** — https://doi.org/10.2139/ssrn.4311507
3. **Impossibility-flavoured result.** Gitcoin DAO Governance Forum — "Our Sybil Resistance Strategy for
   GG20" — **2024-04-04** — https://gov.gitcoin.co/t/our-sybil-resistance-strategy-for-gg20/18524 :
   *"If you can only look at donation data, complete Sybil Resistance is impossible in any QF mechanism…
   any mechanism with this sybil resistance property degenerates into a direct donation mechanism where
   no matching funds are added."* Simulations on real Zuzalu-round data (~4,000 donors): under COCM,
   1,000 injected sybils per top donor yield **≤ +0.2 percentage points**; standard QF far more vulnerable.
4. **Generalized theorem.** Bennett, Vander Vos, Belenkiy & Le — "Concave is the New Linear: Sybil Attacks
   Collapse Anti-Plutocratic DAO Voting" — arXiv:2605.18990 — **preprint**, submitted **2026-05-18** (v2
   2026-11-17) — https://arxiv.org/abs/2605.18990 . For any positive, increasing, concave balance-derived
   power rule (quadratic included), the optimal sybil strategy yields influence *"asymptotically linear in
   token holdings, regardless of the cost scheme"* — k split identities restore ~linear influence, exactly
   cancelling the √ dampener. Measured on real DAO proposal replays (ENS, Compound, Uniswap, Arbitrum,
   ZKsync): sybil amplification **1,172×–4,039×** under quadratic voting, >229,000× for steeper concave
   rules. *This is the closest thing to a field measurement of the formal claim, and it is a preprint.*
5. **Deployed counter-mechanism with platform outcomes.** Miller, Weyl & Kanich — "Fair Decisions through
   Plurality: Results from a Crowdfunding Platform" — arXiv:2509.18343 — **preprint** submitted
   **2025-09-22**; authors announce ACM publication, 2025-11-13 — https://arxiv.org/abs/2509.18343 and
   https://ethresear.ch/t/new-acm-article-fair-decisions-through-plurality-results-from-a-crowdfunding-platform/23445 .
   CO-QF *"has achieved an 89% adoption rate at the platform and has distributed over $4 Million to date."*
   Adoption and dollars distributed — **not** a sybil rate.

### Other deployments: a void, which is itself the finding

Optimism RetroPGF is not quadratic (badgeholder-vote allocations; Round 2 mean-based) and publishes no
sybil rate — Optimism Governance Forum (ARDev097) — "RetroPGF/RF Rounds 1-7…" — **2025-08-08** —
https://gov.optimism.io/t/retropgf-rf-rounds-1-7-uncovering-the-trends-in-participation-categories-op-allocation/10208
(Round 2, Dec 2022–Jan 2023: 73 badgeholders, 15 unique to that round; peak 132 in R3/R4 — participation
concentration only). Anti-manipulation *procedures* are documented (private ballots, dual independent
calculators, EZKL ZK proofs, unclaimed tokens returned after KYC deadline) with **no measured capture or
sybil numbers** — "RetroPGF 3: Results analyses & proofs" — **2024-02-13** —
https://gov.optimism.io/t/retropgf-3-results-analyses-proofs/7657 . clr.fund, GoodDollar, DKG Pudding: no
measured sybil outcome found. **No quadratic deployment other than Gitcoin publishes any sybil rate at all,
and none publishes a post-countermeasure rate.**

### Design implication for the square-root repair

The design review proposed square root "rather than inverse-N convexity if convexity wanted at all". This
evidence does not clear that substitution: √-convexity inherits the same identity assumption as QF and, per
arXiv:2605.18990 (preprint), provably loses to split identities anyway. If convexity is wanted, it must be
bounded by something other than the reward function's own shape — e.g. a per-lineage cap enforced against an
independent identity anchor — and the corpus should stop implying √ is a sybil defence.

---

## Thin or missing

**Q1.**
- **Filecoin small-provider economics: entirely unverified this pass.** `fil.org/blog` → HTTP 429;
  `filecoin.news` DNS failure; `filoz.com` redirects to /lander; CoinMetrics rejected every storage-power
  metric name tried (`Filecoin.MaxFileStoragePower`, `.StoragePower`, `.TotalContractStorage`); Filfox has
  no public stats endpoint; Wikipedia's Filecoin article carries no TiB/price/provider data; Internet
  Archive was offline during the run. The ~USD 1.76/TiB-year vs $30 card and −87% provider figures are
  **carried forward unconfirmed**. Next: fil.org "State of Storage" PDFs (429 looked transient), Starboard
  SpaceGap dataset via `api.observablehq.com/d/691ae3b95f02db79.v3.js`, Filfox `/api/v1/miner/top-miners/power?count=`,
  Lighthouse/Filecoin Foundation quarterly reports.
- **Chia plot-size peak and collapse after Apr 2021** (late-2022 EiB peak, 2023 collapse): unverified —
  `chiaexplorer.com` Cloudflare-walled, all chia stats API guesses failed, Wayback offline. The XCH price-crash
  magnitude and the proposed-then-reverted hard fork that would have halved effective plot size: **no source found**
  (`blog.chia.net` DNS failure; `cryptopolitan.com` 403).
- **Chia GPU plotting: zero dated sources.** The arms race I can evidence is HDD + NVMe/SSD plus purpose-built
  motherboards and cloud bans. HN Algolia queries for "ramplotter", "chia gpu plotting", "chia hard fork" returned
  nothing relevant; MadMax ramplotter unreached. **Treat the user's "GPU-farming episode" framing as unconfirmed** —
  either it happened under different terminology or the hardware race was storage-class, not GPU.
- **Hashprice indices: no numbers.** Luxor `luxor.tech/api/v1/hashprice` and `/api/hashprice` return SPA HTML;
  index page JS-rendered. No dated CoinDesk/Cointelegraph/Compass Mining/Hashrate Index article confirming the
  2026-02-07 record or a named hashprice-trough date (no search access). Realized hashrate (EH/s) series not analysed;
  difficulty used as proxy.
- **Eppley/Seymour/Moallemi "Miner Revenue, Transaction Fees…" and "Spiral of Death" literature: not found** via
  arXiv API — likely elsewhere (Management Science), paywalled.
- **Ethereum:** no independent post-hoc block-time series for Dec 2021 / mid-2022 beyond the EIPs' own predictions
  and EIP-2384's measured 13.1s→14.3s. **Arrow Glacier (EIP-4345) activation date unresolved** — block 13,773,000
  timestamps to 2021-12-09 on Blockscout, conflicting with the widely reported early/mid-2022 date. **EIP-1234
  (Constantinople) offset/fork block not fetched** — note the premise correction: Constantinople's delay is EIP-1234,
  not EIP-649 (EIP-649 = Byzantium).

**Q2.**
- **Bitcoin Cash ChipMint, June 2025: completely missing.** No spam %, no block-full evidence, no fee or
  confirmation-time change, no peak/end dates. `chipmint.net` and `mempool.cash` DNS-fail; news.bitcoin.com search
  empty; Google News RSS zero relevant hits; Wayback CDX scans timed out. **This was the single most-requested data
  point for Q2 and we have nothing on it.** Next: Dune query on BCH, `bchd` RPC snapshot, BTCParadise research PDF
  via browser, `blog.bitcoincash.org`.
- **BSV 2024–25 inscription spam: missing** — no tx counts, no sub-cent per-tx fee figures. Only adjacent lead:
  Decrypt — "What Is BIP-110…" — **2026-07-15**, headline index only.
- **Dogecoin April 2018 dust attack: missing** — no miner relay-fee values; Google News index does not reach 2018;
  Reddit JSON blocked. Only a *different, earlier* episode surfaced: HN — "Dogecoin blockchain being vandalized by
  'dust' transactions" — **2013-12-20**.
- **Nano:** the "~35M spam transactions" figure and the 2018 vintage are **unverified / likely wrong decade**. Dated
  secondary evidence clusters at **Feb–Mar 2021**, peak ~**500 TPS** — approximate, from HN titles (2021-03-03 "over
  1M transactions in 24 hours", 2021-03-04 "18M transaction", 2021-03-11 "multi-week spam attack, up to 500 TPS",
  2021-03-12 LeMahieu rundown) plus CoinDesk — "Nano's Network Flooded With Spam, Nodes Out of Sync" — **2021-03-11**
  (body unreachable, 429). **"Prime nodes" and "rate modulator" not found in official docs** — flag as unverified
  terminology; the documented mechanism is PoW + balance buckets.
- **IOTA:** Nov 2019 – Feb 2020 mainnet halts unverified (no dates, no TPS, no attack sizes). **Fee reintroduction in
  Chrysalis could not be confirmed** — verified only that Chrysalis launched **2021-04-28** (Wikipedia) and that
  current Stardust docs are organised around a **storage-deposit** model (`storage_deposit_return_unlock_condition`),
  i.e. locked capital rather than fees. ePrint "Attacks on the IOTA Cryptocurrency" ID/date unresolved.
- **Solana spam share unmeasured:** only *failed* transactions >70% — FXStreet — "Solana failed transactions exceed
  70% as meme coin frenzy attracts bots" — **2024-03-21** (headline index only; measures failures, not spam). Note the
  near-zero-fee chain with the best-documented congestion response priced capacity, not inclusion. Solana Compass
  dashboards client-rendered; Blockworks Research DNS-failed.
- **No adopted minimum-fee increase verified anywhere.** SIMD-0553 is Draft. Algorand never raised it (source-verified).
  So the sub-question "did any chain raise a minimum fee and measurably kill spam" is **unanswered, not answered
  negatively** — we lack the evidence, not the phenomenon.
- **Ethereum MEV quantification unverified:** MEV-Boost relay share of blocks by date (explore.flashbots.net → HTTP 410;
  ultrasound.money API 404/DNS; blocknative.com/research 404), priority-fee-vs-base-fee split, and builder bid sizes all
  unretrieved. Headline-level and **approximate only**: shattered.io — "Titan, Quasar Build 73% of MEV-Boost Blocks" —
  **2026-10-31**; "MEV Relays Flip: Censoring Share at 19.1%" — **2026-09-02** (bodies not fetched). Paradigm Policy —
  "Time, slots, and the ordering of events in Ethereum Proof-of-Stake" — **2023-04-27** — exists but URL unresolved.
- **Jito tip share of validator revenue: no measured number.** `jito.wtf` index-only; `jito.network/blog` 403. The specific
  arXiv papers sought (Sourcify / "Toward Solana MEV" / metered rewards / Jito tip-share) are **all unresolved — do not cite
  any ID from this digest.**
- **XRPL:** exact dates and old→new reserve values for the 2021/2024 changes, and XRPFees activation date, not machine-readable.

**Q3.**
- **No post-countermeasure sybil rate exists anywhere.** Stated as a finding, not a gap in our search — Gitcoin abolished
  squelching from GG19 (2024-05-16) and its FDD workstream dissolved 2023-04-06.
- **Post-payout clawback after a confirmed sybil incident: not documented.** Searched gov.gitcoin.co for "claw", "returned to
  the treasury", "recovered matching". All recovery found was **pre-payout** (GR15 $285k squelch; GG18 $150k redirected).
  Report as "not documented", not "never happened".
- **clr.fund:** no measured sybil outcome; `clr.fund` homepage is a JS shell, docs.clr.fund and gov.ethereum.org unreachable.
  **Any "EF clr.fund incident" claim in the corpus should be treated as unverified.**
- **Optimism RetroPGF Round 2 capture/self-dealing:** no dated quantified incident located; forum searches for "capture" and
  "bad ideas" returned nothing usable.
- **"Han & Mazières" QF paper (Stanford, ~2023–24): NOT FOUND** via arXiv API full-text, OpenAlex author search, or Semantic
  Scholar; DBLP bot-blocked. Could not confirm such a paper exists — **drop the attribution unless independently sourced.**
- **GR14 figure discrepancy:** a 2026 community retrospective (https://gov.gitcoin.co/t/gitcoin-grants-rounds-gr1-gg24/25253,
  **2026-05-10**, author-labelled AI-generated) cites GR14 as "168K of 623K contributions… $879K (25.4%)" vs the FDD table's
  600,869 total donations. **Trust the 2022 primary report**; flag the retrospective as low-reliability.
- Miller–Weyl–Erichsen publication venue unverified beyond the authors' own ethresear.ch summary; arXiv API and Semantic Scholar
  rate-limited (429) throughout, so peer-review status of items 4–5 above is asserted from author pages only.

**Cross-cutting gap.** Every quantitative claim in this digest that depends on a *news-mediated* or *dashboard-mediated*
measurement failed to retrieve, while every claim from protocol source code, EIP text, explorer APIs and governance forums
succeeded. The evidence base is therefore strongest exactly where the mechanism is specified and weakest exactly where the
outcome was measured — which is worth stating plainly when these verdicts reach Sofia's requirements rather than smoothing over.
