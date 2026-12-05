# Source digest — reward concentration and prior "equal chance" attempts

Retrieved 2026-11-28 by a research subagent for this brief. Claims carry publisher, date and status; preprints are labelled and are not peer-reviewed acceptance. Where evidence was thin it says so rather than padding. Full source list at the end.

## A. Is reward capture by better-resourced actors measured?

- **Bitcoin pool concentration, last 7 days (1,034 blocks):** Foundry USA 24.95%, AntPool 22.73%, F2Pool 15.28%, ViaBTC 8.41%, SpiderPool 8.12% — **top-3 = 63.0%, top-5 = 79.5%**. Network 1,012 EH/s. (mempool.space API via mempool.emzy.de, fetched 2026-11-28; shares computed from published block counts.)
- **Home-machine earnings (computed estimate from those published parameters, subsidy 3.125 BTC):** a ~10 GH/s home CPU rig grosses **~$0.09/year** against ~1,314 kWh; a used 110 TH/s ASIC grosses $1,033/yr and needs power below **3.6 ¢/kWh** to break even; a new 270 TH/s ASIC grosses $2,536/yr and needs below **7.9 ¢/kWh**.
- **Peer-reviewed cost floor:** since June 2018 mining is "no longer profitable for commodity miners without access to electricity prices below $0.14/kWh," which the authors link to small Western miners exiting and rising centralisation; marginal production cost ≈ $1,952. (Jabłczyńska et al., *PLOS ONE* 2023, DOI 10.1371/journal.pone.0283687.)
- **Rich-get-richer is measured:** arXiv:2506.13360 (2025-06-16, **preprint**) finds the effect holds in Bitcoin because unintentional forks reward higher-hashrate miners disproportionately, and the propagation-delay penalty "is more pronounced for small-scale miners."
- **PoS stake concentration:** across 10 PoS chains (snapshot 2023-12-14) liveness Nakamoto coefficient 4–18, safety 11–42, Gini 0.40–0.83; Polygon halts with 4 validators and can be rewritten by 11; Lido controls ≈**32.7% of all Ethereum validators**, reducing the effective liveness coefficient to 1. (*IEEE TNSM* 2025, DOI 10.1109/TNSM.2025.3561098 / arXiv:2504.14351; ICBC 2024, arXiv:2312.13938.)
- **Counterpoint that constrains how the claim may be stated:** per-validator Ethereum PoS rewards are "relatively equal" (Gini < 0.2, low HHI). (*Scientific Data* 12:519, 2025, DOI 10.1038/s41597-025-04623-7.) **Implication: the grievance is an entity/pool-level and access-threshold claim, not a per-validator-income claim.**
- **First-hand complaints (opinion, dated):** HN 2026-04-11 id 47731791 ("big corporations pushed out the smaller players"); HN 2022-09-15 id 32849587 ("2–3 entities over 50% of all validators"); HN 2013-11-01 id 6651954 (difficulty growth zeroing ASIC ROI).

## B. Prior "every node equal" attempts — mechanism, outcome, cause

| Attempt | Mechanism | Outcome / measured distribution | Cause |
|---|---|---|---|
| Ethereum ProgPoW (EIP-1057, 2018; EIP-1485) | PoW tuned to close the GPU/ASIC efficiency gap | **Never adopted; both EIPs Stagnant**; chain moved to PoS | Ethash ASICs arrived anyway (first-party EIP metadata) |
| Monero RandomX (v0.16.0.0, 2020-05-28) | Memory-hard CPU PoW | Chain alive; current pool concentration **not verified this pass — thin** | First-party design doc |
| EOSIO / Steem / TRON DPoS (21–27 rotating producers) | Coin-weighted election of producers | arXiv:2201.06187 (**preprint**): top 5% of voters hold >95% of stake; top 10% of producer candidates get >95% of voting weight. ACM CCS 2023 (arXiv:2310.18596, **peer-reviewed**): TRON founder converted $7,469,573 into voting power and took over Steem's committee "within one hour"; community forked to Hive | **Voting-power capture in a rotating-producer system** (two independent sources) |
| Stellar FBA (quorum slices) | Nodes choose trust slices; no stake or hardware weight | arXiv:1904.13302 (**preprint**, 2019): only **31 continuously active validators**; **83.9%** tied to affiliated organisations; "significantly centralized" | **Trust-graph concentration**; no reward for validating |
| Chia Proof of Space & Time | Disk capacity instead of ASICs | ACM CCS 2020 (arXiv:2005.10484, peer-reviewed): the same resource-race adversary bounds apply; SDS 2025 (arXiv:2604.13044) measured emissions 18× higher than claimed | "Commodity hardware" framing contradicted; resource races recur |
| POPstellar (2020→2025), Encointer (arXiv:1912.12141, 2019) | Proof of personhood via gatherings / social graph | Research demonstrators and niche chains; reward data **thin** | Sybil-resistance failure modes reviewed in arXiv:2008.05300 (2020) |
| Sugarchain ("one-CPU-one-vote", 2019→2026) | CPU-minable PoW | Self-described only; uptake **unmeasurable — thin** | — |
| Primecoin / proof-of-useful-work | Prime-chain computation | Long-term reward distribution **not found — thin** | arXiv:2209.03865 (2022, draft) |

