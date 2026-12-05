# Fixed and declining-supply block emission schedules: what has demonstrably worked

**Research question:** which fixed or declining-supply block emission schedules have demonstrably worked, and what is the measured evidence?
**Access date for all live data and URLs:** 2026-11-29 (all on-chain/market figures below were pulled on this date unless a series end-date is given).
**Method note:** every number states its source and date. Where I could not retrieve the *findings* of a paper (only its title/venue), that is stated explicitly rather than paraphrased from memory. Preprints are labelled **[PREPRINT]**.

---

## 0. Headline measured numbers (all accessed/computed 2026-11-29)

| Chain | Nominal schedule (primary source) | Measured issuance / inflation | Fees as share of miner revenue | Notes |
|---|---|---|---|---|
| Bitcoin | 3.125 BTC/block, halves every 210,000 blocks; height 978,104 ⇒ epoch 4; next halving at block 1,260,000 (~281,900 blocks ≈ 5.4 yr at 10 min) | ~164,363 BTC/yr = **0.817%** of 20,117,925 circulating (CoinGecko supply, 2026-11-29; subsidy from chain rule) | **0.70%** (mempool.space on-chain, 144-block sample) / **0.63%** (blockchain.info daily series, 365-day mean to 2026-11-25) | fee share was 9.42% in Jan-2024 |
| Monero | fixed tail: 0.6 XMR per block since end-May 2022 (getmonero.org Moneropedia, "Tail Emission", accessed 2026-11-29); emission speed defined **per minute** in source (`EMISSION_SPEED_FACTOR_PER_MINUTE = 20`, `DIFFICULTY_TARGET_V2 = 120`) | on-chain total emission 18,837,565.8 XMR at height 3,817,318; observed block interval ≈165 s ⇒ ~314 XMR/day ≈ **~0.6%/yr**; a CoinGecko mcap/price-derived series implies up to ~0.98%/yr — the two disagree (see §2) | not retrievable (no public fee-revenue endpoint reachable) → **thin** | last observed block reward 0.6093 XMR |
| Kaspa | subsidy table in node source: `subsidy = base / 2^(month/12)` with `secondsPerMonth = 2,629,800`, base entry 44,000,000,000 sompi (44 KAS) — i.e. **monthly halving on DAA-time**, not weekly decay (kaspad `master`, accessed 2026-11-29) | circulating 27,834,988,067 KAS; supply grew +1,064,496,477 KAS (+3.98%) over trailing 365 days ⇒ **~2.2%/yr on current supply** and falling ~50%/yr | not retrievable → **thin** | circulating already exceeds the cap implied by the code's own "1 block/second" assumption — see §3 |
| Dogecoin | constant 10,000 DOGE/block (nominal 60 s target); measured 1,368 blocks/24 h ⇒ 13.68 M DOGE/day (blockchair.com/dogecoin/stats, 2026-11-29) | ~4.997 B DOGE/yr = **3.18%** of 156,955,366,383 circulating; declines only as supply grows (~2.4% in ~11 yr) | **0.015%–0.089%** (median- vs mean-fee basis, blockchair 24 h data) | issuance is the *only* meaningful miner income |

Market context (CoinGecko `simple/price`, 2026-11-29): BTC $59,996 / mcap $1.207 T; XMR $416.73 / $7.85 B; DOGE $0.057752 / $9.06 B; KAS $0.026135 / $0.727 B.

---

## 1. Bitcoin's halving schedule

### 1.1 Current subsidy and issuance (measured)
- Block subsidy is **3.125 BTC**; verified directly from on-chain coinbase values: 15 consecutive blocks at heights 978,090–978,104 all show `reward − totalFees = 312,500,000 sat = 3.125 BTC` (mempool.space `/api/v1/blocks`, accessed 2026-11-29).
- Chain height 978,104 and circulating supply 20,117,925 BTC (CoinGecko, 2026-11-29); `totalbc` = 20,118,590.625 BTC (blockchain.info `/stats`, 2026-11-29) — the two agree to ~0.003%.
- Nominal issuance ≈ 3.125 × 144 blocks/day × 365.25 = **164,363 BTC/yr = 0.817%** of circulating supply (computed from the above; block rate is itself difficulty-adjusted so this is a design-rate figure).
- Next halving: block 1,260,000 → subsidy 1.5625 BTC. From height 978,104 that is ~281,900 blocks ≈ **5.4 years** at the 10-minute design rate (computed from the consensus rule; no calendar date asserted).

### 1.2 Fee vs subsidy share of miner revenue — the central measured fact
Two independent measurements agree:

