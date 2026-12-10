# rak200/.github

[![Latest tag](https://img.shields.io/github/v/tag/rak200/.github?sort=semver)](https://github.com/rak200/.github/tags)

The GitHub-native machinery of the rak200 ecosystem: what the platform itself reads.

| What | Where | How it reaches a repository |
| --- | --- | --- |
| Reusable CI workflows | [`.github/workflows/`](.github/workflows) | referenced by each repo's thin caller, at an exact tag |
| Branch and tag rulesets | [`rulesets/`](rulesets) | applied per repo via `gh api` at onboarding, verified by read-back |
| Issue templates, PR template | [`.github/`](.github) | inherited natively by every repo without one |
| `CONTRIBUTING`, `SECURITY`, `CODE_OF_CONDUCT` | repository root | inherited natively |

**This repository is not the baseline.** The conventions, the lifecycle document, the scaffold
and the onboarding script live in **[rak200/workflow](https://github.com/rak200/workflow)**, which
travels into each repository as the `.rak200/` submodule. The split is deliberate: this repository
holds only what GitHub reads on its own, so that everything *else* can be versioned and pinned per
consumer instead of silently tracking a moving target.

## The pipeline

One reusable workflow holds the pipeline; each repository carries a thin caller so the required
check keeps a stable name.

- **`base.yml`** — language-agnostic: the seeded-file conformance check, README mirror badges,
  documentation coverage, roadmap pruning, `gitleaks`, and the aggregator. A repository with no
  language calls it directly.
- **`php.yml`** and **`js.yml`** — call `base.yml`, add that language's matrix (`validate →
  install → lint → analyse → test → coverage floor → scanners`), then the **mutation floor as a job
  of its own**, and aggregate them in their own gate.

  The floor is a separate job because it is the one step whose cost is unlike the rest. Sharing the
  matrix job's budget it got the remainder, and on a pull request that rewrote two source files
  that remainder ran out mid-run — with no survivors found and seventeen of nineteen minutes spent.
  A job that exceeds `timeout-minutes` is recorded as *cancelled*, which the gate below blocks
  correctly and reports as a cancellation rather than as a floor that was measured and missed.

  `php.yml` has one job more, **the databases**, off unless the caller passes `databases: true`,
  which only the `php-database` variant does. It starts MariaDB and PostgreSQL beside the matrix
  and runs the suite's `database` group against them, with a skip failing, so a repository whose
  code executes SQL tests it on the engines it claims. The gate requires the job where it is on
  and refuses it where it is off. rak200/workflow's
  [RFC 0001](https://github.com/rak200/workflow/blob/master/docs/proposals/0001-databases-in-the-pipeline.md)
  holds the measurements behind its shape.

```yaml
jobs:
  ci:
    uses: rak200/.github/.github/workflows/php.yml@1.0.0   # exact tag, never a moving alias
    with:
      php-versions: '["8.4", "8.5"]'
```

**The required check is `ci / gate`, and the name is not incidental.** A caller job invoking a
reusable workflow publishes `<caller job> / <callee job>`, and that name fans out per matrix cell
— so requiring a matrix check breaks at the next version bump. Two names are therefore
conventions: the caller's job is `ci`, and every reusable workflow's last job is `gate`.

Two lines inside the aggregator are rules rather than style, and both were earned by measuring a
gate that looked green and enforced nothing: **`if: always()`** (omit it and a skipped required
check counts as *satisfied*) and **equality with `success`** (inequality with `failure` lets a
cancelled run through).

## Changing the pipeline

This repository's own caller resolves the workflows with `./`, which pins them to the pull
request's commit — so a change to `base.yml` is exercised by the pull request that makes it. That
covers the **shape**, not the languages: a change to `php.yml` or `js.yml` is only genuinely tested
by a pull request in a repository of that language, pointing at the branch.

**A gate that has never failed has never been tested.** After changing one, make it fail on purpose
once and confirm it blocks; `.rak200/CONTINGENCIES.md` §3 carries the canary for each gate.

## Versioning

Tags are bare SemVer (`1.0.0`, no `v`). Consumers pin an exact tag: pipeline releases and
conventions releases have different cadences and must not couple.
