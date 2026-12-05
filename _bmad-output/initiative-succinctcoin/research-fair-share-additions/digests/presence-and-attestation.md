# Can "proof of presence" / liveness attestation anchor Sybil-resistance for a hardware-agnostic, home-operator coin?

**Research question:** can presence/liveness attestation serve as the Sybil-resistance anchor for a cryptocurrency that must stay hardware-agnostic and let ordinary home operators earn?

**Prepared:** 2026-12-03. Every "accessed" date below is **2026-12-03** unless stated. Nothing here is from training data: each claim is tied to a source fetched today (or on the date given). arXiv items are labelled **(preprint)** unless a peer-reviewed venue was verified. Where evidence is thin, it says so in §7.

**Method note / discovery channels.** General web search engines were unreachable from this environment (DuckDuckGo returned a bot challenge; Google News RSS worked for ~3 queries then began returning empty). Discovery therefore ran through: arXiv API; OpenAlex (publication date + venue + citation count, used to separate peer-reviewed work from preprints); HN Algolia (dated story URLs); GitHub (`gh api`, authenticated — repo trees, raw files, code search); Discourse search APIs (gov.gitcoin.co, ethresear.ch); Wikipedia raw wikitext (used only as an index to dated primary sources; the underlying dated citation is named where I relied on it); Wayback CDX. **Consequence:** I could not do open-ended news searching, so several commercially-reported episodes (e.g. the late-2022 Helium hotspot attack) could not be verified and are listed as thin in §7 rather than asserted.

---

## 1. Bottom line up front

* **Presence/liveness has never been demonstrated as a *consensus* anchor at scale.** The academic design that tried it (PoPCoin, IEEE EuroS&PW 2017) is a design, not a measured deployment; the deployed personhood systems (World/Worldcoin, Proof of Humanity, Idena, BrightID, Encointer, Gitcoin Passport) gate **eligibility for rewards**, not block production — and where presence *did* gate earning at scale (Helium Proof-of-Coverage), it was retired in 2026 with governance stating it "pays for existing rather than for serving subscribers".
* **The one place we have hard measured sybil numbers is reputation-score gating, not hardware attestation.** Gitcoin's Fraud Detection & Defense workstream measured **23% of contributors (9,176/39,758) and 33.46% of contributions (155,683/465,267) as sybil** in a single round (GR15, report dated 2022-10-05), with **$285k** of matching squelched. Presence-scoring did not prevent a ~1-in-4 identity inflation; it only taxed it after the fact.
* **"Attested presence" is not hardware-agnostic in practice.** Every deployed attestation stack I could verify depends on vendor-controlled silicon (Intel SGX/TDX, AMD SEV, Arm TrustZone/Rustzone, Apple Secure Enclave, SIM/eSIM, or a purpose-built device like the Orb). Intel deprecated SGX from client CPUs (2021 pivot; documented in the 12th-gen datasheet), and TEE.Fail (IEEE S&P 2026) broke server-grade TEEs via DDR5 bus interposition while noting most deployments assume stronger guarantees than the hardware provides.
* **Uptime/liveness as a reward basis has measurable failure modes** — correlated cluster failures (Ethereum, measured 2024-03-26), inactivity-leak safety breaches (first leak May 2023), and network-reachability attacks (StakeBleed/KnockBlock, 2025-05-12). No system I found rewards raw uptime *and* demonstrably avoided entrenchment; the one design that explicitly attacked entrenchment is Encointer, which decays personhood reputation after 5 ceremonies precisely because "personhood reputation should not benefit early adopters as they are not more human than late adopters" — but it publishes no sybil-outcome data.
* **The cost-asymmetry problem is the binding constraint, and it is documented in dollars.** Biometric/presence registration is bought at retail: an operator's own engineering lead wrote that hiring low-wage workers to sign up on your behalf is "quite cheap and easy", with IDs sold for ~$30 (2023-07-24). Formal work now proves limits rather than solutions: an impossibility theorem for sybil-deterrent slashing in restaking (2025-09-22).

---

## 2. Prior art: presence / liveness / personhood gating — what was measured

### 2.1 The academic origin of "gate consensus on personhood"

* **PoPCoin — the canonical proposal to gate block production on personhood.** M. J. G. Borge, E. Kokoris-Kogias, P. Jovanovic, L. Gasser, N. Gailly, B. Ford, **"Proof-of-Personhood: Redemocratizing Permissionless Cryptocurrencies"**, IEEE European Symposium on Security and Privacy Workshops (EuroS&PW), publication date **2017-04-01**, 151 citations (OpenAlex record `doi:10.1109/eurospw.2017.46`, accessed 2026-12-03). Abstract states the intent directly: PoW "leads to massive amounts of wasted electricity and re-centralization", PoS stakeholders "might be able to create a monopoly", so PoP "binds physical entities to virtual identities" and PoPCoin's consensus "leverages PoP to eliminate the dis-advantages of PoW and PoS". **Measured sybil or capture outcomes: none exist** — this is a design paper. The absence of any post-2017 deployment that gates *block production* on presence (see §2.5) is itself the finding.
* **Subjective sybil-resistance review.** D. Siddarth, S. Ivliev, S. Siri, P. Berman, **"Who Watches the Watchmen? A Review of Subjective Approaches for Sybil-Resistance in Proof of Personhood Protocols"**, *Frontiers in Blockchain*, publication date **2020-11-12**, 71 citations (`doi:10.3389/fbloc.2020.590171`, accessed 2026-12-03). Frames the core unsolved question — "Who verifies the verifier?" — and catalogs vouching/voting/interpreting as substitutes for cryptographic attestation. No quantitative sybil outcomes reported.
* **Survey of personhood in digital democracy** (identity design space, incl. inclusion/equality/security trade-offs): arXiv preprint **2020-11-04**, `arXiv:2011.02412` (accessed 2026-12-03) — **(preprint)**.

### 2.2 Deployed personhood systems and what they gate

Vitalik Buterin, **"What do I think about biometric proof of personhood?"**, personal blog (vitalik.eth.limo), **2023-07-24**, accessed 2026-12-03 — https://vitalik.eth.limo/general/2023/07/24/biometric.html — remains the best dated single-paragraph map of the deployed field, and is explicit that these systems gate *rewards/eligibility*, not block production:

* **Proof of Humanity**: video + deposit + existing-user vouch + challenge window, disputes decided by Kleros court.
* **BrightID**: video-call "verification parties" + graph-based Bitu levels.
* **Idena**: a captcha game at a fixed point in time, with participants authoring the captchas that verify others.
* **Circles**: vouching graph, locally verifiable only.
* All of these feed **Gitcoin Passport** "to verify which accounts are valid for quadratic voting" (same post).

