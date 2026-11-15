# Handoff: take skill-eval-harness from 0.6.0 to the 0.7.0 release

You are taking over a release for `adewale/skill-eval-harness`, a Python CLI (`skill-benchmark`, `skill-trigger-matrix`, …) that measures whether an Agent Skill makes a coding agent do better. It works by running eval cases with and without the skill and with parts of the skill removed (ablations), then grading and testing the difference.

Your job is to get the project to a 0.7.0 release whose headline numbers can be trusted, backed by real-model evals across the owner's portfolio of skills. You'll fix known statistical and isolation defects, clear the PR/issue backlog, and use the owner's own skills both as **eval subjects** and as **working tools** while you improve the harness. Then you'll cut a tagged release.

Read this whole document before you change anything. Section 2 records the owner's decisions and the defaults that apply to anything they haven't decided.

---

## 0. Where things stand (as of `main` @ `64bc5b2`, 2026-11-14)

- The last release is **v0.6.0** (tag at `abd8d7d`), which is also the latest version on PyPI. `main` is 279 commits and about +48k/−6k lines ahead. `pyproject.toml:7` still says `0.6.0`, and `README.md:67`/`:122` tell users to install `==0.6.0` from PyPI while documenting features that exist only on `main`. `CHANGELOG.md` has a long "Unreleased" section that includes **breaking manifest changes**.
- `skill_benchmark.py` is about 22k lines. The test suite is large and green (about 1443 pass, 7 skip), and CI runs Python 3.10–3.12.
- A reviewer found that the three numbers a user acts on each have a validity hole: the headline lift p-value, `confirmed_causal` and judge verdicts. Details are in Workstream B. **Treat every finding as a claim to reproduce, not a fact.** Line numbers are as of `64bc5b2` and will drift.
- Real-model evidence on `main` is thin: one recorded Claude fixture (Claude Code 2.1.269), plus a June cost table and July spot check from a 10-skill ablation study (`docs/ablation-study-walkthrough.md`). Newer real runs, 48 recordings from September on Claude Code 2.1.269/2.1.281, are stranded on PR #85, which is 249 commits behind.
- The owner's skills are pinned in `examples/skill-pins.json`, each in its own repo under `adewale/`: anti-slop-writing, audit-skill, cfdoctor, good-pr, good-readme, good-repo, guardrails-skill, slide-maker, swiss-poster-skill and testing-best-practices. Each repo carries its own eval manifest; `examples/adewale-workspace/all-manifests.txt` lists them.
- Backlog: 14 open PRs, 7 open issues and 62 non-main branches.

---

## 1. Ground rules

**Repo conventions.** These are mandatory; read `CONTRIBUTING.md` in full.
- Run the full validation block from `CONTRIBUTING.md` before every PR: `py_compile`, `ruff check .`, `ty check --error-on-warning`, `python3 -m unittest discover tests -v`, `scripts/check_test_collection_parity.py` and `scripts/check_installed_wheel.py`. Use the pinned linter versions from the `test` extra.
- Write tests as `unittest.TestCase` with `subTest`, never `pytest.mark.parametrize`. Build fixtures through `tests/helpers.py`. Drive commands through `run_cli(...)`. Assert negative controls with `assert_dies(...)`.
- The guard tests are there on purpose. When `test_doc_refs.py`, `test_doc_facts.py`, `test_consolidation_guards.py`, `test_gate_integrity.py` or `test_cli_contracts.py` fail, fix the doc or the code, never the guard (unless the guard itself is wrong, and then say why in the PR). Use `python3 scripts/fix_doc_refs.py` to update line citations in docs.
- Follow `.github/PULL_REQUEST_TEMPLATE.md` for every PR. Any change to a runner, an adapter, or the stop/served-model/effort checks needs the matching checks from `docs/live-verification.md` run before release.
- Eval-safety rules (`CONTRIBUTING.md` § Eval-safety) are absolute. Never put holdout/holdback prompts or answer keys in public fixtures, issues, PRs or logs; this includes the skill repos' private cases. Keep live model calls out of unit tests. Read every recorded fixture for tokens, emails, home paths and session ids before you commit it.

