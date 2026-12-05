---
type: forged-idea
title: SuccinctCoin — fair block production over conserved lineage weight
status: hardened
sources:
  - .memlog.md
---

# Forged idea

## Locked decisions

- **Receipt is unconditional.** Any address can be paid; no sponsor, no membership. Membership gates block production only. This is the product's non-negotiable property.
- **Block production:** recency-weighted probabilistic draw over members. Next producer hidden until reveal. Unreachable winner triggers a redraw among the remaining members — never a demotion for a miss, because "unreachable" measures NAT type and transit links, not honesty.
- **Sybil arithmetic: conserved lineage weight.** All descendants of one root share a single budget, subdivided by grant. Adding nodes adds zero weight; amplification factor is exactly 1. Grants are non-transferable, tied to one node identity, one active grant per identity. Inviting pays nothing from issuance, ever.
- **Independent weight is created two ways only.** (1) *Endorsement*: k=5 existing lineages in ≥3 distinct trust clusters endorse a new lineage, each posting a capped slashable bond ≈ one year of that lineage's expected issuance; negligence clause — if >20% of a lineage misbehaves inside 30 days, endorsers forfeit the full bond and lose weight. (2) *Earned graduation*: sustained, broad, cross-lineage economic participation lets an honest node spin out into independence under caps, without anyone's permission.
- **Endorsement lifecycle:** expiry at 90 days with decay to zero rather than execution; revocation for cause by ⅔ of roots (equal weight per root) against public evidence plus challenge and appeal windows; descendants may migrate to new endorsers with reputation reset and cooldown; max 5 concurrent endorsements per root, making concentration visible in the graph.
- **Reputation input:** breadth of settled value across *distinct other lineages*, decayed over time. Volume is ignored on purpose — fees are trivial next to the reward stream, so volume is farmable and distinctness is not. Only edges across lineages with real history count.
- **Slashing burns** or funds an external pool. It never reassigns upward: reassignment inside a collusion pair makes punishment free.

## Rejected, with reasons

- **Proof-of-work, including ASIC-resistant variants.** Fastest device wins; contradicts equal chance outright.
- **Stake-weighted advantage and referral interest from issuance.** Capital buys share, and any scarce valuable entry right gets priced off-chain. Tried three forms (lent stake repaid with interest, transferable slices, payment-gated sponsorship); all produced the same market.
- **Public deterministic queue with forfeit-on-miss.** Publishes the next producer, turning a $30 botnet hour into permanent censorship of any chosen node.
- **Reputation from uptime or elapsed time alone.** A time-integral cannot be caught up, only started earlier — it entrenches whoever ran racks first and rewards availability that rented droplets supply cheaply.
- **Recency-weighted lottery without dormancy defense.** Register many identities, idle them to max weight, activate together. Anything accruing with time can be pre-accumulated; cap accrual and require presence.
- **Must-invite-the-recipient-to-pay.** Breaks permissionless receipt, makes the sender pay a permanent cost to confer a durable benefit on the recipient, drives users to route through professional hub nodes, and hands entry to whoever pays most off-chain. Rejected; the opposite is locked.
- **TEE/enclave attestation.** An enclave is specialised hardware whose vendor can enrol identities by the million — it reinstates exactly the gatekeeper the design exists to abolish.
- **Proof-of-personhood as the anchor.** Considered and declined: it makes individuals roots, at the price of a permanent registry operator and the exclusion of everyone without documents.
- **IP/ASN rate limiting.** Dies to VPS fleets and residential botnets.

## Weak points that survived

- **Ossification has no cryptographic fix.** Endorsers can collectively stop admitting. Social mitigations only: published admission statistics, cheap migration so any 5 willing endorsers suffice, and the participants' right to fork a competing root set.
- **Cross-lineage aggregation.** Capital can accumulate slices across many lineages. One-grant-per-identity limits it; consent of many independent endorsers gates the rest. Not fully closed.
- **Delegation-as-a-service.** "I'll run your node for a fee" is unstoppable and concentrates operated weight regardless of the rules. Bounding it requires identity, which was declined.
- **Verifiable randomness.** Seed grinding must be eliminated; VRF or a threshold beacon is required. Hardest cryptography in the design and unproven in JS.
- **Consensus in JavaScript.** Determinism hazards (locale/ICU comparison, decimal-library global config, `Math.random` leaking into consensus paths), measured V8 throughput variance across device classes, Electron auto-update causing version skew in protocol-critical code, and libp2p's need for *some* bootstrap entry point against the "no hardcoded bootstrap list" rule.
- **Simplicity vs this mechanism.** "Any developer can read it" and endorsement-graph accounting plus weighted verifiable lotteries do not coexist. Something gets cut; not yet decided what.
- **No demand story.** Nothing here names who uses this chain or why they would leave existing rails. That belongs upstream — a brief or PRFAQ before requirements are written.

## Stack constraints carried forward (not differentiators)

JavaScript only; strict red/green tests-first design; clean architecture with pure functions and functional preference; decimal money via big.js (flagged: pin global config or use integer minor units); libp2p for transport and discovery (flagged: bootstrap conflict); Electron treated as wallet shell, not node runtime (flagged unresolved).
