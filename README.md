# Innlandet

Volunteer Grant Navigator (course project, KIUA2003): an org number and a project idea in, a checked grant checklist
for an Innlandet club out. See [SPEC.md](SPEC.md). The white paper is submitted separately on Wiseflow.

## For the evaluator: the submitted version

The tag `exam` is the submitted commit. Do these steps in one terminal opened in the repo folder:

1. **Set the reference date first, before any command:** `EVAL_TODAY=2026-11-27`.
   - bash: `export EVAL_TODAY=2026-11-27`
   - PowerShell: `$env:EVAL_TODAY = "2026-11-27"`
   - cmd: `set EVAL_TODAY=2026-11-27`
2. `git checkout exam`
3. `python harness/run.py --offline --dry-run` (free, no model calls)
4. `python harness/run.py --offline` (about 0.30 USD, exit 0)
5. `python eval/run_eval.py` (about 3.9 USD, 25/25 PASS)

`python` or `python3` both work; the harness starts every stage with the same interpreter you used.
Steps 4 and 5 need a logged-in Claude Code CLI (see "Offline run" below). No `.env` or API key is needed.

**Budget.** Steps 4 and 5 together cost about 4.2 USD, close to the kill switch cap of 5 USD per 24 h. A second
eval, or a few extra runs, on the same day takes you past it, and the next run halts with exit 4 (`out/HALTED`).
Wait until the 24 h window has passed, then delete `out/HALTED`. To stay under the cap, rerun cheaply with
`python eval/run_eval.py --runs 1` or `--case NAME`. Three failed runs in a row also halt (exit 4), which is what
happens if you forget `EVAL_TODAY` three times.

**Expected leftover file.** `run_eval.py` writes a new raw log to `docs/eval-logs/`, so `git status` shows one
untracked file afterwards. That is expected. Everything else goes to `out/`, which git ignores.

2026-11-27 is the frozen reference date for the final eval (Run B). Run B itself ran on 2026-11-29 with this
reference date; the repo was submitted on 2026-12-03, and the results hold for 2026-11-27 whatever day you run it.

| Command | Date it uses | You set |
|---|---|---|
| `python eval/check_*.py`, `python harness/run.py --offline` | `EVAL_TODAY` | `EVAL_TODAY=2026-11-27` |
| `python eval/run_eval.py` | its own fixed dates: **2026-11-27** for every case, except 06 (deadline passed), which uses **2026-12-02**; frozen corpus `eval/corpus/grants/` | nothing (it overrides `EVAL_TODAY`) |
| `python eval/judge.py` | none (scores a plan, advice only) | nothing |

**Why 2026-11-27 and not the submission day.** The running example (`fixtures/input_hamar.json`, an outdoor project)
is expected to match "Tilskudd til friluftslivsaktivitet" (`fixtures/expected_matches.json`). That grant's only
deadline is 2026-12-01. On any later date the filter correctly drops it (`no_open_deadline`), so the
matcher check (`check_matches.py`) fails, and `run.py` exits 1 after it has called the model. That is the right
answer for that date, but it is not the submitted result. On 2026-11-27 every check passes and the eval has the
same dates.

**If you forget `EVAL_TODAY`.** Then the real date is used:
- from 2026-12-02, the running example fails at stage 4 as described above (exit 1, about 0.20 USD spent);
- from **2026-12-25**, the grant files are also more than 30 days past `checked_at`. `check_grants.py` FAILs, and
  `run.py` halts with exit 4 (`out/HALTED`) before any model call.

Delete `out/HALTED` if it exists, set the date and run again. The "generated" date at the top of the plan is
always the real date, and only that line differs.

**What else to know**
- Use `--offline`. It reads the saved Brreg fixtures. Live Brreg data may have changed since submission.
- The dry run, every `check_*.py` and `python -m pytest` are free. The checks in "Setup" step 3 also need
  `EVAL_TODAY` set.
