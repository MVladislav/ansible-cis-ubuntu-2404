# Contributing

Thanks for taking the time to contribute to this role.

## Project

An Ansible role that applies the hardening recommendations of the
**CIS Ubuntu Linux 24.04 LTS Benchmark v1.0.0** to Ubuntu 24.04 hosts.

## Development setup

Use the Python version listed in this repository's CI workflow. Keep tools and
project dependencies inside a virtual environment; this avoids system Python
installation restrictions.

```sh
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install --upgrade pip
python3 -m pip install -r requirements-dev.txt
uv pip install -r requirements.txt
ansible-galaxy collection install -r requirements.yml
prek install
```

## Testing

A `default` alias points to this role's newest supported Ubuntu scenario. Bare
`molecule test` runs that scenario; pass `-s <scenario>` to choose another. CI
runs every supported scenario.

Run the full molecule scenario (Docker based, Ubuntu 24.04):

```bash
molecule test -s ubuntu2404
```

Run only the linters:

```bash
prek run --all-files
ansible-lint
```

CI runs the lint and Molecule checks on every pull request targeting `main`.

## Rule conventions

- One task per recommendation, named `SECTION<n> | <cis-id> | <title>`.
- Rule switches live in `defaults/main.yml` as
  `cis_ubuntu2404_rule_<section>_<id>` and must be `true`/`false`.
- Tags: `rule_<section>_<level>` plus `server_l1`, `server_l2`,
  `workstation_l1`, `workstation_l2`.
- Non-CIS additions are marked `EXTENDED` in the task name.

## Pull requests

Use the pull request template and describe:

- what the change does and which CIS recommendation(s) it affects (if any)
- how it was tested (molecule scenario, manual steps)

Keep commits small and use conventional commit messages
(`feat:`, `fix:`, `refactor:`, `chore:`, `docs:`).
