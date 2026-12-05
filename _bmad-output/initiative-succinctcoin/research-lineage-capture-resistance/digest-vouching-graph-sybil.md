# Trust / Vouching Graphs & Human-Identity Gating — Empirical Evidence Digest

*Compiled 2026-12-03. Every number carries a source and validity date. Labels: PR=peer-reviewed, PD=project data, PS=press/analysis. UNCONFIRMED = attempted but not verified this session.*

## 1. PGP Web of Trust — scale and documented failure as a Sybil defence

- Strong-set growth — Penning archive: ~18,000 in April 2003 → ~62,000 early 2018 → **~57,500 by May 2019** (PD — Penning 2019; archived 2020-06). ~25% of keys have one signature; most-common distance fell from just below 6 (2003) toward 5.5 (2019); ~50% of April 2003 keys vanished by 2019.
- **Wolf & Ortega-Arjona, "A proposal for the survival of the OpenPGP decentralized trust network," ACM GoodIT '22** (Sep 2022): only **~60,000 keys comprise the entire strong set** (PR — DOI 10.1145/3524458.3548488). This is the scale denominator: a decentralized vouching graph never covered millions.
- Ulrich et al., "Investigating the OpenPGP Web of Trust," ESORICS 2011 (PR): the WoT is small and dense, not a large open graph.
- Penning (2019): deleting core keys collapses the strong set to splinters after ~1/3 removal; fringe keys are nearly irrelevant — the graph is brittle at the top, exactly what Sybil actors attack. (PD.)
- Documented failure as Sybil defense: no published attack-cost rate; the graph is a small island (~60k keys) inside a much larger key population, and the 2019 measurement shows it shrinking. Treat "WoT is Sybil-resistant" as unsupported. UNCONFIRMED: no published Sybil-cost figure for the WoT.

**Keybase social-graph verification (context for vouching)**
- Keybase proved identity links via signed statements (Twitter/GitHub/Reddit + PGP keys). 407,163 members as of 2019-08-22 (Wikipedia infobox, citation-needed). **2020-05-07: acquired by Zoom**; development stopped, the service kept functioning — no formal shutdown documented as of 2026-12-03.
- Documented failures: **none found** in this session (a) the 2019 figure is unverified; (b) vouching zoo-farming is exactly what 2022-2023 sybil attacks hit in Grants/RetroPGF (below).

## 2. "One human, one vote" episodes that were attacked

**Gitcoin Grants (GR11–14), project data (gov.gitcoin.co GR14 Governance Brief, 2022-07-01, PD):**
- GR14 (mid-2022): Sybil incidence **22.1% ±3%** (95% CI); estimated ~9,916 Sybil users (8,585–11,247); 16,073 of 44,886 users flagged (**35.8% of users**, 167,988 of 623,400 contributions, **25.4% fraud-tax mitigated, $879k**); flagging 162.1% — i.e. over-flagging. GR12: 16.4% incidence; 8,100 flagged (**27.9% of users**, 21.7% of contributions). GR13: 14.1% incidence ±1.3% (2,453 estimated Sybils); 2,071 flagged. GR11: 6.4% incidence (3.6–9.3%); 853 flagged (5.3%). Squelched-account count in GR14 was **7.8× GR13 and 2× GR12**.
- Human-evaluation cost: GR11 $1.25/eval (1,400), GR12 $4.39/eval (6,000; $26,350), GR13 $1.42/eval (12,000), GR14 $1.00/eval (3,000; $3,000) — ~$10–15k/season, a large share of FDD budget.
- Motivations observed: airdrop farming, grant-owner Sybils, pay-for-promotion of a grant. ~15,000 completed Passports in GR14. Airdrop farming dominated GR14 (PD).

