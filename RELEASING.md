# Releasing

How to cut a release of `skill-eval-harness`. There are two kinds of release:

- **Tag-only release** (the current policy, used for 0.7.0): an annotated git tag on `main`. Users install from the tag. Nothing goes to PyPI.
- **PyPI release**: the tag plus a published GitHub Release. Publishing the GitHub Release triggers `.github/workflows/publish.yml`, which uploads the wheel to PyPI.

Steps 1–9 apply to both. Step 10 differs.

> **The PyPI trap.** `publish.yml` runs on `release: published` and on manual `workflow_dispatch`. Pushing a tag does **not** trigger it. But creating and publishing a GitHub Release from that tag does, and so does pressing "Run workflow". For a tag-only release, never create a GitHub Release and never dispatch that workflow. A PyPI version number can never be reused, even after the release is deleted.

Throughout, `X.Y.Z` is the new version and `P.Q.R` is the previous release.

---

## 1. Decide the scope

- Read the `## Unreleased` section of `CHANGELOG.md` end to end. Everything in it ships.
- Pick the version. While the project is `0.x`, breaking changes bump the minor version (`0.6.0` → `0.7.0`) and fixes-only releases bump the patch.
- List anything that should land first. Every open PR that is not in the release should be deliberately deferred, not forgotten.

## 2. Run live verification, if it is due

CI never runs a real agent. If the release touches a runner, an adapter, or the stop, served-model or effort checks, or if an agent CLI has had a new version since the last verification, run the matching checks in [`docs/live-verification.md`](docs/live-verification.md) on a machine with credentialed CLIs.

- Record the CLI versions you used.
- Commit any recorded fixtures (after reading them for tokens, emails, home paths and session ids).
- In the changelog, label any backend you did not re-verify as "not re-verified for X.Y.Z".

## 3. Bump the version

- `pyproject.toml`: `version = "X.Y.Z"`. This is the only place the package version lives; `publish.yml` refuses a tag that is not exactly `v` + this value.
- Search for the old version and decide on each hit:

  ```sh
  grep -rn "P.Q.R" --include='*.md' --include='*.py' --include='*.toml' . | grep -v CHANGELOG.md
  ```

  - **Update:** install instructions and "the current release" wording.
  - **Leave alone:** historical statements ("harness <= 0.6.0 inferred …"), the upgrade guide's older sections, and `LESSONS_LEARNED.md`.
  - **Decide case by case:** example manifests that declare `"version": ">=P.Q.R"` for the harness. Bump them only if they now rely on something new in X.Y.Z.

## 4. Cut the changelog

In `CHANGELOG.md`:

1. Rename `## Unreleased` to `## vX.Y.Z — YYYY-MM-DD` (the same heading style as earlier releases). For a tag-only release, add a line under the heading: `Git tag only; not published to PyPI.`
2. Order the entries: **Breaking** first (manifest changes, invalidated saved runs or reports, changed numbers), then Added, Fixed, and **Known limitations** (unverified backends, scope caveats).
3. Add a fresh, empty `## Unreleased` section above it.

## 5. Write the upgrade path

- Add a `P.Q.R → X.Y.Z` section to [`docs/upgrading.md`](docs/upgrading.md). Cover:
  - the manifest edits users need
  - whether to re-run `prepare`
  - which saved runs, judge verdicts and trigger reports are invalidated, and why
  - any reported number whose meaning or value changed
- Update the upgrade row in [`docs/README.md`](docs/README.md) ("How do I upgrade the harness from P.Q.R to X.Y.Z?") and the matching `TODO.md` journey entry.
- Replace any "unreleased" or "since P.Q.R" wording in living docs with the version number.

## 6. Update the README's install section

- **Tag-only release:**
  - Make the recommended install the tag:

    ```sh
    uv tool install git+https://github.com/adewale/skill-eval-harness@vX.Y.Z
    uvx --from git+https://github.com/adewale/skill-eval-harness@vX.Y.Z skill-benchmark --help
    ```

  - State plainly which version PyPI carries and that it lacks this release.
  - Keep the `@main` snapshot instructions.
- **PyPI release:** update the `==X.Y.Z` pin lines.

## 7. Refresh the docs the release touches

- If code that docs cite by line moved, run `python3 scripts/fix_doc_refs.py`.
- Any "Real output" block in the docs should be real output from this version. If it is stub output, say so.
- Every new command, flag, finding kind or module must already be documented; the guard tests (`test_consolidation_guards.py`, `test_doc_facts.py`, `test_doc_links.py`) fail otherwise.

