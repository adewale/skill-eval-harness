# Handoff: take skill-eval-harness from 0.6.0 to the 0.7.0 release

You are taking over a release for `adewale/skill-eval-harness`, a Python CLI (`skill-benchmark`, `skill-trigger-matrix`, …) that measures whether an Agent Skill makes a coding agent do better. It works by running eval cases with and without the skill and with parts of the skill removed (ablations), then grading and testing the difference.

Your job is to get the project to a 0.7.0 release whose headline numbers can be trusted, backed by evals on real models. You'll fix known statistical and isolation defects, clear the PR/issue backlog, run a budgeted set of real-model evals and ship.

Read this whole document before you change anything. Section 2 lists decisions that belong to the owner. Where the owner hasn't filled them in, use the stated default and say so in your first progress report.

---

## 0. Where things stand (as of `main` @ `64bc5b2`, 2026-11-14)

- The last release is **v0.6.0** (tag at `abd8d7d`). `main` is 279 commits and about +48k/−6k lines ahead. `pyproject.toml:7` still says `0.6.0`, and `README.md:67`/`:122` tell users to install `==0.6.0` while documenting features that exist only on `main`. `CHANGELOG.md` has a long "Unreleased" section that includes **breaking manifest changes**.
- `skill_benchmark.py` is about 22k lines. The test suite is large and green (about 1443 pass, 7 skip), and CI runs Python 3.10–3.12.
- A reviewer found that the three numbers a user acts on each have a validity hole: the headline lift p-value, `confirmed_causal` and judge verdicts. Details are in Workstream B. **Treat every finding as a claim to reproduce, not a fact.** Line numbers are as of `64bc5b2` and will drift.
- Real-model evidence on `main` is thin: one recorded Claude fixture (Claude Code 2.1.269), a June cost table and a July spot check. Newer real runs, 48 recordings from September on Claude Code 2.1.269/2.1.281, are stranded on PR #85, which is 249 commits behind.
- Backlog: 14 open PRs, 7 open issues and 62 non-main branches. Only #106 merges cleanly with green CI.

---

## 1. Ground rules

**Repo conventions.** These are mandatory; read `CONTRIBUTING.md` in full.
- Run the full validation block from `CONTRIBUTING.md` before every PR: `py_compile`, `ruff check .`, `ty check --error-on-warning`, `python3 -m unittest discover tests -v`, `scripts/check_test_collection_parity.py` and `scripts/check_installed_wheel.py`. Use the pinned linter versions from the `test` extra.
- Write tests as `unittest.TestCase` with `subTest`, never `pytest.mark.parametrize`. Build fixtures through `tests/helpers.py`. Drive commands through `run_cli(...)`. Assert negative controls with `assert_dies(...)`.
- The guard tests are there on purpose. When `test_doc_refs.py`, `test_doc_facts.py`, `test_consolidation_guards.py`, `test_gate_integrity.py` or `test_cli_contracts.py` fail, fix the doc or the code, never the guard (unless the guard itself is wrong, and then say why in the PR). Use `python3 scripts/fix_doc_refs.py` to update line citations in docs.
- Follow `.github/PULL_REQUEST_TEMPLATE.md` for every PR. Any change to a runner, an adapter, or the stop/served-model/effort checks needs the matching checks from `docs/live-verification.md` run before release.
- Eval-safety rules (`CONTRIBUTING.md` § Eval-safety) are absolute. Never put holdout/holdback prompts or answer keys in public fixtures, issues, PRs or logs. Keep live model calls out of unit tests. Read every recorded fixture for tokens, emails, home paths and session ids before you commit it.

**How to work.**
- Keep PRs small, one responsibility each, against `main`. Any change that moves the numbers (Workstream B) states in its description which reported numbers change and why, and adds a `docs/upgrading.md` note.
- For each defect, **reproduce first**: write the failing test that demonstrates it, then fix it. If you can't reproduce a finding, say so and drop it. Don't "fix" something you haven't shown is broken.
- **You open PRs; the owner merges.** Don't merge, force-push to `main`, delete branches, close other people's PRs, or reply on external contributors' threads (#82, #83, #103) unless Section 2 authorises it.
- Never skip, disable or loosen a test to get CI green.
- **Spend:** every real-model run goes through the spend ceiling (Workstream A2) once it exists. Before it exists, only the ≤$5 live-verification checks may run, by hand. Stop and report if cumulative spend reaches 80% of the budget in Section 2.
- **Credentials:** use only credentials the owner has provided to your environment. Never print, log or commit them.

