# Attack model: does conserved lineage weight resist capture?

Internal half of the open-question-8 probe. Written 2026-12-04, before the two evidence digests landed, so it contains no external figures — only the mechanism as locked in `../forge-succinctcoin/forge-succinctcoin.md` and `../brief-succinctcoin/brief-succinctcoin.md`, attacked.

**The property under test.** Conserved lineage weight: one lineage root holds one share budget; descendants subdivide it, never multiply it. Measured as amplification factor = (production share of a subtree) / (share of its root). Claimed value: 1 for any number of nodes. **Status: unproven in production — the highest-risk claim in this project.**

## Where security actually lives now

With proof-of-presence withdrawn and hardware ruled out as an anchor, the whole budget sits on one question: **how expensive is it to obtain a lineage root?** Every node under an existing root is worth at most that root's share, so Sybil nodes are pointless — but roots are not subdivided. Capture is therefore root acquisition, and nothing else. Two consequences follow immediately, and neither is currently measured anywhere in the brief:

1. The security metric is the **Nakamoto coefficient of roots**, not of blocks. Block-share caps (5% per lineage, top-3 under 20%) can be satisfied while a single party controls a majority of *roots*, each individually small.
2. Revocation is a share-transfer vector. Lock 6 says slashing never reassigns weight upward; it says nothing about revocation. If a revoked lineage's share flows to the remaining producers, then a cartel that can revoke can *buy share with votes*, which is exactly the transfer lock 6 exists to forbid. **Gap: state explicitly that a revoked lineage's issuance is burned or redistributed only by dilution, never concentrated on the revokers.**

## Attack routes, ranked by how little they cost

**A1 — Buy roots (the main attack).** Cost per root = bond ≈ one year of expected issuance for one producer. To hold fraction *f* of production an attacker needs ~*f·N* roots, so capital at risk ≈ *f × I*, where *I* is annual issuance. Because the bond is refundable and only slashed on misbehaviour, the real cost is not the principal but the **float**: roughly *r × f × I* per year at funding rate *r*. At *r* = 8% and a modest issuance budget this is not obviously prohibitive — it is a carrying cost, not a wall. Purchase-invariance therefore holds only in the sense that honest members post the same bond; it does **not** hold in the sense of being free to enter.

> **Crack worth naming plainly:** the endorsement bond is itself a capital gate. It contradicts "joining costs no money" just as surely as the open-question-10 deposit does, and refundability does not help an operator with no savings — they cannot float it either. If someone else posts it for them, patronage returns in the feudal form the forge already killed (a patron's bloc is a kill switch). This has to be resolved on paper before requirements: either the bond is small enough to float from a consumer budget, or independence-by-endorsement is not the low-capital path the brief claims.

**A2 — Collude the endorsers.** Roothood needs *k* = 5 endorsements across ≥3 clusters plus max 5 concurrent endorsements per root. The concurrency cap rate-limits minting (a corrupt cartel of *R* roots can hold at most 5*R* candidates live), which is a genuine defence worth keeping. But it does not bound the steady state: slots recycle, so a cartel's root count grows without limit — only its *speed* is capped.

**A3 — Fake the clusters.** The ≥3-cluster requirement is the only thing standing between 5 colluding roots and unlimited minting, so **the cluster definition is load-bearing and currently undefined.** If a cluster means network reachability class (IP block, ASN, region), faking three costs a handful of VPS bills per month — trivially cheaper than one bond. Note this does not resurrect the killed IP/ASN *rate* limits: here diversity is an admission predicate, not a throttle. It still needs a definition that is expensive to duplicate, and none has been proposed.

**A4 — Graduation is the loophole.** Conserved weight holds for invitation-grown descendants. The alternative path to roothood — earned graduation from broad, decayed cross-lineage participation — deliberately creates an *unsquashed* new root, so its amplification factor is not 1 by construction. If a party can run *N* nodes participating across many lineages and graduate them, it obtains *N* full budgets: amplification *N*. Graduation must therefore cost at least as much as endorsement, or it becomes the cheap capture route and the conservation invariant is decorative. Worse, "broad decayed participation" is an uptime-and-time integral — a mechanism the forge already killed for entrenching early adopters. **The graduation path is currently both unsafe and partly re-killed-by-precedent.**

**A5 — Vote with your root count.** Two-thirds-of-roots revocation means one-third of roots vetoes every purge, and a majority-plus can purge honest lineages and (per the gap above) possibly inherit their share. Root concentration converts directly into membership control, so concentration measurement must include roots.

**A6 — Outlast the honest members.** Roots expire on a 90-day decay clock; recency accrual is capped to stop dormancy farming. Both defences protect against idle Sybils but leave an asymmetry: a professional cartel stays active indefinitely by construction, while low-capital operators churn. Over years this drifts toward the ossification the brief already lists as a surviving weak point — not through cheating, simply through endurance.

**A7 — Delegation-as-a-service.** A single operator running nodes for many lineages concentrates *operation* even when share stays distributed: one key compromise, one auto-update, one outage takes down an arbitrary slice of production. It also hands one party the fleet that makes A4 cheap. Recorded as unstoppable in the forge; it needs to be a named design target (isolation of operator blast radius), not just an acknowledged residual.

## What would falsify the design

- **F1 Root cost.** If measured carrying cost per additional root is far below one producer-year of issuance, or if roots can be minted by fewer than *k* genuinely independent parties, purchase-invariance fails and the anchor changes.
- **F2 Amplification.** Simulate a subtree of *n* maximally active nodes under one root: production share must not exceed the root's budget as *n* grows. Any upward drift at realistic *n* kills the invariant.
- **F3 Graduation rate bound.** Bound how many new roots *N* sybil nodes can graduate in time *T*, and require that number to be no larger than what endorsement of equal cost could produce. If graduation is cheaper, delete it or gate it behind endorsement.
- **F4 Revocation gain.** With φ of roots colluding, show that purging an honest lineage yields the cartel no share gain (burn or uniform dilution). Must hold at φ = 0.34 and φ = 0.67.

## What this probe must produce before Sofia writes requirements

1. A definition of *cluster* that is expensive to duplicate, or an admission rule that does not depend on one.
2. A graduation path that cannot be farmed — or its removal, leaving endorsement alone (which pushes the capital-gate problem in A1 back into view).
3. A revocation rule that transfers no share.
4. Concentration criteria stated over **roots** as well as blocks, with a stop-number.

Evidence from deployed delegated and vouching systems is being gathered in `digest-delegated-election-capture.md` and `digest-vouching-graph-sybil.md`; the synthesis will judge each route above against what those systems actually measured.