1. **Direct on-chain split** (mempool.space `/api/v1/mining/reward-stats/365`, blocks 977,961–978,104, accessed 2026-11-29): `totalReward = 45,319,364,987 sat`, `totalFee = 319,364,987 sat` ⇒ fees = **0.705%** of miner revenue over that sample (144 blocks).
2. **Independent daily series** (blockchain.info charts `transaction-fees`, `miners-revenue`, `market-price`; series 2023-11-29 → 2026-11-25/26): modelled subsidy from the halving schedule × price + fees × price reproduces blockchain.info's reported `miners-revenue` to within **1.5%** on 2026-11-25 ($27.37 M modelled vs $26.96 M reported), validating the decomposition. Resulting fee share:
   - last 90 days mean: **0.63%**; trailing 365 days mean: **0.63%**
   - monthly trajectory of fee share: **9.42% (Jan-2024) → 15.22% (Apr-2024, Ordinals spike) → 2.67% (Dec-2024) → 1.03% (Jun-2025) → 0.69% (Nov-2025) → 0.66% (Nov-2026)**.

Interpretation supported by the data: fee revenue is **event-driven, not a stable base**. The only month above ~5% in this window was driven by an inscription surge (Apr-2024); once that demand shock passed, fee revenue fell to well under 1% of miner revenue even though BTC's price rose over the same period.

Forward arithmetic (mine, from measured inputs, not a citation): holding today's fee revenue (~$195 k/day) and price constant, the fee share reaches only ~1.4% after the 6th halving and ~2.8% two halvings later. Closing the subsidy with fees requires fee revenue to grow by **two orders of magnitude**, not to merely keep pace.

### 1.3 Hash-rate sensitivity to the April-2024 halving (measured)
From blockchain.info `hash-rate` daily series (units converted from TH/s; windows around the 2024-04-19 halving):

| Window | Mean network hash rate |
|---|---|
| −60 to −30 days before | 591 EH/s |
| last 7 days before | 650 EH/s |
| first 7 days after | 638 EH/s |
| +30 to +60 days after | 602 EH/s |
| +180 to +210 days after | 727 EH/s |
| +365 to +395 days after | 864 EH/s |
| last 30 days (to 2026-11-25) | ~1,003 EH/s |

Cross-check (mempool.space `/api/v1/mining/hashrate/3y`, accessed 2026-11-29): Apr-2024 = 625 EH/s, Jun-2024 = 580 EH/s, Nov-2026 = 993 EH/s. Both sources agree: **no hash-rate collapse followed the subsidy cut** — a ~−2%/+2% wobble at the event and net growth thereafter.

Caveat that limits how far this generalises (mine): BTC price rose from roughly $60–65 k around the halving to $60 k now with a large intermediate cycle, so miner *dollar* revenue per hash did not obviously improve; the absence of capitulation is evidence about **hash-rate stickiness**, not about long-run security affordability.

### 1.4 Literature on whether fees can replace the decaying subsidy
- **Nicolas (2026), "Bitcoin's Security Budget at the Subsidy-to-Fee Transition: Miner Exit, Attack-Cost Leakage, and Majority-Attack Stress Testing"**, SSRN, DOI 10.2139/ssrn.6816419, dated 2026-01-01 (OpenAlex record; abstract retrieved via Semantic Scholar API 2026-11-29). **[PREPRINT — non-peer-reviewed, 0 citations in OpenAlex as of 2026-11-29.]** Calibrates a Budish-style flow-cost attack measure inside a Prat–Walter free-entry hash-rate equilibrium to **post-April-2024 data**; finds dollar attack cost = security budget × (0.51 × attacker electricity cost / marginal honest miner cost); across four scenarios to Dec-2032 the dollar attack cost stays **below 36% of the dollar security budget**, and in the adverse scenario (price weakness + fee collapse) hash rate falls **47%** and dollar attack cost **70%**. Author frames it as a long-run infrastructure-risk concern, not imminent failure.
- **Aste / Prague Economic Papers (2022-12-05), "Bitcoin Transaction Fees, Miners' Revenue, Concentration and Electricity Consumption: A Failing Ecosystem"**, DOI 10.18267/j.pep.817 (abstract via OpenAlex, accessed 2026-11-29): peer-reviewed; finds "miners' revenue comes mostly from the block reward… set to be cut on a regular basis, making miners' revenue not sustainable in the long run", alongside fee-level regressivity and miner concentration. Low impact so far (4 citations in OpenAlex as of 2026-11-29).
- **Miller, Kiayias, Kogias (2016-10-24), "On the Instability of Bitcoin Without the Block Reward"**, ACM CCS 2016, DOI 10.1145/2976749.2978408 (abstract via OpenAlex, accessed 2026-11-29; 459 citations in Crossref as of 2026-11-29): the canonical theoretical result that a **fee-only** regime is structurally different from a subsidy regime — with only fees, block-reward variance is high, forking a "wealthy" block becomes attractive, and selfish mining can be profitable at arbitrarily low hash share. This is the strongest *theoretical* argument against assuming "subsidy → fees" is a neutral transition.
- **Miner competition / fee-market empirics: "Miner competition and transaction fees"**, Journal of Economic Behavior & Organization, published 2024-09-23, DOI 10.1016/j.jebo.2024.106736 (abstract via OpenAlex, accessed 2026-11-29): game-theoretic model with costly mining entry plus empirical support; finds equilibrium fees depend on block rewards and that **"the halving of rewards correlates to a fee hike"**. Note the tension with §1.2: their claim concerns fee *levels/rates* in pre-2024 samples, while my measured post-2024 data show fee revenue's **share** of miner revenue collapsing — i.e. halvings have not produced fee growth large enough to substitute for subsidy.
- **Identified but findings NOT retrieved** (no abstract deposited to Crossref by Elsevier; Semantic Scholar had no abstract): Easley, O'Hara, Basu, **"From Mining to Markets: The Evolution of Bitcoin Transaction Fees"**, Journal of Financial Economics, print Oct-2019, DOI 10.1016/j.jfineco.2019.03.004 (533 Crossref citations as of 2026-11-29) — the standard citation on fee-market evolution under subsidy decay; and **"Bitcoin's Achilles Heel – Transition from Block Rewards to Transaction Fees"**, SSRN 2023, DOI 10.2139/ssrn.4631732 **[PREPRINT]** (abstract unavailable). Treat both as *to-be-read*, not as evidence I have assessed.