Two load-bearing quotes from that post (both directly about cost asymmetry):

> "it seems like at the present moment neither protocol is yet seeing significant deep fake attacks, for the simple reason that **hiring real low-wage workers to sign up on your behalf is quite cheap and easy**."

> "if you tell them to hold up a QR code and scan their eyes for **$30** they will do that" (on ID selling), plus the "renting IDs" variant, which re-registration does *not* fix.

And on hardware attestation's structural weakness:

> "The Orb is a hardware device, and we have no way to verify that it was constructed correctly and does not have backdoors… the Worldcoin Foundation still has the ability to insert a backdoor into the system, **letting it create arbitrarily many fake human identities**."
> "if even one Orb manufacturer is malicious or hacked, it can generate an unlimited number of fake iris scan hashes" (the "federated protocol trap": one manufacturer dominates in practice).
> Accessibility: "while there are billions of smartphones, there are only a few hundred Orbs."

### 2.3 World / Worldcoin — the largest presence-attestation deployment, and its state of capture

Wikipedia **"World (blockchain)"** (redirect target for "Worldcoin"/"World ID"), accessed 2026-12-03 — https://en.wikipedia.org/wiki/World_(blockchain) — used here as an index to dated primary reporting; each fact below carries its own dated source in the article.

* Scale: **450,000 individuals verified in 24 countries by March 2022** using the Orb; exit from beta **2023-07-24**; rebranded World Network **October 2024**; parent Tools for Humanity ~**400 employees (2025)**.
* The attestation layer is **switchable by states**, which is the decisive fact for anyone planning to anchor a coin on presence:
  * France CNIL questioned legality of biometric collection — **July 2023**; UK ICO inquiry — 2023.
  * Offline Orb verification discontinued in **India** — reported **2023-12-21** (Moneycontrol).
  * Hong Kong PCPD executed warrants on six World premises — **late January 2024**.
  * Spain AEPD ordered World to stop biometric collection and "block all data collected in Spanish territory" — **2024-03-06** (reported by FT).
  * Indonesia's Komdigi temporarily suspended operations — **May 2025**.
  * Philippines NPC cease-and-desist order against Tools for Humanity — **October 2025**.
  * Thailand PDPC ordered the iris-scan service halted and data of **1.2 million people** deleted — **November 2025**.
* **Measured sybil outcome: none published.** World/World Network has not published a sybil-attack post-mortem or a duplicate-registration rate that I could find (§7).

### 2.4 Gitcoin Passport-style sybil scoring — the only place with measured numbers

**GitcoinDAO Fraud Detection & Defense workstream (author "DisruptionJoe"), "GR15 Fraud Report"**, gov.gitcoin.co topic 11609, posted **2022-10-05**, accessed 2026-12-03 — https://gov.gitcoin.co/t/gr15-fraud-report/11609. Verbatim TL;DR figures:

> "Contributor Fraud (Sybil Donations) — Prevented Fraud Tax (Squelched) = **$285k** — Contributors = **23% (9,176 / 39,758)** — Contributions = **33.46% (155,683 / 465,267)** — $ Value of Sybil Donations = **17.5% ($225k / $1.3m)**"

Interpretation (mine): a fully instrumented, credential-scored presence system still faced roughly **one-in-four fake contributors and one-in-three fake contributions** in one round; the defence was ex-post squelching, not ex-ante exclusion. Grant-side filtering the same round: 1,150 applications → 700 platform-approved → 300 main-round approved, with 70 disputes and 32 appeals (same post).

* **Adversarial drift is documented.** In the Beta Round ratification thread (**2023-05-27**, gov.gitcoin.co topic 15166, accessed 2023→accessed 2026-12-03), results had to be re-published twice as "more robust Sybil detection" was added, and an external reviewer (epowell101) complained the sybil filtering was less transparent than the OpenData hackathon that attacked it, noting "the presence of many Sybils identified from the **Hop airdrop** in our Gitcoin beta round" — i.e. identity farms migrate between airdrops and grant rounds.
* **Self-reported improvement, unaudited:** Gitcoin's own research page **"Sybil Resistance in Quadratic Funding: 2024 Approaches"** (repo `gitcoinco/gitcoin_co_30`, `src/content/research/quadratic-funding-sybil-resistance.md`, `lastUpdated: 2024-12-25`, accessed 2026-12-03) claims "**~60% reduction in suspicious activity in GG23**" from ML-based Passport scoring and "some sophisticated attacks still succeed". Treat as **self-reported marketing-adjacent**, not a measured result — the repo page gives no methodology.
* Also relevant to design: Gitcoin's KB defines sybil per Douceur's *The Sybil Attack* (2002) (`gitcoinco/gitbook-KB`, `about-gitcoin/policy/understanding-potential-attack-vectors/sybil-attack.md`, accessed 2026-12-03). Passport itself spun out of the DAO (KB `misc/passport.md`, accessed 2026-12-03), so post-2024 measured data is not in Gitcoin's public KB.

### 2.5 Chains that gated *block production* on presence or attestation

| System | What was gated | Status / outcome, with date |
|---|---|---|
| **Hyperledger Sawtooth — Proof of Elapsed Time** | Leader election inside an Intel SGX enclave (enclave-measured PoET) | Repo `hyperledger/sawtooth-poet` is **archived**, last push **2024-02-01**; README: "This Hyperledger project, Hyperledger Sawtooth, has been archived and is no longer active within Hyperledger" (GitHub API + raw README, accessed 2026-12-03). **Caveat:** no source I found attributes the retirement to SGX specifically — do not claim causation. |
| **Encointer** (Kusama common-good parachain) | Issuance (community UBI) gated on in-person ceremony attendance; block production is Kusama's PoS | Live: ceremonies every **10 days**; docs accessed 2026-12-03. Its TEE-based privacy testnet **Cantillon is "Discontinued"** (`encointer/book`, `src/deployments.md`). No sybil-outcome data published. |
| **7aychain** (7ayLabs) | "Layer 1 blockchain with on-chain Proof of Presence — validators triangulate physical presence through network latency, no GPS required" | GitHub repo pushed **2026-06-22**; hobby-scale; **no published sybil/capture data** (accessed 2026-12-03). Latency-triangulation presence proofs are exactly the class of claim with no peer-reviewed spoofing analysis I could find (§7). |
| **Ixian (Proof of Collaborative Work)** | "tracks … base presences" in PoCW consensus | Repo pushed **2026-08-10**; no published sybil outcome data (accessed 2026-12-03). |
| **ChiCoin** | "Proof of Presence Mining" | Repo last push **2018-08-21** — dead (accessed 2026-12-03). |
| **World Chain (OP Stack L2)** | Not consensus: WIP-1005 evaluates ZK/TEE fault-proof systems to replace Cannon | `worldcoin/world-chain`, `wips/wip-1005.md`, created **2026-05-20**, status Draft — evidence that *attestation* is being pushed into proving layers, not out of them (accessed 2026-12-03). |
| **Waku RLN / "RLN" (rate-limit nullifier)** | Not block production: per-member **membership-weighted rate limiting** as sybil resistance for gossip | G. Chon et al., **"WAKU-RLN-RELAY: Privacy-Preserving Peer-to-Peer Economic Spam Protection"**, arXiv **2022-06-30**, `arXiv:2207.00117` — **(preprint)**; accessed 2026-12-03. This is the closest formal primitive to "liveness → bounded send rate" and is the most likely referent of "rlu" in the brief (§7 notes the ambiguity). |

