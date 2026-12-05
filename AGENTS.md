# Agent instructions

<!-- bmad:context -->
<!-- Verified 2026-12-05 against 24ed361. Managed by bmad-project-context; edits inside this block are replaced on refresh. Keep anything you want preserved outside the markers. -->

## succinctcoin.ai

A JavaScript-native cryptocurrency whose differentiator is that block production cannot be bought with hardware or capital ("purchase-invariance"). Design phase — no source code yet. Stack decisions locked: JavaScript, Electron + React UI, big.js for money, libp2p for networking, clean architecture with pure functions. Design rationale and locked mechanism live in `_bmad-output/initiative-succinctcoin/` — read `forge-succinctcoin/forge-succinctcoin.md` before changing any mechanism.

## Where things are

- Locked design decisions and kill list: `_bmad-output/initiative-succinctcoin/forge-succinctcoin/forge-succinctcoin.md`
- Live product brief (`status: draft`): `_bmad-output/initiative-succinctcoin/brief-succinctcoin/brief-succinctcoin.md`
- Research digests (emission, capture resistance, hardware-neutral anchors): `_bmad-output/initiative-succinctcoin/research-*/`

## Running and verifying

- TODO (no code yet): test runner Vitest, strict red/green TDD — tests first, then implementation. Verify on first refresh after code exists.
- Run BMad scripts with `uv run` from the repo root, e.g. `uv run _bmad/scripts/memlog.py append …`; plain `python3` fails (missing `yaml` module).

## Known pitfalls

- Never set `big.js` global decimal/config values at runtime — consensus-critical numeric behavior must be identical on every node.
- `uv run _bmad/scripts/knowledge.py --content` output exceeds inline tool limits; redirect to a temp file and grep it, do not print it directly.

<!-- /bmad:context -->