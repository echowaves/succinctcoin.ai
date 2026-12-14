---
title: 'technical research: coin mechanism — fair, hardware-agnostic minting'
type: 'technical'
topic: 'coin mechanism — fair, hardware-agnostic minting'
decision: 'Which minting/consensus mechanism for succinctcoin achieves hardware- and capital-agnostic fair rewards (every node equal, uptime-only advantage), how demand-dynamic emission and invitation-graph Sybil defense shape reward allocation, and whether the JS/libp2p/big.js/Electron stack supports it under test-first design'
source: 'run (native deep-recon fan-out)'
status: complete
preset: 'standard'
validation: 'normal'
created: '2026-12-13'
updated: '2026-12-13'
claims_total: 45
claims_verified: 30
claims_unverified: 14
claims_disputed: 1
---

# technical research: coin mechanism — fair, hardware-agnostic minting

**Decision this research serves:** Which minting/consensus mechanism for succinctcoin achieves hardware- and capital-agnostic fair rewards (every node equal, uptime-only advantage), how demand-dynamic emission and invitation-graph Sybil defense shape reward allocation, and whether the JS/libp2p/big.js/Electron stack supports it under test-first design.

**Reading path:** decision → Executive summary + Recommendations · evidence → D1–D4 · stack → D4 · maintenance → Staleness map.

## Executive summary

**What the evidence says to do:** build succinctcoin's minting as an **equal-weight VRF lottery** — one lottery ticket per qualified running node, weight = 1, selection private and unpredictable until reveal — and solve the *qualification* problem with an **invitation graph carrying signed accept/reject feedback plus cluster detection**, not graph topology alone. Then make emission **usage-indexed, AIMD-controlled, and identity-anchored**: mint proportional to graph-trusted demand, never to price, with a slow variable adjustment rate. This is the only design corner the evidence supports, and the combination (invitation-graph trust feeding demand-indexed emission) has **no precedent in the retrieved prior art — a genuine novelty gap**, not a rediscovery.

**Stack verdict:** this stack — libp2p + big.js (strict mode, dedicated constructor, canonical string encoding) + Vitest/fast-check TDD on a pure-function core — is buildable and matches the test-first requirement. The custom work — health scoring, neighbor-list gossip, message framing — concentrates exactly where tests pay off most; relay operation inherits a documented (partially fixed) reservation-leak bug class, and Electron-as-node has no proven lifecycle story, so spike it before locking the architecture.

**Three findings drive that answer.**

1. Every existing mechanism family converts a purchasable resource into mint share, and the two closest equal-chance designs punt on machine-count Sybil — one admits the hole outright, the other assumes it away (evidence and citations in D1).
2. The invitation graph is the only candidate anchor the evidence surfaced, but topology alone is gameable by targeted rings near trusted seeds; signed accept/reject feedback bounds Sybil community size, and cluster detection must precede any even-split rule (D2).
3. Every demand signal found is gameable by its reward recipient; the working fixes — usage-indexing (POKT), AIMD control, identity anchoring — converge on the graph-trust score as the native, non-KYC anchor, which is why D2 and D3 interlock (D3).

**Biggest caveats:**

- **The trilemma trade is real:** permissionlessness, Sybil-resistance, and freeness cannot all hold (Platt et al. 2024, abstract-level) — invitation-only membership deliberately sacrifices permissionlessness; the choice must be explicit in the design.
- **The fairness anchor is narrowed, not solved:** how the graph certifies "one qualified running node" without re-importing identity gating is the open design question the brief must face.
- **The design-void claim is an absence claim** about the literature as of 2026-12 — the claim most likely to be overturned by new publication.

## D1 — Hardware/capital-agnostic fairness: what exists and what survives

**The core finding: every existing mechanism family converts some purchasable resource into mint share.** The failure modes are structural, not implementation bugs:

| Family | Purchasable resource | Failure mode |
|---|---|---|
| ASIC-resistant PoW (RandomX, EtHash) | hashrate per dollar | Resistance is economic, not absolute — the X41 audit modeled a feasible 28nm ASIC "within the capability of a small team"[1][2]; EtHash's ASIC resistance eroded — ASICs came to market and are available[3] |
| PoSpace / PoST (SpaceMint, Chia, Filecoin) | disk capacity | Capacity is openly rentable[66]; compute substitutes for storage via time/memory trade-offs, degenerating back into PoW[4][5]; pooling re-concentrates (Chia PoST 2.0 plot pools[69]); Filecoin mints proportional to storage power[13] |
| PoET / PoL (SAPU, Proof of Luck) | TEE machines | One corrupted SGX chip wins every round ("broken chip problem")[7][8]; the multi-certificate attack is purchasable Sybil, effective even on patched Sawtooth[6]; single-vendor trust anchor[18] |
| VRF lottery (Algorand) | stake | The primitive is capital-agnostic, but selection is deliberately stake-weighted — capital buys mint share directly[9][67] |
| Proof-of-Personhood (Worldcoin) | identity hardware + human cohorts | Participation gated behind purchasable Orbs and biometric enrollment; identity ≠ uptime[14][15][16] |
| Contribution minting (Gridcoin) | donated compute + PoS stake | Both layers capital-coupled; trusted central credit server[17] |