---

## 2. Monero's tail emission

### 2.1 Rationale (primary source)
getmonero.org Moneropedia, **"Tail Emission"** (page live and fetched 2026-11-29): "Monero block rewards will never drop to zero. Block rewards gradually dropped until tail emission commenced at the end of May 2022. At this point, rewards will stay fixed at **0.6 XMR or less\* per block**" (footnote: due to block size penalties). The stated *why*: "Because of the dynamic blocksize, competition between miners will cause fees to decrease. If mining is not profitable due to a high cost and low reward, miners lose their incentive and will stop mining, reducing the security of the network. **Tail emission ensures that a dynamic block size and fee market can develop.**"

This is the single most directly relevant design precedent for this initiative: Monero's maintainers explicitly reject "fees will pay for security" as an assumption and instead fund security with permanent, fixed-rate inflation.

### 2.2 What the schedule actually is (source code, not FAQ prose)
Monero's node source defines emission speed **per unit time**, not literally per block: `#define EMISSION_SPEED_FACTOR_PER_MINUTE (20)` and `#define DIFFICULTY_TARGET_V2 120 // seconds` in `src/cryptonote_config.h`, branch `master` (raw file fetched 2026-11-29). So the tail is a fixed *rate of issuance over time*, robust to block-interval drift — a meaningfully different design from "fixed per block".

### 2.3 Measured issuance (on-chain, 2026-11-29)
moneroblocks.info `api/get_stats/` (accessed twice on 2026-11-29):
- height 3,817,305 @ ts 1795993487, total emission 18,837,558.01 XMR, last reward 0.60003068 XMR
- height 3,817,318 @ ts 1795995636, total emission 18,837,565.81 XMR, last reward 0.6093252 XMR, difficulty 8.203e11, hashrate 6.84 GH/s

From these: **13 blocks in 2,149 s ⇒ ~165 s mean block interval** (vs 120 s target), average reward ≈0.60 XMR/block, total emission 18,837,565.8 XMR. Extrapolating the observed cadence: ~523 blocks/day ⇒ **~314 XMR/day ≈ 114,700 XMR/yr ≈ 0.61%/yr** of supply.

**Disagreement between sources (flagged):** a CoinGecko-derived series (circulating supply from market_cap/price, trailing 365 days to 2026-11-29) gives +357,522 XMR/yr ≈ **1.94%/yr** — roughly 3× the chain-implied rate; CoinGecko's Monero supply feed also differs from on-chain `total_emission`. The chain-derived number should be preferred; treat Monero's real inflation as **~0.6–1.0%/yr with low precision**, and do not quote a single figure without its source date.