**Optimism OP Airdrop #1 (2022-05-31) — project/press data:** initially **265k eligible addresses**; **17k sybil addresses excluded** before launch (~14m OP recovered/redistributed); ~215m OP across ~250k addresses (avg 863 OP, median 681 OP) (Galaxy Research, Jan 2023). Quests gameable: 3.4m NFTs by ~457k addresses (~7.5 NFTs/address; 36% minted 10); ~83% new users; <$100 requirement (Galaxy). No published cost-per-Sybil-identity figure (UNCONFIRMED).

**Ethereum Foundation / Discord role-gating (2023–2024 bot armies): UNCONFIRMED.** No incident report located via gov.optimism.io, gov.gitcoin.co, or indexes. Do not cite as verified.

## 3. Attestation / dispute markets — documented attacks and costs

- **Proof of Humanity (built on Kleros)** — Kleros blog (2024-02-09, PD): late-2023 attacker put a malicious transaction list to the PoH DAO Kleros Governor, targeting **>46 ETH (~$100k)** — nearly the treasury — carrying a **4.495 ETH deposit**; BlockSec flagged him as an "exploiter"; a correct counter-proposal (case 1621) reversed it and forfeited the deposit. 1inch DAO (>$17M as of 2024-01-15) used the same module; an unvoted transaction (case 1595) was correctly blocked.
- **Kleros Curate** — token-curated registry: submissions and challenges stake a refundable deposit; winner takes both deposits minus fees. Defense costs ~2× deposit per item. **No published attack-cost figures** (UNCONFIRMED). Slider-configurable deposits (Classic deprecated; Light/Stake Curate live; Stake Curate deployed 2025-08).
- Game theory (Kleros docs, PD): attacker needs majority of staked PNK in the court; appeals roughly double the jury each round (cost grows exponentially). **No numerical 51%-attack cost published** (UNCONFIRMED).

## 4. Gitcoin Passport / trust scores — measured manipulation

- GR14-era: Passport required PII-free, public-data verification; Trust Bonus boosted donation weight 50%→150%; Gitcoin searched **37 billion** trust-score combinations (2 computers, 6 days) to tune Passport. Nearly **15,000** users created Passports in GR14 (PD).
- GR14 effectiveness (PD): incidence 22.1% ±3%; 35.8% of users flagged; flagging/incidence = **162.1%** (over-flagging) — over-flagging attributed to a drastic cut in human evaluations (3,000 vs 12,000 in GR13), pushing 3 of 4 flags to heuristics. Precision not published; do not treat 35.8% as accuracy. UNCONFIRMED for Passport-specific precision/recall.
- **cheap-stamp farming: UNCONFIRMED.** No documented per-stamp price or per-tier farming rate in this session. Related documented fact: airdrop farming motivation dominated GR14 sybil attacks.

## 5. Biometric / state-ID gating — capture, coercion, resale, regulatory halts

- **Spain — 2024-03-06 (AEPD, GDPR Art. 66):** ordered World (Tools for Humanity) to stop biometric collection and block Spanish data; three-month suspension; 72h to comply; a Madrid court refused an injunction 2024-03-11 (FT/Reuters 2024-03-06; TechCrunch 2024-03-11 — fetched directly). 4 complaints: minors' data, insufficient information, no withdrawal, broken deletion (late mailed code).
- **Kenya — 2023:** Africa ODPC (May 2023) ordered Worldcoin to stop data collection; **the company kept collecting**; Aug 2023 Kenya suspended it and barred collection Apr 19–Aug 8, 2023; 2024-06 investigations dropped; **2025-05 Kenya ordered deletion of all locally-collected biometric data** (TechCrunch 2023-08-15; Business Daily).
- Resale/coercion pattern — TechCrunch (2023-08-15): operators paid per sign-up; after the July 2023 launch, Kenyans resold WLD for USDT or cash to brokers — the promise of "free money" drove queuing (including elders); MIT Technology Review (2022-04-06, cited by Wikipedia): deceptive marketing, more data than acknowledged, no meaningful informed consent.
- **Portugal — 2024-03-26 (CNPD):** temporary order to stop data collection (inability to withdraw consent, minor data). **Hong Kong — 2024-05-22 (PCPD):** six World premises raided Jan 2024; May 22, 2024 ruling: Worldcoin contravened the Personal Data (Privacy) Ordinance. **Indonesia — 2025-05-04/05:** operations temporarily suspended over suspicious-activity complaints. **Philippines — 2025-10-08 (NPC):** cease-and-desist order; invalid consent via monetary incentives; collected beyond what's necessary; TFH disputed (Philippine Star 2025-10-11); reconsideration filed. **India — 2023-12-21:** offline Orb verification discontinued. **Brazil:** operations suspended. **Colombia — 2024 (Rest of World).** **South Korea:** 2024 investigation. **Kenya — 2025-05:** deletion order (above).
- **Thailand — 2025-11-25 (PDPC):** halt iris scan service and delete **1.2 million records**, citing illegal overseas transfers; targets TIDC Worldverse, the local partner; the order was also premised on "cryptocurrency in exchange for personal data" (Bangkok Post, 2025-11-25 — independently verified).
- Scale context: ~450k users (24 countries) by Mar 2022; ~2M May 2023; ~25M by Feb 2025; ~33M app / 15M verified by Sept 2025 (Wikipedia infobox).

