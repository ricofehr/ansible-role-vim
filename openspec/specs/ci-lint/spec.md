# ci-lint Specification

## Purpose

How the role is linted in CI: ansible-lint at the production profile, with pinned tools, on the cluster's self-hosted runners, and without depending on Ansible Galaxy being up.

## Requirements

### Requirement: The Ansible lint runs with pinned tools and without Galaxy
The `build` job (check `Ansible Lint`) SHALL run on every push and pull request, install the
`ansible-core` and `ansible-lint` versions pinned in `requirements.txt`, and run
`ansible-lint --offline`. It SHALL NOT download anything from Ansible Galaxy.

#### Scenario: Galaxy is unavailable
- **WHEN** Ansible Galaxy answers with an error and a pull request is opened
- **THEN** the `Ansible Lint` check runs ansible-lint and its result depends only on the lint

#### Scenario: A lint violation fails the check
- **WHEN** a pull request introduces a violation of the `production` profile
- **THEN** the `Ansible Lint` check fails

### Requirement: CI jobs run on the cluster runners
Every CI job of the repository SHALL run on the cluster's self-hosted runners
(`runs-on: yakir`), and `.github/actionlint.yaml` SHALL declare the `yakir` label.

#### Scenario: A job starts
- **WHEN** any workflow job of the repository starts
- **THEN** it runs on a runner of the `yakir-ansible-role-vim` scale set, not on a GitHub-hosted
  runner