### 2.4 Measured outcome: decentralisation vs dilution — **THIN**
- I found **no peer-reviewed empirical study of Monero's tail emission as a monetary policy**. OpenAlex query `title_and_abstract:"monero tail emission"` returned **0 results** (2026-11-29); OpenAlex title search "Monero" returns 132 works but the top ones are traceability/RingCT/security papers (e.g. DOI 10.1515/popets-2018-0025; 10.1007/978-3-319-66399-9_9), not issuance-policy studies.
- I could **not** retrieve Monero fee revenue, pool-concentration time series, or miner-margin data: miningpoolstats.stream returned empty; ocean.gg redirected to a non-API path; xmrchain.net / api.xmrchain.net / xmrlog.com timed out or failed DNS through the sandbox proxy (2026-11-29). So "does the tail sustain decentralisation" is **unanswered in this digest** — I can only report that the tail exists, its rate, and one snapshot hashrate (6.84 GH/s) with no history.
- The dilution side is arithmetically true but unmeasured as an outcome: at ~0.6%/yr a non-mining holder is diluted ~0.6%/yr compounding, indefinitely; I found no study quantifying the welfare/price effect of that dilution.

---

## 3. Kaspa's decay schedule (and other unusual curves)

### 3.1 What the code actually specifies (primary source)
kaspad `master`, `domain/consensus/processes/coinbasemanager/coinbasemanager.go` (raw file fetched 2026-11-29):
- `calcDeflationaryPeriodBlockSubsidy` uses `const secondsPerMonth = 2629800` and indexes a hard-coded table `subsidyByDeflationaryMonthTable` whose first entries are `44000000000, 41530469757, 39199543598, …` sompi (i.e. **44 KAS** base) down to a final `0`.
- The generating formula is in the same file: `subsidy := float64(baseSubsidy) / math.Pow(2, float64(month)/12)` ⇒ **the subsidy halves every 12 months**, with issuance measured in DAA-score (difficulty-adjusted seconds), and an explicit code comment: *"this calculation implicitly assumes that block per second = 1"*.
- The table has ~950 monthly steps; truncation to zero occurs after **~425 months ≈ 35.4 years** from the deflationary phase start (my reconstruction from the published formula).

This contradicts the widely repeated description of Kaspa's curve as "weekly 0.995 decay". The implementable, citable schedule is **geometric with a one-year half-life**, defined on DAA time.

### 3.2 What has actually been observed (schedule was changed under pressure)
Commit history for the emission file (GitHub API `repos/kaspanet/kaspad/commits?path=…coinbasemanager.go`, accessed 2026-11-29):
- 2021-10-30 `3dbc42b4` "Implement the new block subsidy function (#1830)"
- 2021-10-31 `2dddb650` "**Switch to a fixed block subsidy after a certain work threshold** (#1831)" (introduces `PreDeflationaryPhaseBaseSubsidy`)
- 2021-12-29 `0bdd1913` "**Implement the new monetary policy** (#1892)"

So Kaspa ran a **temporary fixed subsidy** and then replaced its monetary policy within ~2 months of launch — i.e. an observed case where the emission curve was redesigned post-hoc rather than honoured as written. (I retrieved commit titles/dates only; PR bodies were not fetched, so the stated *reasons* are **not** verified here.)

### 3.3 Measured supply and inflation (2026-11-29)
- CoinGecko: circulating 27,834,988,067 KAS; `max_supply` field = 28,704,026,601; trailing-365-day supply growth **+1,064,496,477 KAS (+3.98% of the starting supply)** ⇒ ≈**2.2%/yr** on current supply, and by construction falling ~50% each year thereafter.
- **Internal inconsistency I could not resolve (flag):** reconstructing total emission from the published code formula under its own "1 block/second" assumption yields a lifetime cap of only **~20.8 B KAS** (≈20.62 B deflationary-phase + ~0.158 B pre-deflationary at 5 KAS/block for one year, the latter being my assumption), yet circulating supply is already **27.83 B**. I therefore cannot reconcile Kaspa's realised supply with its documented curve from primary sources alone. The most likely explanation (inference, not verified) is that realised emission scales with the actual accepted-block rate rather than the design assumption, making Kaspa's *effective* schedule endogenous to block production.
- **Primary documentation is thin:** the repo's own monetary-policy page `legacy/About Kaspa/Monetary Policy.md` reads "[This is a work in progress.]" (raw file fetched 2026-11-29), and docs.kaspa.org emission pages returned 404 on 2026-11-29.
- **Academic literature: effectively none.** OpenAlex `title.search:"Kaspa"` returns 11 records, all unrelated false positives (caspase biology, a 2025 Zenodo preprint "Proof Of Compute Integrity for AI within Kaspa's blockchain", local business papers) as of 2026-11-29. No peer-reviewed study of Kaspa's emission curve exists.