**PAM / POAP (proof-of-attendance):** no measured sybil outcome found anywhere. Nearest scholarly item: **"Privacy-preserving and reward-based mechanisms of proof of engagement"**, arXiv **2025-06-14**, `arXiv:2506.12523` — **(preprint)** (accessed 2026-12-03). Report as thin (§7).

**Kilt / Iden3:** no measured sybil-outcome publication found in the channels available; only the general credential-stack framing (see "Personhood credentials", below, which evaluates these tools). Report as thin (§7).

### 2.6 Personhood-credential evaluation literature (for scoring design)

* **"Personhood credentials: Artificial intelligence and the value of privacy-preserving tools to distinguish who is real online"** — Oxford University Research Archive / arXiv `10.48550/arxiv.2408.07892`, publication date **2024-08-15**, 54 citations (OpenAlex, accessed 2026-12-03); companion design-recommendation version **"Personhood Credentials: Human-Centered Design Recommendation Balancing Security, Usability, and Trust"**, arXiv **2025-02-22**, `arXiv:2502.16375` — **(preprint)**. Useful for the ranking of credential assurance levels; no chain-level sybil rates.

---

## 3. Attestation hardware dependence — why "prove I am this one live device" is not hardware-agnostic

### 3.1 Vendor gatekeeping is explicit in the licence, not implied

* **World's Orb:** `worldcoin/orb-hardware` README: "As we work towards decentralization, we are incrementally open sourcing the Orb… Ultimately, we plan to decentralize everything involving the Orb, enabling others to develop, manufacture, and operate similar devices" — while the licence is the **"Worldcoin Responsible Use License, version 1.0"** with a "Review Date: February 1st, 2025", i.e. rights are granted by the Worldcoin Foundation and revocable on terms it sets (GitHub raw, accessed 2026-12-03). Around it sits an active first-party stack: `orb-software`, `orb-firmware`, `orb-core`, **`orb-secure-element`**, **`orb-rustzone`** (Arm TrustZone), `orb-kit` ("the Proof of Humanity (PoH) issuer package for World ID") — all pushed late Nov/Dec 2026 (GitHub search, accessed 2026-12-03). So the deployed "one live device" proof is: one vendor's silicon + one vendor's secure element + one vendor's licence.
* **App-level attestation is even more vendor-locked** (`worldcoin/attestation-gateway`, "Protects app integrity through the Attestation Gateway", pushed **2026-11-30**, accessed 2026-12-03): device-integrity gates inherit whatever Apple/Google decide about which devices are attestable. *(I could not reach primary Apple/Google docs for Play Integrity / App Attest deprecation dates in this environment — that specific claim is unverified, §7.)*

### 3.2 SGX: vulnerability history and the client-hardware withdrawal

Wikipedia **"Software Guard Extensions"**, accessed 2026-12-03 (article text quoted; it cites dated advisories/press):

* **2017-03-27**: Graz University of Technology PoC extracted RSA keys from SGX enclaves on the same machine "within five minutes" using CPU instructions as a fine-grained cache timer.
* **Spectre** adapted to attack the enclave (Imperial College LSDS group); **MicroScope** class of attacks that defeat the "needs tens of thousands of measurements" defence.
* **SGAxe** — "an SGX vulnerability published in 2020", speculative + cache side-channel leak.
* **2022**: APIC-based vulnerability letting a root/admin attacker recover keys by inspecting L1/L2 cache transfers.
* CVEs indexed in the article: **CVE-2018-3615** (Foreshadow), **CVE-2019-11157** (MDS/ZombieLoad family), **CVE-2020-0549**, **CVE-2020-0551**.
* **The supply fact that matters for home operators:** "A pivot by Intel in 2021 resulted in the **deprecation of SGX from the 11th and 12th generation Intel Core processors**, but development continues on **Intel Xeon for cloud and enterprise use**"; and in both Rocket Lake (11th) and Alder Lake (12th), "SGX is listed as 'Deprecated' and thereby not supported on 'client platform' processors." Corroborating primary document: Intel's own 12th-gen Core datasheet Vol. 1, **"Deprecated technologies"** page (edc.intel.com; first submitted to HN **2022-04-16**), accessed 2026-12-03.
* *Inference (mine, flagged):* if attestation-capable silicon is server-only, then a "home operator" who wants an attestable node must rent a confidential VM from a small number of clouds — i.e. presence attestation silently re-imports cloud concentration. I did not find a source that measures this directly (§7).

### 3.3 Server-grade TEEs are broken at the memory bus, and deployments assume more than they get

* **Peer-reviewed:** J. Chuang, A. Seto, N. Berrios, S. van Schaik, C. Garman, D. Genkin, **"TEE.Fail: Breaking Trusted Execution Environments via DDR5 Memory Bus Interposition"**, IEEE Symposium on Security and Privacy (S&P), OpenAlex publication date **2026-05-18**, DOI `10.1109/sp63933.2026.00101`, 51 citations (OpenAlex record, accessed 2026-12-03). Abstract: TEEs have shifted "from enclaves running on PC-oriented hardware to confidential virtual machines executing on server-grade CPUs", and that shift removed "integrity guarantees and protections against replay attacks"; "**most TEE deployments appear to fail to acknowledge the difference in security guarantees, assuming a stronger security model than truly afforded** by the implementation."
* **Preprint corroboration of the 2025 physical-attack wave:** A. Sakurai, **"TEE Anchor: Cross-TEE Organizational Endorsement for Mitigating TEE Physical Attacks"**, arXiv **2026-09-28**, `arXiv:2609.35919` — **(preprint)** — states "In 2025, practical physical-access attacks against TEEs, such as **TEE.fail and Battering RAM**, were disclosed", and that "existing attestation cannot prove a machine's organizational affiliation", letting an attacker pass off a physically accessible box as legitimately operated (accessed 2026-12-03). *(I could not verify a primary source for "Battering RAM" itself — §7.)*
* **Attestation itself is a centralization vector, by the people proposing to fix it:** G. M. Cristiano, S. D'Antonio, J. Giglio, G. Mazzeo, **"Enhancing the Security of Rollup Sequencers using Decentrally Attested TEEs"**, arXiv **2025-11-27**, `arXiv:2511.22317` — **(preprint)**: "the attestation of TEEs introduces additional centralization, which is in contrast with the core Blockchain principle" (accessed 2026-12-03).
* **The other side of the ledger (steelman):** A. Shamis, M. Stephenson, L. Zhou, **"TEE-BFT: Pricing the Security of Data Center Execution Assurance"**, arXiv **2025-10-30** (v3), `arXiv:2510.26091` — **(preprint)** — builds a cost-of-collusion model (K-of-n threshold, detection risk *q*, heterogeneous sanctions *Fᵢ*, flow prize ∝ value secured) and claims calibrations "indicate that plausible TEE parameters can protect on the order of one trillion dollars in value" (accessed 2026-12-03). Note this is a *model*, not a measurement, and its deterrence depends on sanctions/detection that a permissionless home-operator set cannot supply.