---

## 2. Owner decisions (fill in before starting; defaults apply otherwise)

| # | Decision | Default if unanswered |
|---|---|---|
| D1 | Total real-model budget for this release | **$40**, hard cap via `--max-cost-usd` |
| D2 | Which backends are *verified* for 0.7.0 | **Claude Code only.** Codex, Pi, Gemini, Vibe and Jetty are labelled "not re-verified for 0.7.0" in README and CHANGELOG |
| D3 | Inference unit when several models are run | **Case is the unit.** Per-case deltas are averaged over models before the test, and per-model results are reported separately as descriptive. Never pool (case × model) cells as independent |
| D4 | Replicate-level test for ablation confirmation | **Unpaired exact test on pass counts** (Fisher exact, two-sided) instead of the index-paired sign-flip. Update every doc that states the "needs 6 pairs" rule |
| D5 | Multiplicity across ablation cohorts / assertions | **Holm correction** over the cohorts a report tests |
| D6 | Product positioning in the README's first paragraph | **"Measures the lift from a skill the agent is told to load (forced-load text lift)"**. Native activation (#48) is stated as future work |
| D7 | Publish the anti-slop-writing result even if the skill is shown to hurt | **Yes**, as the README's real-model example, with the skill pinned by SHA |
| D8 | External contributor PRs (#82, #103) and issue #83 | Agent **drafts** review comments and replies into the progress report; the owner posts them. Fork CI is approved by the owner |
| D9 | Close the stale stack (#90, #91–#96) and close/re-slice #85 | Agent **recommends**; the owner closes |
| D10 | Delete merged/abandoned branches | **No**; the agent lists candidates only |
| D11 | Publish 0.7.0 to PyPI | The agent prepares the tag and release notes; **the owner pushes the tag** |

---

## 3. Workstreams, in order

### A. Unblock (do first)

**A1. Merge-ready hygiene.**
- #106 is test-only and green; recommend that the owner merge it.
- Extract the Gemini test isolation fix from #82 into its own small PR. On `main`, `tests/test_gemini_backend.py:133-318` reads the developer's real `~/.gemini`, so it fails on machines that have one. #82 fixes this with a scrubbed environment (`clear=True`). Credit the external author in the commit trailer.
- Add Python 3.13 to the CI matrix (the suite already passes on 3.13).

**A2. Spend ceiling plus real recordings, sliced from PR #85.**
- Re-land only the `--max-cost-usd` spend ledger and its tests on current `main`, as a new PR. Do not rebase #85 itself: it has 21 conflicted files.
- Requirement: a run that would exceed the ceiling stops before starting the next model call, records why, and leaves a valid partial run directory. Cumulative spend persists across invocations within one run directory.
- Second slice: commit #85's recorded real Claude streams into `tests/fixtures/claude/` with their provenance sidecars, after reading each one for secrets. Make sure every recording parses under `claude_terminal_result_index`.
- Leave `verifier_review` (should-have, later) and the plugin importer (deferred) for later.

### B. Number-changing fixes (one coherent batch, one upgrade note)

These change reported results, so land them close together and invalidate saved artifacts once. Each item is its own PR, each listed in a single "Results change in 0.7.0" section of `docs/upgrading.md` and `CHANGELOG.md`.

**B1. Pseudo-replication across models (finding A).** No issue exists yet; open one.
- Evidence: `build_paired_summary` builds deltas per (case, model) (`skill_benchmark.py:15818-15849`), then calls `Estimate.from_deltas(..., unit=InferenceUnit.CASE)` (`:15717`).
- Reproduce: take the 2-case demo with the stub runner.
  - 1 model × 6 repeats gives n=2, p=0.5.
  - `--models m1,m2,m3` × 1 repeat (the stub ignores the model) gives n=6, p=0.031, "significant".
  - Write this as a failing test.
- Fix per D3. Also update `noise_check.cases` and every note that says "cases". Check `paired_edit_summary` and `token-overhead` for the same pattern.
- Acceptance: the repro reports n=2 with any number of models. The per-model breakdown is still visible.

**B2. `confirmed_causal` tests the wrong thing (finding B) + replicate test (finding D).** Ship these as one PR.
- Evidence in `build_ablation_regression_report`:
  - A "flip" is any drop in the cited assertion's rate (`:16379`).
  - The p-value is computed on the whole-run combined score, not the cited assertion (`:16404`).
  - Cohorts are combined with `any()` without correction (`:16409`).
  - Confirmation pairs with_skill run-*i* with ablation run-*i*, which share only an index. The same 5/6 vs 1/6 counts give p=0.125 or p=0.219 depending on which index failed.
- Reproduce: in a scratch copy of the demo, declare that an ablation regresses an assertion it does not affect. Make the stub drop that assertion in 1 of 6 runs while the ablation's real target fails. On `main` this reports `confirmed_causal` / `expected_regression_confirmed: true`. That is the failing test.
- Fix:
  - Test the cited assertion's own pass counts.
  - Use the D4 test.
  - Apply D5 across cohorts.
  - Rename or re-document evidence classes if their meaning changes.
- Acceptance:
  - The false hypothesis is not confirmed.
  - The demo's genuine `no-severity` ablation is still confirmed at the planned repeat count.
  - The result no longer depends on how runs are numbered (add a property test that permutes run indices).
- Re-read the walkthrough's anti-slop-writing result (1/5 vs 5/5): p=0.125 under the current test, about 0.048 under Fisher. Update `docs/ablation-study-walkthrough.md` accordingly, but final wording waits on the real study in Workstream E.

**B3. Judge sees the arm (finding C) + #98 prompt guards.**
- Evidence: `judge_prompt` (`:12018-12030`) sends `variant` (e.g. `"ablation:no-severity"`) and `judge_task_id` (which embeds the variant) to the judge.
- Fix:
  - Send an opaque, per-task random id with no variant information, and map it back on the harness side.
  - Add a regression test that renders a judge prompt for every arm type and asserts that no arm name, ablation id or component name appears.
  - Fold in #98's four prompt items (guards in `judge_prompt` `:12020-12110`, more negative controls near `:13641`, a stricter self-judge check than the exact string at `:20813`).
  - Version the judge prompt so old verdicts are detectably stale.
  - #98's "probes" are out of scope.

**B4. Arms graded on different assertion sets (finding I).** Verified in code only, so reproduce first.
- Evidence: variant-scoped assertions are skipped per arm (`:14432`), but process assertions still count in the objective rate (`:322`, `:14746`). `README.md:337-344` recommends scoping `skill_invoked` to `with_skill`, which inflates lift: identical answers read 1/2 vs 0/1, a lift of 0.5. The owner's comment on #88 works this out.
- Fix: compute paired lift only over the assertions that apply to both arms. Add an `audit-manifest` finding (register it in `FindingKind`; `test_doc_facts.py` will name the docs to update) when a gate assertion is scoped to one arm. Fix the README guidance.

**B5. Trigger identity under-hashes (finding J).**
- Evidence: a stub trigger run loads 14 repo modules missing from `TRIGGER_IDENTITY_MODULES` (`:264-281`), e.g. `text_contracts.py` and `runner_contracts.py`, so `trigger-compare` can accept reports made under different code.
- Fix: compute the identity from the actual import closure. #96 has an implementation to borrow; extract it, don't rebase the stack. Bump the trigger harness identity version.

### C. Make the CI gate real (finding E)

- Branch `claude/twitter-thread-analysis-nrvg2d` has one commit adding `report --fail-on` and a `regressions` preset. It conflicts only in `CHANGELOG.md`, `LESSONS_LEARNED.md` and `docs/eval-framework-roadmap-spec.md`. Rebase it onto `main` and open a PR.
- That branch fixes the stale-runs case (a gutted `SKILL.md` with old runs now exits 1). It does **not** catch a gutted skill with fresh runs where with_skill drops from 1.00 to 0.25, because the preset only fires on critical vetoes, declared regression guards and negative lift. Add a lift-drop / with_skill-rate-drop rule against a stored baseline, or document precisely what the gate catches.
- Rewrite `docs/gating-ci-on-evals.md` so the recipe it gives actually fails both cases. Emit the failure as a real GitHub `::error` annotation on its own line, not appended to the step summary.
- Acceptance: a model-free test that runs the documented recipe end-to-end against a gutted skill, with both stale and fresh runs, and asserts a non-zero exit.

### D. Isolation for Claude answer runs (finding F)

- Evidence: answer runs invoke `claude -p … --no-session-persistence` with no config isolation or tool policy (`skill_benchmark.py:10863`), so they inherit the user's `~/.claude`, including globally installed skills. A global copy of the skill under test can therefore reach the `without_skill` arm. The trigger path already isolates config (`seed_claude_config_dir`, `run_trigger_matrix.py:365`). The confidence-floor test only checks workspace files (`tests/test_confidence_floor.py:104-140`).
- Fix:
  - Reuse the trigger path's config seeding for answer runs.
  - Record `config_isolated` and the offered skills on every run.
  - Make `audit-manifest` raise a run-condition finding when a baseline run could see the skill.
  - Evaluate `--bare` and document the decision in `docs/agent-cli-control-plane.md:35`.
- Also fix the two other ways arms differ, so that eval-health mark 5 (`arms-differ-only-in-skill`) means what it says:
  - The arm instructions differ beyond the skill ("Read and follow the skill file(s)…" vs "Do not use any skill…", `:9065`/`:9068`). Neutralise this, or report it honestly as part of the treatment.
  - Both arms are told "for this eval task" (`:9081`). Check whether that framing is necessary.
- Add a **skill-echo lint**: an `audit-manifest` finding when a gate assertion checks a literal string that appears in the skill's own text. The demo's lift of 1.0 comes from checking labels the skill invents (Blocking/Minor/Clean). Real recordings show that without the skill, Sonnet reasonably answers "Cannot review" because the prompt contains no code.
- Update the demo so at least one case measures quality rather than format compliance.
- PR #103 (external) declares the `claude` backend `contained` based on the trigger adapter's `--allowedTools`, which is false for the answer path. Draft a review asking for per-surface posture (trigger vs answer), for the owner to post per D8.

### E. Real-model evals (after A2 and B–D are merged)

Run these on current Claude Code (record `claude --version`; 2.1.325 or later at the time of writing), under the spend ceiling. Cost basis from the repo: about $0.04–0.06 per Claude answer run, $0.02–0.04 per trigger run, with judging adding about 12%. Store every run directory and commit a summary (not raw holdout content) under `docs/` or `examples/`.

| # | Eval | Design | Budget | Passes when | Closes |
|---|---|---|---|---|---|
| E1 | Live verification | `docs/live-verification.md`, Claude sections, cheapest model | ≤$5 | Every Claude check reported. A current stream with a post-`result` record is committed via `scripts/record_claude_stream.py` and parses | #101 (Claude part) |
| E2 | Null / A–A test | One real skill (e.g. good-pr) with `old_skill_paths` set to the **identical** tree. All tune answer cases × 6 repeats, then repeat with `--models haiku,sonnet,opus` | $6–10 | No significant `paired_edit_summary`. Reported `n` equals the number of cases in both runs | Validates B1 |
| E3 | Ablation control | Demo, 4 arms × 6 repeats, Sonnet. Judge on a **different** model, blinded (B3). Include the deliberately false hypothesis from B2 | ~$3 | `no-severity` confirmed; the false claim is not | Validates B2, B3 |
| E4 | Real study | anti-slop-writing, with vs without, 8 repeats, all tune answer cases, isolated config (D). Re-judge with a second judge model | $8–12 | A determinate verdict on the earned-antithesis question that holds under the second judge. It becomes the README's real example (D7) | The walkthrough's open rerun |
| E5 | Trigger re-baseline | Demo, haiku/sonnet/opus × 6, baseline and `weaker-description` | ~$3 | No incomplete cells, `config_isolated: true`, `trigger-compare` not blocked | #101 Q4–Q5 |
| E6 | Isolation probe | Install the skill globally, then run one `without_skill` answer run | <$0.10 | The baseline is not offered the skill, and the run records it | Validates D |
| E7 | CI gate | Gutted skill, stale and fresh runs; model-free | $0 | Non-zero exit in both | Validates C |

If any eval fails its pass condition, stop, report what happened with the run artifacts, and propose a fix. Don't re-run until a fix lands or the owner decides. Don't tune cases until a test passes.

The repo's consumer skill repos may not be reachable from your environment. If they aren't, use the demo plus any skill the owner points you to, and say which.

### F. Backlog dispositions

| Item | Action |
|---|---|
| #106 | Recommend merge (A1) |
| #87 (Pi retries, conflicts are docs only) | Rebase and open for merge |
| #88 (stacked on #87) | Only after B4: rework its `skill_invoked` guidance, then rebase |
| #103 (external) | Draft review per D (per-surface posture) and answers to its four open questions, for the owner |
| #82 (external, Antigravity backend) | Defer past 0.7.0; the Gemini test fix is extracted in A1 |
| #85 | Recommend closing after the A2 slices land; list the remaining slices (`verifier_review`, importer) as follow-up issues |
| #86 (tool faults) | Defer; note in TODO.md |
| #90 | Recommend closing; superseded by `docs/upgrading.md:5` |
| #91–#96 (module split stack) | Recommend closing. After 0.7.0, regenerate the pure-move split from released `main` |
| #98 | Prompt items closed by B3; probes become a follow-up issue |
| #99 | Its "closed on branch" group merged via #100. Propose splitting the rest into separate issues, and note that its "every block names its unit" claim was false until B1 |
| #101 | Claude sections closed by E1/E5; other backends per D2 |
| #48, #49, #37, #83 | Deferred; README wording per D6. Draft a reply to #83 for the owner |

### G. Smaller fixes (should-have)

- `docs/ablation-study-walkthrough.md`: 8 of 10 commit SHAs differ from `examples/skill-pins.json`, and the guard test (`tests/test_consolidation_guards.py:1162-1182`) only compares tree hashes. Reconcile the SHAs and extend the test to compare them too.
- `TODO.md` calls Jetty "not production-proven", which contradicts `README.md:528`. Reconcile the two.
- The README's comparison section omits the nearest neighbours: Anthropic's skill-creator benchmarking and SkillsBench (already cited in #48). Add them, honestly.
- Every "Real output" block in the journey docs that is actually stub output should say so, or be replaced with E-series output.
- The wheel installs about 30 flat top-level modules with generic names (`telemetry`, `findings`, `gate_policy`), which can collide with other packages. Don't fix this in 0.7.0; record it as a known issue and a follow-up.

### H. Release mechanics

1. Bump `pyproject.toml` to `0.7.0`. Update the README install lines (`:67`, `:122`) and every "since 0.6.0 / unreleased" reference.
2. Cut `CHANGELOG.md`: move "Unreleased" under `## 0.7.0`. Lead with **Breaking** (manifest changes, skill mount layout / hash changes, trigger identity bump, results-change section from B), then Added, Fixed, and Known limitations (unverified backends per D2, forced-load scope per D6).
3. In `docs/upgrading.md`, write a complete 0.6.0 → 0.7.0 path: manifest edits, re-prepare, which saved runs, verdicts and trigger reports are invalidated, and why the numbers moved.
4. Replace the README's headline example with E4's real output.
5. Run the full validation block plus `scripts/check_installed_wheel.py` at the release commit. Confirm `.github/workflows/publish.yml` gates pass on that exact commit.
6. Prepare the annotated tag message and GitHub release notes. **The owner pushes the tag** (D11).

---

## 4. Definition of done

- B1–B5, C and D merged, each with a failing-then-passing test. E2, E3, E6 and E7 pass, which demonstrates that the fixes work on real or model-free runs.
- E1, E4 and E5 completed within budget, with results committed as summaries and the README example drawn from E4.
- No open PR is left without a recorded disposition. Every deferred item has an issue or a TODO.md entry.
- Version, changelog, upgrade guide and README agree with each other and with the code. The full CI suite is green on the release commit.
- Total real-model spend is reported and within D1.

## 5. Reporting

- **First report**, before writing code: confirm which owner decisions are filled in versus defaulted, which findings you reproduced or could not reproduce, and your PR plan with order.
- **After each merged-ready PR:** one line with link, what changed, and any number that moved.
- **Before Workstream E:** an itemised cost estimate. Wait for an explicit go if it exceeds 50% of D1 in one batch.
- **Final report:** the definition-of-done checklist with evidence (PR links, run summaries, spend), plus the open questions left for the owner.