**The one family that survives the purchase-invariance filter is the equal-chance lottery — and its open problem is machine-count Sybil.** Algorand's VRF self-selection primitive is private, unforgeable, and unpredictable-until-reveal, independent of weight; setting weight = 1 per qualified node yields an exactly equal-chance lottery[9]. The 2025 IoT fair-lottery paper (full text read) implements precisely this: VRF sortition giving "equal chances of selection to every legible [sic] node, without prioritizing nodes based on any other factor than the random lot," with no TEE, no dedicated hardware, no stake[11]. But its own authors concede the gap: "Such a scenario would be feasible in a permission-less network via Sybil-attacks since our algorithm lacks explicit protection against Sybil attacks"[11]. The structural consequence is that one entity running N cheap nodes holds N tickets; the paper's own framing is modest — such an attacker "will only be able to slow down the rate of adding blocks," with reputation-based mitigation "left for future work"[11]. The 2021 TEE-free elapsed-time result ("bitcoin without proofs of work"; ePrint 2021/086, reported as INDOCRYPT 2021) is real and well-cited, but its security proof assumes honest majority over undefined "players" — machine-count Sybil is assumed away by the model's scope, not solved[10]. Two independent 2021/2025 papers each punt on the gap rather than solve it — one admits it outright[11], the other assumes it away[10]: **no published mechanism grants equal mint probability to every running node without a capital, identity, or hardware gate.** This is the design void the coin should target.

**Secondary findings.** "Proof of uptime" is an existing term but only as a staking-reward modifier inside staked systems (Avalanche)[12] — a standalone, identity-anchored uptime minting anchor does not exist in the literature searched. The nearest hardware-free node-selection work is PoVF (Xiong et al. 2025): VDF+VRF node selection where consensus nodes are chosen by the previous epoch's VDF output and VRF supplies verifiable uniform randomness — no TEE/ASIC/GPU required (4-core CPU nodes), ~4×10³ TPS claimed[70] (verified against full text in the verification pass). Avoid, per evidence: stake-weighted sortition, disk/capacity proofs, TEE-anchored fairness, identity gating, and any claim of permanent ASIC resistance.

Confidence note: family-level failure modes are multi-sourced and high confidence; the "design void" absence claim rests on one paper's explicit admission, a second paper's honest-majority assumption, and systematic absence across searches — high confidence for the searched literature, not a proof of nonexistence.

## D2 — Invitation-graph Sybil defense: sound with feedback, gameable with topology alone

**The raw invitation graph is demonstrably attackable; graph + feedback signals are the actual prior art.** SybilGuard/SybilLimit bound Sybil admission per attack edge via random walks over the honest social graph, assuming few attack edges[19] — a lineage extended by SybilInfer, SumUp, and trust-propagation methods[20][65], where SybilFence already showed that negative feedback reduces attack-edge impact[23]. Viswanath et al. (SIGCOMM 2010) showed the whole lineage degrades in strongly-community-structured networks and that **ranking is proximity-based**: all these schemes rank nodes within local communities around the trusted node higher than the rest of the network, so a Sybil cluster anchored near a trusted seed inherits the community's high rank. The paper's own measurements confirm the consequence: under targeted link placement, defense accuracy fell "significantly below 0.5" — schemes ranked Sybils *higher* than non-Sybils, admitting Sybils and blocking honest nodes (conditional on targeted links + strong community structure)[22]. Generic community detection matched or beat SybilGuard/SybilLimit, while Alvisi's SoK independently found ACL/Mislove-style detection "essentially perfect" against them[20]. A mutual-invite ring anchored to a highly-trusted node is exactly this attack vector.

**VoteTrust (IEEE TDSC 2016) is the direct prior art for invite-graph minting, and its lesson is the design constraint.** It models invitations as a *directed signed* graph — +1 accept / −1 reject — propagates votes from human-selected trust seeds, and combines voting-based Sybil detection with Sybil-community detection against colluding groups; the paper bounds Sybil attack-link counts and Sybil *community (clique) size* (theorem numbering not independently confirmed)[21]. Measured results, confirmed against an independent mirror of the paper: precision +32.9% over TrustRank on the manually-checked dataset (+50.1% at 80% recall on banned accounts); the paper's own evaluation used ~230K PKU users with 2,502 PKU Sybil accounts plus a Renren ground-truth sample of 1,000 real + 1,000 Sybil accounts[21]. The community-size bound is the formal answer to "can a clique game the graph": it holds *given* accept/reject feedback, because a mutual-accept ring produces vote patterns inconsistent with seed-trust propagation — honest users reject most invites. (Independently verified.)

**The crypto-world experiments are cautionary.** Pi Network runs invitation-only membership with referral-multiplier rewards (+25% per active referral, security circles ~20% each)[24] — and visible referral-code trading communities persist; the team's mitigation was KYC-gating bonuses, shipped (≈119K unlocked on mainnet migration) but with no retrieved evidence farming actually decreased[25]. Arcium uses invitation-based cluster membership, but as permissioned infrastructure access control, not public-currency Sybil resistance[26]. Quadratic funding's literature independently confirms the breaking pattern: coordinated clusters. Gitcoin's connection-oriented cluster matching "strengthens but does not eliminate" the attack, and Gitcoin's own 2024 analysis concedes "some sophisticated attacks still succeed" — Passport identity gating cut flagged addresses ~60% (vendor-self-reported), and their recommendation is layering, no single solution[27][28][29][30].

**The trilemma makes the trade explicit.** Platt et al. (2024) formalize permissionlessness ∧ Sybil-resistance ∧ freeness — no protocol achieves all three[40]. An invitation-only coin is a coherent, deliberate choice to sacrifice permissionlessness and buy Sybil resistance; the trilemma says the sacrifice is unavoidable, not a design mistake. Given the stated goals — invitation-only membership and hardware-agnostic fairness — "freeness" becomes *uptime*, the resource every node spends equally: the only coherent corner of the design space. (Abstract-level evidence only; full text paywalled; not independently verified within budget.)

**Privacy cost of a traceable graph is unquantified** in the retrieved literature; the nearest answer is zk-PoI, which proves membership properties in zero-knowledge against state-issued certificates — shifting the cost from graph privacy to state-trust dependence, in a non-peer-reviewed preprint[41].