### 3.4 GPU-vs-CPU / cheap-vs-expensive hardware asymmetry — with numbers

* **A. Biryukov, D. Khovratovich, "Egalitarian computing"**, arXiv **2016-06-11** (v2), `arXiv:1606.03588` — **(preprint**; the research line behind Monero's RandomX) — accessed 2026-12-03. Frames the general problem: "an adversary has an upper hand over the defender by using special hardware", and the fix is memory-hardness so that "transferring the computation to GPU, FPGA, and even ASIC brings little or no cost reduction… both users and attackers are equal in the price-performance ratio conditions."
* **D. Karakostas, A. Kiayias, C. Nasikas, D. Zindros, "Cryptocurrency Egalitarianism: A Quantitative Approach"**, arXiv **2019-07-04**, `arXiv:1907.02434` — **(preprint)**, full text read via ar5iv HTML, accessed 2026-12-03. This is the closest thing to a measured "hardware-agnosticism" audit:
  * They coin an **egalitarianism** metric (how equal the chance of earning a coin is across participants) and compute it from real machine prices/hash rates and market data (Jan 2019): **Bitcoin −0.03449**, **Ethereum −0.006926**, **Monero −0.002206**, **Litecoin −0.000272**, **Decred PoW side −0.4125** (its PoS side −0.000348), **Ouroboros (PoS) −0.000000295**. Ranking: "Bitcoin is the least egalitarian, followed in turn by Ethereum, Monero, and Litecoin."
  * Their machine table makes the spread concrete for a GPU-mined algorithm: rigs from **"Shark Extreme 2 (8× GTX 1080 Ti)" 420 MH/s at $1,500** down to **"Shark Extreme 2 (8× GTX 1070 Ti)" 245 MH/s at $1,400**, plus **"A10 EthMaster" 365 MH/s at $650** — i.e. **~1.7× hash rate for ~1.0–2.3× the price**, and they state plainly: "Although the pricing of such devices may be similar, the hashing rate and, in turn, the return on investment, is highly dependent on the hardware's tier."
  * Counter-intuitive result worth carrying into our design discussion: **correctly parameterised PoS came out "perfectly egalitarian"** (Ouroboros ≈ −3e-7), better than every hardware-based scheme they measured. So "hardware-agnostic" does not automatically mean "more equal"; the asymmetry returns through *capital* unless something else anchors it.
  * They also push back on the rich-get-richer intuition with a mechanism both models share: "both mining and minting follow Pólya processes as modelled by their paper… empirical data show that large-scale miners pay for electricity using their proceeds" (i.e. proceeds reinvestment compounds in *both* regimes).
* **Measured spread inside a chain that claimed permissionless hardware:** Helium is the best-documented case, and it is documented as an *abuse* surface rather than a clean cheap-vs-expensive earnings curve: HIP-107 (**2023-12-31**) imposed maximum asserted antenna heights (outdoor Wi-Fi capped at 100 ft for reward modelling) and location-trust score cliffs; HIP-119 (**2024-04-25**) tightened them after the author "tested various methods in which deployers can game and cheat the MOBILE network" (e.g. trust score → `0.25` at 201–300 m asserted error, `0.00` beyond 301 m indoor / ≥100 m outdoor GPS error); HIP-125 (**2024-05-20**) states that "the strong economic incentives that were required for this success attracts malicious actors to **spoof or lie about their location**". All three from `helium/HIP` on GitHub, accessed 2026-12-03. A quantified earnings spread by antenna/height tier: **not found** (§7).

---

## 4. Liveness / uptime as the reward basis — measured failure modes

### 4.1 Downtime penalties are a live attack surface, not just a nuisance tax

* **Pavloff, Amoussou-Genou, Tucci-Piergiovanni, "Byzantine Attacks Exploiting Penalties in Ethereum PoS"**, arXiv **2024-04-25** (v2), `arXiv:2404.16363` — **(preprint)**, accessed 2026-12-03: "In **May 2023**, the Ethereum blockchain experienced its **first inactivity leak**, a mechanism designed to reinstate chain finalization amid persistent network disruptions… aims to reduce the voting power of validators who are unreachable within the network, reallocating this power to active validators." Their result: penalising inactive nodes "can compromise blockchain properties" — Byzantine validators can be pushed past the ⅓ safety threshold. **Read-across for us:** a coin that mints on liveness must assume the leak/penalty curve itself is an attack target.
* **Doumanidis & Apostolaki, "Routing Attacks in Ethereum PoS: A Systematic Exploration"**, arXiv **2025-05-12** (v2), `arXiv:2505.07713` — **(preprint)**; OpenAlex also lists a Springer *Lecture Notes in Computer Science* version dated 2027-02-02, 1 citation (forward-dated proceedings entry — treat the arXiv date as the reliable one), accessed 2026-12-03. Two attacks that fuse Internet routing with reward/penalty rules: **StakeBleed** "where the attacker triggers an inactivity leak, halting block finality and causing financial losses for all validators", and **KnockBlock**. They also build a framework to infer validator distribution on the Internet — i.e. reachability/topology is now a measured, attackable property of staking sets.
* **Penalty parameters (mainnet), verifiable today:** `ethereum/consensus-specs/configs/mainnet.yaml` at commit `a0d94fdc` (commit date **2026-12-01**): `INACTIVITY_SCORE_BIAS: 4`, `INACTIVITY_SCORE_RECOVERY_RATE: 16`, `EJECTION_BALANCE: 16000000000` (16 ETH) — fetched via GitHub raw, accessed 2026-12-03. *(Aggregate "total ETH lost to penalties" figures are widely dashboared but I could not reach a primary dashboard/API from this environment: gap, §7.)*

### 4.2 Uptime rewards punish diversity and reward clustering — measured

**Vitalik Buterin, "Supporting decentralized staking through more anti-correlation incentives"**, ethresear.ch topic 19116, **2024-03-26**, accessed 2026-12-03 — https://ethresear.ch/t/supporting-decentralized-staking-through-more-anti-correlation-incentives/19116 (marked "preliminary research"; code in `ethereum/research/correlation_analysis`). Method: cross reference attestation inclusion data against public validator→cluster mappings ("Lido", "Coinbase", "Vitalik Buterin") and count **co-failures** vs expected under uncorrelated behaviour, separating *fumbles* (miss this epoch, attested last) from *misses* (miss two in a row).

| Metric | Expected (uncorrelated) | Actual |
|---|---|---|
| Fumbles | 8,602,090 | **15,481,500** |
| Misses | 1,695,490 | **7,584,178** |
| Single-slot fumbles | 604,902,393 | **678,853,421** |
| Single-slot misses | 2,637,879 | **8,564,344** |

> "Uniformly, we see strong evidence of 'excess correlated failures' within clusters: two validators in the same cluster are significantly more likely to miss attestations at the same time than two validators in different clusters."

And the sentence that is the crux of the cost-asymmetry question for uptime-based rewards:

> "Such stakers could always make an independent physical setup for each node, but if they end up doing so, **it would mean that we have completely eliminated economies of scale in staking**."

Replies in the same thread (both 2024-03-27) sharpen who wins under an uptime anchor:

* **ComfyGummy**, self-described home staker: "the hardware cost of replicating identical physical setups is only a tiny part of the economies of scale that large service operators enjoy. The other large-but-scalable cost… are in the form of 'devops' or maintenance work" (monitoring, incident response, redundancy, key rotation).
* **vshvsh**: home stakers "have a definite advantage in diversity… only on operating person, physical machine, and, to a lesser extent, internet connection"; but if misses come from a client bug or country-wide outage they are "at disadvantage vs. professional operations who can afford 24/7 incident response, multi-client setups with fast switching", and "the market's answer to this might be more along the lines of improving liveness in bigger operations instead of decentralizing the stake more. The tech is already there… DVT is working in production."
* **potuz**: "we have essentially **3 builders responsible for all of our blocks** and in the event that they fail then this would trigger heavy penalties on validators until the circuit breaker kicks in and we revert to local building" — i.e. an uptime-rewarded set is exposed to a third-party reliability failure it does not control.

### 4.3 Reachability / NAT disadvantage — real, but mostly undocumented quantitatively

* **ProbeLab (author "srene"), "Probing Ethereum nodes using Sonar"**, ethresear.ch topic 26268, **2026-11-19**, accessed 2026-12-03 — https://ethresear.ch/t/probing-ethereum-nodes-using-sonar/26268. The tool exists *because* residential-style reachability failures are routine: "A node can look healthy in its own logs and still be hard for the rest of the network to reach. Common cases: the ENR advertises an IP or port that is not reachable (**NAT, a firewall rule, a public IP that changed**); only some transports work, for example TCP answers but QUIC does not; the ENR and the node's Status/MetaData disagree (fork digest, **attestation** or sync-committee subnets, custody group count)."
* **ProbeLab / Cortze & Yiannis (yiannisbot), "Ethereum Node Message Propagation Bandwidth Consumption"**, ethresear.ch topic 19952, **2024-07-02**, accessed 2026-12-03 — GossipSub measurement study (3.5 h trace; listener held ~250 connections), noting "the distributed nature of p2p systems makes them generally less effective in computational, latency, and bandwidth consumption."
* **Gap:** I found **no** published figure of the form "validators/NAT'd operators miss X% more attestations or earn Y% less" (§7). The mechanism is documented (NAT → unreachable ENR → fewer inbound peers); the magnitude for home operators is not.

### 4.4 Genesis-cohort entrenchment, dormancy farming, idle-node gaming — who has actually solved it?

* **Encointer is the only system I found that names entrenchment and builds a decay rule against it.** `encointer/book`, `src/protocol-reputation.md` (accessed 2026-12-03): "Reputation has limited lifetime, currently set to **5 ceremonies on mainnet**. The reasoning is that **personhood reputation should not benefit early adopters as they are not more human than late adopers** [sic]. The upside is also that identity loss has limited impact." Anti-idle rule: "**No-Show Punishment** — Every time you register as reputable, you actually *spend* your reputation on your guaranteed slot… if you do not show up although you have registered, your reputation will not refresh and you fall back to newbie status." Anti-farming arithmetic: "3/5 will prove that you are not maintaining 2 or more accounts with that reputation, because **you can only attend one meetup per ceremony**" (ceremonies every **10 days**, `src/deployments.md`). Their own threat model lists the two attacks we care about verbatim: "**Get reward without showing up**", "**Sign sybil id's to collect more rewards**", and states the rule-design trade-off: restrictive anti-sybil rules "will make it very easy for the saboteur to demoralize participants by turning meetups invalid deliberately" (`src/protocol-threat-model.md`). Meetup sizing rules: min 3, max 12 participants. **No published sybil-success statistics** (§7).
* **Helium is the counter-example where presence rewards *became* entrenchment, in its own governance's words:** HIP-149 (**start-date 2026-06-02**, Approved per repo commit **2026-07-06**): "**Proof-of-Coverage pays for existing rather than for serving subscribers.** The work that grows the network now is offload utility, not coverage proofs." (`helium/HIP/0149-helium-utility-and-emissions-realignment.md`, accessed 2026-12-03.)
* **Helium also documented multi-identity presence farming at a location** and fixed it by rule: HIP-136 (**2024-10-16**) "Eliminate IOT Rewards for Redundant Coverage" — hotspots within 8 h3-res-11 hexes (~**350 m**) of an already-rewarded witness are invalidated as "Redundant Coverage", keeping **first-to-witness**; stated goals: "**Dissuade people from installing multiple Hotspots per location** when additional rewards are the motivation" (accessed 2026-12-03).
* **Dormancy/idle farming measured elsewhere:** not found for any uptime-rewarded chain in reachable sources (§7). The closest rigorous statement is Karakostas et al. 2019's Pólya-process reinvestment argument (§3.4): proceeds-compounding entrenches *any* fixed-rate earner, presence-based or capital-based.

### 4.5 Reliability pressure → professionalisation (DVT / builder concentration)

* **B. Öz, D. Sui, T. Thiery, F. Matthes, "Who Wins Ethereum Block Building Auctions and Why?"**, arXiv **2024-07-18**, `arXiv:2407.13931` — **(preprint)**, accessed 2026-12-03: "The MEV-Boost block auction contributes approximately **90% of all Ethereum blocks**. Between **October 2023 and March 2024, only three builders produced 80% of them**, highlighting the concentration of power within the block builder market." Market share correlates with order-flow diversity; profitability with exclusive order flow.
* **Wahrstätter, Zhou, Qin, Svetinovic, Gervais, "Time to Bribe: Measuring Block Construction Market"**, arXiv **2023-05-25** (v2), `arXiv:2305.16468` — **(preprint)**: longitudinal study of builder/relay market shares from PoS/PBS launch (Sept 2022) to May 2023, with MEV spikes coinciding with crisis moments (FTX collapse, USDC de-peg). Accessed 2026-12-03.
* **DVT as the professional answer to uptime pressure** is asserted in-thread by operators (vshvsh, 2024-03-27: "inter- and intra-operators DVT is working in production") rather than measured; I found no reachable dated adoption-share measurement (§7).

---

## 5. Helium Proof-of-Coverage — why it was retired, and the money around it

All HIPs below are from `github.com/helium/HIP` (raw file contents), accessed **2026-12-03**. This is the single most instructive case for our question because it *is* a presence/coverage-rewarded network that ran at scale and then deliberately dismantled its presence mechanism.

**Timeline of the gaming problem → redesign → retirement**

| Date | HIP / event | Substance (quoted or closely paraphrased) |
|---|---|---|
| **2023-12-31** | **HIP-107** *Preventing Gaming Within the MOBILE Network* | Nova Labs "expressed concern for ongoing gaming that they've identified within the MOBILE subnetwork" but lacked authority; proposal let Service Providers stop heartbeats (reward multiplier → `0X` for PoC and data, up to 10 epochs) for suspected gaming; outdoor Wi-Fi assert height capped at **100 ft**; >1,000 m asserted-location error ⇒ trust score `0.00`. |
| **(rejected)** | HIP-107 outcome | Per HIP-119's motivation: "the community voted against the HIP, which is believed to be due to the power it gave Service Providers to ban devices." |
| **2024-04-25** | **HIP-119** *Closing Gaming Loopholes* | Author "tested various methods in which deployers can game and cheat"; trust-score cliffs: indoor ≥301 m error ⇒ `0.00`; outdoor GPS ≥100 m ⇒ `0.00`. |
| **2024-05-20** | **HIP-125** *Temporary Anti-Gaming Measures for Boosted Hexes* | "hotspot operators that are engaging in malicious activity in order to earn boosted hex rewards **without providing legitimate coverage**"; "the strong economic incentives… attracts malicious actors to **spoof or lie about their location**"; abusers "**eliminate the economic incentive for legitimate deployers**… divert emissions from legitimate network operators". 182-epoch sunset pending a programmatic fix (HIP-118). |
| **2024-10-16** | **HIP-136** *Eliminate IOT Rewards for Redundant Coverage* | Invalidates co-located witnesses (<8 h3-res-11 hexes ≈ 350 m), keeps first-to-witness; goal: "**Dissuade people from installing multiple Hotspots per location**". |
| **2025-08-20** | **HIP-147** *Mobile Data Eats First* | Removes the **20%** emissions reservation for PoC: "Since the recent halving, Data Transfer has been increasing, while HNT prices have been volatile… **PoC rewards are no longer the primary driver of network growth. Data Transfer is the ultimate proof of utility.**" If DC burn exceeds 60% of Mobile emissions, "PoC rewards to Mobile Hotspots will be zero". |
| **2026-06-02 → Approved 2026-07-06** | **HIP-149** *Helium Utility and Emissions Realignment* | Decision 3: "**Retirement of Proof-of-Coverage on both Mobile and IoT**"; PoC bucket → **0**; "Proof-of-Coverage is already retired by consensus"; IoT Operations Fund absorbs the former PoC bucket. |
| **2026-08-18 → Approved 2026-09-02** | **HIP-150** *Mobile Deployer Prioritization* | Deploys per-hotspot multipliers, mints the HIP-149 backstop straight to deployers, raises the target minimum from 50% to **80%** of the payer rate for a year, and moves Nova's Service Provider rewards into the deployer pool (Mobile data bucket **70% → 94%**). |

**The money around the change (all figures as stated in HIP-149, dated 2026-06-02; accessed 2026-12-03)**

* "The **$0.50/GB** target earn rate set in HIP-53 has **compressed at the Hotspot**. Over the past year, network rewardable bytes grew ≈**4×** (from ≈**24K GB/day in June 2025** to ≈**97K GB/day in April 2026**) while HNT issuance stayed fixed under the HIP-20 schedule and **HNT price more than halved**."
* Pricing power moved off the community: "**Before the vote, and separately from this proposal, Nova reduces the payer rate from $0.50/GB to ≈$0.10/GB** under HIP-143 (its existing authority)" — an **80% cut in the earn-rate reference that deployers cannot vote on**.
* Deployer baseline at time of writing: "≈**91K GB/day** rewardable volume, and the ≈**13,870 HNT/day** Mobile data deployer baseline"; target rule `clamp(baseline_$/GB, 0.5 × R_payer, 3.0 × R_payer)`.
* Supply consequence of the pivot: a new operations/growth supplement of "≈**141M HNT over 36 months**, about **77% of current on-chain HNT supply (≈182.5M)**", ≈**$42M at an HNT $0.30 reference**; effective max supply rises from ≈**206M to ≈347M**.
* Design intent for small operators: HIP-149 keeps the deployer bucket at 70% and adds a downside floor; HIP-150 then raises the floor to 80% and re-routes SP rewards to deployers — i.e. **the fix for presence-farming was to pay for delivered bytes, with a protocol-guaranteed dollar floor**, not to improve the presence proof.

**What I could NOT establish (→ §7):** median/typical per-hotspot monthly HNT or USD earnings before and after (a) the HIP-20 halvings, (b) the April 2023 Solana migration, (c) HIP-147 (2025) and HIP-149 (2026); hotspot-count time series; and the widely-referenced late-2022 fake-hotspot/"data-poisoning" incident (date, scale, HNT value). I searched HN Algolia for Dec-2022–Feb-2023 Helium stories, Wayback CDX for `blog.helium.com/*` security/attack posts (found only "An Update on the Helium Network", which I could not fetch — 50-redirect loop), arXiv and OpenAlex for Helium PoC security analyses. **Academic literature on Helium PoC security is effectively absent** (OpenAlex returned only LoRaWAN-deployment studies, e.g. "LoRaWAN & The Helium Blockchain: A Study on Military IoT Deployment", 2023-02-28, 17 citations).

---

## 6. Formal work on the cost-asymmetry problem (attacker per-identity cost vs honest per-node cost)

1. **Impossibility result (most important recent theory).** T. Chitra, P. Penna, M. Schneider, **"On Sybil-proofness in Restaking Networks"**, arXiv **2025-09-22**, `arXiv:2509.18338` — **(preprint)**, accessed 2026-12-03. Introduces "a formal framework for Sybil-proofness in restaking networks", distinguishes two attack types (sybils excluding other sybils vs multiple sybils attacking together), analyses marginal vs multiplicative slashing, and proves: "**no slashing mechanism can simultaneously prevent both attack types**"; and empirically via random graphs, "while Erdös-Rényi networks remain Sybil-proof, **even minimal heterogeneity in a two-block stochastic block model makes Sybil attacks profitable**." Read-across: heterogeneity among operators (which is exactly what a home-operator network wants) is what opens the sybil-profit window.
2. **Measured per-identity fraud economics.** Gitcoin GR15 Fraud Report (**2022-10-05**, §2.4): 23% of contributors / 33.46% of contributions flagged sybil; $285k squelched against $1.3m of donations — the ratio implies fake identity creation cost well below the marginal matching reward, i.e. a **negative-cost-per-identity** regime for the attacker at round scale.
3. **Retail price of a presence attestation.** Buterin (**2023-07-24**, §2.2): low-wage sign-up farms are "quite cheap and easy"; IDs sold for ~**$30**; renting an ID costs "just the value of the day's share of UBI coin" — i.e. for a per-day presence dividend, the attacker's per-identity cost is roughly the *daily* dividend, which makes idle-identity farming profitable whenever the dividend exceeds the identity's acquisition/maintenance cost.
4. **Hardware-tier asymmetry as a measurable quantity.** Karakostas, Kiayias, Nasikas & Zindros (**2019-07-04**, §3.4) — egalitarianism metric + machine price/hash tables; Biryukov & Khovratovich (**2016-06-11**) — memory-hardness as the known remedy for GPU/FPGA/ASIC advantage (the design that became RandomX). Both are preprints.
5. **Economies of scale in node operation, stated by operators and quantified indirectly.** Buterin (**2024-03-26**, §4.2): independent-per-node setups would "completely eliminate economies of scale in staking", plus the measured excess-correlated-failure table; ComfyGummy's reply identifies **devops/incident response, not hardware**, as the scalable cost line — a directly useful input for any "home operator vs colo" cost model.
6. **Sybil detection in multi-account farming.** Z. Liu, H. Zhu, **"Fighting Sybils in Airdrops"**, arXiv **2022-09-10**, `arXiv:2209.04603` — **(preprint)**, accessed 2026-12-03: models accounts/transactions as graphs and detects shared-funding signatures of sybil clusters in a real airdrop. Detection-side only; it does not bound attacker cost.
7. **Survey / baseline.** Mohaisen & Kim, **"The Sybil Attacks and Defenses: A Survey"**, arXiv **2013-12-22** (`arXiv:1312.6349`); Gupta, Saia & Young, **"Bankrupting Sybil Despite Churn"**, arXiv **2020-10-12** (`arXiv:2010.06834`) — **(preprints)**, accessed 2026-12-03. The latter is the closest to "make sybil attack unprofitable under churn" as a formal target.
8. **Newer AI-agent-era framing (relevant if our coin must exclude bots):** **"Human Challenge Oracle: Designing AI-Resistant, Identity-Bound, Time-Limited Tasks for Sybil-Resistant Consensus"**, arXiv **2026-01-07**, `arXiv:2601.03923` — **(preprint)**; and **"Sybil-Resistant Service Discovery for Agent Economies"**, arXiv **2025-10-31**, `arXiv:2510.27554` — **(preprint)**. Both accessed 2026-12-03; neither reports deployment measurements.

**Not found (→ §7):** any study that measures, in dollars, the ratio *attacker cost per synthetic identity* ÷ *honest operator cost per node*, for a presence-gated or uptime-gated network; and any measurement of VPS-farm / colocation cost curves as applied to validator fleets.

---

## 7. Thin or missing evidence (report honestly)

1. **No measured sybil outcome exists for any presence-attestation system.** World/Worldcoin, Proof of Humanity, Idena, BrightID, Circles, Kilt/Iden3, Encointer, PAM/POAP: none published a duplicate-registration rate, attack post-mortem, or capture statistic in the sources reachable today. The only hard numbers are for *reputation-score* gating (Gitcoin GR15) and they are 2022-vintage.
2. **The "chain that gated block production on presence" case is essentially empty.** PoPCoin (2017) never became a measured deployment; Sawtooth PoET (enclave-gated leader election) is archived but with no published post-mortem attributing anything to SGX; the live "proof-of-presence" chains (7aychain, Ixian PoCW) are hobby-scale with zero published security data. **Conclusion for us: we would be first-movers on the measurement, not the design.**
3. **"rlu" in the brief is ambiguous.** Best match found: **RLN** (Rate-Limit Nullifier), Waku-RLN-Relay paper (arXiv 2022-06-30). A repository/project literally named "rlu" was not found via GitHub search. Flag for clarification.
4. **Helium small-operator earnings: no primary time series.** I have governance-dated statements of direction and a few aggregate figures (HIP-149), but no median-hotspot monthly earnings, no hotspot-count series, no per-tier antenna/height earnings spread, and **I could not verify the late-2022 fake-hotspot/"data-poisoning" incident at all** (no reachable primary or press source). Do not cite that incident in the initiative until someone pulls a dated source.
5. **NAT/residential disadvantage is mechanistically documented but unmeasured.** Sonar (2026-11-19) proves the failure mode is common; no source quantifies the earnings/penalty impact on NAT'd or residential operators. This is a **measurement opportunity**, and it is cheap: ProbeLab-style reachability probes × attestation performance.
6. **Aggregate Ethereum penalty totals (ETH lost, split by cause)** — commonly dashboared (e.g. Miga Labs), not reachable from this environment; I cite spec constants and the primary inactivity-leak literature instead. Anyone continuing this should pull a Dune query or the `ethereum/research/correlation_analysis` dumps used in §4.2.
7. **TEE supply concentration is asserted, not measured here.** Intel's client-SGX deprecation (2021 pivot; 11th/12th-gen datasheet) and the server-only continuation are documented; a market-share number for attestation-capable silicon (Intel vs AMD vs Arm; cloud confidential-VM availability) was **not** verified — no reachable dated IDC/Mercury source. Treat "TEE supply is concentrated" as *inference from the deprecation fact* until sourced.
8. **"Battering RAM"**: named only in a preprint's related-work sentence (arXiv 2609.35919); primary venue/date unverified.
9. **Apple/Google device-attestation gatekeeping** (App Attest, Play Integrity, SafetyNet sunset dates): plausible and important, but I could not reach primary docs — excluded from the verdict rather than cited loosely.
10. **Latency-triangulated presence proofs (the 7aychain-style approach, and anything resembling "prove presence by network latency")**: no peer-reviewed spoofing/distance-bounding analysis surfaced in arXiv or OpenAlex searches today. If our design leans on latency as a presence signal, treat its security as **unreviewed**, which is itself a finding.
11. **Search-engine dependence.** Google News RSS worked for three queries then went silent; DDG/Google/Bing HTML were blocked. A follow-up with normal search access should re-check: Helium earnings dashboards, the 2022 attack, TEE market share, and any 2025–2026 PoP sybil post-mortems.

---

## 8. Verdict — what presence can and cannot anchor

**Presence/liveness attestation can be a good *rate-limiter* and a poor *anchor*.** Everything I could verify points the same way: (i) it works as a **bounded-membership primitive** — Encointer's one-meetup-per-10-days rule, RLN's membership-weighted rate limiting, Gitcoin's score thresholds all meaningfully tax sybil growth; (ii) it fails as the **sole Sybil-resistance anchor for earning**, because the marginal cost of a synthetic presence is retail-priced and state-switchable.

**What presence CAN anchor**

1. **A per-identity emission rate cap, not the right to earn.** The only mechanism with a clean formal analogue is membership-weighted rate limiting (RLN, arXiv 2022-06-30): "one identity ⇒ at most *k* actions per window." Encointer's reputation ratio (3/5) and one-meetup-per-ceremony rule are the deployed version.
2. **A decay schedule that structurally prevents genesis entrenchment.** Encointer's 5-ceremony reputation lifetime is the single best-designed rule in this whole literature, with the anti-entrenchment rationale stated explicitly; its no-show → newbie reset is a cheap anti-dormancy-farming device.
3. **A first-deployment bootstrap subsidy that is scheduled to die.** Helium's PoC did attract early coverage (HIP-147: "PoC was an important motivator of deployment in the early stages"), then had to be zeroed because it "pays for existing rather than for serving subscribers" (HIP-149, 2026). If we use presence, budget it as a *temporary* bootstrap with a sunset written in.
4. **A soft reputation prior used ex-post**, where Gitcoin's numbers show honest operators can be protected while ~a-quarter of sybil weight is squelched after the fact — at the price of transparency complaints and endless adversarial churn (Beta Round, 2023-05-27).

**What presence CANNOT anchor**

1. **Hardware-agnosticism.** Every deployed "I am one live device" proof runs on vendor silicon or a vendor-built device: Orb + secure element + TrustZone under a Responsible Use Licence; SGX/TDX/SEV-SNP with Intel having deprecated client SGX (2021 pivot) so attestation is server/cloud-only; TEE.Fail (IEEE S&P 2026) showing the server-grade ones are broken at the memory bus while "most TEE deployments… assum[e] a stronger security model than truly afforded." An attestable-presence coin quietly becomes a cloud-VM coin.
2. **State/vendor independence.** World's attestation layer was halted or forced to delete data in France (2023), India (offline, 2023-12-21), Hong Kong (2024-01), Spain (2024-03-06), Indonesia (2025-05), the Philippines (2025-10) and Thailand (2025-11, 1.2M people's data). A coin anchored on presence inherits the regulator surface of its attester.
3. **Cost-asymmetric Sybil resistance.** The attacker's per-identity cost is a wage payment ("hiring real low-wage workers… quite cheap and easy"; ~$30/ID, 2023-07-24) and, formally, no slashing mechanism deters both sybil attack types while "even minimal heterogeneity… makes Sybil attacks profitable" (Chitra et al., 2025-09-22). Heterogeneity is precisely what a home-operator network wants — so the very property we are optimising for widens the window.
4. **Uptime as a proxy for worthiness.** Measured: clustered operators suffer 1.8×–4.5× excess correlated attestation failures (2024-03-26 table), which means uptime rewards push everyone toward professional reliability *or* punish diversity; the inactivity-leak itself is an exploitable attack surface (first leak May 2023; StakeBleed, 2025-05-12); and residential reachability failures are common enough that a whole diagnostic product exists for them (Sonar, 2026-11-19). Meanwhile the reliability chain is already concentrated upstream — ~90% of blocks via MEV-Boost with three builders producing 80% (Oct 2023–Mar 2024) — so an uptime-gated set takes penalties for failures it does not control.
5. **Fairness across hardware tiers.** The one quantitative audit of "hardware-agnostic" claims found the ranking Bitcoin −0.0345 < Ethereum −0.0069 < Monero −0.0022 < Litecoin −0.00027 in egalitarianism, with correctly-parameterised **PoS at ≈−3e-7** — better than every hardware scheme measured (Karakostas et al., 2019). "Anyone can run a node" is not a property presence attestation delivers and it is not obviously delivered by *any* anchor; the asymmetry just moves between hardware, capital, and ops/devops (ComfyGummy, 2024-03-27: the scalable cost is maintenance, not boxes).

