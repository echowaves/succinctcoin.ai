# Reconciliation: `brief-succinctcoin.md` against `forge-succinctcoin.md`

**Purpose.** Find what the brief dropped from the forge — the adversarial stress-test it is supposed to be built on. Read-only pass; nothing was edited.

**Inputs.**
- Source of truth: `_bmad-output/initiative-succinctcoin/forge-succinctcoin/forge-succinctcoin.md` (status: `hardened`; 7 locked decisions, 9 rejected mechanisms with reasons, 7 surviving weak points, 6 stack constraints).
- Under review: `_bmad-output/initiative-succinctcoin/brief-succinctcoin/brief-succinctcoin.md` (version 1.1.0, status `draft`, updated 2026-11-28).
- Corroboration only: `forge-succinctcoin/.memlog.md` (the raw stress-test log; used to confirm that dropped items were genuinely *locks*, not stray remarks — see Appendix).

**Verdict.** **23 material gaps out of 29 findings** (6 low-severity noted separately). The brief is faithful on the headline property (unconditional receipt) and on the demand question, which the forge explicitly handed to it. What it loses is almost everything that made the forge *adversarial*: the two security-critical locks that make the rotating draw survivable, the entire endorsement lifecycle, every rejected alternative with its reason, and all three structural weak points that survived the stress test. The brief argues a position; the forge argued against one.

Severity scale: **Critical** = a reader would build or fund the wrong thing; **High** = a serious objection goes unanswered on the page; **Medium** = argument weakened / risk understated; **Low** = wording drift, no decision changes.

| Section | Findings | Material (Critical/High/Medium) |
|---|---|---|
| 1. Locked decisions omitted or misstated | 9 | 7 |
| 2. Rejected mechanisms missing | 8 | 7 |
| 3. Surviving weak points never acknowledged | 5 | 5 |
| 4. Contradictions / unsupported assertions | 7 | 4 |
| **Total** | **29** | **23** |

---

## 1. Locked decisions the brief omits or misstates

### G-01 · The producer is hidden until reveal — **gone**. `Critical`
Forge, locked: *"Next producer hidden until reveal."* It also rejected the opposite design precisely because publishing it enables targeted censorship (see R-01).

Brief (line 61), the whole mechanism as written: *"Members take turns by a recency-weighted draw: the longer it has been since you produced, the better your odds. Being briefly unreachable costs you a turn's wait, never your standing."*

Nothing anywhere in the brief says the winner is concealed before reveal, or that hiding requires commit-reveal rounds. This is not a detail: it is what makes "unreachable triggers a redraw" a defense rather than a target painted in advance. Its absence is also what lets Success criterion 4 contradict the design (C-01). A reader of the brief would design a public schedule and believe they had implemented the locked mechanism.

### G-02 · The endorsement lifecycle — **entirely absent**. `Critical`
Forge, locked: expiry at 90 days with decay to zero rather than execution; revocation for cause by ⅔ of roots (equal weight per root) against public evidence plus challenge and appeal windows; descendants may migrate to new endorsers with reputation reset and cooldown; max 5 concurrent endorsements per root, *"making concentration visible in the graph."*

Brief: none of it. The word "endorse" appears once (line 63), as a one-clause origin story for independence. No expiry, no revocation, no appeal, no migration path, no per-root cap.

Why it matters: this lifecycle *is* the design's only answer to the failure the brief itself says scared it most — *"the endorsement layer is precisely where both recorded failures occurred"* (Stellar, 83.9% affiliated validators). The brief states the fear and deletes the mitigation, then hands the problem to architecture as an open item (brief item 8) without noting that a mitigating design already exists on the record. It also removes every observable signal (max-5-per-root, published admission stats) that the brief's own concentration metrics would need.

### G-03 · Endorsement economics reduced to "put capital at risk". `High`
Forge, locked: k=5 existing lineages in ≥3 distinct trust clusters; each posts a **capped slashable bond ≈ one year of that lineage's expected issuance**; negligence clause — if >20% of a lineage misbehaves inside 30 days, endorsers forfeit the full bond **and lose weight**.

Brief (line 63): *"being endorsed by established members who put capital at risk on your behaviour."*