- **The repo is frozen.** The tag `exam` is the submitted commit and the last commit; it is never moved. The weekly
  grant update (`update-grants.yml`) has no schedule and is disabled on GitHub, so nothing commits after the tag.
  It also does nothing if someone starts it by hand while the tag exists (why and how, with evidence: see
  "How it ran automatically, and how it is stopped for the exam" below). CI (`checks.yml`) runs only on pull
  requests and manual runs, never commits, and sets `EVAL_TODAY=2026-11-27` itself.

## Setup

1. Python 3.12 or newer, started as `python` or `python3`. Harness and checks use the standard library only.
2. No `.env` or API key is needed. Stages 4 and 5 call the Claude Code CLI, which runs on its own login
   (see `docs/safe-operation.md`).
3. Run the checks for each stage, e.g. `python harness/entity.py fixtures/input_hamar.json --offline`,
   then `python eval/check_entity.py`. Every check must print PASS. The checks in `eval/` are the source of truth.
4. Optional extra unit tests: `python -m pytest` (needs pytest installed).

## Offline run

One command runs the whole chain (stages 1–6) on the saved Brreg fixtures, with a check after each stage.

**You need**
- Python 3.12 or newer, started as `python` or `python3` (check: `python --version`).
- Claude Code CLI, logged in (check: `claude --version`; log in once with `claude`). Stages 4 and 5 call it.
- A terminal opened in the repo folder. PowerShell, cmd or bash all work.

**1. Check the wiring (free, no model calls)**
```
python harness/run.py --offline --dry-run
```
This prints six lines, `[1] entity` to `[6] render`, each showing its input, output and check.
It runs nothing.

**2. Run the chain** (about 0.30 USD)
```
python harness/run.py --offline
```
It uses `fixtures/input_hamar.json` by default. To use another request, give its path first:
`python harness/run.py fixtures/input_bad_checksum.json --offline`.
Each stage prints a line such as `[4] matcher  attempt 1/3 (0.14 USD)  check PASS`. The last line starts
with `ok:` when everything has passed.

**3. Read the result** in `out/grant_action_plan.md`. Other files in `out/`:
`plan.json` (the same plan as JSON), `cost_log.jsonl` (one line per model call), and the files each
stage hands to the next.

**Exit codes**

| Code | Meaning | What to do |
|------|---------|------------|
| 0 | Plan delivered | Open `out/grant_action_plan.md` |
| 1 | A check failed | Read the `FAIL:` line printed above it. The model stages (4, 5) were already tried 3 times |
| 1 | Brreg or `claude` is down (`upstream_unavailable` in `out/rejection.json`) | Not your input: try again later. Brreg was already retried twice |
| 3 | Input rejected (expected for bad input) | Read `out/rejection.json` for the reason |
| 4 | Halted by the kill switch | Read `out/HALTED`, fix the cause, then delete the file. Every run exits 4 until you do |

See the exit code in PowerShell with `$LASTEXITCODE`, in bash with `echo $?`.

**Good to know**
- `out/` is emptied at the start of every run, so copy anything you want to keep first. Only the
  kill switch state survives: `out/HALTED`, `out/run_history.jsonl` and `out/cost_history.jsonl`.
- Each model call has a 0.50 USD budget cap, a run stops (exit 1) once it has spent 1.50 USD, and
  the kill switch halts (exit 4) above 5 USD in 24 h, after 3 failed runs in a row, or when a grant
  file was last checked more than 30 days ago. See `docs/safe-operation.md`.
- Rejected input (for example a bad orgnr) stops before any model call and costs nothing.
- `claude CLI not found on PATH`: install Claude Code, open a new terminal, and try `claude --version`.
- Fault injection (task 013): set `FAULT` to `brreg_timeout`, `brreg_500`, `brreg_429`,
  `brreg_500_once`, `brreg_429_once`, `brreg_silent`, `claude_missing` or `claude_badjson`
  (comma-separated for several) to simulate a broken dependency, also with `--offline`. Unset, it
  does nothing. See `harness/faults.py` and `docs/stress/013-stress-dependency.md`.