## 8. Run the release gates locally

These mirror the gates in `publish.yml`, which only runs when a GitHub Release is published. For a tag-only release, this is the only time they run against the release commit, so run all of them. Start from a clean checkout of the release commit, on the oldest supported Python (3.10) and the newest one in CI:

```sh
python -m pip install -e ".[test]"
python -m py_compile *.py scripts/*.py examples/adewale-workspace/*.py examples/demo-skill/*.py type_tests/*.py tests/*.py
ruff check .
ty check --error-on-warning
python -m unittest discover tests -v
python scripts/check_test_collection_parity.py

rm -rf dist && python -m pip install --upgrade build twine && python -m build
python -m twine check dist/*
python scripts/check_installed_wheel.py --wheel dist/*.whl
```

Then smoke the built wheel in a fresh venv, the way `publish.yml` does:

```sh
python -m venv /tmp/release-smoke
/tmp/release-smoke/bin/python -m pip install dist/*.whl
/tmp/release-smoke/bin/python -c "import importlib.metadata as m; print(m.version('skill-eval-harness'))"   # must print X.Y.Z
/tmp/release-smoke/bin/skill-benchmark --help
/tmp/release-smoke/bin/skill-pi-trigger-eval --help
/tmp/release-smoke/bin/skill-trigger-matrix --help
```

Finally, run the offline demo end to end (`examples/demo-skill/`) and check that its output matches what the README shows.

## 9. Land the release commit on `main`

- Open one PR containing steps 3–7 only: version, changelog, upgrade guide, README and doc refreshes. No code changes.
- Merge it, and wait for CI on `main` to pass on the merge commit. CI runs on pushes to `main`, not on tags, so this green run is the CI record for the release.
- Note the merge commit SHA. That exact commit gets the tag.

## 10. Tag, then publish (or not)

Create an annotated tag on the merge commit and push it:

```sh
git fetch origin main
git checkout <merge-commit-sha>
python -c "import tomllib; print(tomllib.load(open('pyproject.toml','rb'))['project']['version'])"   # must print X.Y.Z
git tag -a vX.Y.Z -m "vX.Y.Z

<two or three lines: headline changes, breaking changes, link to the CHANGELOG section>"
git push origin vX.Y.Z
```

### 10a. Tag-only release

- **Stop here on GitHub.** Do not create a GitHub Release and do not run "Publish to PyPI".
- Verify the tag installs, from a clean environment:

  ```sh
  uv tool install --force git+https://github.com/adewale/skill-eval-harness@vX.Y.Z
  skill-benchmark --help
  uv tool list | grep skill-eval-harness   # shows X.Y.Z
  ```

- Check the Actions tab: no "Publish to PyPI" run should exist for this tag.

### 10b. PyPI release

- On GitHub, create a Release from tag `vX.Y.Z`. Use the CHANGELOG section as the notes, then publish it. This starts `publish.yml`.
- `publish.yml` runs in the `pypi` environment (trusted publishing). Approve the environment if it asks, and watch the run. It repeats every gate from step 8, checks that the tag matches `pyproject.toml`, and uploads.
- Verify: `uv tool install --force skill-eval-harness==X.Y.Z && skill-benchmark --help`.
- If the workflow fails before the upload step, fix it on `main` and cut `X.Y.Z+1`, or delete and recreate the tag. Recreating is only safe if nothing was uploaded and nobody has installed from the tag. If it fails after uploading, the version is spent; cut the next patch.

## 11. After the release

- Confirm `CHANGELOG.md` on `main` has an empty `## Unreleased` section ready for new entries.
- Close the issues the release resolves, citing the version.
- Tell consumers, especially the skill repos whose manifests pin the harness, about breaking changes and the upgrade guide.
- Write down anything about this procedure that surprised you, here or in `LESSONS_LEARNED.md`.

## If something goes wrong

- **Tag on the wrong commit, not yet installed by anyone:** `git push origin :refs/tags/vX.Y.Z`, delete it locally, re-tag the right commit and push again. Announce nothing until it's right.
- **Tag already used by others:** don't move it. Fix forward with `X.Y.Z+1`.
- **Accidentally published to PyPI:** the version cannot be withdrawn and reused. Yank it on PyPI if it is harmful (yanking hides it from resolvers that don't pin it), and decide whether to keep publishing from then on.