Dropped: the quorum and cluster spread (the part that stops one cartel endorsing itself), the bond sizing (which sets whether vouching is rational at all), and the negligence clause — which is the actual incentive, because without it an endorser's downside is bounded by a deposit they can treat as a fee. The forge capped liability per endorsement deliberately *"so honest vouching stays rational"*; the brief keeps only the soundbite.

### G-04 · One active grant per node identity — **missing**. `High`
Forge, locked: *"Grants are non-transferable, tied to one node identity, one active grant per identity."*

Brief (line 62): *"grants cannot be sold or transferred and nobody is paid in new coins for inviting."* Non-transferability survives; the one-grant-per-identity cap does not. That cap is the specific device that limits cross-lineage aggregation (W-02), and the brief's Success criteria measure sybil uplift without ever stating the rule being tested.

### G-05 · Slashing: burns or funds an external pool, never reassigns upward — **missing**. `Medium`
Forge, locked: *"Slashing burns or funds an external pool. It never reassigns upward: reassignment inside a collusion pair makes punishment free."*

Brief: no slashing model at all; only the implied "capital at risk". A reader who reaches the mechanics will do the obvious thing — return a misbehaving child's slice to its inviter — which is exactly the free-punishment collusion loop the forge closed. The brief also loses "queue position resets on re-rooting", so migration looks free.

### G-06 · Reputation inputs, and why volume is deliberately ignored — **missing**. `Medium`
Forge, locked: breadth of settled value across *distinct other lineages*, decayed over time; *"Volume is ignored on purpose — fees are trivial next to the reward stream, so volume is farmable and distinctness is not."* Only edges across lineages with real history count.

Brief (line 63): *"being a broad and honest economic counterparty to many unrelated members."* "Broad" survives; decay, the real-history requirement, and above all the anti-wash-trading rationale do not. That rationale is load-bearing for this brief specifically: its named audience is the population that took 87% of one airdrop through 11,204 wallets and sold 73% within a day. They will farm volume on day one, and the brief contains no line explaining why that fails.

### G-07 · Redraw-on-unreachable is used but never defined. `Medium`
Forge, locked: *"Unreachable winner triggers a redraw among the remaining members — never a demotion for a miss, because 'unreachable' measures NAT type and transit links, not honesty."*

Brief: Solution (line 61) says only *"Being briefly unreachable costs you a turn's wait"*; the redraw appears undefined in Success criteria (line 102): *"redraw-on-unreachable means the attacker gains nothing measurable."* A metric that depends on an undesigned mechanism, described as though settled. The forge's reason — unreachability measures NAT topology, not honesty — does surface once, softened into line 101's *"so NATed and home-line nodes are not quietly filtered out of the draw by their reachability"*, but never as a design rationale.

### G-08 · "Two ways only" became an either/or example; independence softened. `Low`
Forge: independent weight is created **two ways only**. Brief (line 63): *"comes either from … or, over years, from …"* — the exclusivity that closes third routes is gone, and earned graduation loses *"without anyone's permission"*, the property that distinguishes it from patronage.

### G-09 · Amplification factor exactly 1 recast as a ±5% tolerance. `Low`
Forge: *"Adding nodes adds zero weight; amplification factor is exactly 1."* Brief (line 100): *"a lineage running ten nodes produces no more than **5%** above an identical single-node lineage."* A structural invariant became an empirical band. Defensible as a test, but it silently permits a 5% purchasable edge that the forge defined as impossible; worth one sentence saying which reading is meant.

---

## 2. Rejected mechanisms with reasons — what the brief loses

The brief's differentiation table lists five external alternatives (PoW, PoS, consortium, L2, doing nothing). It contains **no record of a single mechanism this design considered and refused**, or why. That is the difference between "we chose this" and "this is the only thing that survived". Each omission below weakens the argument; most weaken it in front of exactly the reader the brief says it wants to convince ("the first objection a serious reader raises").

### R-01 · Public deterministic queue with forfeit-on-miss. `High` — missing
Forge: *"Publishes the next producer, turning a $30 botnet hour into permanent censorship of any chosen node."* Absent from the brief, which never explains why turns are drawn secretly or why a missed turn costs nothing. Combined with G-01/C-01, the brief currently reads as if a published schedule were acceptable.

### R-02 · Recency-weighted lottery **without dormancy defense**. `Critical` — missing
Forge: *"Register many identities, idle them to max weight, activate together. Anything accruing with time can be pre-accumulated; cap accrual and require presence."*

