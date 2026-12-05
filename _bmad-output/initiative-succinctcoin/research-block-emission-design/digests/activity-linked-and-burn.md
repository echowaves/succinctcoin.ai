# Activity-linked issuance vs fixed schedules: measured evidence

**Research question:** does tying issuance to network activity (burn-based or fee-funded models) work better than fixed schedules? What is the measured evidence?

**Prepared:** 2026-11-29 (all "accessed" dates below are 2026-11-29 unless stated).
**Method note:** no general web search engine was reachable from this environment (DuckDuckGo/Google/Bing/Mojeek all returned bot challenges or empty results), so discovery went through: (a) direct on-chain queries (Ethereum execution RPC, Solana RPC, Polkadot RPC, Cosmos Hub REST); (b) Discourse search APIs (ethresear.ch, forum.polkadot.network, forum.celestia.org); (c) OpenAlex for scholarly records (publication dates + venues used to separate peer-reviewed from preprints). Every number below is either measured by me on 2026-11-29 or quoted from a dated source. Where I could not verify something, it is in §7.

---

## 1. Summary of what the evidence says

* **Burn models work only when fees are high, and they go inert exactly when a chain succeeds at scaling.** Ethereum's EIP-1559 burn destroyed ~13–17 ETH/day on 2026-11-29 (measured two ways), against Merge-era issuance of ~1,700 ETH/day (§2). The "ultrasound money" scarcity engine is currently contributing essentially zero to supply dynamics.
* **Activity-linked fee revenue collapses hardest where the design goal is cheap blockspace.** Ethereum's own blob (L2 data-availability) market cleared at ≈$0.0075 per blob on 2026-11-29, with total network-wide blob-fee burn of ~0.008 ETH/day (~$13/day) — measured (§4). Celestia's governance is now explicitly trying to *add* a burn and *research* "revenue-responsive issuance" because blob fees are too marginal to fund security (§4).
* **Chains that under-collect activity revenue do not shrink issuance; they re-tether to it.** Cosmos Hub's on-chain mint parameter was pinned at its maximum (inflation 10.0%, `inflation_max` 10%) on 2026-11-29 — i.e. max subsidy despite sub-target bonding (§4). Polkadot cut issuance hard via a hard cap and then re-routed mint + protocol revenue through a managed buffer (DAP), with large distributional side effects on nominators vs validators (§3).
* **Rigorous comparative evidence is thin.** There is no head-to-head causal cross-chain study of burn vs fixed supply on price stability, holder concentration or validator decentralization in the sources reachable here. The strongest items are one peer-reviewed multi-variable ETH study (Frontiers in Blockchain, 2026-05-26), one CESifo theory working paper (2026-08-03), a doctoral thesis on fee-only security budgets (2026-01-01), and two NPoS centralization papers (AAAI 2024; IEEE ICBC 2026) — none of which is a cross-model comparison.

---

## 2. Ethereum after the Merge and EIP-1559

### 2.1 Measured current state (my own measurements, 2026-11-29)

| Metric | Value | Method / source |
|---|---|---|
| Total ETH supply | 122,262,548 ETH | Ultrasound.money "current supply" breakdown (`ultrasound.money/`, accessed 2026-11-29) |
| Total ETH supply (cross-check) | 122,374,665.7 ETH | Blockchair Ethereum stats API `api.blockchair.com/ethereum/stats`, best block 26,522,768 at 2026-11-29 18:40 UTC |
| Cumulative ETH burned since EIP-1559 | 4,640,449.7 ETH | same Blockchair stats response (`burned`) |
| ETH burned in last 24 h | **13.09 ETH** (~$22k at $1,668) | same Blockchair stats response (`burned_24h`) |
| Independent burn estimate, 900-block sample | **≈17.4 ETH/day** base-fee burn | my computation: `eth_feeHistory` (900 blocks) + latest block gasLimit 60,000,000 on `ethereum-rpc.publicnode.com`, sample ending at block 26,523,032 (2026-11-29 19:33 UTC); burn ≈ Σ gasUsedRatio × gasLimit × baseFee, extrapolated at 12 s blocks |
| Priority fees (tips) to validators | **≈10.1 ETH/day** (lower bound; p50 reward basis) | same sample (`eth_feeHistory` p50 rewards × gas used) |
| Blob-fee burn (DA revenue destroyed) | **≈0.008 ETH/day (~$13/day)** | same sample: `baseFeePerBlobGas` 5,745,696 wei/blob-gas × blob target 786,432 × `blobGasUsedRatio` (0.10–0.38) |
| Blob base fee per blob | **≈0.0000045 ETH ≈ $0.0075** | derived from the same `baseFeePerBlobGas` value; ETH price $1,665–1,668 (Ultrasound.money and Blockchair, both 2026-11-29) |
| L1 base fee at sample time | ~0.14 gwei (`mempool_median_gas_price` 0.122 gwei on Blockchair) | as above |