**Design implication (synthesis of D2):** record accept/reject feedback (and ideally reject reasons), not just edges; derive reward weight from vote-aggregated trust, not graph level alone; run cluster detection before any even-split rule; treat identity gating (KYC/Passport-style) as a backstop layer, not the defense itself.

## D3 — Demand-indexed (demand-dynamic) emission: viable, with three hard-won constraints

**Two proven patterns exist; one famous failure mode bookends them.**

*Pattern 1 — fee-market demand signal (EIP-1559).* Works empirically for UX (wait times ~17s→~10s post-London, fees roughly stable, fork rate +3%)[31][32], but the fill-rate signal is gameable by minority-power actors: a miner proposing empty blocks to depress the base fee and then mining full blocks at the lower fee is profitably deviant with **less than 50% — even ~20–30% — of mining power**, and non-colluding miners rationally free-ride on the manipulation[33]. Roughgarden's original analysis showed incentive-compatibility only for myopic miners[34]. Worse for any fixed-rate controller: EIP-1559's constant learning rate produces "intense, chaotic oscillations in block sizes" even under *stable* demand; the fix is an AIMD (additive-increase/multiplicative-decrease) variable rate that robustly outperforms fixed-rate adjustment[37][38]. And if the demand signal spans multiple chains/domains, delayed feedback causes "delay-amplified over-correction" that shrinks the safe parameter space by up to 84.8% — Polkadot responded by enforcing conservative rates, "effectively disabling fee adaptivity"[39] (preprint; verified against the live abstract in the verification pass).

*Pattern 2 — usage-indexed minting (Pocket Network).* POKT has no fixed block reward: "the amount minted is proportional to the volume of relays served… Minting is demand-driven, not time-driven"[35]. Production since July 2020 with a Mint=Burn module (mint_ratio 0.975). Its documented gaming vector is exactly the one succinctcoin would inherit: "a malicious actor controlling both an Application and Supplier could mint unlimited inflationary tokens via fake traffic" — patched by forcing self-dealers to identify themselves (KYC) so the inflation overcharge is recouped[35]. **The demand signal must not be controllable by the reward recipient; POKT's fix was identity coupling.**

*The failure mode — price-keyed supply.* Ampleforth rebased supply to chase a price target; when price fell, holders watched balances shrink daily — a reflexive "negative rebase spiral" that "punished holders and destroyed confidence"[36]. AMPL was later delisted by Bitfinex (trading ceased 2026-03-04) — though in a batch delisting of ~19 tokens citing a listing-qualifications review, so the two facts are sourced but the causal link between them is not[36]. Keying supply to a *market* signal rather than a *usage* signal is the documented failure path. No "hoarding loop" failure mode was found for demand-indexed emission — the Ampleforth spiral (holders flee shrinking balances) is the closest reflexive-dynamics evidence.

**Absence finding that matters for the design:** no cryptocurrency adjusts its *base block subsidy* to measured on-chain demand except POKT (usage-indexed minting); EIP-1559 tunes fees, not issuance. If succinctcoin wants subsidy keyed to demand, POKT is the only production precedent found — and its anti-gaming fix was identity/KYC coupling, which is precisely where the D2 invitation graph plugs in (see cross-dimension insights).