The brief's headline mechanism *is* a recency-weighted draw (line 61), presented with no dormancy defense, no accrual cap, no liveness/presence requirement. Its anti-sybil metrics count nodes within a lineage (line 100) — they do not touch pre-accumulated idle weight across identities. So the single attack the forge flagged for this exact mechanism, against this exact audience of professional multi-wallet operators, is unmentioned and unmeasured. This is the most dangerous silence in the document.

### R-03 · Reputation from uptime or elapsed time alone. `High` — missing
Forge: *"A time-integral cannot be caught up, only started earlier — it entrenches whoever ran racks first and rewards availability that rented droplets supply cheaply."*

The brief's draw is a function of elapsed time since last production. Without R-03 on the page, nothing distinguishes it from the entrenchment mechanism the forge rejected, and nothing answers the obvious question: what stops whoever installs first from holding permanent recency advantage? — which is fatal to a brief whose selling point is entry for people arriving *now*, in Q4 2026.

### R-04 · Must-invite-the-recipient-to-pay. `Medium` — missing
Forge rejected it with four reasons: breaks permissionless receipt; makes the sender pay a permanent cost to confer a durable benefit on the recipient; drives users to route through professional hub nodes; hands entry to whoever pays most off-chain. *"Rejected; the opposite is locked."*

The brief asserts unconditional receipt but never mentions that the invite-gated alternative was tried and killed. Its audience lives in referral economies (Grass seasons, invite boosts), so "where's the invite bonus?" is their first question, and the brief has no answer on record — only line 62's flat "nobody is paid in new coins for inviting".

### R-05 · Stake-weighted advantage and referral interest from issuance — three forms. `High` — missing
Forge: *"Tried three forms (lent stake repaid with interest, transferable slices, payment-gated sponsorship); all produced the same market"*, because *"any scarce valuable entry right gets priced off-chain."*

This is the forge's most repeatable finding — a fourth variant also re-produced the market. The brief keeps only the conclusion in sanitised form (line 62: grants non-transferable; line 75 table: "more capital buys no additional production share"). Its own design creates exactly such a scarce entry right (grants, and endorsement bonds ≈ one year of issuance), so without R-05 the brief has no answer to "who gets the first grants, and what will they sell them for off-chain?" The three named forms are also the best available evidence that this failure is structural rather than a matter of parameter choice.

### R-06 · TEE/enclave attestation. `Medium` — missing
Forge: *"An enclave is specialised hardware whose vendor can enrol identities by the million — it reinstates exactly the gatekeeper the design exists to abolish."*

The brief's segment is precisely the population that trusts attested boxes (Helium hotspots, GEODNET stations), and "why not just attest the device?" is the cheapest objection in the file. Gone.

### R-07 · IP/ASN rate limiting. `Low` — missing
Forge: *"Dies to VPS fleets and residential botnets."* Minor, but the brief introduces a residential-vs-datacenter fairness metric (line 101) while dropping the reason network-class inference cannot be trusted as a control — i.e. it keeps a metric built on the thing the forge said is unmeasurable reliably.

### R-08 · Proof-of-personhood: question reopened, reasons deleted. `Medium`
Forge: *"Considered and declined: it makes individuals roots, at the price of a permanent registry operator and the exclusion of everyone without documents."*

Brief item 5 asks: *"Is the proof-of-personhood refusal permanent, given it is the only known way to make **individuals** rather than institutions the roots of independence?"* It reproduces the strongest half of the case for PoP and none of the recorded answer. As written, the question is unanswerable by anyone reading only this brief — and note the brief's own secondary segment ("recipients whom banks or custodial rails refuse") is exactly who "exclusion of everyone without documents" would harm.

---

## 3. Surviving weak points the brief never acknowledges anywhere

The forge closed with seven weak points explicitly labelled as still open. The brief picks up two, and demotes both (W-04, W-05). It never mentions the other three — which are the *social* failure modes, i.e. the ones the brief's own graveyard section says have actually happened before.

### W-01 · Ossification has no cryptographic fix. `Critical` — never mentioned
Forge: *"Endorsers can collectively stop admitting. Social mitigations only: published admission statistics, cheap migration so any 5 willing endorsers suffice, and the participants' right to fork a competing root set."*