## 6. Vouching/admission-at-scale — what an attacker actually has to buy/build

No documented system publishes a per-Sybil-identity vouching cost. **This absence is itself the finding.**
- PoH (PoH 2.0, Gnosis Chain): admission = video + profile + refundable deposit + **≥1 vouch from an existing verified user** + challenge period (disputes → Kleros Court). **No published per-identity cost** — deposit, vouch count, court fees unpublished. Vouching across independent groups is NOT a measured parameter.
- Gitcoin Passport / Trust Bonus (GR14): admission = verified socials (no published price); Trust Bonus scaled donation weight 50%→150% — measured numerical amplification factor for vouched rewards.
- Optimism RetroPGF: one-person-one-vote via elected **"badge holders"** (24 in Round 1, 90 in Round 2); the attack was not admission but sybil farming of badges/voting rights — no documented badge-cost per identity. Galaxy's investigation (2023) notes badge-holders as a small, chosen group; Galxe Quests caveat (<$100 requirements) is the only measured spend figure — it measures onboarding, not vouching.
- RetroPGF Round 3 (2023-06-21, Optimism Collective): a contributor suggested *increasing criteria for RetroPGF-list admission* citing sybil attacks — no weight or cost published.

## 7. Conserved/budgeted influence — MLM negative example

- MLM/pyramids: most crypto-ponzi schemes use MLM structures (Wikipedia cryptocurrency and crime); OneCoin — founded 2014 by Ruja Ignatova — estimated **~$4B** in income (De Gruyter citation; Wikipedia); SEC halted its ICO early 2018 and fined CEO/COO **$2.7M**; 2020 SEC/DOJ actions and a 20-year prison sentence for a co-founder (2023). ~**80% of 2017 ICOs were scams** (Satis Group).
- FATF VA/VASP standards (2019+) and 2024 Treasury Investment-Adviser Risk Assessment flag pyramid/MLM-style fraud qualitatively; no published statistical study models conserved-downward allocation.
- **Formal result — UNCONFIRMED.** No peer-reviewed paper deriving "amplification factor = 1" for conserved downward allocation was located. Quadratic-funding literature describes total-influence conservation descriptively (user weight declines as the tree grows); cite it as descriptive, not as a theorem.

## What the evidence does NOT show
- No published attack-cost-per-Sybil-identity figure for PGP WoT, Keybase, Gitcoin Passport, PoH, or Kleros Curate — admission-via-vouching is not measured publicly.
- No precision/recall for Sybil-detection against Passport or RetroPGF (only incidences and flagged ratios).
- No 2023–2024 primary-source bot-army Discord role-gating incident report could be verified.
- No formal conserved-downward-allocation theorem; MLM evidence is qualitative/regulatory (pyramid economics) plus OneCoin-scale AML/law-enforcement figures.
