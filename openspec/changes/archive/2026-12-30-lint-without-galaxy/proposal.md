# Proposal

## Why

The `Ansible Lint` check (job `build`) depends on the `ansible/ansible-lint` action, which
installs collections from Ansible Galaxy before linting. Galaxy has answered
`503 Service Unavailable` for days, so the check cannot be trusted: a Galaxy outage and a real
lint failure look the same. Both workflows of the repository also still run on GitHub-hosted
runners, while every pipeline is meant to run on the cluster's self-hosted runners.

## What Changes

- The `build` job no longer uses the `ansible/ansible-lint` action. It installs the pinned
  `ansible-core` and `ansible-lint` from a new `requirements.txt` with a pinned
  `actions/setup-python`, then runs `ansible-lint --offline`. Nothing is fetched from Galaxy.
- The role lints without any collection (its one collection module,
  `community.general.homebrew`, is only a name to ansible-lint), so no collection is installed.
- The `build` job runs on `runs-on: yakir`, with a timeout, a read-only token and a pinned
  checkout that does not keep credentials.
- `openspec-archive.yml` is refreshed to the current verbatim copy of the shared workflow, which
  already runs on `yakir`.
- New `.github/actionlint.yaml` declares the `yakir` runner label.
- The check name (`Ansible Lint`) does not change.

## Capabilities

### New Capabilities
- `ci-lint`: how the repository's CI lints the role and where its jobs run.

### Modified Capabilities

## Impact

- Branch: `ci/lint-without-galaxy`
- Files: `.github/workflows/ansible-lint.yml`, `.github/workflows/openspec-archive.yml`
  (verbatim copy), `.github/actionlint.yaml` (new), `requirements.txt` (new).
- No change to the role itself. PR title type `ci`: no release.
- Needs the `yakir-ansible-role-vim` runner scale set (already live).