The word does not appear in the brief. This is the failure mode most likely to be raised by anyone who has watched a validator set mature, and it is the direct successor to the Stellar evidence the brief cites at length. The brief therefore: (a) never states the risk; (b) never lists the mitigations (all of which are cheap and publishable — admission statistics, migration cost, per-root endorsement caps) that its Success criteria could measure today; (c) drops *"the right to fork a competing root set"*, the last-resort answer, even though the brief's Scope already contemplates a *"published genesis member set"* that a fork would compete with.

### W-02 · Cross-lineage aggregation is not fully closed. `High` — never mentioned
Forge: *"Capital can accumulate slices across many lineages. One-grant-per-identity limits it; consent of many independent endorsers gates the rest. **Not fully closed.**"*

The brief asserts the opposite register (line 62: *"Running more machines buys nothing"*) and its metrics only test within-lineage node count. The residual hole — one operator accumulating slices across lineages, which is what capital actually does — gets no acknowledgement and no measurement. Note the brief's stop-number ("Sybil uplift exceeds 2×") would not fire on it if each lineage stays compliant-looking.

### W-03 · Delegation-as-a-service. `Critical` — never mentioned
Forge: *"'I'll run your node for a fee' is unstoppable and concentrates operated weight regardless of the rules. Bounding it requires identity, which was declined."*

For this brief's named segment this is not an edge case, it is the business model already in front of them: people who rent out idle capacity for a fee, with operators who already farm at 11,204-wallet scale. One professional operator running 100 community nodes satisfies the brief's *"at least 100 operators"* success metric (line 103) while destroying the equality claim the metric is supposed to demonstrate — and the forge recorded that no rule in this design prevents it. The brief never says so, not even as a caveat on its own metric.

### W-04 · Verifiable randomness: severity demoted. `Medium`
Forge: *"Seed grinding must be eliminated; VRF or a threshold beacon is required. **Hardest cryptography in the design and unproven in JS.**"*

Brief (line 110): listed first among five things *"Deliberately left out of v1, each unresolved in the forge: which verifiable-randomness construction replaces seed grinding"*. The open choice survives; the severity does not. An unsolved cryptographic requirement in the mechanism's core is presented as a deferred nicety beside formatting decisions about decimal libraries. If seed grinding survives into the testnet, every concentration metric in the brief is measurable and meaningless — producers can bias the draw toward their own lineages and the metrics would show only the resulting inequality, not its cause.

### W-05 · Consensus in JavaScript: specifics dropped. `High`
Forge enumerated: determinism hazards (locale/ICU comparison, decimal-library global config, `Math.random` leaking into consensus paths); measured V8 throughput variance across device classes; Electron auto-update causing version skew in protocol-critical code; libp2p needing *some* bootstrap entry point against the "no hardcoded bootstrap list" rule.

Brief (line 110) keeps three bare topic labels (runtime/Electron, decimal library vs integer minor units, bootstrap peer list). All four determinism hazards are gone, along with Electron auto-update as a fork-risk (silent uncoordinated version skew in consensus-critical code), and V8 throughput variance across device classes — the very measurement that justifies the whole project's premise. The brief commits to *"ordinary hardware"* and to a ±20% residential fairness band while dropping the recorded evidence that ordinary devices differ by orders of magnitude, which is what made "equal chance per node" hard in the first place.

---

## 4. Things the brief asserts that the forge contradicts (or cannot support)

### C-01 · *"denial-of-service against a producer's known address"* — `High`
Brief Success criterion 4 (line 102) presumes the next producer is **known**, then concludes *"redraw-on-unreachable means the attacker gains nothing measurable."* The forge locked "next producer hidden until reveal" and rejected the public-schedule alternative because publishing it turns a $30 botnet hour into permanent targeted censorship — a threat a redraw does not remove, since the victim can be identified before it is asked to produce. The brief's own acceptance test is written against the rejected design.

### C-02 · Absolute "cannot be multiplied" vs three recorded open holes — `High`
Brief (line 26): *"Membership in block production costs nothing to enter and cannot be multiplied at will"*; (line 62) *"Running more machines buys nothing."* The forge never claims closure: cross-lineage aggregation is *"Not fully closed"*, delegation-as-a-service is *"unstoppable"*, ossification has *"no cryptographic fix"*. "At will" is the only surviving hedge, and it sits in the executive summary alone — by Solution time the guarantee is flat. Later hedging ("Neither answer has been tested in production") helps but does not restore the named holes; a reader cannot tell *which* way multiplication might still happen.

