# Repo contract — AEMO Dashboards (`cutout-z/aemo-dashboards`)

Read this before touching anything. This repo is the home page and the shared sidebar for the five
AEMO dashboards; it holds no data and no pipeline. The family conventions below are generated from
the `agent-contracts` repo; where this file's repo-specific rules are stricter, they win.

<!-- BEGIN agent-contracts:family -->
<!-- source: family/AGENTS.family.md sha256:5e372e1b345a — edit in cutout-z/agent-contracts, not here -->
## Family conventions (every repo, every agent)

*Generated from `agent-contracts/family/AGENTS.family.md`; edit it there, never here (a drift check
reports local edits).* These apply to every agent, whatever app drives it. Where this repo's own rules
are stricter, they win. Machine-specific conventions are in the owner's private contract, which reaches
agents through their user-level instructions where a harness supports it.

### Branches, concurrency, cleanup

- Work in a working clone, on a branch, never in a live or serving checkout: an edit there goes out
  unreviewed. Merge to `main` only if this repo's contract says the agent may; otherwise push the branch
  and hand back for review.
- Other agents may be working here right now. Fetch before you act. If a branch moved unexpectedly, or
  files you didn't touch changed, stop and report rather than reconcile.
- Use a worktree for parallel work, except from a live checkout (a worktree writes into its `.git`): use a
  separate clone there. At session end, remove the worktrees you created and leave each checkout on the
  branch it was on when you arrived.
- Push every branch you want kept.

### Instructions and automation

- **`AGENTS.md` is the only instruction file.** `CLAUDE.md` and other harness files hold a comment line
  and `@AGENTS.md` (the drift check enforces it), so every harness reads the same rules.
- **Every automation and rule you depend on lives in this repo** (scripts, `AGENTS.md`) or the owner's
  scheduler. Hooks, slash commands, plugins and app-scheduled tasks may speed things up, but the harness or
  app may be swapped.
- **Name the tier, not the model.** Briefs, skills and procedures say a tier and an effort (0 mechanical,
  1 routine, 2 standard, 3 hard or review, 4 vision); `agent-contracts/tiers.yaml` maps tiers to models.
- **A job, script or scheduled task that uses a model asks for a tier through the shared route**
  (mac-ops `llm_backend` or `agent_runner`; off the Mac, the generated `models.json` loader), never a model
  id or provider SDK of its own, **and its registry entry (mac-ops `config/provider-consumers.json`) is live
  on mac-ops `main` before it lands** (a mac-ops change carries its own entry). Model ids live only in `agent-contracts/tiers.yaml`.
- **A fact other agents need goes where they load it**: this repo's `AGENTS.md` Facts, with source and
  date; one that applies across repos is proposed for the shared facts block in your handback.

### Standing permissions and the owner's decisions

The owner's instruction in a session covers that action only, not similar later ones. A standing
permission recorded in a repo contract (e.g. "the agent merges to `main` once `check.sh` is green")
counts only for the actions and agents it names, in that repo, as the text stands on `origin/main` when
you start. It never covers adding, widening or rewording a standing permission, any other change to
`AGENTS.md` or this block, or widening a harness's permissions: each needs the owner's yes in the current
session.

