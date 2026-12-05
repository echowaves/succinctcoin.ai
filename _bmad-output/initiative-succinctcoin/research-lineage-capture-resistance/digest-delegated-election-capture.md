# Delegated/Elected Block-Producer Capture and Concentration — Empirical Digest

_Scope: elected or delegated block-producer sets. Every figure labelled peer-reviewed / preprint / chain data / press. "UNCONFIRMED" = attempted but not verifiable; endpoints tried are listed._

## 1. Delegated-PoS proxy-vote markets and vote-buying — EOS/Steem/TRON (BitShares/Lisk: UNCONFIRMED)

Evidence is strong for EOSIO and Steem.

- **Steem takeover (2 Mar 2020).** In early 2020, the TRON founder purchased ~20% of STEEM pre-mined coins from Steemit Inc. Top BPs (non-Steemit) prohibited them via fork 0.22.2. 2 Mar 2020, within one hour, all Steem BPs were replaced by TRON-founder-controlled accounts, who revoked 0.22.2 via fork 0.22.5. **Peer-reviewed (CCS'23, Nov 2023), arXiv:2310.18596.** Dataset: 67,605 voters / 890 candidates (2018-06-18→2020-07-31); Steem's takeover risk index dropped to 1 that month.
- **EOS pre-mined transfer blocked (Dec 2021).** Block.one announced transferring ~6% of the EOS total supply; top EOSIO BPs (EOS Network Foundation) deployed a proposal that stopped it; attributed to EOSIO's higher passive resistance. **Same source (CCS'23). Dataset: 56,119 voters / 596 candidates (2016-03-24→2020-07-31).**
- **EOSIO concentration (2022).** Up to 135,000,000 blocks (>600 days): top 5% of voter accounts hold **>95% of stakes**; top 10% of BP candidates **>95% of voting weight**; 615 BP candidates, 602 won. Voting proxies: 1,792 registered, 924 delegated; **40,561/84,668 voters (>47%) voted via proxies**; **>70% of voting weight to proxies after May 2019**. **Preprint, arXiv:2201.06187.**
- **Mutual-voting collusion in EOSIO (same preprint).** Linear June 2018 (eosnationftw/eoslaomaocom/argentinaeos); triangular May 2019 (starteosiobp/games.eos/eos.fish/dilidilifans via proxies); eight-shaped Oct 2018 (acroeos12345/eoseouldotio via votetochange). Community detection found **11 abnormal voting gangs**; a 41-account cluster overlaps 14 of the Cointelegraph-reported (2019) alleged accounts; **24 of 26 reported accounts detected**; a 105-account regular-naming cluster ('hayd'/'g44t'+'ge') has 102/105 matching. **Preprint, arXiv:2201.06187.**
- **Steem / voting-power masking (14 Feb 2020 snapshot).** Suspected Sybil accounts: **Steem 1,534 vs EOS 795**; 225 Steem delegators starting "bitcoiner"+suffix. EOS high-degree delegatees rose 3%→~26% (year 1); Steem fell ~50%→~16%; ~40% of delegatees on both platforms have a single delegator; EOS representativeness index ~3× Steem's by Jul 2020. **Peer-reviewed, arXiv:2309.01090.**
- **Steem vs Bitcoin decentralization (2020).** Rank-1 Steem stakeholder: 177,698 blocks (30.5% of top-30 allocation; 20.0% of all); rank-3 91,207 (16.1%/10.1%); only 3 top-7 stakeholders cast 30 votes in full. Steem less decentralized among top stakeholders than Bitcoin among top miners, but more decentralized overall. **Preprint, arXiv:2002.02082.** Data: Steem block 24,671,073–25,563,499; Bitcoin blocks 534,762–539,261.
- **Voting-power decay.** Nearly half of EOSIO voters cast <5 votes; >half of Steem voters cast <3 (of 30) — below the equilibrium-suggested thresholds (7 for EOSIO, 4 for Steem). **Peer-reviewed, arXiv:2310.18596.**
- **BitShares/Lisk: UNCONFIRMED.** No dedicated BitShares/Lisk cartel numbers could be verified (no Wikipedia article; no arXiv hits for "BitShares" cartels; DuckDuckGo/Bing bot-walled; OpenAlex/arXiv keyword searches returned nothing). Do not import stale "BitShares cartel" hearsay without a primary source.

## 2. Cosmos Hub — validators, voting behaviour, cartels