### C-03 · *"on a chain whose money does not collapse"* — `Medium`
Brief (line 79), flagged as its own highest-risk claim, bundles two things: sybil-resistant production share **and** token value that holds. The forge addresses only the first; it records nothing about monetary policy, issuance curve, fee burn, or anything else that would make "does not collapse" a design property rather than a hope — and the brief's own Problem section is full of tokens down 98–99.95% without ever connecting that to a mechanism here. The claim as written has no support in the source of truth it was built from, and it is doing real work: it is what makes the segment's exit plausible ("whose value does not evaporate", Who it serves).

### C-04 · *"cut by a company"* — `Low`
Brief (line 28): production share cannot be *"multiplied, bought, or cut by a company"*. Nothing locked in the forge prevents a founding entity from changing issuance or parameters; and the forge's ossification weak point says a fixed set of endorsers *can* collectively control admission — i.e. some group does hold that power. "Cut by a company" implies a governance guarantee that was never designed.

### C-05 · *"no account"* to receive — `Low`
Brief (line 26) says receipt needs *"no account, no sponsor, no permission"*; the forge's lock is *"Any address can be paid; no sponsor, no membership."* Receiving still requires an address, and the brief's own Solution bullet correctly says "any address". Minor, but "no account" invites a support question about key custody that neither document answers.

### C-06 · *"over years"* for earned graduation — `Low`
Brief (line 63) invents a horizon. The forge says only "sustained … participation … under caps", and elsewhere the mechanism's timing parameters are specified in days (90-day endorsement expiry, 30-day negligence window). "Over years" is unsourced specificity that a founder may later treat as commitment; it also makes graduation sound unreachable to an audience whose patience ran out at $10/month.

### C-07 · *"Answered"* / *"accepted 2026-11-28"* where the forge says unstarted — `Medium`
The forge's last open item is blunt: *"**No demand story.** Nothing here names who uses this chain or why they would leave existing rails. That belongs upstream — a brief or PRFAQ before requirements are written."* The brief marks segment and why-now *"Answered"*, then concedes (correctly, in its own voice) that evidence is trade-press only, that no first-hand account exists, and that the numbers were accepted "in a single word". The self-flagging in items 3, 4 and 8 is genuinely good — but the header words "Answered" and "accepted" contradict it, and the *segment* is inferred from Discord member counts plus delisting dates, not from anyone in it. The forge's framing ("nothing names who uses this chain") was closer to the truth than the brief's status labels.

---

## 5. Tone: whose voice is this?

**Mostly the same person; sanded at the edges where the riskiest admissions live.** The brief keeps real bite in several places — *"One correction, because an informed reader will raise it"*, *"The graveyard, stated plainly because it is the first objection a serious reader raises"*, *"'73% sold within a day' says these operators are mercenary"*, *"an ask would be invented"*. It still hedges honestly and still numbers its claims. This is not marketing copy by accident; `[ASSUMPTION]` tags and stop-numbers survive.

But the forge's habit of naming a failure at full strength, then stating what remains open, degrades into topic labels and status labels in exactly the places where the forge was most blunt. Concrete examples:

1. **The clearest sanding.** Forge: *"**Simplicity vs this mechanism.** 'Any developer can read it' and endorsement-graph accounting plus weighted verifiable lotteries do not coexist. **Something gets cut; not yet decided what.**"* → Brief (line 110): *"how much of this an 'ordinary developer can read', which the chosen mechanism currently contradicts."* A forced choice ("something gets cut") becomes a bullet in a list of deferred items — and elsewhere the brief keeps selling readability to a secondary segment (*"hobbyist auditors who want a chain they can read end to end"*), which the forge said cannot coexist with the chosen mechanism.
2. **Severity sanded.** Forge: *"Hardest cryptography in the design and unproven in JS."* → Brief: *"Deliberately left out of v1, each unresolved in the forge: which verifiable-randomness construction replaces seed grinding"*. "Unsolvable-so-far core requirement" becomes "we'll decide later".
3. **Honesty sanded into certainty.** Forge: *"Not fully closed."* → Brief: *"Running more machines buys nothing"* (line 62), tagged `[LOCKED.]`. The hedge is deleted and the lock tag borrows the forge's authority for a stronger claim than the forge made.
4. **New pitch voice the forge never used.** *"SuccinctCoin offers them the one thing none of those networks give"*, and *"an ordinary computer, honestly run, has a real and non-purchasable chance to earn from the network."* The forge's equivalent line is: *"Nothing here names who uses this chain or why they would leave existing rails."* Same document family, opposite confidence.
5. **Deletion as sanding.** The largest tonal loss is not wording but absence: nine rejected mechanisms with reasons and three surviving weak points vanish, so the brief reads like someone who has not yet been argued with — while the forge reads like someone who just was.