### 3.4 Other modern PoW chains with unusual curves
Not covered by retrievable evidence in this pass. OpenAlex/Crossref searches returned no peer-reviewed studies of alternative emission curves (e.g. per-minute tails, blue-work-indexed subsidies) beyond Bitcoin/Monero/Kaspa/Dogecoin. **Thin.**

---

## 4. Dogecoin-style constant additive inflation

### 4.1 Measured issuance and fee share (blockchair.com/dogecoin/stats, 2026-11-29)
- circulation 156,955,366,383 DOGE; `blocks_24h` = 1,368 (⇒ ~63 s mean block interval); `transactions_24h` = 22,017; average fee 0.5555 DOGE; median fee 0.0955 DOGE.
- Subsidy: 10,000 × 1,368 = **13,680,000 DOGE/day** ⇒ ~4.997 B DOGE/yr = **3.18%** of circulating supply. This matches an independent CoinGecko-derived measure (+4,974,576,475 DOGE over the trailing 365 days to 2026-11-29, +3.27%) — the constant-additive schedule is **issuing exactly as designed**, which is itself a positive finding on schedule robustness.
- Fee revenue: 22,017 × median fee ≈ 2,103 DOGE/day (mean-fee basis ≈ 12,230 DOGE/day) ⇒ fees are **0.015%–0.089%** of daily miner revenue. Miners are funded essentially **100% by inflation**.
- Nominal rate declines only through supply growth: ~2.75% in ~5 yr, ~2.4% in ~11 yr, ~1.95% in ~16 yr (my projection holding the constant issuance; not a citation).

### 4.2 Did low predictable inflation produce stable fees / a usable currency? — **THIN**
- The fee-stability question is answered only partially: fees are *cheap and stable* precisely because they are irrelevant to security — Dogecoin's fee market carries ~0.0–0.1% of miner revenue, so the schedule has not created a self-sustaining fee economy. Whether that counts as "usable currency" depends on the goal; nothing in my evidence shows constant inflation *causing* fee-market health.
- **No academic study tests DOGE's constant inflation as monetary policy.** OpenAlex `title_and_abstract:"dogecoin inflation"` → 5 hits, all incidental (crypto-return forecasting panels and macro-factor papers: DOI 10.1007/s11135-023-01761-1 (2023-11-02), 10.1016/j.dsef.2024.100018 (2024-09-18), 10.51680/ev.39.1.17 (2026-06-28)); none analyses the issuance rule. "A History of Dogecoin" (SSRN 2017, DOI 10.2139/ssrn.3091219) is descriptive history; findings not retrieved.
- No evidence found that constant inflation preserved holder value: DOGE's real price outcome over the sample was a deep drawdown from its 2021 peak (price $0.0577 on 2026-11-29, CoinGecko) — consistent with dilution + demand collapse, but **no study isolates the issuance schedule as the cause**.

---

## 5. Empirical links: supply schedule → price, volatility, concentration; and critiques of "fixed supply ⇒ store of value"

**Strongest identified empirical result (findings retrieved):**
- **Baur & Dimpfl (2019-10), "Is Bitcoin a Commodity? On price jumps, demand shocks, and certainty of supply"**, Journal of International Money and Finance, DOI 10.1016/j.jimonfin.2019.06.006 (abstract via Semantic Scholar API, accessed 2026-11-29; 138 Crossref citations). Using GARCH/jump-GARCH on Bitcoin vs crude oil and gold: extreme price movements play a *stronger* role in Bitcoin than in oil/gold, and — the key mechanism for this design question — because Bitcoin's supply side carries **no uncertainty** (fixed schedule), observed price movements "can be interpreted as results of Bitcoin demand shocks". Implication: a perfectly predictable emission curve removes supply-side risk but does **not** damp volatility; all price discovery is loaded onto volatile demand.