- **Peer-reviewed (IEEE MASCOTS 2024): Smuseva, Piazza, Malakhov, Marin, Rossi, "Cosmos discovery: Quantitative assessment of Cosmos blockchain" (21 Oct 2024), DOI 10.1109/mascots64422.2024.10786573.** Reports a **skewed distribution of voting power among validators, favouring top-ranked members**, threatening "the network's decentralisation and immutability, as it allows a small group of members to potentially corrupt the consensus process". Full text IEEE-paywalled; no Gini/Nakamoto number stated in the abstract.
- **UNCONFIRMED: Cosmos Hub validator counts, top-N stake share, Gini/Nakamoto coefficient, cartel studies.** Tried: api.cosmos.network (HTTP 526), rpc.cosmos.network (525), mintscan.io (SPA), mintscan.io API (HTML only), OpenAlex/arXiv/Crossref. No verifiable current figure (press range ~130–190, unverified).

## 3. Tezos — baker cartel formation after 2021–2022 rights sale / atomic swap

- **UNCONFIRMED: the 2021–2022 rights sale / atomic swap and the number of bakers that sold voting power.** Could not verify the event from any source: Wikipedia shows no rights-sale entry; no arXiv hits for "Tezos rights" or "baker cartel"; tzkt.io API returns SPA HTML, not JSON. If you can verify this event, ask for the concrete baker list and figures; do not write numbers here.
- Adjacent verifiable data: "Liquid Proof-of-Stake in Tezos: An Economic Analysis" (MDPI, 27 Nov 2022) discusses Tezos liquid/delegated staking economics, not concentration. Tezos capture threshold = <1/3 Byzantine bakers (protocol docs; unverified in session).

## 4. Cardano — saturation, pool piracy, Nakamoto coefficient

- **Concentration (2025 preprint):** "Consensus Power Inequality: A Comparative Study of Blockchain Networks" (arXiv:2506.14393), data Jan 2022–Jul 2024, across Bitcoin/Ethereum/Cardano/Hedera/Algorand, using **inverted Gini** (closer to 1 = more equal): **Cardano ~0.15 (high concentration, stable)**, Algorand lowest/near-zero (most concentrated), Hedera ~0.9, Bitcoin 0.4–0.8 (dropping below 0.4 from early 2023), Ethereum 0.3→0.15 post-merge. **Theil index:** Hedera ~1.0, Bitcoin moderate, Cardano low/stable ("lower equality than Bitcoin"), Ethereum 0.6→0.4 post-merge, Algorand lowest. Paper classifies Cardano as "intermediate", between Ethereum and Hedera.
- **Pool count (chain data via Wikipedia, 2023):** ~3,264 stake pools globally as of Nov 2023 (adatools.io, cited via "Cardano (blockchain platform)"). Cardano's pledge-based saturation model is documented in the Cardano whitepaper/Ouroboros papers; saturation caps per-pool influence but leaves concentration high (verified via Gini).
- **Pool piracy: UNCONFIRMED.** No verifiable source; Cardano explorers unreachable (adatools.io/pooltool.io/cardanoscan.io failed or returned SPA HTML); no arXiv hits for "pool piracy".

## 5. Algorand — capture attempts / participation-reward criticism, node counts

- **Concentration (2025 preprint, arXiv:2506.14393):** Algorand has the **lowest inverted Gini** (near-zero first half of study, slight upward trend from mid-2023) and lowest inverted Theil — "a broad base of consensus participants, its power distribution remains concentrated among a select few", ranked last for equality.
- **Incentive/reward criticism (2023 preprint):** "IRS: An Incentive-compatible Reward Scheme for Algorand" (Liao, Golab, Zahedi, 30 May 2023; DOI 10.65109/tijh9275): Algorand "lacks a reward-distribution scheme that can effectively incentivize nodes to participate"; Bayesian-game fix proposed. Cross-ref: "On Incentive Compatible Role-Based Reward Distribution in Algorand" (Fooladgar et al., IEEE DSN 2020).
- **Protocol assumption (peer-reviewed, SOSP 2017):** Algorand tolerates malicious stake only below supermajority-honest (Gilad et al., arXiv:1607.01341); VRF-weighted lottery.
- **UNCONFIRMED: current eligible-consensus-node vs total-node count; documented capture attempts.** Tried: algoexplorer.io, algoscan.io, perawallet explorer (DNS/Cloudflare-blocked).

## 6. Attack thresholds and whether they were approached in practice

- **DPoS (EOSIO/Steem/TRON):** fork/rule-change proposals need **15/21 (EOSIO), 17/21 (Steem), 19/27 (TRON)** BPs; reverse confirmed transactions and change account private keys requires this supermajority (peer-reviewed, arXiv:2310.18596).
  - Nov 2018: 16/21 EOSIO BPs approved the first-ever proposal to change an account's private key — in-practice precedent.
  - 2 Mar 2020: Steem takeover (~20% pre-mined coins + top-BP collusion; documented).
  - Dec 2021: Block.one's ~6% transfer blocked (avoided).