**Reading:** with the burn running at 13–17 ETH/day, and issuance at Merge-era scale of ~1,700 ETH/day *at 14M ETH staked* (see below), Ethereum is **clearly net inflationary in late 2026**; the burn offsets well under 2% of issuance right now.

### 2.2 Issuance baseline and stake growth

* ethereum.org, "How The Merge impacted ETH supply" (roadmap/merge/issuance, accessed 2026-11-29; figures are Merge-era): pre-Merge annualised issuance ~4.61% of supply (~13,000 ETH/day to miners + ~1,700 ETH/day to stakers); post-Merge "Execution layer issuance: 0", consensus-layer issuance "~0.52% annualized … with 14 million total ETH staked" (~1,700 ETH/day), i.e. an **88.7% issuance cut** at the Merge. The same page states the break-even condition: a daily average gas price of ≥16 gwei offsets ~1,700 ETH/day issued. Today's measured average is ~0.1 gwei — two orders of magnitude below break-even.
* Ultrasound.money's supply decomposition (accessed 2026-11-29) shows `EVM balances 170,911,132 + beacon chain balances 44,778,713 − beacon chain deposits 93,427,297 = 122,262,548 ETH`, i.e. beacon-chain balances are now ~44.8M ETH — roughly 3× the 14M staked assumed in the ethereum.org issuance figure. Since consensus-layer issuance scales with total stake, **current gross issuance is materially above ~1,700 ETH/day** (inference from these two sourced inputs; I could not obtain a primary current-issuance number — see §7).
* Consequence: net issuance today is dominated by staking rewards, not fees. The share of validator revenue coming from activity (tips + MEV) versus emissions is therefore *lower* in late 2026 than during the high-fee era that motivated EIP-1559 advocacy — but I could not obtain a current primary split (§7).

### 2.3 Peer-reviewed / rigorous literature on burning base fees (with dates and venues)

Peer-reviewed:
* R. Ley-Wong, J. P. Seitz, Z. Tovar, L. Reiter, **"Empirical Analysis of EIP-1559: Transaction Fees, Waiting Times, and Consensus Security"**, ACM CCS, published 2022-11-07 (cited 161 per OpenAlex, accessed 2026-11-29) — large-scale empirical validation of the fee market's effect on fees/waiting times.
* D. Fox, B. Shurmer, J. Q. Zhang, **"Transaction Fee Mechanism Design for the Ethereum Blockchain: An Economic Analysis of EIP-1559"**, RePEc working paper 2020-12-01 / Journal of ACM 2021-06-01 (cited 179 / 228) — the canonical formal analysis of fee burning vs fee retention.
* **"Dynamical analysis of the EIP-1559 Ethereum basefees"**, ACM AFT, 2021-09-26 (cited 103) — stability/dynamics of the base-fee controller.
* **"Transaction Fees on a Honeymoon: Ethereum's EIP-1559 One Month Later"**, IEEE Intl. Conf. on Blockchain, 2021-12-01 (cited 79) — early empirical effect of burning on fees.
* **"An Event Study of the Ethereum Transition to Proof-of-Stake"**, MDPI *Commodities*, 2023-03-29 (cited 162) — measured −99.98% energy; finds **miners did not convert into validators** and documents block-revenue changes around the transition (relevant to "who captures issuance").
* **"Ethereum tokenomics and token value: a quantitative analysis of on-chain fundamentals (2021–2025)"**, *Frontiers in Blockchain*, 2026-05-26, DOI 10.3389/fbloc.2026.1817622 (cited 2) — 52-month window (Aug 2021–Sep 2025) testing statistical relationships between ETH price and five on-chain variables: gas fees, TVL, token unlocks, **tokens burned**, and governance concentration (Gini). This is the closest peer-reviewed attempt to measure burn/activity effects on price and holder concentration; only the abstract was reachable, so effect sizes/signs are unverified (§7).
* **"Blockchain Fee Policies: Quantity- vs Price-Control Design Across Protocols"**, CESifo Working Paper, 2026-08-03, DOI 10.65864/cr5m0a1g5k (earlier SSRN preprint version 2024-01-01, DOI 10.2139/ssrn.4538150) — theory of when burning/price-control fee policies beat quantity controls: price controls dominate "when demand volatility is significant, the correlation between marginal costs and demand is low, and validators hold substantial bargaining power — conditions aligning closely with Ethereum's current structure following its proof-of-stake transition".