---

## 6. What the brief got right (so this list isn't mistaken for a rejection)

- Unconditional receipt is carried faithfully and marked locked; it appears in the summary, the Solution, and the differentiation table.
- The demand question the forge explicitly handed upstream is genuinely engaged: "fairness alone is not the differentiator", the narrower/harder restatement, and `[ASSUMPTION: fairness of reward allocation is a purchase reason rather than a designer's preference]` are all in the forge's spirit.
- It adds what the forge lacked and says it should have: measured capture baselines, a named segment sized from public data, falsifiable success criteria with a stop-number, and honest disclosure that acceptance was bundled (item 8). Those are additions, not drift.
- Item 8 ("Carried into architecture") correctly identifies endorsement/voting-power capture as the load-bearing risk — it just stops short of naming the three specific open holes the forge already recorded.

## Appendix — corroborated in `forge-succinctcoin/.memlog.md`

Used only to confirm these were decisions, not musings; not counted in the 23.
- `(lock) Receipt of funds must never require membership … membership is required only to produce blocks.` → confirms C-05's wording drift is against a lock.
- `(lock) Anchor 1+3 adopted. Independent lineage weight is created two ways only: endorsement by k=5 existing lineages in at least 3 distinct clusters, each posting a capped slashable bond of about one year of that lineage's expected issuance with a negligence clause (20% … inside 30 days forfeits the full bond and cuts endorser weight)` → confirms G-03/G-08 omissions are against locks.
- `(direction) … grants are non-transferable and tied to one node identity with exactly one active grant; slashing burns rather than reassigns; queue position resets on re-rooting.` → confirms G-04, G-05 (plus the reset-on-re-rooting rule, also absent from the brief).
- `(crack) Ossification has no cryptographic fix: incumbents can simply stop endorsing and the network becomes hereditary.` → confirms W-01.

Two further items appear **only** in the memlog and are also absent from both summaries — worth surfacing before architecture, not counted above:
- **Hidden-leader trilemma:** *"Hidden leader, fast finality and simple code cannot all hold: hiding requires commit-reveal or extra consensus rounds (latency), and any deterministic liveness fallback republishes the schedule."* This directly constrains G-01/C-01 and the brief's simplicity selling point.
- **Nearest design family missing from the differentiation table:** the memlog compares the draw to PoET (*"Real improvement over PoET: because the order is recorded on-chain rather than claimed locally, 'did this node really wait' needs no trusted enclave"*). The brief's alternatives table lists PoW, PoS, consortium and L2 but omits elapsed-time/lottery chains (PoET-style, e.g. Chia) — the closest technical relatives of the chosen mechanism, and the ones an informed reader will name first.

## Suggested resolution order (no edits made)

1. Restore G-01 + R-01 and rewrite Success criterion 4 against a hidden-until-reveal draw (C-01 disappears with them).
2. Add the dormancy/pre-accumulation defense and a liveness/presence requirement to Solution, plus a metric for it (R-02, R-03), and name delegation-as-a-service as unmeasurable-but-real next to the "100 operators" target (W-03).
3. Restore the endorsement lifecycle and admission-statistics/migration/fork mitigations as design content, not architecture homework; state ossification and cross-lineage aggregation as open risks in Scope or Open questions (G-02, G-03, G-04, W-01, W-02).
4. Add a short "Rejected, with reasons" section carrying R-04, R-05, R-06, R-08 — four paragraphs, and the strongest anti-objection armoury in the document.
5. Restore severity language for verifiable randomness and consensus-in-JS (W-04, W-05), and restate C-02/C-03's guarantees with their named limits.