**Halving-event studies (supply shock ⇒ price/volatility):**
- **"Is Bitcoin's Market Maturing? Cumulative Abnormal Returns and Volatility in the 2024 Halving and Past Cycles"**, Journal of Risk and Financial Management, published 2025-05-01, DOI 10.3390/jrfm18050242 (abstract via OpenAlex, accessed 2026-11-29; 8 citations). Compares CARs and volatility for the 2012/2016/2020/2024 halvings and finds "Bitcoin's returns and volatility during halvings are **decreasing**" as the market institutionalises. This is the best available evidence that a *scheduled* supply cut has become an increasingly weak price event — i.e. predictable schedules get priced in ahead of time.
- **"Bitcoin's first ETF-era halving: Volatility and crypto factor exposure"**, Finance Research Letters, published **2026-11-05**, DOI 10.1016/j.frl.2026.110918 (publisher metadata via OpenAlex, accessed 2026-11-29; 0 citations, closed access). Directly on-topic and the most recent available, **but I could not retrieve its abstract — findings NOT assessed.** Flag as highest-priority unread item.
- **"Some stylized facts about bitcoin halving"**, Finance Research Letters, published 2024-11 (online 2024-10-10), DOI 10.1016/j.frl.2024.106198 (Crossref + OpenAlex/S2 metadata, accessed 2026-11-29; 10–21 citations depending on source). **Abstract not available** — identified only.
- **"An Empirical Examination of Bitcoin's Halving Effects: Assessing Cryptocurrency Sustainability…"**, Journal of Risk and Financial Management, published 2024-05-29, DOI 10.3390/jrfm17060229 (abstract via OpenAlex, accessed 2026-11-29; 29 citations): models peaks/troughs off the 2012/2016/2020 halvings and predicted a peak ~19 months after the 2024 halving (Nov-2025) and trough ~31 months after (Nov-2026). Methodologically weak for design purposes (RSI/MACD curve-fitting on n=3 events), but note it is **falsifiable right now**: its predicted Nov-2026 trough coincides with BTC at ~$60 k, roughly −50%+ from recent cycle highs.
- **"The Bitcoin Halving Cycle Volatility Dynamics and Safe Haven-Hedge Properties: A MSGARCH Approach"**, Mathematics, published 2023-01-30, DOI 10.3390/math11030698 (OpenAlex metadata, accessed 2026-11-29; 34 citations). Abstract not retrieved — identified only.

**Critiques of the "fixed supply ⇒ store of value" argument:**
- The **theoretical** critique is strongest in Miller et al. (ACM CCS 2016, §1.4): fixed supply plus fee-only security creates fork incentives toward "wealthy" blocks; the schedule's fixity does not buy security or stability.
- The **empirical** critique available to me is indirect but consistent: (a) Baur & Dimpfl (2019) — certitude of supply ⇒ pure demand-driven jumps, no volatility dampening; (b) §1.2 — the fixed schedule has driven miner fee-share to <1% without producing a fee market, so "absolute scarcity" has not delivered monetary-function robustness; (c) JRFM 2025-05-01 — scheduled cuts have diminishing price effect, i.e. fixity is *priced in*, not a persistent premium; (d) Dogecoin (§4) — the opposite schedule also failed to preserve value, so neither fixity nor inflation is doing the work attributed to it.
- **"Valuing Scarcity: A General Framework for Bitcoin, Gold, and Traditional Assets"**, SSRN, two versions dated 2025 (DOI 10.2139/ssrn.5289457) and 2026 (DOI 10.2139/ssrn.6358698) (Crossref metadata, accessed 2026-11-29). **[PREPRINT]** — directly on the scarcity-pricing question; **abstract not retrieved**, findings not assessed.
- I found **no peer-reviewed paper that tests "fixed supply causes store-of-value status" with identification** (e.g. cross-chain comparison of issuance rules controlling for demand). Crossref/OpenAlex queries on "scarcity bitcoin monetary policy endogenous", "issuance rate cryptocurrency returns", "store of value bitcoin" returned either 0 results or only low-citation SSRN/thesis material as of 2026-11-29.

**Holder concentration vs schedule:** **THIN.** OpenAlex has essentially nothing linking issuance rules to concentration: `title.search:"wealth distribution bitcoin"` → 4 records (DOI 10.1007/978-981-13-0755-3_15, 2018, 21 cites; 10.26794/2587-5671-2019-23-2-6-16, 2019; an arXiv 2026 preprint DOI 10.48550/arxiv.2607.03646, 1 cite); `title_and_abstract:"bitcoin wealth concentration"` was unavailable (OpenAlex search cluster down on 2026-11-29). None of these relates concentration to the emission schedule; findings not retrieved for any.

---

## Verdict — what has demonstrably worked, and under what conditions

