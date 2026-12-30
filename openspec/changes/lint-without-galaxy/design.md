# Design

## Context

The `build` job used `ansible/ansible-lint@v25.2.1`, which installs the collections it finds
(and the action's own dependencies) from Galaxy. The self-hosted `yakir` runners use GitHub's
stock runner image: git, curl and sudo, but no python3 and no Docker daemon, so neither the
action's container nor a bare `pip` works there.

## Goals / Non-Goals

**Goals:** the lint result depends only on the repository and on pinned tools; every job of the
repository runs on `yakir`; the check name stays.

**Non-Goals:** linting with collection argument specs; adding other linters or a release flow.

## Decisions

- **Pinned tools, no action.** `actions/setup-python` (pinned by commit, Python 3.13) provides
  python on the runner; `pip install -r requirements.txt` installs `ansible-core==2.22.1` and
  `ansible-lint==26.11.1`; `ansible-lint --offline` is the same command a local run uses, and
  `--offline` stops ansible-lint from installing requirements itself.
- **No collections (KISS).** The role uses one collection module, `community.general.homebrew`.
  ansible-lint at the `production` profile passes without the collection installed: it only logs
  that it cannot resolve the module. Installing `community.general` would add argument checks for
  one task at the price of a Galaxy dependency or a source fallback to maintain; not worth it
  today. If a future rule needs the collection, pin it in a `requirements.yml` and install it
  with a Galaxy-then-GitHub fallback.
- **Shared workflow replaced, not edited.** `openspec-archive.yml` is a verbatim copy of the
  shared file; the current upstream copy already targets `yakir`, so it is copied again as is.
- **actionlint config.** `.github/actionlint.yaml` declares `yakir` so actionlint accepts the
  label.

## Risks / Trade-offs

- A typo in a `community.general.homebrew` argument is not caught by the lint (it never was
  reliably: the old action installed whatever Galaxy served at the time).
- `setup-python` downloads Python from GitHub at each run; a GitHub outage still fails the job,
  but GitHub hosts the repository anyway.
- The job needs the `yakir-ansible-role-vim` scale set; if it is gone the check stays queued.

## Follow-ups

- **Dependabot.** Weekly updates for GitHub Actions, the pip-pinned lint tools and every other supported manifest; Galaxy collections have no Dependabot ecosystem, so they stay manual (with their fallback line).