- Leave out `--offline` to look the club up live in Brreg. Grants are read from `context/grants/`,
  unless `GRANTS_DIR` is set; `EVAL_TODAY=YYYY-MM-DD` fixes the date the filter uses.

## Evaluation (task 009)
`python eval/run_eval.py` runs every case in `eval/cases/` against the frozen corpus
`eval/corpus/grants/` (never `context/grants/`), 3 runs per case that calls the model.
It prints a pass/fail table, writes `out/eval_report.json` and a raw log in `docs/eval-logs/`, and
exits 0 only if all cases pass. `--case NAME` runs one case, `--runs 1` is a cheap smoke test.
A full run is 25 cases: 15 reach the model and run 3 times, 10 stop before it and run once. It costs about
3.9 USD (Run B 29.11: 3.91 USD; Run A, 23 cases: 2.49 USD), so check the budget first (kill switch: 5 USD per 24 h).
Every case runs on the `today` in its `expected.json` (2026-11-27, case 06 2026-12-02), not on the real date.
Each case's `expected.json` is written by the Author before the case is first run.
Refreshing the corpus is a human act: copy, re-check every `expected.json`, commit.

## Weekly grant update (task 015)
`python harness/update_grants.py` compares each county page's "Sist endret" with the stored
`source_modified` and writes `out/update_report.json`. It only refreshes dates and wording; anything that
may change a fact becomes a draft in `context/grants_pending/` for a human. Offline test:
`python eval/check_update.py`.

### How it ran automatically, and how it is stopped for the exam
**What it did.** `.github/workflows/update-grants.yml` ran every Monday at 05:00 UTC (`schedule: cron`). After
`update_grants.py` and a green `check_grants.py` it either committed the refreshed grant files straight to `main`, or
opened a PR with the drafts for a human (the human gate), or opened an issue if the kill switch fired. It really did
this: the scheduled run on 2026-11-23 committed `023dc04` ("Weekly grant update 2026-11-23") as `github-actions[bot]`.

**Why it is stopped.** The next scheduled run was Mon 30.11, before the submission. A bot commit after the tag would
mean the submitted commit (`exam`) is no longer the last one, and refreshed grant files could change which grants
match, so the results in this README and in the eval logs would no longer reproduce. The submitted repo must not
change on its own.

**How it is stopped (three independent layers, done 26.11).**
1. *No trigger.* The `schedule:` block is removed. The workflow can only be started by hand:
   ```yaml
   on:
     workflow_dispatch:
   ```
2. *Disabled on GitHub.* `gh workflow disable update-grants`, so it cannot be started at all until someone
   re-enables it.
3. *Tag guard in the workflow.* A first job checks whether the tag `exam` exists. If it does, the `update` job is
   skipped: no fetch, commit, PR or issue, even if someone re-enables and starts the workflow by hand.
   ```yaml
   freeze:
     steps:
       - run: |
           if gh api "repos/${{ github.repository }}/git/refs/tags/exam" > /dev/null 2>&1; then
             echo "frozen=true" >> "$GITHUB_OUTPUT"   # exam tag exists: nothing to do
   update:
     needs: freeze
     if: needs.freeze.outputs.frozen == 'false'
   ```

**Evidence (checked 01.12).**
```
$ gh workflow list --all
checks          active
update-grants   disabled_manually
$ gh run list --workflow update-grants.yml
completed  success  update-grants  main  schedule  2026-11-23   <- last run; none on 30.11
completed  failure  update-grants  main  schedule  2026-11-16
```
The only bot commit in the history is `023dc04` (`git log --all --author=github-actions`). The other workflow,
`checks.yml`, runs only on pull requests and by hand, has `contents: read`, and never commits.

What is still possible: a person can run `python harness/update_grants.py` locally by hand. That only changes local
files and `out/`, and nothing reaches the repo without a human commit.