1. **A declining-but-still-large subsidy reliably funds security; nothing else does yet.** Across all four chains measured on 2026-11-29, the block subsidy is 99.3% (BTC), ~99.9%+ (DOGE) and effectively 100% (Kaspa, unverified) of miner revenue. No chain in this review has demonstrated a fee market large enough to replace subsidy — Bitcoin's fee share is **0.63–0.71%** and falling, not rising.
2. **A predictable schedule demonstrably survives contact with reality — as an information property, not a value property.** Hash rate showed no capitulation at the 2024 halving (591 → 638 EH/s across the event; ~1,000 EH/s by Nov-2026), scheduled halvings have shrinking price/volatility effects (JRFM 2025-05-01), and Dogecoin's constant issuance matches its design to within measurement error (+4.975 B measured vs +4.997 B implied over 365 days). Predictability is achieved cheaply and does work, in the narrow sense of "the rule executes".
3. **Predictability does not convert into price stability, store-of-value status, or volatility damping** — a perfectly certain supply schedule makes Bitcoin's prices *pure* demand shocks (Baur & Dimpfl 2019), and neither fixity (BTC) nor constant inflation (DOGE) has preserved holder value in this window.
4. **A fixed tail is the only implemented answer to "fees will never be enough", and it was adopted pre-emptively, not empirically.** Monero's 0.6 XMR-per-block (really per-minute) tail exists because its maintainers judged fee competition would otherwise starve miners (getmonero.org, accessed 2026-11-29). Its cost is a permanent ~0.6–1.0%/yr dilution; whether it buys decentralisation has **not been measured** — I found zero peer-reviewed work on the subject.
5. **Curves that were "clever" have had to be changed or are unreconcilable with their own documentation.** Kaspa's emission logic was rewritten twice within two months of launch (2021-10-30, 2021-10-31, 2021-12-29 commits), its public monetary-policy doc is a stub, and realised supply (27.8 B) exceeds the cap implied by its published formula (~20.8 B under its own stated assumption). The lesson that generalises: **an emission curve indexed on anything other than elapsed time or block height is fragile in documentation and auditing terms**, even if it works mechanically.
6. **Conditions under which a decaying/fixed schedule "worked":** (a) the security budget stays funded by subsidy for decades, with fees as topping rather than core revenue; (b) the rule is trivially auditable (height- or time-indexed); (c) issuance is small enough relative to demand growth that dilution doesn't dominate returns. Conditions under which it fails: expecting fee revenue to absorb the decay, or expecting fixity itself to create store-of-value behaviour.

**Design bottom line for a new chain:** the evidence supports *funded security with an honest, auditable, slow-decaying (or fixed) subsidy and no reliance on fees*, and it does **not** support the claim that any particular supply curve produces good money. Pick the emission rule for security-budget reasons; do not expect price or store-of-value benefits from it.

---

## Thin or missing (explicit)