## Gaps and thin evidence

- No first-party postmortem by a *dead* egalitarian chain was found.
- Current Monero pool concentration, ASIC-vendor market share and live personhood-coin reward distributions were not retrieved: several search engines refused automated access; arXiv, Crossref/EuropePMC, Semantic Scholar, GitHub and public node APIs were used instead.
- Ethereum staking share is a December 2023 academic snapshot, not a live figure.

## Sources

1. mempool.space API via mempool.emzy.de (fetched 2026-11-28) — https://mempool.emzy.de/api/v1/mining/pools/1w ; https://mempool.emzy.de/api/v1/mining/hashrate/3m
2. Jabłczyńska et al., *PLOS ONE* (2023) — https://doi.org/10.1371/journal.pone.0283687
3. "The Rich Get Richer in Bitcoin Mining Induced by Blockchain Forks," arXiv:2506.13360 (2025-06-16, preprint) — https://arxiv.org/abs/2506.13360
4. "Decentralization in PoS Blockchain Consensus," *IEEE TNSM* (2025), DOI 10.1109/TNSM.2025.3561098; arXiv:2504.14351 — https://arxiv.org/abs/2504.14351
5. "How Does Stake Distribution Influence Consensus?", ICBC 2024, arXiv:2312.13938 — https://arxiv.org/abs/2312.13938
6. "Analyzing Reward Dynamics and Decentralization in Ethereum 2.0," *Scientific Data* 12:519 (2025), DOI 10.1038/s41597-025-04623-7 — https://arxiv.org/abs/2402.11170
7. "Understanding the Decentralization of DPoS: Data-Driven Analysis on EOSIO," arXiv:2201.06187 (2022, preprint) — https://arxiv.org/abs/2201.06187
8. "How Hard is Takeover in DPoS Blockchains?", ACM CCS 2023, arXiv:2310.18596 — https://arxiv.org/abs/2310.18596
9. "Is Stellar As Secure As You Think?", arXiv:1904.13302 (2019, preprint) — https://arxiv.org/abs/1904.13302
10. Alevy et al., "Everything is a Race and Nakamoto Always Wins," ACM CCS 2020, arXiv:2005.10484 — https://arxiv.org/abs/2005.10484
11. "Green by Design? Energy and Carbon Footprint of Chia Network," SDS 2025, arXiv:2604.13044 — https://arxiv.org/abs/2604.13044
12. EIP-1057, EIP-1485, EIP-3675 — https://eips.ethereum.org/EIPS/eip-1057 ; /eip-1485 ; /eip-3675
13. RandomX design doc — https://github.com/tevador/RandomX/blob/master/doc/design.md ; Monero v0.16.0.0 release — https://github.com/monero-project/monero/releases/tag/v0.16.0.0
14. "Challenges of Proof-of-Useful-Work," arXiv:2209.03865 (2022, draft) — https://arxiv.org/abs/2209.03865
15. "Who Watches the Watchmen? … Sybil-resistance in Proof of Personhood Protocols," arXiv:2008.05300 (2020, preprint) — https://arxiv.org/abs/2008.05300
16. Encointer, arXiv:1912.12141 — https://arxiv.org/abs/1912.12141 ; POPstellar — https://github.com/dedis/popstellar ; Sugarchain — https://github.com/sugarchain-project/sugarchain
17. Hacker News comments (opinion): ids 47731791 (2026-04-11), 32849587 (2022-09-15), 6651954 (2013-11-01)
