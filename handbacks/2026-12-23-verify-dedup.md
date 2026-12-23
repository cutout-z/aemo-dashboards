---
project: AEMO Dashboards
agent: antigravity
branch: verify-dedup
pr: cutout-z/aemo-dashboards#14
status: landed on main (fd72012); To-Do c57cac7a884490cb2 closed
closes:
  - c57cac7a884490cb2
noticed: []
outstanding: []
---

# Handback: deduplicate `AGENTS.md` § Verify

## What changed

- Removed the redundant manual verification paragraph under `AGENTS.md` § Verify (`efab300`, squashed onto `main` as `fd72012f970ede768bea3e6f265fa2187b089818` via PR #14), leaving the `docs/verify.md` verify-recipe pointer as the single verification procedure so it cannot drift.
- Condition touched: **Publishing** (`main` deploys GitHub Pages; landed through `land` with a full adversary review verdict on record).

## Evidence

- Verified line-by-line that `docs/verify.md` covers every check from the removed manual paragraph (serving under `/aemo-dashboards/`, each dashboard loading the checkout's `nav.js`, 1440 px and 375 px dark and light, current-page highlight, sidebar non-overlap, chart width, phone drawer open/Escape/backdrop close, no console errors).
- Repo gate: `python3 -m pytest -q -rfEs -p no:cacheprovider tests` exited 0 (`11 passed in 3.40s`); `land` re-ran the gate on `05edf70+efab300` and passed. `nav.js` and `index.html` were unchanged, so `scripts/verify.py` was not required.
- Adversary change review (full size, `gemini-4-carbon-high` fallback because `claude-opus-5-5-high` hit third-party quota, round 1 on `efab300`): `Verdict: pass` (0 H, 0 M, 2 L; L1 confirmed `check_stamps.py` ok and 0 public-repo violations on `efab300`; L2 noted `Closes To-Do: c57cac7a884490cb2` must be in the PR body, which was included).
- Landing output confirmed merge (`fd72012f970ede768bea3e6f265fa2187b089818`) and closed To-Do `c57cac7a884490cb2`.

## What's left

Nothing.