**How to work.**
- Keep PRs small, one responsibility each, against `main`. Any change that moves the numbers (Workstream B) states in its description which reported numbers change and why, and adds a `docs/upgrading.md` note.
- For each defect, **reproduce first**: write the failing test that demonstrates it, then fix it. If you can't reproduce a finding, say so and drop it. Don't "fix" something you haven't shown is broken.
- **You open PRs; the owner merges.** You may close the stale PRs listed in Workstream F, each with a comment saying why and what replaces it. Don't merge, force-push to `main` or delete branches.
- **Ignore PRs #82 and #103 and issue #83 entirely.** Don't read them for fixes, comment on them, close them or base work on them.
- Never skip, disable or loosen a test to get CI green.
- **Spend:** there is no budget cap. Run as many real-model evals as the work needs, and size repeats and models for statistical power rather than cost. You still record spend: every real run goes through the spend ledger (Workstream A2), which you use for accounting. Set a per-invocation ceiling only as a guard against runaway loops (e.g. 3× that invocation's estimate). Report cumulative spend in each progress report.
- **Credentials and access:** use only credentials the owner has provided to your environment. Never print, log or commit them. If the skill repos under `adewale/` are not reachable from your environment, ask the owner for access rather than working around it.
- **Never publish to PyPI** (see H). Don't create a GitHub Release object and don't run `.github/workflows/publish.yml`.

### 1a. Use the owner's skills while you work

The owner wants their skills used together to improve this harness, and the harness used to measure whether they helped. Before starting:
- Fetch each skill at the SHA in `examples/skill-pins.json` (or at `main`, if the owner says so), read its `SKILL.md`, and write down what it is for. The mapping below is a starting guess from the names only; replace it with what the skills actually say:

| Skill | Likely use in this release |
|---|---|
| testing-best-practices | Writing the failing-then-passing tests for Workstreams B–D |
| good-pr | Every PR description, and the shape of the PR slices |
| good-readme | The README rewrite in H, including the positioning paragraph (D6) |
| anti-slop-writing | CHANGELOG, `docs/upgrading.md`, walkthrough and other prose |
| audit-skill | A pre-release audit of the repo; compare its findings with this brief |
| good-repo | Backlog cleanup, branch hygiene recommendations, repo-level docs |
| guardrails-skill | Eval-safety and isolation work (Workstream D), if its content fits |
| slide-maker, swiss-poster-skill | Optional: a one-page release explainer |
| cfdoctor | Probably not applicable; eval subject only |

- Load the relevant skills when you do each piece of work. Keep a short log (`docs/release-0.7.0-skill-log.md`, or in the progress reports) of which skill you used, on what, and whether it changed the outcome. Note anything it got wrong or missed.
- Turn what you observe into evals. When a skill clearly helped or hurt on real harness work, write that situation up as a candidate eval case for that skill's own manifest, in the skill's repo, as a PR or issue there if you have access. Strip anything private. This is how improving the harness feeds back into the skills.

---

## 2. Decisions

**Decided by the owner**

| # | Decision |
|---|---|
| D1 | **Budget is unlimited.** Spend is recorded and reported, not capped |
| D7 | **Use the whole skill portfolio**, singly and in combination, as eval subjects and as working tools (§1a, Workstream E). No single skill is the centrepiece. Real results are published even where a skill is shown not to help or to hurt |
| D8 | **Ignore #82, #83 and #103** |
| D9 | **This agent closes the stale PRs** listed in Workstream F |
| D11 | **No PyPI publish for 0.7.0.** The release is a git tag; README install instructions point at the tag (see H) |

**Defaults (the owner may override; otherwise apply them and say so in your first report)**

| # | Decision | Default |
|---|---|---|
| D2 | Which backends are *verified* for 0.7.0 | **Claude Code only.** Codex, Pi, Gemini, Vibe and Jetty are labelled "not re-verified for 0.7.0" in README and CHANGELOG |
| D3 | Inference unit when several models are run | **Case is the unit.** Per-case deltas are averaged over models before the test, and per-model results are reported separately as descriptive. Never pool (case × model) cells as independent |
| D4 | Replicate-level test for ablation confirmation | **Unpaired exact test on pass counts** (Fisher exact, two-sided) instead of the index-paired sign-flip. Update every doc that states the "needs 6 pairs" rule |
| D5 | Multiplicity across ablation cohorts, assertions and skills | **Holm correction** within each report |
| D6 | Product positioning in the README's first paragraph | **"Measures the lift from a skill the agent is told to load (forced-load text lift)"**. Native activation (#48) is stated as future work |
| D10 | Delete merged/abandoned branches | **No**; list candidates only |
| D12 | Who pushes the `v0.7.0` tag | **The owner**; the agent prepares the tagged commit and tag message |

---

## 3. Workstreams, in order

### A. Unblock (do first)

**A1. Merge-ready hygiene.**
- #106 is test-only and green; recommend that the owner merge it.
- Fix the Gemini tests that read the developer's real `~/.gemini` (`tests/test_gemini_backend.py:133-318`), so the suite passes on machines that have one. Patch the environment with `clear=True` / a scrubbed `HOME`. Do this independently; don't take it from #82.
- Add Python 3.13 to the CI matrix (the suite already passes on 3.13).

**A2. Spend ledger plus real recordings, sliced from PR #85.**
- Re-land only the `--max-cost-usd` spend ledger and its tests on current `main`, as a new PR. Do not rebase #85 itself: it has 21 conflicted files.
- Requirement: the ledger records the cost of every model call and keeps a running total across invocations within one run directory. When a ceiling is set, a run that would exceed it stops before starting the next model call, records why, and leaves a valid partial run directory. Here the ceiling is a runaway guard, not a budget (D1).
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
- Every conclusion in `docs/ablation-study-walkthrough.md` that rests on the old test needs re-reading; several results sit near the threshold. The walkthrough is rewritten from fresh runs in E4, so don't patch its numbers by hand.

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
- Fix: compute the identity from the actual import closure. #96 has an implementation to borrow; extract it before closing #96. Bump the trigger harness identity version.

### C. Make the CI gate real (finding E)

- Branch `claude/twitter-thread-analysis-nrvg2d` has one commit adding `report --fail-on` and a `regressions` preset. It conflicts only in `CHANGELOG.md`, `LESSONS_LEARNED.md` and `docs/eval-framework-roadmap-spec.md`. Rebase it onto `main` and open a PR.
- That branch fixes the stale-runs case (a gutted `SKILL.md` with old runs now exits 1). It does **not** catch a gutted skill with fresh runs where with_skill drops from 1.00 to 0.25, because the preset only fires on critical vetoes, declared regression guards and negative lift. Add a lift-drop / with_skill-rate-drop rule against a stored baseline, or document precisely what the gate catches.
- Rewrite `docs/gating-ci-on-evals.md` so the recipe it gives actually fails both cases. Emit the failure as a real GitHub `::error` annotation on its own line, not appended to the step summary.
- Acceptance: a model-free test that runs the documented recipe end-to-end against a gutted skill, with both stale and fresh runs, and asserts a non-zero exit.

### D. Isolation for Claude answer runs (finding F)

- Evidence: answer runs invoke `claude -p … --no-session-persistence` with no config isolation or tool policy (`skill_benchmark.py:10863`), so they inherit the user's `~/.claude`, including globally installed skills. A global copy of the skill under test can therefore reach the `without_skill` arm. **This matters more now:** you will have the owner's skills installed while you work (§1a), so contamination is likely unless this is fixed first. The trigger path already isolates config (`seed_claude_config_dir`, `run_trigger_matrix.py:365`). The confidence-floor test only checks workspace files (`tests/test_confidence_floor.py:104-140`).
- Fix:
  - Reuse the trigger path's config seeding for answer runs.
  - Record `config_isolated` and the offered skills on every run.
  - Make `audit-manifest` raise a run-condition finding when a baseline run could see the skill.
  - Evaluate `--bare` and document the decision in `docs/agent-cli-control-plane.md:35`.
- Also fix the two other ways arms differ, so that eval-health mark 5 (`arms-differ-only-in-skill`) means what it says:
  - The arm instructions differ beyond the skill ("Read and follow the skill file(s)…" vs "Do not use any skill…", `:9065`/`:9068`). Neutralise this, or report it honestly as part of the treatment.
  - Both arms are told "for this eval task" (`:9081`). Check whether that framing is necessary.
- Add a **skill-echo lint**: an `audit-manifest` finding when a gate assertion checks a literal string that appears in the skill's own text. The demo's lift of 1.0 comes from checking labels the skill invents (Blocking/Minor/Clean). Real recordings show that without the skill, Sonnet reasonably answers "Cannot review" because the prompt contains no code.
- Run the lint over every portfolio skill's manifest and report what it flags. Update the demo so at least one case measures quality rather than format compliance.

### E. Real-model evals (after A2 and B–D are merged)

Run these on current Claude Code (record `claude --version`; 2.1.325 or later at the time of writing). Budget is unlimited (D1), so choose repeats and models for power. Use at least 8 repeats per arm, and cover Haiku, Sonnet and Opus wherever a question depends on the model. Judge with a model different from the one under test, blinded (B3), and re-judge any headline result with a second judge model.

Store every run directory and commit summaries under `docs/` or `examples/`, never raw holdout content. Pin every skill by SHA in `examples/skill-pins.json`.

| # | Eval | Design | Passes when | Closes |
|---|---|---|---|---|
| E1 | Live verification | `docs/live-verification.md`, Claude sections | Every Claude check reported. A current stream with a post-`result` record is committed via `scripts/record_claude_stream.py` and parses | #101 (Claude part) |
| E2 | Null / A–A test | Two or three portfolio skills, each with `old_skill_paths` set to the **identical** tree. All tune answer cases × 8 repeats, single model, then haiku/sonnet/opus | No significant `paired_edit_summary` in any run. Reported `n` equals the number of cases | Validates B1 |
| E3 | Ablation control | Demo, 4 arms × 8 repeats, Sonnet. Include the deliberately false hypothesis from B2 | `no-severity` confirmed; the false claim is not | Validates B2, B3 |
| E4 | Portfolio study | **Every** portfolio skill with its own manifest: with vs without plus its declared ablations, isolated config (D), haiku/sonnet/opus. Rerun the whole of `docs/ablation-study-walkthrough.md` under 0.7.0 | Each skill gets a determinate verdict, or is explicitly labelled underpowered/saturated with the reason. The walkthrough is rewritten from these runs. Results hold under the second judge | Supersedes the July study |
| E5 | Combination study | Groups of skills that would plausibly be used together, e.g. {good-readme, anti-slop-writing}, {good-pr, testing-best-practices}, {audit-skill, guardrails-skill}, {good-repo, good-readme}. Final groups follow what you learn in §1a. Arms: none, each skill alone, all together; use cases drawn from the group's manifests plus harness work from §1a | The harness can express and report the comparison: complementarity, redundancy or interference, with the case as the unit (D3) and Holm correction (D5). If it can't, write down exactly what is missing as a design note on #49 and implement the smallest version that makes this eval possible | Moves #49 forward |
| E6 | Trigger re-baseline | Demo and all portfolio skills, haiku/sonnet/opus × 8, with other portfolio skills installed as competitors in some cells | No incomplete cells, `config_isolated: true`, `trigger-compare` not blocked. Report how often one skill steals another's prompts | #101 Q4–Q5 |
| E7 | Isolation probe | Install a portfolio skill globally, then run its `without_skill` answer arm | The baseline is not offered the skill, and the run records it | Validates D |
| E8 | CI gate | Gutted skill, stale and fresh runs; model-free | Non-zero exit in both | Validates C |
| E9 | Dogfood check | Evals for the skills you used as tools in §1a, built from the cases you captured there | At least one new case per skill used, landed in that skill's repo (or written up as an issue there), with run results | Closes the loop in §1a |

If any eval fails its pass condition, stop, report what happened with the run artifacts, and propose a fix. Don't re-run until a fix lands or the owner decides. Don't tune cases until a test passes.

The README's real-model example (H) is the clearest, most instructive result from E4/E5, whichever skill it comes from. Prefer one that shows a combination or an ablation over a plain with-vs-without, and include at least one negative or null result in the docs.

### F. Backlog dispositions

| Item | Action |
|---|---|
| #106 | Recommend merge (A1) |
| #87 (Pi retries, conflicts are docs only) | Rebase and open for merge |
| #88 (stacked on #87) | Only after B4: rework its `skill_invoked` guidance, then rebase |
| #85 | **Close** after the A2 slices land. In the closing comment, link the replacement PRs and the follow-up issues you open for `verifier_review` and the importer |
| #86 (tool faults) | Leave open; defer past 0.7.0 and note in TODO.md |
| #90 | **Close**; superseded by `docs/upgrading.md:5` |
| #91–#95 (module split stack) | **Close** with a comment saying the pure-move proof is void after the drift. Open one issue to regenerate the split from 0.7.0 |
| #96 | Extract the trigger-identity fix into B5, then **close** with the stack |
| #82, #103, #83 | Ignore (D8) |
| #98 | Prompt items closed by B3; probes become a follow-up issue |
| #99 | Its "closed on branch" group merged via #100. Split the rest into separate issues, then close it, noting its "every block names its unit" claim was false until B1 |
| #101 | Claude sections closed by E1/E6; other backends per D2 |
| #49 | Advanced by E5; update it with what E5 found |
| #48, #37 | Deferred; README wording per D6 |

### G. Smaller fixes (should-have)

- `docs/ablation-study-walkthrough.md`: 8 of 10 commit SHAs differ from `examples/skill-pins.json`, and the guard test (`tests/test_consolidation_guards.py:1162-1182`) only compares tree hashes. Extend the test to compare SHAs too. E4 rewrites the table anyway.
- `TODO.md` calls Jetty "not production-proven", which contradicts `README.md:528`. Reconcile the two.
- The README's comparison section omits the nearest neighbours: Anthropic's skill-creator benchmarking and SkillsBench (already cited in #48). Add them, honestly.
- Every "Real output" block in the journey docs that is actually stub output should say so, or be replaced with E-series output.
- The wheel installs about 30 flat top-level modules with generic names (`telemetry`, `findings`, `gate_policy`), which can collide with other packages. Don't fix this in 0.7.0; record it as a known issue and a follow-up.
- `verifier_review` from #85, re-landed on main, if time allows.

### H. Release mechanics (no PyPI)

Follow [`RELEASING.md`](RELEASING.md) as a **tag-only release** (steps 1–9 and 10a). The points below are the 0.7.0-specific parts of it.

**Never publish to PyPI.** `.github/workflows/publish.yml` publishes to PyPI whenever a GitHub Release is *published* (`on: release: types: [published]`) or the workflow is dispatched by hand. So:
- Don't create or publish a GitHub Release, even a draft you might later publish.
- Don't dispatch that workflow.
- Make sure the tag push alone can't trigger it; check the workflow before the owner pushes the tag.

1. Bump `pyproject.toml` to `0.7.0`.
2. Update the README install section:
   - The recommended install is from the git tag, e.g. `uv tool install git+https://github.com/adewale/skill-eval-harness@v0.7.0`.
   - Say plainly that PyPI still carries 0.6.0, which lacks everything in this release.
   - Fix lines `:61`, `:67`, `:114-130` and every "since 0.6.0 / unreleased" reference.
3. Cut `CHANGELOG.md`: move "Unreleased" under `## 0.7.0 (git tag only; not on PyPI)`. Lead with **Breaking** (manifest changes, skill mount layout / hash changes, trigger identity bump, the results-change section from B), then Added, Fixed, and Known limitations (unverified backends per D2, forced-load scope per D6).
4. In `docs/upgrading.md`, write a complete 0.6.0 → 0.7.0 path: manifest edits, re-prepare, which saved runs, verdicts and trigger reports are invalidated, and why the numbers moved.
5. Replace the README's headline example with real E4/E5 output (see E).
6. Run the full validation block plus `scripts/check_installed_wheel.py` at the release commit. Confirm the same gates `publish.yml` would run all pass on that commit, by running them locally, not by triggering the workflow.
7. Prepare the annotated tag message. **The owner pushes `v0.7.0`** (D12).

---

## 4. Definition of done

- B1–B5, C and D merged, each with a failing-then-passing test. E2, E3, E7 and E8 pass, which demonstrates that the fixes work on real or model-free runs.
- E1, E4, E5, E6 and E9 completed, with results committed as summaries. The walkthrough is rewritten from E4, and the README example is drawn from E4/E5.
- The §1a skill log exists, and every skill you used as a tool has at least one new captured case (E9).
- Every stale PR in F is closed with an explanatory comment. Every other open PR has a recorded disposition, and every deferred item has an issue or a TODO.md entry.
- Version, changelog, upgrade guide and README agree with each other and with the code, and say clearly that 0.7.0 is git-tag only. The full CI suite is green on the release commit. Nothing was published to PyPI.
- Total real-model spend is reported.

## 5. Reporting

- **First report**, before writing code:
  - which defaults (Section 2) you are applying
  - which findings you reproduced or could not reproduce
  - what each portfolio skill actually does and how you'll use it (§1a)
  - your PR plan, with order
- **After each merge-ready PR:** one line with link, what changed, and any number that moved.
- **Before Workstream E:** the eval plan with repeats, models and an estimated cost. This is for the record, not for approval; proceed unless the owner objects.
- **Final report:** the definition-of-done checklist with evidence (PR links, run summaries, skill log, spend), plus the open questions left for the owner.
