# Deep-research brief — fair, Sybil-resistant block production

**Decision this research serves:** Which mechanism family lets an open, permissionless network allocate block production so that no actor increases their share by spawning additional nodes — without ASIC mining, without stake-weighted advantage, and implementable in JavaScript/Node by a small team?

**Audience:** protocol designers who are distributed-systems literate but have never published on consensus. Implementation constraint: JavaScript/TypeScript only, small team, code must stay readable enough that an ordinary developer can audit it.

**Depth:** deep pass — this decision is expensive to reverse. Prefer primary sources and postmortems over announcements.

---

## Research questions

Answer each numbered question separately, with findings as standalone claim sentences.

### A. Canon and state of the art

1. Produce a taxonomy of Sybil-resistance mechanisms for open networks, with an explicit **cost model per identity** for each: proof-of-work (including ASIC-resistant memory-hard variants), proof-of-stake and capital bonds, proof-of-personhood (biometric, government ID, attestation apps), web-of-trust / social-graph methods, graph-theoretic Sybil bounds (SybilGuard, SybilLimit and successors — including their fast-mixing assumptions and whether real social graphs satisfy them), resource-based limits (one-IP-one-vote, ASN/residential classification), proof-of-elapsed-time and TEE/enclave attestation, and hybrid bonded-vouching designs.
2. For each family, state what the attacker must **buy or destroy per additional identity**, and whether that cost has **economies of scale** (does 10,000 identities cost ~10,000× or much less?). Include measured figures where published: $/month VPS, electricity, capital lockup, hardware price, ID enrolment cost.
3. State-of-the-art in rotating-leader and committee-election BFT/BFT-like protocols: proposer rotation (Tendermint, QBFT), VRF sortition (Algorand, Ouroboros), and any published work on **least-recently-served / recency-weighted leader selection**. Has anyone studied weight-accrual schedulers where eligibility rises with time since last turn? What attacks are known against them — especially **dormant pre-registration** (identities registered early, kept idle to accumulate weight, then activated together)?
4. Verifiable randomness for hidden-leader protocols: VRF standardisation (ECVRF), distributed randomness beacons and threshold constructions (drand, DKG-based beacons), grinding resistance, and measured latency/complexity overhead. Is there any production-grade construction that a small team can implement without a trusted dealer or a TEE?
5. Can **lineage-disjoint weighting** — where all nodes descending from one admission root share a single weight budget ("one subtree, one share") — be shown in the literature to bound Sybil amplification? What assumptions does it need, and what published attacks exist on vouch/endorsement graphs (XChain and successors, guaranteed-correctness results under web-of-trust assumptions)?
6. Evidence on **liability-bearing delegation**: delegated staking concentration, slashing propagation up a vouching chain, pool/cartel formation outcomes in production networks. Did attaching loss to the voucher actually reduce Sybil or cartel behaviour?

### B. Implementation reality and failure history

7. Postmortems of "every node equal" attempts: Monero RandomX (measured hashrate concentration, botnet share, farm economics), CPU-minable ASIC-resistant chains and how quickly ASICs/FPGAs arrived (KawPow, Ethash history), BitMOK one-IP-one-vote and its abandonment — cause of failure documented by whom, Chia's proof-of-space-and-time farming centralisation, Worldcoin/World ID per-identity enrolment cost and throughput. One postmortem is an anecdote: require a second independent account for every "this failed" claim.
8. Vouch-graph consensus in production: **Stellar/FBA quorum slices** (how successor networks and transitive trust are handled, documented failure modes), Hyperledger Fabric/Corda membership models, Tor directory-consensus trust roots. What do these systems say about the political problem of who admits new roots and how a root is removed?
9. Consensus implementations in JavaScript/Node: documented determinism hazards (locale- and ICU-dependent string comparison and case folding, decimal-library global configuration, `Math.random` leaking into consensus paths), measured V8 throughput variance across device classes (phone vs single-board computer vs server), and what teams report 6–12 months in. Is there a JS/TypeScript consensus implementation with public load or fuzz testing, and any JMLC/Jepsen-style fault-injection work on JS distributed systems?
10. Current status and maintenance health of libp2p (js-libp2p specifically): release cadence over the last 24 months, open critical issues around NAT traversal, relay/DCUtR reliability reports, and whether teams have replaced it and why. Also: is running a long-lived network daemon inside Electron ever recommended, and what do teams say about silent auto-update causing version skew in protocol-critical code?
11. Test and specification practice for consensus where tests are written first: what do practitioners report about red/green TDD on consensus algorithms versus model checking (TLA+, Ivy, quickspec-style executable specs) and property-based testing? Which specific bugs did each class of technique catch that the other missed?
12. Reachability fairness: published measurements or operator reports on how often residential/NATed nodes are unreachable compared with datacenter nodes, eclipse-attack literature against gossip networks, and whether any chain has empirically solved "penalise the offline miner without penalising the poorly-connected one".
13. Legal and exchange posture today: how do MiCA, US securities enforcement, and major exchanges treat **invite-only or permissioned-membership** chains, and what obligations attach to a public who-invited-whom graph (GDPR on association data) or to identity-based node admission?

## Recency requirements

- Versions, compatibility, library status: within 1 month.
- Ecosystem health signals (releases, contributors, issue backlog): within 6 months.
- Landscape and state-of-the-art claims: within 12 months.
- Architecture patterns: within 2 years.
- Seminal papers have no recency bar, but check explicitly whether they were since superseded or refuted.

## Evidence rules (non-negotiable)

- Every claim is a sentence carrying **publisher, publication date, URL, and access date**. No naked numbers.
- Two independent sources required for: any claim that a mechanism or chain **failed** (at least one must be a postmortem or first-party incident account); any performance or scale number a recommendation rests on; and any empirical claim a conclusion depends on — corroboration from an independent group, not the same lab twice.
- Label every citation **peer-reviewed or preprint**. arXiv is not acceptance. Take benchmark numbers from the original paper, never from a competitor's comparison table.
- Read retrospective threads and incident reports, not launch announcements; prefer accounts with production numbers over advocacy. Before citing a pain point, check whether it has since been fixed — an old complaint against a current version is a false claim. For library health, read repository metrics **over time**, never a snapshot.
- Prefer primary sources: papers, protocol specs, source repositories, regulator publications, first-party incident write-ups. Do not let SEO crypto blogs, Medium posts, or exchange-funded research be the sole source for any claim.
- Report contrary evidence and admit gaps. Thin public data is reported **as thin**; absence of evidence is itself a finding. Never pad.

## Required output structure

1. **Findings per numbered question**, each as claim sentences with inline citations.
2. **Mechanism comparison table** — one row per family: what the attacker pays per identity · economies of scale yes/no · verifiable without TEE yes/no · production deployments · documented failure modes · JavaScript implementation cost (low/medium/high, with reason).
3. **Cost-inequality verdict**: for each family, state whether the per-identity carrying cost can plausibly exceed an honest node's expected reward share for attackers while staying below that threshold for ordinary participants — and name the numbers you used.
4. **Kill list**: mechanisms demonstrated not to work, with the evidence and the cause of death.
5. **Open problems**: what the field genuinely disagrees about today, and which labs or groups are producing the live work.
6. **Consolidated source list**, deduplicated, each with publisher, date, URL, access date.
