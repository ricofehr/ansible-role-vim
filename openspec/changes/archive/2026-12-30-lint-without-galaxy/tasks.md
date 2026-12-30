## 1. Lint without Galaxy

- [x] 1.1 Add `requirements.txt` pinning `ansible-core==2.22.1` and `ansible-lint==26.11.1`
- [x] 1.2 Rewrite `.github/workflows/ansible-lint.yml` (job `build`, name `Ansible Lint`): `runs-on: yakir`, timeout, `permissions: contents: read`, pinned checkout without persisted credentials, pinned `actions/setup-python` (3.13), `pip install -r requirements.txt`, `ansible-lint --offline`
- [x] 1.3 Check locally that `ansible-lint --offline` passes with the pinned tools and no collection installed

## 2. Runners

- [x] 2.1 Replace `.github/workflows/openspec-archive.yml` by the current verbatim copy of the shared workflow (on `yakir`)
- [x] 2.2 Add `.github/actionlint.yaml` declaring the `yakir` label; actionlint clean on all workflows

## 3. Live check

- [x] 3.1 On the PR: `Ansible Lint` runs on a `yakir-ansible-role-vim` runner pod and passes Done: on PR #10, both runs passed on `yakir-ansible-role-vim` runner pods (e.g. `yakir-ansible-role-vim-runner-c4g7p`), profile `production`.

## 4. Follow-ups asked during review

- [x] 4.1 Add `.github/dependabot.yml` (weekly, minor/patch grouped per ecosystem) for every manifest Dependabot supports; list the uncovered pins in its header. Validated with `check-jsonschema --builtin-schema vendor.dependabot`