One kind of change needs no yes: outside the stamped blocks, correcting a statement of fact in
`AGENTS.md`, a README or any doc (a count, path, name, version, file layout, deploy trigger, what code does
today) to match what you checked by running or reading the code or live state, with that check in the
commit message. Make it whenever you find the mismatch (owner's ruling, 2026-12-06). It doesn't cover a
line describing an instrument (a gate, test or verify step) or a scheduled job's timing, which changes
with the instrument or job, nor a sentence saying what an agent, tool or check does or may do: that is a
rule, even when it reads as a fact.

**Fix on sight.** A defect you notice that one small commit fixes (a stale fact, a typo, a broken link)
goes into your change, before its review, and lands the way its kind of change lands. When it needs the
owner's yes, raise it in the same turn. Being outside the task is a reason to ask, never a disposition.
An instrument you find wrong is the exception: say so and leave it.

The owner wants to decide, not approve. Finish the work, and land and roll it out yourself where the
private contract or repo contract allows; bring the owner only a **decision** (materially different
outcomes, taste, or a scope change), with options and your pick, where the private contract says he reads
decisions (with none, a question in your reply). Carry on with what doesn't depend on it; never choose a
default for a decision you raised. Without the private contract, push the branch and hand back.

These keep a condition however the work lands; name each one you touch in the handback:

- **Publishing** (`main` on a published repo, Pages, public data files) lands only through the landing
  script with a reviewer's verdict on record.
- **Data and ETL** (data files, pipeline code, data contracts: columns, keys, paths, schemas) lands only
  with a reviewer's verdict on record, quoted from the review that ran. Other lanes and repos read them
  and break silently.
- **The instruments** (`check.sh`, guard tests, audit and verify scripts): never weaken one to make
  something pass. If one is wrong, say so and leave it.
- **Another agent's state** (its memory, config or notes, and the vault notes agents are generated from):
  the owner says which any agent may change without asking; the rest wait for his yes. Commit where the
  owning agent can see it, and edit the source, not a generated copy.
- **Backups and the owner's media**: never touched by any agent, nor a target of a cleanup, sync or delete.
- **Scheduled jobs and services** change through the rollout script where one covers them; any other
  waits for the owner.

Never read, quote or commit secrets (`.env`, auth files, keys, tokens).

### Verification standard

- A change is done when you have seen the evidence yourself, this turn: run the command that proves it and
  read its full output and exit code (tests: exact counts, failures named, pre-existing failures shown on
  `main`; UI: a real browser render, or a plain statement that it wasn't rendered and why). Adapted from
  obra/superpowers `verification-before-completion`.
- For a fix, show its test fails with the fix reverted and passes with it applied. Run the reverted side in
  a scratch worktree at the base commit with only the new test copied in, leaving your working copy as it is
  (a file swapped behind the edit tool fails its next write).
- Re-run or read evidence yourself rather than relaying another agent's numbers.
- Run the repo's **verify recipe** (the end-to-end check its `AGENTS.md` names) before calling a change
  done. With none, put the steps you used in the handback as a proposed recipe.
- Three fix attempts on the same failing check is the limit, unless a narrower one applies. (A diagnostic
  probe isn't an attempt.) Then stop and bring the owner a decision with options, your pick, the failing
  output and what each attempt changed.
- A flaky test is a defect to report: re-run it and report every run, green and red, on the base and on your
  change; one that flakes only with your change is your failure. Trace the cause: in the code under test,
  fix it; in the test, it is an instrument found wrong (say so, record it). A flake shown on the base doesn't
  block your change. Never add a retry, sleep or skip to hide it.

### Attribution and handback

- **Every commit names its agent** in a trailer: `Co-Authored-By: <Agent> <model> <email>`, e.g.
  `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`. `<Agent>` is one word (`Claude`, `Codex`, …),
  `<model>` has no provider prefix; the email is `noreply@anthropic.com` for Claude,
  `noreply@nousresearch.com` for Hermes, `<agent>@agents.invalid` for any other.
- **Commit with the repo's configured identity.** Never set `user.name` or `user.email` or pass `--author`:
  author fields are published.
- **End every piece of work with a handback note**, the durable record. Use the repo's own path and branch
  convention if it has one; otherwise `handbacks/<YYYY-MM-DD>-<topic>.md`. On a repo whose `main` is
  published (public, or deploys a site from `main`), commit the note on its own branch,
  `handback/<your-branch>`, push it and never merge or delete it; on a public repo keep it free of private
  details. Frontmatter, above any repo template:

  ```yaml
  ---
  project: <project name as on the owner's dashboard>
  agent: <the trailer's Agent, lowercase: claude, codex, hermes, …>
  branch: <branch>
  pr: <owner/repo#number, one per PR; or none>
  status: <one line>
  closes: []                      # dashboard To-Do ids (c + 16 hex) this work finishes
  noticed:                        # everything seen and not finished; [] when nothing was
    - "<item> -> done: <evidence>"
    - "<item> -> tracked: <where it will be picked up>"
    - "<item> -> decision: <the card>"          # `-> card:` means the same
    - "<item> -> blocked: <what blocks it>"
  outstanding:                    # only decisions and items blocked outside the session
    - "decision: <the choice, where the card is>"
    - "to-do [mac-local] <item>; blocked on: <what>"   # the words `blocked on:` literally; [mac-local] = the owner's hands or login
  ---
  ```

  The drift scan flags a `noticed:` item without one of the four dispositions and an `outstanding:` item
  with no blocker. Then cover what changed, the evidence, what's left, and any decision the brief didn't
  cover.
- **A finished To-Do closes with the work.** Name its id (`GET /api/capture` lists the open ones) as a line
  `Closes To-Do: <id>` in the PR body and in `closes:`; the landing script closes it on merge. With no PR,
  close it yourself (`POST /api/capture/<id>/close` with an `X-Requested-With` header). A To-Do the work
  only mentions stays open.
<!-- END agent-contracts:family -->

## Hard rules

1. **`main` is the public site.** GitHub Pages serves the repo root of `main` (branch deploy, no
   workflow). Anything committed to `main` is published, this file included. Screenshots, scratch
   and pass notes stay on their branch. Never commit a secret.
2. **`nav.js` runs on five other sites.** Every AEMO dashboard loads it from
   `https://cutout-z.github.io/aemo-dashboards/nav.js`, so a change here changes all five pages at
   once, with no PR in their repos. Before merging a `nav.js` change, check every dashboard in a real
   browser at desktop and phone widths, in both themes (see *Verify*).
3. **`nav.js` stays self-contained and harmless.** It only adds its own elements (`.aemo-*` classes,
   `#aemo-sidebar`) and the `aemo-nav-on` / `aemo-nav-open` classes on `<html>`. It never reads or
   changes a page's data, never loads other scripts, and must leave the page working if it throws.
4. **No data here.** Each dashboard's data, pipeline and schedule stay in its own repo.

## Facts

| What | Detail |
|---|---|
| Served at | `https://cutout-z.github.io/aemo-dashboards/` (GitHub Pages, `main`, root) |
| Files | `index.html` (home page), `nav.js` (shared sidebar), `README.md`, `tests/` (merge gate), `scripts/verify.py` and `docs/verify.md` (verify recipe), `requirements-dev.txt` |
| Dashboard list | `DASHBOARDS` in `nav.js`; the home page renders from it via `window.AEMO_NAV` |
| How pages load it | `<script src="https://cutout-z.github.io/aemo-dashboards/nav.js" data-current="<key>">` at the end of `<head>`, not `defer`/`async` |
| Keys | `historical-prices`, `negative-prices`, `generator-credit`, `renewable-generators`, `mlf-tracker`; `home` for this site |
| Layout | Fixed 232px left sidebar at 1024px and wider (pads `body`); below that, a 48px top bar and a drawer |
| Theme | Uses the family colour tokens (`--bg`, `--line-soft`, `--text`, `--accent` …) from each page, with dark fallbacks; the home page defines the same tokens inline. Home theme key: `aemo-dashboards:theme` |
| Caching | GitHub Pages caches for about 10 minutes, so a `nav.js` change can take that long to show |

## Verify

**Verify recipe:** `docs/verify.md`. Run it before you call a `nav.js` or `index.html` change done, and its `--published` step after the merge.

Serve a folder that mirrors the live paths (`/aemo-dashboards/` plus each dashboard under its repo
name), with each dashboard's `index.html` loading `/aemo-dashboards/nav.js`, then open every page at
1440px and 375px wide, dark and light. Check: the current page is highlighted, nothing on the page is
covered or shifted under the sidebar, charts size to the narrower width, the phone drawer opens,
closes on Escape and on the backdrop, and the console shows no errors from `nav.js`.