Preprints / working papers (labelled as such):
* **"On the Welfare of EIP-1559 with Patient Bidders"**, arXiv, 2025-02-27 (**preprint**, cited 5) — welfare analysis relaxing the myopic-bidder assumption.
* **"The Economic Security of Exponential EIP-1559"**, arXiv, 2026-10-07 (**preprint**).
* **"Base Fee Manipulation In Ethereum's EIP-1559 Transaction Fee Mechanism"**, arXiv, 2023-04-22 (cited 14) — incentive vulnerability of the burn controller.
* **"MEV Is the PFOF of Crypto: An Implicit Tax Per Transaction"**, SSRN working paper, 2026-01-01 (**preprint**) — frames MEV as an implicit tax, i.e. activity revenue that is *not* burned and accrues to the block-producer stack.
* **"Empirical Analysis of TEE-Enabled Rollup Designs"**, arXiv, 2026-10-16 (**preprint**) — sequencer centralization/extraction on L2s.

### 2.4 "Ultrasound money" critiques and the issuance-reduction debate (community research, dated)

* **"Maximum Viable Security: A New Framing for Ethereum Issuance"** (ethresear.ch, 2024-07-06) — the main published critique of issuance reduction/burn-maximalism: argues that assuming Ethereum "overpays" for security is wrong and that **reducing issuance may centralize the validator set** (ETF inflows concentrating in large operators, worse solo-staker economics, LST dominance).
* **Anders Elowsson, "FAQ: Ethereum issuance reduction"** (ethresear.ch, 2024-05-29) — the pro-reduction case: stake participation growing beyond what security requires; reward curve should drift down; warns against using EIP-1559-style dynamic targeting to fix a stake level.
* **"Practical endgame on issuance policy"** (ethresear.ch, 2024-10-23) — proposes a social cap of ~**0.5% annual issuance**, explicitly noting that because protocol revenue can be burned "the ETH inflation rate can be sustainably negative (deflation)" while preserving consensus incentives; treats MEV burn as the missing piece.
* **"Validator Redirected Revenue"** (ethresear.ch, 2026-06-21) — 2026 proposal to let validators redirect up to **10% of staking rewards** to ecosystem funding, justified by "underfunding at the protocol level" and a free-riding/deadweight-loss argument. This is direct evidence that, as of mid-2026, activity-linked revenue was judged too small to fund public goods and emission-funded staking revenue was being considered as the funding source — i.e. the opposite of burn-funded self-sufficiency.
* **"Properties of issuance level: consensus incentives and variability across potential reward curves"** (ethresear.ch, 2024-01-24) — how issuance level changes reward variance for solo vs pooled stakers (decentralization channel).

### 2.5 Frequency of net-deflationary periods in 2024–2026

**Not verifiable from primary data in this session** (§7). What is measurable: on 2026-11-29 the burn was 13–17 ETH/day against issuance plausibly several thousand ETH/day, so net deflation days in late 2026 are effectively nil; and both supply sources above (~122.26M / ~122.37M) exceed the ~120.52M at the Merge (ethereum.org), i.e. supply has grown since the Merge, with cumulative burn of only 4.64M ETH over 5+ years versus ~2 years' worth of post-Merge issuance at 1,700 ETH/day (~1.2M/yr) and rising stake. Treat year-by-year counts as **thin**.

---

## 3. Polkadot: from inflation-funded staking to a hard cap

### 3.1 The policy change (dated)