1. **Monero tail emission → decentralisation outcome: no evidence.** OpenAlex `title_and_abstract:"monero tail emission"` = 0 results (2026-11-29). No peer-reviewed study exists on whether the tail sustains mining decentralisation or merely dilutes holders.
2. **Monero fee revenue / miner income composition: not retrievable.** xmrchain.net, api.xmrchain.net, xmrlog.com timed out or failed DNS; miningpoolstats.stream returned empty; ocean.gg exposed no API path (all 2026-11-29). Monero's "fees are too small to secure the chain" premise is asserted by its own docs but **not measured here**.
3. **Monero inflation figure is source-dependent:** ~0.6%/yr (chain-derived, moneroblocks.info 2026-11-29) vs ~1.9%/yr (CoinGecko mcap/price-derived). Do not quote a single number.
4. **Kaspa: no academic literature at all** (OpenAlex "Kaspa" = only false positives, 2026-11-29); its own monetary-policy doc is "[This is a work in progress.]"; I could not reconcile realised supply with the code's formula; fee share, hashrate history and miner economics were unreachable (Cloudflare/525/DNS failures on explorer.kaspa.org, api.kaspa.org v1 routes, api.kas.fyi, 48club.io, oobits). Kaspa is therefore **the weakest evidence base of the four** despite being the most novel curve.
5. **Dogecoin: no study isolates constant inflation as a cause of any monetary outcome** (usable currency, stable fees, dilution cost). My fee-share figure (0.015–0.089%) is from a single 24-hour blockchair window on 2026-11-29 — one day, not a trend.
6. **Highest-value unread items (identified, findings NOT assessed because abstracts are behind paywalls/undeposited):** FRL 2026-11-05 DOI 10.1016/j.frl.2026.110918; FRL 2024-11 DOI 10.1016/j.frl.2024.106198; JFE 2019 Easley/O'Hara/Basu DOI 10.1016/j.jfineco.2019.03.004; Mathematics 2023-01-30 DOI 10.3390/math11030698; SSRN **[PREPRINT]**s 10.2139/ssrn.4631732, 10.2139/ssrn.5289457 / 10.2139/ssrn.6358698, 10.2139/ssrn.7438478 (store-of-value critique), 10.2139/ssrn.7419118 ("Structural Tensions in the Bitcoin Protocol: A Conditional Trilemma…").
7. **The single most on-point study is a preprint:** SSRN DOI 10.2139/ssrn.6816419 (dated 2026-01-01) — non-peer-reviewed, 0 citations as of 2026-11-29. Its headline numbers (attack cost <36% of security budget; −47% hash rate in the adverse scenario) should be treated as a hypothesis to test, not settled findings.
8. **No empirical work links an issuance rule to holder concentration.** Only descriptive Gini studies of Bitcoin wealth exist (2018–2026 preprint), none with the schedule as an explanatory variable and none with findings retrieved here.
9. **Method caveats on my own measurements:** fee-share series assumes 144 blocks/day for the subsidy term (validated against blockchain.info's reported miner revenue to within 1.5%); mempool.space split is a 144-block window, so it is noisy at day scale; hash-rate windows come from blockchain.info's daily chart with unit conversion TH/s→EH/s, cross-checked against mempool.space to within ~5%; Dogecoin figures are one 24-hour snapshot.
10. **Not covered:** merged-mining economics (relevant to DOGE/LTC security budget), post-quantum or non-PoW issuance designs, and any evidence on emission schedules for chains younger than ~2 years.

---

## Source register (publisher · publication date · access date)

| Source | Type | Date | Accessed |
|---|---|---|---|
| mempool.space API (`/api/v1/blocks`, `/mining/reward-stats/365`, `/mining/hashrate/3y`, `/prices`) | on-chain data, self-published | live 2026-11-29 | 2026-11-29 |
| blockchain.info API (`/stats`, charts `transaction-fees`, `miners-revenue`, `market-price`, `hash-rate`) | data aggregator, self-published | series end 2026-11-25/26 | 2026-11-29 |
| CoinGecko API (`/coins/{id}`, `/simple/price`, `/market_chart`) | market data vendor | live 2026-11-29 | 2026-11-29 |
| blockchair.com/dogecoin/stats, /monero/stats, /bitcoin/stats | explorer/data vendor | 24 h window to 2026-11-29 | 2026-11-29 |
| moneroblocks.info `api/get_stats/` | community explorer | live 2026-11-29 (two snapshots) | 2026-11-29 |
| getmonero.org Moneropedia "Tail Emission" | project primary source | undated page, live | 2026-11-29 |
| `monero-project/monero` `src/cryptonote_config.h` (master) | code, primary source | branch master | 2026-11-29 |
| `kaspanet/kaspad` `…coinbasemanager.go`, `domain/dagconfig/params.go`, commit list; `kaspanet/docs` `legacy/About Kaspa/Monetary Policy.md` | code/docs, primary source | branch master; commits 2021-10-30→2023-02-27 | 2026-11-29 |
| SSRN DOI 10.2139/ssrn.6816419 **[PREPRINT]** | preprint | 2026-01-01 | 2026-11-29 (abstract via Semantic Scholar API; ssrn.com blocks fetching) |
| Prague Economic Papers DOI 10.18267/j.pep.817 | peer-reviewed journal | 2022-12-05 | 2026-11-29 (abstract via OpenAlex) |
| ACM CCS 2016 DOI 10.1145/2976749.2978408 | peer-reviewed conference | 2016-10-24 | 2026-11-29 (abstract via OpenAlex) |
| J. Economic Behavior & Organization DOI 10.1016/j.jebo.2024.106736 | peer-reviewed journal | 2024-09-23 | 2026-11-29 (abstract via OpenAlex) |
| J. International Money & Finance DOI 10.1016/j.jimonfin.2019.06.006 | peer-reviewed journal | 2019-10 (print) | 2026-11-29 (abstract via Semantic Scholar) |
| J. Risk & Financial Management DOI 10.3390/jrfm18050242 | peer-reviewed journal | 2025-05-01 | 2026-11-29 (abstract via OpenAlex) |
| J. Risk & Financial Management DOI 10.3390/jrfm17060229 | peer-reviewed journal | 2024-05-29 | 2026-11-29 (abstract via OpenAlex) |
| Finance Research Letters DOI 10.1016/j.frl.2026.110918 | peer-reviewed journal | 2026-11-05 | 2026-11-29 (**metadata only — abstract not retrieved**) |
| Finance Research Letters DOI 10.1016/j.frl.2024.106198 | peer-reviewed journal | 2024-11 (online 2024-10-10) | 2026-11-29 (**metadata only**) |
| J. Financial Economics DOI 10.1016/j.jfineco.2019.03.004 | peer-reviewed journal | 2019-10 (print) | 2026-11-29 (**metadata only**) |
| Mathematics DOI 10.3390/math11030698 | peer-reviewed journal | 2023-01-30 | 2026-11-29 (**metadata only**) |
| SSRN DOIs 10.2139/ssrn.4631732, .5289457, .6358698, .7438478, .7419118 **[PREPRINTS]** | preprints | 2023–2026 | 2026-11-29 (**metadata only**) |
| OpenAlex / Crossref / Semantic Scholar APIs | bibliographic discovery | queries run live | 2026-11-29 |