**Design implication for SuccinctCoin.** The evidence supports presence as a **bounded, decaying, non-custodial rate-limit on an otherwise hardware-free identity** — with (a) mandatory decay so no genesis cohort compounds, (b) no reliance on vendor attestation for the reward path (use it only for optional higher-assurance tiers), (c) rewards tied to *delivered work* rather than liveness, learning from Helium's 2025–2026 pivot, and (d) an explicit anti-correlation term so that clustered professionals are not paid more for the same "uptime" signal. It does **not** support presence as the sole anchor, and it says nothing good about uptime-only rewards.

---

## 9. Suggested follow-ups (cheapest first)

1. Pull `ethereum/research/correlation_analysis` inputs (`correlation_analysis` repo path cited in §4.2) and reproduce the co-failure table with current epochs — gives us a home-vs-cloud correlated-failure baseline we can design against.
2. Run Sonar-style reachability probes over a sample of validators/our own nodes to produce the missing "NAT'd operators lose X%" number (§7.5).
3. Re-do Helium earnings with normal search access: Dune `helium_*` dashboards + the 2022 attack primary post (`blog.helium.com/an-update-on-the-helium-network-2100c27205f1`, Wayback snapshot 2023-02-03 — fetch failed here on redirect loops).
4. Source TEE supply concentration properly (IDC/Mercury server CPU share; cloud confidential-VM SKU counts) before making the "vendor gatekeeping" claim quantitatively.
5. Ask for clarification on "rlu" (§7.3) — if it means RLN, we already have the right primitive cited.