- **Tendermint (Cosmos Hub):** safety under <1/3 Byzantine validators (Buchman, Kwon, Milosevic, arXiv:1807.04938, peer-reviewed 2018). No hub-wide 1/3 capture documented in the literature I could verify.
- **Tezos:** <1/3 Byzantine bakers (protocol docs; unverified in session).
- **Cardano/Ouroboros:** >2/3 honest stake (Ouroboros papers; unverified in session).
- **Algorand:** below supermajority-honest malicious stake (Gilad et al., SOSP 2017).
- **Bitcoin/PoW:** majority coin-weighted mining power to reverse confirmations (cited as PoW analog in both DPoS papers).
- **Practical proximity verified here:** only the 2 Mar 2020 Steem takeover, and Nov 2018 EOSIO key-change proposal.

## 7. Capped/equalized per-validator rewards — did they reduce concentration?

- **No clear win — they change shape, not concentration.**
- **Cardano pledge-based saturation** leaves **inverted Gini ~0.15 (stable)** Jan 2022–Jul 2024 (arXiv:2506.14393) — caps per-pool influence, does not remove dominance.
- **Algorand lottery is NOT deconcentrating** — lowest inverted Gini/Theil of the five networks studied (arXiv:2506.14393). The IRS paper (2023) shows participation rewards, not the lottery, are the binding constraint.
- **Ethereum PoS (contrast):** MORE concentrated after the Oct 2022 merge (inverted Gini 0.3→0.15; Theil 0.6→0.4) — PoS with a per-validator reward does not reduce concentration (arXiv:2506.14393).
- **EOSIO vote-cap experiments:** small MaxVote *increases* passive resistance; large MaxVote hurts small/diverse systems (Steem, TRON); EOSIO's large MaxVote (30) is best for its diverse voters (peer-reviewed, arXiv:2310.18596). Cap on votes ≠ deconcentration guarantee; the 2025 study shows all five networks remain concentrated.
- **BitShares/Lisk:** UNCONFIRMED.

## What the evidence does NOT show

- No peer-reviewed figure for **BitShares/Lisk** cartel size or vote-buying episodes.
- No verified Cosmos Hub **validator count, top-N share, Gini/Nakamoto coefficient, or cartel-specific studies** — MASCOTS 2024 shows skew but no numbers; chain data unreachable (Cloudflare/SPA) in this session.
- No verified **Tezos** baker cartel-after-rights-sale event; neither the event nor any numbers could be confirmed; tzkt.io API is an SPA shell.
- No verified **Cardano** pool-piracy incidents, top-pool stake share, or Nakamoto coefficient — explorers unreachable; only the 2025 comparative study's inverted Gini (~0.15, stable) is verifiable.
- No verified **Algorand** eligible-node vs total-node count or capture-attempt record.
- No peer-reviewed study isolates whether caps/equalized rewards **reduced** concentration vs merely reshaping it. Direct causal attribution is not available; the only comparative study (2025) shows all five networks remain concentrated, Ethereum got worse.
- No verifiable numbers for **Bitcoin-style** cartels (out of scope).

## Sources (all fetched this session)
Li, Palanisamy, Xu 2023 (CCS). arXiv:2310.18596 — peer-reviewed. | Liu et al. 2022. arXiv:2201.06187 — preprint. | Li, Xu, Duan 2023 (ACM ISBC). arXiv:2309.01090 — peer-reviewed. | Li et al. 2020. arXiv:2002.02082 — preprint. | Smuseva et al. 2024 (MASCOTS). DOI 10.1109/mascots64422.2024.10786573 — peer-reviewed; abstract only. | "Consensus Power Inequality" 2025. arXiv:2506.14393 — preprint. | Liao, Golab, Zahedi 2023. DOI 10.65109/tijh9275 — preprint. | Fooladgar et al. 2020 (IEEE DSN). DOI 10.1109/dsn48063.2020.00059 — peer-reviewed. | Gilad et al. 2017 (SOSP). arXiv:1607.01341 — peer-reviewed. | Buchman, Kwon, Milosevic 2018. arXiv:1807.04938 — peer-reviewed. | Wikipedia 2023–24, "Cardano (blockchain platform)" — ~3,264 stake pools, Nov 2023. | Ouroboros (Kiayias et al.) — pledge/saturation concept; unverified.