**Constraints for a demand-dynamic emission design, in order of evidence strength:**
1. Control-loop stability: AIMD-style variable adjustment rate, never fixed-rate (high confidence: peer-reviewed + preprint, two independent groups[37][38]).
2. Identity-anchored demand oracle: the demand signal must be attributable to graph-trusted demand, not raw usage counters (high confidence for EIP-1559 gaming[33]; POKT's own documented fix[35]; the graph-coupled variant is our synthesis, not sourced).
3. Reflexivity guard: never key supply to a market price signal[36] (medium-high, two sources on the failure, one on the delisting).

## D4 — JS stack reality: the spec is buildable, with three sharp edges

**The discovery spec is supported by native libp2p capabilities.** js-libp2p is actively maintained (monorepo releases shipped the day of this research; main bundle v5.x)[42][43]. Direct dial-by-multiaddr is native, with PeerId embedded for impersonation resistance; with peer routing enabled, peers can be dialed by PeerId alone without knowing transport addresses[46]. Circuit Relay v2 is a ratified spec (stage 3A) with an official js-libp2p example: a NAT'd node takes a *reservation* from a relay, and others dial it through a relay-path multiaddr like `/ip4/…/p2p/QmRelay/p2p-circuit/p2p/QmAlice` — a plain-text string, exactly the "shareable dialable address" the spec requires; relay traffic is end-to-end encrypted but not anonymous (all participants identified by PeerId)[44][45][47]. Kademlia DHT and pubsub-based peer discovery (`@libp2p/pubsub-peer-discovery`) are first-party, and the official discovery examples explicitly invite custom discovery services ("a registry, a list, a radio beacon, you name it")[50].

**Edge 1 — the bootstrap paradox.** The libp2p community's own position is that some seeding mechanism is unavoidable for joining a *public* network: mDNS is LAN-only, rendezvous is centralized/deprecated, random-walk cannot introduce a new node[48]. And NAT makes "dialable by address" false for most home nodes[49]. Practical resolution for this spec: treat the first bootstrap as a human/pairing step (paste-the-multiaddr, which the spec already allows), use relay reservations as the fallback reachability mechanism for NAT'd nodes, and let neighbor-list sharing become the de facto bootstrap after joining. "No hardcoded bootstrap list" is achievable as "no *hardcoded* list — bootstrap is human-pairing plus gossip," not as bootstrap-from-absolute-zero on the open internet.

**Edge 2 — health ranking and neighbor lists are yours to build.** No native per-connection health/quality ranking API was found in js-libp2p (closest: Prometheus metrics plumbing, and DHT k-bucket latency heuristics — with a documented warning that naive latency-based replacement "will not be resilient to churn"[51]). Projects like Telcoin measure per-peer latency/failure at the application layer[52]. The neighbor-list sharing protocol is custom work on top of libp2p streams/pubsub — the largest genuine implementation cost in the spec. Also: if nodes act as relays, they inherit a relay server with a documented reservation-leak bug class — js-libp2p issue #2833 ("relay stops accepting new reservations after 5-10 connections"; open with no fix as of Dec 2026, labeled kind/support)[58]; community threads flagged relay v2 flakiness early[68]; and CVE-2026-77384 (reservation-refresh abort-listener leak enabling remote resource exhaustion; CVSS 7.5 — fixed in js-libp2p 4.2.9, so pin ≥4.2.9 / the 5.x line)[59]. Pin versions, monitor reservations, rate-limit them yourself.

**Edge 3 — streams don't preserve message boundaries.** A third-party benchmark (biased source, version-skewed) reports libp2p streams splitting messages ("200 sends of 65,537 bytes arrived as 201 events") and ~63s to create 100 in-process nodes, ~111 MB RSS idle per node, plus an `INBOUND_CONNECTION_THRESHOLD = 5`/sec per-IP throttle that will bite local test meshes[60][63]. Design consequence: the consensus wire format needs its own length-prefix framing, and the test harness must plan around per-IP throttling.

**Money arithmetic (big.js) is viable with discipline.** big.js v7.0.1: stable, ~2-year release cadence, 45.9M weekly downloads, zero deps[53] (the *old* `big-js` package is the one Snyk flags[55] — don't confuse them). Confirmed consensus-relevant semantics from the official API reference[54]: only `div`/`sqrt`/negative-exponent `pow` round (everything else is exact); `Big.DP`/`Big.RM` are per-constructor settings via the `Big()` factory (there is **no** `Big.clone()`, and constructors share a prototype — monkey-patching leaks across constructors); `Big.strict = true` blocks float construction and lossy `toNumber`; `c/e/s` internals are writable and lossy for −0/trailing zeros, so the canonical wire encoding should be the plain `toString()`/`toJSON()` string, with round-trip tests. BigInt-as-minor-units is the most deterministic alternative for integer amounts (MDN/V8 guidance exists; no consensus-specific guidance found)[64].

**Electron-as-node: workable, lifecycle unresolved.** The official security checklist is current and concrete (contextIsolation on by default since v12, sandboxing since v20, IPC sender validation, fuse flips, keep-current mandate)[56]; `utilityProcess` is the documented mechanism for running a persistent Node.js process inside the app isolated from the UI[57]. But no production write-up of node-in-Electron vs headless-daemon lifecycle was found; the update-restart implication (checklist #16 mandates keeping Electron current ⇒ app restarts ⇒ node restarts unless the node lives outside the app) is an inference, not a documented statement. **Recommendation: spike it before locking the architecture; design the node as a separately-restartable process from day one.**

**Test-first fit.** Property-based testing of the pure core with fast-check + Vitest is a first-party-supported pattern[61]; libp2p ships test-plans and transport-compliance suites to reuse[62]; but there is no JS mocknet equivalent to go-libp2p's, js-libp2p tracks flaky tests publicly[63], and the in-process multi-node cost data point (63s/100 nodes, biased source) suggests a subprocess-based or reduced-node-count test topology. The pure-function core (consensus rules, reward math, graph trust scoring) is exactly where red/green TDD pays off; the network layer needs contract-style tests plus a small number of real multi-node integration scenarios.

## Cross-dimension insights

**The two design ideas interlock — and the interlock is the novel part.** D1's search found no mechanism anywhere that binds mint eligibility to a non-purchasable resource; the invitation graph is the only candidate anchor the evidence surfaced. But D2's evidence shows a topology-only graph is gameable by targeted rings near trusted seeds[22] — so the anchor must be graph + signed accept/reject feedback + cluster detection[21][27]. Meanwhile D3 shows every demand signal found so far is gameable by the reward recipient (EIP-1559's fill rate[33], POKT's traffic[35]) and that POKT's fix was *identity coupling*. The graph-trust score is exactly the identity anchor POKT had to buy with KYC. **No retrieved source implements the POKT-style identity-anchored demand minting combined with VoteTrust-style invitation feedback — the succinctcoin combination is a genuine novelty gap, not a rediscovery.**

The other cross-cutting threads live in their source sections rather than being restated here: the trilemma trade (D2), the single-domain slow-demand constraint (D3), and the consensus-adjacent custom-code cost that defines the test-first surface (D4).

## Recommendations

Bound to the decision (which mechanism to build) and to the technical pack's feeds (architecture spine, brief feasibility, roadmap risk):

1. **Minting primitive: equal-weight VRF lottery, not any purchasable-resource proof.** Algorand's VRF self-selection minus stake weighting[9] is the only primitive the evidence supports for "equal chance per running node," and the 2025 IoT paper demonstrates equal-chance VRF sortition running without TEE/hardware/stake[11]. Do **not** ship it naked: the machine-count Sybil hole is admitted in [11] and assumed away — not solved — in [10]'s honest-majority, permissioned scope. Open in both. Confidence basis: high (full-text + multi-source).
2. **Eligibility anchor: invitation graph with signed accept/reject feedback + cluster detection.** Record invite accept/reject (VoteTrust pattern[21]), derive reward weight from vote-aggregated trust — not graph level alone — and run cluster detection before any even-split rule[27][30]. Level-only even-split is gameable by targeted rings[22]. Accept the permissionlessness sacrifice explicitly (trilemma[40], abstract-level evidence). Confidence basis: medium-high (one sub-claim partially unverified).
3. **Demand-indexed emission: usage-indexed, AIMD-controlled, identity-anchored.** Follow POKT's pattern (mint proportional to real served demand with a burn floor[35]); never key supply to price[36]; use an AIMD variable adjustment rate[37][38]; and gate the demand signal on graph trust so self-dealing traffic is recouped[33][35] — the graph-coupled variant is our synthesis, flagged as such. Confidence basis: high for the controller and anti-gaming constraints; the coupling is un-sourced novelty.
4. **Stack: proceed with libp2p + big.js + Vitest/fast-check; spike Electron before locking.**
   - **Native — use as-is:** dial-by-multiaddr, relay-path plain-text addresses, reservation-based NAT reachability[44]–[47]; bootstrap as human pairing + neighbor gossip, not a hardcoded list[48][49][50].
   - **Custom build:** health scoring and neighbor-list gossip as protocols[51][52]; length-prefix framing on the wire format[60].
   - **Pin and guard:** libp2p ≥ 4.2.9 / 5.x; rate-limit relay reservations[58][59].
   - **Money:** big.js in strict mode, dedicated constructor, canonical `toString()` encoding, round-trip tested[53][54]; BigInt minor-units as the deterministic fallback[64].
   - **Electron:** workable via `utilityProcess` + the security checklist, but the lifecycle/update story has no production evidence[56][57] — run a spike; design the node as a separately-restartable process regardless.
5. **Test topology: property tests on the pure core; reduced-node integration tests.** fast-check + Vitest for consensus rules, reward math, trust scoring[61]; reuse libp2p test-plans/compliance suites[62]; expect no JS mocknet — plan subprocess-based or small-topology integration scenarios and account for the 5/sec per-IP inbound throttle in local tests[60][63].

## Open questions

What the research could not answer, and what it would take:

1. **Does the ePrint 2021/086 z-test bind "player" to a node key or an identity, and does the TEE-free result extend permissionless?** The abstract says private blockchains[10]. Needed: PDF text extraction / library access to ePrint 2021/086.
2. **Exact φ stability bounds for the AIMD/fee controller.** Theorem 3.1 gives chaos-above/bounded-below thresholds; the numeric values are in a paywalled companion[38]. Needed: library access to the KCL PDF.
3. **Viswanath et al. full text** — the inversion result is confirmed from the paper's indexed text; the degradation curves and figures still deserve a full read[22]. Needed: ACM DL / library access.
4. **Platt trilemma proof details** — abstract-level only[40]; the formal paradigm's boundaries decide whether succinctcoin's design falls inside or outside the impossibility. Needed: Taylor & Francis full text.
5. **VoteTrust on modern-scale graphs** — measured on Renren (2011-era); no re-evaluation evidence found[21]. Needed: replication studies or a prototype measurement.
6. **Did Pi's KYC gating actually reduce referral farming?** Only mechanism-change evidence found[25]. Needed: Pi post-migration outcome data.
7. **Privacy cost of a traceable invitation graph** — unquantified; zk-PoI shifts the cost to state trust[41]. Needed: a ZK membership scheme evaluation, or an empirical privacy study.
8. **PoVF's practical selection fairness** — verified as hardware-free[70], but its VDF-latency dependence and any Sybil analysis were not dug into. Needed: full read of arXiv 2501.01146 §4–5.
9. **Electron node lifecycle in production** — no daemon-vs-embedded case study found[56][57]. Needed: a spike, or a production write-up search.
10. **`@libp2p/prometheus-metrics` per-connection latency exposure** — unverified[51]. Needed: package docs read or a probe experiment.
11. **JS multi-node test orchestration** — how `integration-tests` runs multi-node tests; whether any JS mocknet exists[60][63]. Needed: repo exploration / experiment.
12. **Empirical centralization of capacity chains** — Guidi et al. 2022 Filecoin findings unread; the "centralized in practice" claim stays medium[68-lead]. Needed: full read of the DICG 2022 paper.

## Source appendix

| # | Supports | Publisher | Pub date | Accessed | Confidence |
|---|---|---|---|---|---|
| [1] | RandomX ASIC resistance economic, not absolute ([x41-dsec.de](https://www.x41-dsec.de/static/reports/X41-RandomX-Audit-2019-Final-Report-Public.pdf)) | X41 D-Sec | 2019-08 | 2026-12-13 | high |
| [2] | RandomX parameter brittleness; VLIW/ASIC weaknesses ([blog.trailofbits.com](https://blog.trailofbits.com/2019-07-02/state/)) | Trail of Bits | 2019-07 | 2026-12-13 | high |
| [3] | EtHash ASIC resistance eroded; ASICs came to market ([ethereumclassic.org](https://ethereumclassic.org/mining/hardware/)) | Ethereum Classic | ongoing | 2026-12-13 | high |
| [4] | SpaceMint design, FC 2018 ([dci.mit.edu](https://www.dci.mit.edu/projects/spacemint-a-cryptocurrency-based-on-proofs-of-space)) | MIT DCI | 2018 | 2026-12-13 | high |
| [5] | SpaceMint attack taxonomy: T/M trade-offs, grinding, parallel chains ([di.ens.fr](https://www.di.ens.fr/~fuchsbau/spacemint.html)) | G. Fuchsbauer (Inria/ENS) | circa 2015–2017 | 2026-12-13 | high |
| [6] | PoET multi-certificate attacks; sequential MCA effective on patched Sawtooth ([ndss-symposium.org](https://www.ndss-symposium.org/wp-content/uploads/2022-158-paper.pdf)) | NDSS | 2022 | 2026-12-13 | high |
| [7] | PoET broken-chip problem ([usenix.org](https://www.usenix.org/system/files/conference/usenixsecurity17/sec17-zhang.pdf)) | USENIX Security (REM) | 2017 | 2026-12-13 | high |
| [8] | PoET vulnerable with Θ(log log n / log n) corrupted nodes ([springer.com](https://link.springer.com/chapter/10.1007/978-3-319-69084-1_19)) | SSS / Springer | 2017 | 2026-12-13 | high |
| [9] | Algorand sortition stake-weighted by design; VRF primitive capital-agnostic ([eprint.iacr.org](https://eprint.iacr.org/2017/454.pdf)) | IACR ePrint / MIT CSAIL | 2017 | 2026-12-13 | high |
| [10] | TEE-free elapsed-time consensus, honest majority, permissioned scope ([eprint.iacr.org](https://eprint.iacr.org/2021/086)) | IACR ePrint (reported INDOCRYPT 2021) | 2021 | 2026-12-13 | high (verified) |
| [11] | Equal-chance VRF lottery without hardware/stake; authors admit Sybil gap ([arxiv.org](https://arxiv.org/html/2503.08607v2)) | arXiv / Springer CCIS | 2025 | 2026-12-13 | high (full text) |
| [12] | "Proof of uptime" exists as staking-reward modifier only ([wisdomtree.com](https://www.wisdomtree.com/gb/strategies/crypto-education/what-is-avalanche) + 3 others) | WisdomTree / Crypto.com / Cryptoslate / Bitcoin.com News | undated | 2026-12-13 | medium |
| [13] | Filecoin mints proportional to storage power ([docs.filecoin.io](https://docs.filecoin.io/core-concepts/filecoin-virtual-machine/proofs)) | Filecoin | ongoing | 2026-12-13 | high |
| [14] | Worldcoin PoP claims ([world.org](https://world.org/blog/world/proof-of-personhood-what-it-is-why-its-needed)) | World (vendor) | undated | 2026-12-13 | medium |
| [15] | Worldcoin halted Orb verification in 3 countries ([theblock.co](https://www.theblock.co/news/business/2023-12-21-worldcoin-halts-orb-verification-india-brazil-france-268796)) | The Block | 2023-12 | 2026-12-13 | medium-high |
| [16] | Orb = lower-assurance Sybil-proofing, not an identity provider ([forrester.com](https://www.forrester.com/blogs/worldcoin-orb-identity-verification-device-faces-headwinds-in-mass-adoption/)) | Forrester | 2024 | 2026-12-13 | medium-high |
| [17] | Gridcoin = PoS base + BOINC contribution rewards ([gridcoin.us](https://gridcoin.us/wiki/)) | Gridcoin | ongoing | 2026-12-13 | medium-high |
| [18] | Proof of Luck, TEE-based PoET cousin ([eprint.iacr.org](https://eprint.iacr.org/2017/249.pdf)) | IACR ePrint | 2017 | 2026-12-13 | high |
| [19] | SybilGuard/SybilLimit random-walk bounds per attack edge ([cs.columbia.edu](https://www.cs.columbia.edu/~danr/6772/papers/sybil.pdf) + IEEE S&P) | SIGCOMM / IEEE S&P | 2006/2008 | 2026-12-13 | high (snippet-level) |
| [20] | Sybil-defense SoK; "Maginot syndrome"; ACL/Mislove detection outperforms ([oaklandsok.github.io](https://oaklandsok.github.io/papers/alvisi2013.pdf)) | IEEE S&P (Alvisi et al.) | 2013 | 2026-12-13 | medium |
| [21] | VoteTrust signed invitation graph; community-size bound; +32.9% precision ([doi.org](https://doi.org/10.1109/tdsc.2015.2410792)) | IEEE TDSC | 2016 | 2026-12-13 | high (verified) |
| [22] | Proximity-based ranking; targeted links invert defenses; community detection ≥ purpose-built ([ccr.sigcomm.org](http://ccr.sigcomm.org/online/files/p363.pdf)) | SIGCOMM (Viswanath et al.) | 2010 | 2026-12-13 | high (verified; inversion confirmed in paper text) |
| [23] | SybilFence: negative feedback reduces attack-edge impact ([arxiv.org](https://arxiv.org/html/1304.3819v1)) | arXiv | 2013 | 2026-12-13 | medium |
| [24] | Pi Network invitation-only + referral multipliers ([minepi.com](https://minepi.com/white-paper) + bybit wiki) | Pi Network / Bybit | undated | 2026-12-13 | medium-high |
| [25] | Pi KYC-gated referral bonuses shipped; code-trading market persists ([coincentral.com](https://coincentral.com/pi-network-moves-referral-rewards-to-mainnet-with-kyc-rule) + Binance Square) | CoinCentral / Binance | 2025–2026 | 2026-12-13 | medium |
| [26] | Arcium invitation-based cluster membership (permissioned) ([docs.arcium.com](https://docs.arcium.com/clusters/sybil-resistance)) | Arcium | undated | 2026-12-13 | medium |
| [27] | QF vulnerable to coordinated clusters; cluster matching strengthens not eliminates ([gitcoin.co](https://gitcoin.co/blog/leveling-the-field-how-connection-oriented-cluster-matching-strengthens-quadratic-funding)) | Gitcoin | undated | 2026-12-13 | medium |
| [28] | GG23: Passport detection; no mechanism-level silencing ([gov.gitcoin.co](https://gov.gitcoin.co/t/gg23-oss-program-quadratic-funding-results/20334)) | Gitcoin forum | 2023 | 2026-12-13 | medium |
| [29] | Passport ~60% flagged-address reduction (vendor-reported); "sophisticated attacks still succeed" ([gitcoin.co](https://gitcoin.co/research/quadratic-funding-sybil-resistance)) | Gitcoin | 2024-12 | 2026-12-13 | medium (self-reported) |
| [30] | Collusion = hidden tax on QF efficiency ([chainscorelabs.com](https://chainscorelabs.com/de/blog/public-goods-funding-and-quadratic-voting/sybil-and-collusion-resistance/the-hidden-tax-of-collusion-on-quadratic-funding-efficiency)) | Chainscore Labs | undated | 2026-12-13 | medium |
| [31] | EIP-1559 mechanics ([eips.ethereum.org](https://eips.ethereum.org/EIPS/eip-1559)) | Ethereum EIPs | 2019/2021 | 2026-12-13 | high |
| [32] | EIP-1559 empirical record (wait times, fees, fork rate, MEV) ([decentralizedthoughts.github.io](https://decentralizedthoughts.github.io/2022-03-10-eip1559/)) | Decentralized Thoughts | 2022-03 | 2026-12-13 | high |
| [33] | Empty-block base-fee suppression profitable with <50% (20–30% realistic) power ([arxiv.org](https://arxiv.org/html/2304.11478v3)) | DISC / arXiv | 2023 | 2026-12-13 | high (full text) |
| [34] | EIP-1559 incentive-compatible only for myopic miners ([timroughgarden.org](https://timroughgarden.org/papers/eip1559.pdf)) | Roughgarden | 2019/2021 | 2026-12-13 | medium-high |
| [35] | POKT usage-indexed minting; fake-traffic self-dealing fixed via KYC ([docs.pocket.network](https://docs.pocket.network/token/tokenomics)) | Pocket Network | current | 2026-12-13 | high (fetched) |
| [36] | Ampleforth negative rebase spiral; Bitfinex batch delisting (causal link between them not established) ([onchainatlas.org](https://onchainatlas.org/ampleforth/history) + Bitfinex support) | OnchainAtlas / Bitfinex | 2026 | 2026-12-13 | medium-high |
| [37] | EIP-1559 constant rate → chaotic oscillations; AIMD outperforms ([arxiv.org](https://arxiv.org/abs/2110.04753)) | IEEE Blockchain / arXiv | 2021 | 2026-12-13 | high (verified) |
| [38] | Oscillations formally chaotic under stable demand; φ thresholds (Thm 3.1) ([kclpure.kcl.ac.uk](https://kclpure.kcl.ac.uk/ws/portalfiles/portal/180741130/EIP1559.pdf)) | KCL | 2021 | 2026-12-13 | medium (theorem snippet) |
| [39] | Multi-chain delay-amplified over-correction; 84.8% safe-space erosion; Polkadot retreat ([arxiv.org](https://arxiv.org/abs/2610.23305)) | arXiv (preprint) | 2026-10 | 2026-12-13 | high (verified) |
| [40] | Sybil trilemma: permissionlessness ∧ resistance ∧ freeness ([doi.org](https://doi.org/10.1080/17445760.2024.2352740)) | Taylor & Francis (Platt et al.) | 2024-05 | 2026-12-13 | medium-high (abstract-level) |
| [41] | zk-PoI: ZK membership vs state certificates ([eprint.iacr.org](https://eprint.iacr.org/2019/546)) | IACR ePrint (preprint) | 2019 (rev. 2024) | 2026-12-13 | medium/low |
| [42] | js-libp2p actively maintained (releases 2026-12-13) ([github.com](https://github.com/libp2p/js-libp2p/releases)) | libp2p | 2026-12 | 2026-12-13 | high |
| [43] | Main libp2p bundle v5.x ([libp2p.io](https://libp2p.io/releases/2026-03-04-js-libp2p-5-0-13/)) | libp2p.io | 2026-03 | 2026-12-13 | medium |
| [44] | Circuit Relay v2 ratified spec (stage 3A r3) ([github.com](https://github.com/libp2p/specs/blob/master/relay/circuit-v2.md)) | libp2p specs | 2023-02 | 2026-12-13 | high |
| [45] | Official relay example (relay + listener + dialer) ([github.com](https://github.com/libp2p/js-libp2p-example-circuit-relay)) | libp2p | current | 2026-12-13 | high |
| [46] | Dial-by-multiaddr; dial-by-peerID with peer routing ([libp2p.io](https://libp2p.io/docs/listen-and-dial/)) | libp2p.io | 2026-01 build | 2026-12-13 | high |
| [47] | Relay reservations; relay-path multiaddrs; E2E encrypted, not anonymous ([libp2p.io](https://libp2p.io/docs/circuit-relay/)) | libp2p.io | current | 2026-12-13 | high |
| [48] | Bootstrap lists hard to avoid for public networks ([discuss.libp2p.io](https://discuss.libp2p.io/t/are-there-decentralized-alternatives-to-bootstrap-lists/417)) | libp2p Discuss | 2020-01 | 2026-12-13 | medium (snippet) |
| [49] | Behind-NAT peers not directly dialable ([discuss.libp2p.io](https://discuss.libp2p.io/t/small-group-use-case-10-peers-optimal-peer-discovery-protocol/464)) | libp2p Discuss | recent/undated | 2026-12-13 | medium |
| [50] | Official discovery examples: DHT, pubsub-peer-discovery, custom services ([github.com](https://github.com/libp2p/js-libp2p-example-discovery-mechanisms)) | libp2p | current | 2026-12-13 | high |
| [51] | No native health-ranking API; naive latency replacement not churn-resilient ([discuss.libp2p.io](https://discuss.libp2p.io/t/use-latency-while-replacing-a-peer-in-k-bucket/434)) | libp2p Discuss | undated | 2026-12-13 | medium |
| [52] | Application-layer per-peer latency measurement (Telcoin) ([github.com](https://github.com/Telcoin-Association/telcoin-network/issues/1742)) | Telcoin | current | 2026-12-13 | medium |
| [53] | big.js v7.0.1: 45.9M weekly downloads, zero deps ([npmjs.com](https://www.npmjs.com/package/big.js)) | npm | v7.0.1 | 2026-12-13 | high |
| [54] | big.js semantics: DP/RM per-constructor via Big() factory; strict mode; mutable c/e/s; toString serialization ([mikemcl.github.io](https://mikemcl.github.io/big.js/)) | big.js docs | v7.0.x | 2026-12-13 | high |
| [55] | Legacy `big-js` package is the unmaintained one ([security.snyk.io](https://security.snyk.io/package/npm/big-js)) | Snyk | current | 2026-12-13 | high |
| [56] | Electron security checklist: contextIsolation/sandbox defaults, IPC validation, fuses, keep-current ([electronjs.org](https://www.electronjs.org/docs/latest/tutorial/security)) | Electron | current (v45.7.0) | 2026-12-13 | high |
| [57] | utilityProcess: isolated Node.js child process ([electronjs.org](https://www.electronjs.org/docs/latest/api/utility-process)) | Electron | current | 2026-12-13 | medium (snippet) |
| [58] | Relay reservation-stop issue, open (kind/support) as of Dec 2026 ([github.com](https://github.com/libp2p/js-libp2p/issues/2833)) | js-libp2p | 2024-11 | 2026-12-13 | high (verified) |
| [59] | CVE-2026-77384: reservation-refresh listener leak; fixed in 4.2.9 ([cve.org](https://www.cve.org/CVERecord?id=CVE-2026-77384)) | CVE Program | 2026-08 | 2026-12-13 | high (verified) |
| [60] | Stream framing gotcha; 63s/100 nodes; 5/sec per-IP throttle ([blog.degitx.com](https://blog.degitx.com/blog/librats-vs-libp2p/)) | DEgITx (competing-vendor author) | 2026-08 | 2026-12-13 | low-medium (biased, version mismatch) |
| [61] | fast-check × Vitest property testing (first-party tutorial) ([fast-check.dev](https://fast-check.dev/docs/tutorials/setting-up-your-test-environment/property-based-testing-with-vitest/)) | fast-check | current | 2026-12-13 | high |
| [62] | libp2p test-plans + transport compliance suites ([github.com](https://github.com/libp2p/test-plans)) | libp2p | current | 2026-12-13 | medium |
| [63] | js-libp2p flaky-test list discussion ([github.com](https://github.com/libp2p/js-libp2p/discussions/3387)) | js-libp2p | current | 2026-12-13 | medium (snippet) |
| [64] | BigInt guidance: >2^53, no coercion; BigDecimal basis mention ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt) + v8.dev) | MDN / V8 | current | 2026-12-13 | medium |
| [65] | SybilInfer; detection-vs-tolerance taxonomy ([ucl.ac.uk](http://www0.cs.ucl.ac.uk/staff/G.Danezis/papers/sybilinfer.pdf) + mpi-sws.org) | UCL / MPI-SWS | 2013 | 2026-12-13 | medium (snippet) |
| [66] | Capacity miners "effectively rent out disk space" ([sciencedirect.com](https://www.sciencedirect.com/science/article/pii/S1572308926000719)) | ScienceDirect (Scharnowski et al.) | 2026 | 2026-12-13 | medium |
| [67] | Algorand deployed-security analysis ([doi.org](https://doi.org/10.1145/3576915.3623167)) | ACM CCS | 2023-11 | 2026-12-13 | medium |
| [68] | Early relay-v2 flakiness thread ([discuss.ipfs.tech](https://discuss.ipfs.tech/t/roadmap-for-circuit-relay-v2-file-transfer/14713)) | IPFS forum | undated | 2026-12-13 | low |
| [69] | Chia PoST phases; plot pooling ([docs.chia.net](https://docs.chia.net/chia-blockchain/consensus/proof-of-space-1.0/)) | Chia | current | 2026-12-13 | high |
| [70] | PoVF: VDF+VRF hardware-free node selection ([arxiv.org](https://arxiv.org/abs/2501.01146)) | arXiv (Xiong et al.) | 2025-01 | 2026-12-13 | high (verified) |

## Staleness map

Computed from the ledger (45 unique claims; 35 dated — 10 undated absence-findings excluded) against the technical pack's freshness bars (versions/compat ≤ 1–3 mo · ecosystem ≤ 6 mo · landscape ≤ 12 mo · patterns ≤ 24 mo):

- **28 claims are past their re-check date; earliest 2010-01-01.** For canonical theory papers (SybilGuard/SybilLimit 2006–08, Viswanath 2010, REM 2017, Algorand 2017, SpaceMint taxonomy), "stale" does not mean the fact expired — it means **check for successors that supersede or contradict** before leaning on them in a design doc.
- **The real re-check queue is the fast-decaying classes:** `libp2p-capability` (3-month window) — js-libp2p release state, issue #2833 status, CVE fix rollout, prometheus-metrics exposure; `money-arithmetic` (2-month) — big.js release cadence; `electron-runtime` / `testing-pattern` (6-month) — Electron defaults, Vitest/fast-check ecosystem, JS mocknet emergence.
- **Re-check dates for the next 6 months (2027-06-13 and earlier):** all `libp2p-capability` and `money-arithmetic` claims land in Jan–Mar 2027; the ecosystem classes in mid-2027. Everything else re-checks 2027-08 or later.
- This is the Refresh work order: a `refresh` run on this folder should re-verify the fast-decaying classes first and scan for new Sybil-defense / equal-chance-lottery papers (the D1 design-void claim is the one most likely to be overturned by new publication — it is an absence claim about the literature as of 2026-12).