* **"Polkadot Digest 15 Sep 2025"** (forum.polkadot.network, 2025-09-15): "Referendum 1710 has passed and executed, directing developers to implement a **capped supply of 2.1 billion DOT** and a stepped supply schedule."
* **"WFC — Completing the #1710 Monetary Reform"** (forum.polkadot.network, 2026-08-21): "Referendum #1710 was an important step for Polkadot: **annual issuance was reduced from roughly 120M DOT to approximately 55.8M DOT**, with a long-term supply cap of 2.1B DOT." The same post documents the offsets that emerged afterwards: "**Treasury burns were suspended**, validators were initially protected through a 10% minimum commission" (later "reset to 0%"), and "a significant share of the DAP was later allocated to validator self-stake incentives", creating a risk that "part of the benefit created by #1710 … is subsequently offset through new allocation mechanisms."
* **"The Roadmap for the Dynamic Allocation Pool (DAP)"** (forum.polkadot.network, W3F's jonas, 2025-12-29; WFC referendum #1827): the DAP is "**an issuance buffer that soaks up all newly minted DOT as well as protocol revenue (fees, coretime revenue, slashes)**", with separable, dynamically adjustable budgets for staker interest vs validator/security operations, and outflows deliberately allowed to be lower than inflows (a savings/strategic-reserve effect). Its stated purpose: "prepare the Polkadot protocol for the upcoming reduction in issuance and the resulting declining issuance curve."
* Counter-argument, same forum, earlier: **"Polkadot's Economic Resilience and the role of Issuance"** (2025-08-20) — reports that "**a reduction of issuance would almost proportionally reduce the economic resilience of Polkadot**", so further cuts need compensating policies.

### 3.2 Current magnitude (measured/derived, 2026-11-29)

* Total = circulating supply **1,714,395,141 DOT**, max supply **2,100,000,000 DOT**, price $0.6408 (CoinGecko `/coins/polkadot`, `last_updated` 2026-11-29T19:36Z).
* **Derived nominal issuance ≈ 55.8M / 1.714B ≈ 3.26% of supply per year** (my computation from the two dated sources above; label *derived*, not a published rate). Pre-reform equivalent ≈ 120M/1.6B ≈ 7–8%.
* **Real (net-of-burn) issuance:** I could not find evidence that any material part of DOT issuance is currently burned — to the contrary, the 2026-08-21 post states **Treasury burns were suspended**, and the Kusama comparison thread (below) records Polkadot/Kusama burns as disabled with transaction fees flowing to treasury rather than being destroyed. So real ≈ nominal, with the DAP deciding how much mint actually reaches stakers — a *managed* rather than activity-linked schedule. Flagged thin: no verified DOT fee-burn split or coretime-burn total for 2026 (§7).
* **On-chain check that failed to reconcile:** querying `Balances.TotalIssuance` over `wss://rpc.polkadot.io` (runtime `polkadot` spec 2006000) returned raw 2,462,427,821,433,876 planck = **246,242.8 DOT** at chain decimals 10, and `Staking.CurrentEra`/`ActiveEra` returned null on that endpoint — inconsistent with CoinGecko's 1.71B. I did not resolve this (likely a post-reform storage/type change or an RPC serving partial state) and therefore do **not** rely on the on-chain number; §3.2 rests on CoinGecko + forum governance texts.

### 3.3 Did inflation-funded staking produce decentralization or subsidized yield?

* **"Validators Up 85%, Nominators Down 70% staking rewards"** (forum.polkadot.network, 2026-07-09): before the DAP staking changes validators earned "around 23 DOT per day"; with a 10K DOT self-bond requirement they earn "43 DOT per day" (+~85%), while **nominator rewards fell ~70%**. A reply (2026-07-10) puts nominal nominator yield at ~6% and "**if you account for inflation, real yield for nominators is not 6% but 3%**", concluding staking DOT compensates poorly for the risk. Related: "Staking APY is misleading" (2026-07-15). → Direct evidence that emission-funded staking on Polkadot behaved as a *subsidy allocation* whose incidence could be re-cut by governance, hurting the delegating class most — closer to yield-farming capture than decentralization dividend.
* **"⚠️" thread context:** the DAP self-stake incentive is precisely an emission-funded response to validator economics; the 2026-08-21 WFC argues it partly re-inflated what Ref #1710 removed.
* Academic NPoS centralization work: **"Nominated Proof of Stake: A Reality Check"**, IEEE Intl. Conf. on Blockchain and Cryptocurrency (ICBC), 2026-06-01, DOI 10.1109/icbc67748.2026.11575543 — states that "**no study has focused on verifying whether these mechanisms prevent centralization in practice**", and contributes graph-based centralization metrics for representative-based PoS (validators↔nominators). **"Approval-Based Committee Voting in Practice: A Case Study of (over-)Representation in the Polkadot Network"**, AAAI, published 2024-03-24 (cited 38) — first large-scale dataset of NPoS committee elections (~1,000 candidates, tens of thousands of weighted voters per election) with quantitative representation/over-representation findings. Also "Risk-free Selfish Mining in Hybrid Predictability Model: A Case Study on Polkadot's NPoS" (WWW conference record, 2026-04-12).
* **Unstaking behaviour** specifically: no rigorous published study reachable here (§7).

---

## 4. Low-fee chains and L2s where fee revenue collapsed

### 4.1 Ethereum's DA market as the canonical collapse (measured)

Blob base fee ≈ $0.0075 per blob and network-wide blob-fee burn ≈ 0.008 ETH/day (~$13/day) on 2026-11-29 (§2.1). Ethereum *is itself* the low-fee DA provider whose activity-linked revenue no longer funds anything: L1 base-fee burn (~17 ETH/day ≈ $28k/day) is the only non-trivial burn left, and it corresponds to ~0.000014% of supply per year. Blob usage was still 10–38% of target in my sample, so this is a **price** collapse, not a usage collapse — the clearest measured case that "fee-funded security" does not scale with throughput when blockspace is abundant.

### 4.2 Celestia: a DA chain explicitly asking whether fees can replace issuance

* **"Sustainable DA Economics: Implementing Dynamic Blob Fee Burning and Rollup Staking Requirements"** (forum.celestia.org, 2026-11-07): "Because **blob fees are marginal**, exponential throughput growth does not adequately translate into native token scarcity or economic security. To prevent **systemic dilution from the native inflation schedule**, Celestia must transition from a 'basically free' model to a Sustainable Blob Economy." Proposes EIP-1559-style 100% base-fee burn on blob space plus rollup TIA bonding, framed as "Inflation Offset … adding an aggressive, usage-driven deflationary offset".
* **"Blob economy proposal package" v2.0** (forum.celestia.org, posted 2026-07-17, revised version dated 2026-09-22): the programme's stated objective is to "establish measurable sources of protocol revenue, and **determine whether those revenues can eventually replace part of issuance without weakening security**", with Proposal 5 = "**Security budget: research into revenue-responsive issuance**" requiring a separate monetary-policy CIP. It also cautions that "Growth in service-provider or corporate revenue contributes to the validator security budget only to the extent that an enforceable on-chain mechanism actually transfers funds into that budget."
* Reading: a low-fee chain whose fee revenue is insufficient is (a) proposing to *add* burning and (b) considering raising/steering issuance responsively — i.e. it does not treat activity-linked funding as sufficient, and treats emission as the security-budget backstop.

### 4.3 Cosmos Hub: max subsidy despite cheap fees (on-chain, same day)

* `GET /cosmos/mint/v1beta1/inflation` → **0.10 (10.0%)**; `/cosmos/mint/v1beta1/params` → `inflation_min 0.07`, `inflation_max 0.10`, `goal_bonded 0.67`, `blocks_per_year 4,360,000`; `GET /cosmos/bank/v1beta1/supply/by_denom?denom=uatom` → **544,747,078.8 ATOM** (all via `cosmos-rest.publicnode.com`, 2026-11-29).
* Interpretation: inflation is pinned at its **maximum**, which in the Cosmos mint model means bonded ratio is below the 67% target — the chain pays the largest legal subsidy and still does not reach its staking target. Supply (544.7M) also exceeds the Hub's historical 500M hard cap, implying the cap no longer binds (inference; the specific cap-removal proposal was **not** verified in this session — §7).
* Governance precedent for *lowering* the subsidy: proposal **#848 "ATOM Halving: Set the max. Inflation Rate to 10%"**, submitted 2023-11-11, status PASSED (Cosmos Hub gov v1 API): "reduce the max_inflation param from 20% to 10%, which would bring ATOM's current inflation from ~14% to 10% and adjust the Staking APR from ~19% to ~13.4%". Three years later inflation is again at the 10% ceiling — a documented case of an activity-insensitive subsidy floor that keeps binding.
* Note: I did **not** locate verified text for "ATOM 2.0" (2024) or a formal decision to *raise* issuance on the Hub; my claim here is limited to "inflation pinned at max, supply above the old cap".

### 4.4 Chains that raised issuance because fee revenue was insufficient

Verified in this session: **none as a completed on-chain parameter increase.** What I did verify are (a) Cosmos Hub sitting at its inflation maximum (§4.3); (b) Celestia governance actively proposing "revenue-responsive issuance" and burn additions (§4.2); (c) Polkadot *reducing* issuance but re-allocating mint + protocol revenue through the DAP, including validator self-stake incentives, which critics say offsets the cut (§3.1). Requests to raise emission on Ethereum's side exist only as research proposals redirecting staking rewards to funding (ethresear.ch, 2026-06-21). Treat "a chain raised emission because fees were insufficient" as **partially evidenced / thin** (§7).

### 4.5 Rollup sequencer revenue

* ETHBEAT (formerly L2BEAT) tracks on-chain costs paid by L2s to Ethereum for calldata/blobs/compute/overhead; its "Costs" page covers the window **30 Oct – 29 Nov 2026** and lists 21 rollups, 21 validium/optimium and 48 other projects (ethbeat.org/layer2s/costs, accessed 2026-11-29). Values are rendered client-side and the public JSON API (`api.ethbeat.org/v1/…`, endpoints: projects, project tokens, TVS, activity) exposes **no fee/revenue or cost series**, so I could not extract sequencer net income (§7).
* Supporting measured fact from §4.1: whatever L2 DA costs were in Nov 2026, the *price* of Ethereum DA was ~$0.0075/blob, implying near-zero DA revenue for Ethereum and low DA cost for L2s — consistent with sequencer margins being driven by L2-native pricing rather than by any fee-funded security linkage.
* Qualitative/academic: "Empirical Analysis of TEE-Enabled Rollup Designs" (arXiv preprint, 2026-10-16) documents sequencer centralization and value extraction; "Ethical Risk Analysis of L2 Rollups" (ACM Transactions on the Web, 2026-09-18, cited 2) analyses operator discretion/information asymmetry in L2s. Neither measures sequencer revenue vs security cost.

---

## 5. Studies comparing burn models vs fixed supply

| Study | Date | Venue / status | What it measures | Relevance |
|---|---|---|---|---|
| "Ethereum tokenomics and token value: a quantitative analysis of on-chain fundamentals (2021–2025)" | 2026-05-26 | *Frontiers in Blockchain*, DOI 10.3389/fbloc.2026.1817622 (peer-reviewed) | Statistical relationships of ETH price with gas fees, TVL, unlocks, **tokens burned**, governance Gini; 52 months (Aug 2021–Sep 2025) | Only peer-reviewed multi-variable test of burn/activity vs price & concentration found; effect sizes unverified (§7) |
| "Blockchain Fee Policies: Quantity- vs Price-Control Design Across Protocols" | 2026-08-03 (CESifo WP; SSRN preprint versions 2024-01-01 and 2026-01-01) | Working paper / preprint | When price-control fee policy (burn-style) beats quantity control (fixed-cap/block-space style) | Direct theory of burn vs fixed rules; conditions favour Ethereum-type design under volatile demand |
| "The Great Fee Migration" | 2026-01-01 | Lancaster University doctoral thesis, DOI 10.17635/lancaster/thesis/3151 | Transition from block-reward+fees to **fee-only** funding: revenue volatility undermines the security budget and invites fee-sniping; proposes a "Reserve Pool TFM" recycling surplus fees to subsidise payouts in low activity | Closest rigorous treatment of what fails when activity-linked funding replaces scheduled issuance |
| "[WFC] Burn-Based Tokenomics for Kusama: The Ethereum Model, Not a Hard Cap" | 2026-01-02 | Governance forum (community proposal; not peer-reviewed) | Explicit head-to-head framing: "**Polkadot just passed Referendum 1710: a 2.1B DOT hard cap with stepped inflation decline** … Let Polkadot prove the cap model. Let Kusama prove the burn model." Records Kusama at **inflation 7.82%**, "Burns Disabled (0%)", "Treasury Spends ~7x its revenue", supply growth 10M→17.4M in 6 years; proposes 7.82%→5% phased, 50% tx-fee burn, 10% treasury-inflow burn, 25% coretime-revenue burn | A live, documented burn-vs-cap policy debate with numbers; single-source and community-authored (thin) |
| "Nominated Proof of Stake: A Reality Check" | 2026-06-01 | IEEE ICBC 2026, DOI 10.1109/icbc67748.2026.11575543 (peer-reviewed) | Graph-based centralization metrics for representative-based PoS; notes the absence of prior empirical verification that NPoS "prevents centralization in practice" | Decentralization outcome measurement for an inflation-funded staking system |
| "Approval-Based Committee Voting in Practice … Polkadot Network" | 2024-03-24 | AAAI 2024 (peer-reviewed, cited 38) | Real NPoS election data: candidate/nominator representation, over-representation | Evidence on how inflation-funded nomination actually distributes power |
| "An Event Study of the Ethereum Transition to Proof-of-Stake" | 2023-03-29 | MDPI *Commodities* (peer-reviewed, cited 162) | −99.98% energy; miners did not become validators; block-revenue shifts around a large issuance-schedule change | Natural experiment on a big scheduled issuance cut |
| "Valuation of proof-of-stake and smart contract cryptocurrencies" | 2026-04-13 | *Finance Research Letters* (peer-reviewed, cited 1) | Valuation with staking/issuance parameters | Price-side theory incl. dilution |
| "Understanding Solana Supply: Insights into the Token Economics and Future Growth of Solana" | 2026-07-15 | Zenodo record (self-archived, **not** peer-reviewed) | Solana circulating supply, inflation rate, staking rewards | Secondary; used only as corroboration pointer |

**Gap:** no study found that compares burn vs fixed-supply chains *causally* on price stability, holder concentration, or validator decentralization with cross-chain identification.

---

## 6. Solana's disinflationary schedule (measured) and validator economics

* **On-chain parameters and rate** (Solana JSON-RPC `api.mainnet-beta.solana.com`, 2026-11-29):
  * `getInflationRate` → epoch **1100**, `total` = `validator` = **0.035350012** → **3.535% annual issuance**, foundation share 0 (the original foundation allocation is complete).
  * `getInflationGovernor` → `initial 0.08`, `taper 0.15`, `terminal **0.015**` — i.e. the schedule on chain tapers 8%/yr by 15% toward a **1.5%** terminal rate (note: some Solana documentation is quoted as a 1% terminal; the live governor value I read is 1.5%. Treat the doc discrepancy as unresolved, §7).
  * `getSupply` → circulating **5,924,854,104 SOL**, non-circulating **45,921,753 SOL** (total ≈ 638.4M) ⇒ gross issuance ≈ **22.6M SOL/yr ≈ 3.5% of total supply / ~3.8% of circulating** (my computation).
* **Validator revenue composition, observed:** Solana Compass's validator ranking (accessed 2026-11-29) lists **661 active validators**, with APYs of ~5.08–5.54% explicitly labelled "**inflation + MEV**, after commission", and commission structures such as "0% commission on inflation rewards and 10% on MEV tips". So validator income = scheduled emission + MEV + (small) fees, with emissions ≈ two-thirds of a ~5.3% APY.
* **Post-collapse structural change:** Alpenglow "**activated on 21 October 2026**", after which "validators vote off-chain with certificates" and raw TPS counts only user transactions (Solana Compass statistics page, accessed 2026-11-29). This changes fee/throughput measurement baselines and is the most significant recent change to Solana's validator economics stack that I could date from a reachable source.
* **Thin:** no post-2022 measured study linking Solana's emission schedule to validator margins or stake concentration was found in OpenAlex/forum sources; validator count (661) and APY composition are the only hard observations here (§7).

---

## 7. Thin or missing evidence (explicitly labelled)

1. **Ethereum current gross issuance (ETH/day or %/yr) — not verified from a primary source.** Beacon-chain APIs (`beaconcha.in/api/v1/*`, public beacon RPC variants) returned key-required or 404 errors; ultrasound.money's data API is no longer reachable at its documented paths. Bounding statements in §2 are inferences from supply decomposition + stake growth, not measured issuance.
2. **Frequency of net-deflationary days/months for ETH in 2024–2026 — unverified.** CoinGecko `market_chart` and `/history` now return HTTP 401 (key required); Dune/Blockscout-style series were not accessible. Do not cite a year-by-year deflation count from this digest.
3. **Validator revenue split (issuance vs tips vs MEV) for Ethereum, current — unverified.** Only my measured L1 base-fee burn (~17 ETH/day) and p50-based tip estimate (~10 ETH/day) are available; MEV was not measurable from these endpoints.
4. **Polkadot on-chain monetary state — unresolved conflict.** `Balances.TotalIssuance` via `wss://rpc.polkadot.io` (spec 2006000) returned 246,243 DOT and null `Staking.CurrentEra/ActiveEra`, irreconcilable with CoinGecko's 1,714,395,141 DOT. §3 relies on CoinGecko + governance posts; the derived ~3.26% nominal rate is arithmetic on those two sources.
5. **Polkadot: no verified 2025–2026 figures for (a) fee-burn share, (b) coretime-revenue burn total, (c) treasury net inflow/outflow.** The "Treasury burns were suspended" claim is from a single forum post (2026-08-21). Kusama's 7.82% inflation / 0% burns / treasury spending ~7× revenue are also single-source (2026-01-02 community proposal).
6. **Polkadot unstaking behaviour:** no rigorous study found; only anecdotal forum evidence of nominator reward collapse post-DAP and the "real yield ≈3%" claim (2026-07-09/15).
7. **Sequencer revenue / L2 profitability series:** ETHBEAT's public API has no fee/cost endpoints and its pages are client-rendered; no dated sequencer net-income figure is asserted here. My DA-price measurement stands in as a proxy.
8. **"A chain raised emission because fee revenue was insufficient":** not verified as an executed parameter increase. Nearest verified facts: Cosmos Hub inflation pinned at `inflation_max` (2026-11-29); Celestia proposing "revenue-responsive issuance" research (2026-07-17/2026-11-07); Ethereum researchers proposing to redirect up to 10% of staking rewards to funding (2026-06-21).
9. **Cosmos Hub supply-cap removal:** inferred from supply >500M; the specific proposal/upgrade was not verified.
10. **Solana terminal-rate discrepancy** (on-chain governor 1.5% vs documentation commonly quoted as 1%) — unresolved; docs pages were bot-walled (solana.com behind a Vercel checkpoint, HTTP 429).
11. **No cross-model causal study exists in the reachable corpus** for burn vs fixed supply on price stability / holder concentration / validator decentralization. The Frontiers 2026 paper's findings beyond its abstract were not retrievable (paywall-agnostic full text not fetched).

---

## 8. Verdict

**Activity-linked issuance is a good *supplement* and a bad *substitute*.** Where fee revenue was genuinely large, burning measurably changed outcomes — EIP-1559 destroyed 4.64M ETH cumulatively and made supply growth near-zero during high-fee periods (Blockchair stats, cumulative figures as of 2026-11-29; peer-reviewed validation in ACM CCS 2022). But the burn is state-contingent and vanishes when fees are cheap: on 2026-11-29 Ethereum burned only ~13–17 ETH/day with base fees at ~0.1 gwei, and its DA (blob) market cleared at ≈$0.0075/blob for a network-wide blob burn of ~0.008 ETH/day — so the "ultrasound" leg of monetary policy is currently inert while issuance scales with stake. Chains whose security depends on cheap activity revenue are visibly re-tethering to scheduled or governed issuance: Celestia's governance states blob fees are too "marginal" to offset "systemic dilution from the native inflation schedule" (2026-11-07) and is commissioning "revenue-responsive issuance" research (2026-09-22 package), while Cosmos Hub sits with mint inflation pinned at its 10% legal maximum despite a sub-target bonding ratio (on-chain, 2026-11-29).

**Fixed/capped schedules do not remove the subsidy — they make it explicit and governable.** Polkadot's Referendum #1710 (passed/executed by 2025-09-15) capped supply at 2.1B DOT and cut annual issuance from ~120M to ~55.8M DOT, yet by 2026 the *allocation* mechanism (DAP self-stake incentives, suspended treasury burns) had shifted staking income violently — validators +~85%/day, nominators −~70% (forum, 2026-07-09) — with real nominator yield around 3% after dilution. That is the strongest available evidence that **allocation design, not the burn-vs-fixed axis, drives decentralization outcomes**, consistent with academic NPoS findings (AAAI 2024 over-representation; IEEE ICBC 2026 "no study has verified whether these mechanisms prevent centralization in practice").

**Comparative evidence quality is low.** One peer-reviewed multi-variable ETH study (Frontiers in Blockchain, 2026-05-26), one CESifo theory paper on price vs quantity fee controls (2026-08-03), a doctoral thesis showing fee-only funding destabilises security budgets ("The Great Fee Migration", 2026-01-01), and community-grade burn-vs-cap debates (Kusama, 2026-01-02) are what exists. Anyone claiming a measured "burn beats fixed schedule" result is ahead of the evidence; the defensible claim is narrower: **burning adds demand-coupled scarcity when activity is high and costs nothing when it is not, whereas caps and disinflationary curves guarantee the security budget but leave its distribution entirely to governance.**
