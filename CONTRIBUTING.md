# Contributing

Refer to the [Ansible community guide](https://docs.ansible.com/ansible/devel/community/index.html).

## Commit and pull request titles

Releases are automated with [release-please](https://github.com/googleapis/release-please), which
derives the next version and the `CHANGELOG.md` entries from commit messages. Pull requests are
squash-merged, so the **pull request title** becomes the commit message and must follow
[Conventional Commits](https://www.conventionalcommits.org/):

```
<type>[optional scope]: <description>
```

`.github/workflows/check-pr.yml` enforces this. Accepted types are `feat`, `fix`, `chore`, `docs`,
`refactor`, `test`, `ci`, `build`, `perf`, `style` and `revert`. The description must start with a
lowercase letter and must not end with a period.

`feat` bumps the minor version. `fix`, `perf` and `revert` bump the patch version. A `!` after the
type bumps the major version, whatever the type. A `BREAKING CHANGE:` footer does the same. Only
these commits appear in the changelog and start a release. Commits of the other types ship with the
next release.

## Tests

`.github/workflows/ansible-test.yml` runs the sanity tests, the Molecule scenarios and a lint of the
collection docs.

The sanity tests need the collection in an `ansible_collections/hoeze/hardening` directory. Run
them there with:

```sh
ansible-test sanity --docker default
```

To lint the collection docs as CI does, install `docs.txt` in a virtual environment
with Python 3.13. Then run the lint from the root of the repository:

```sh
pip install --require-hashes -r .github/requirements/docs.txt
antsibull-docs lint-collection-docs . --plugin-docs
```

The integration tests are the Molecule scenarios in `extensions/molecule`. They start one systemd
container per supported system with podman, run the role, connect with weak and strong algorithms,
and run failure cases. Install their requirements in a virtual environment with Python 3.13.
`molecule.txt` also pins an ansible-core. To test another branch, install it after `molecule.txt`,
so that it replaces the pinned one:

```sh
pip install --require-hashes -r .github/requirements/molecule.txt
pip install https://github.com/ansible/ansible/archive/stable-2.22.tar.gz
ansible-galaxy collection install -r extensions/molecule/requirements.yml
```

Run `ansible-galaxy` and Molecule from the root of the repository.

The controller also needs podman and the OpenSSH client (`ssh` and `ssh-keygen`) 8.5 or later, the
first version with `sntrup761x25519-sha512@openssh.com`. The strict KEX check for Terrapin
(CVE-2023-48795) also needs 9.6 or later, or a distribution client with a backport of the strict
KEX fix. With another client, only this check fails.

From the root of the repository, run all scenarios on all hosts of
`extensions/molecule/inventory/hosts.yml` with:

```sh
molecule test --all
```

`MOLECULE_DISTRO` limits the run to one system. Its value is a host name of
`extensions/molecule/inventory/hosts.yml`, for example `el9`:

```sh
MOLECULE_DISTRO=el9 molecule test --all
```

The `default` scenario starts the containers, runs the role for the first time and takes the
baseline that the other scenarios compare against. So run another scenario together with
`default`, in this order:

```sh
molecule test -s default -s edge_cases
```

The scenarios run podman rootless. `PODMAN_ROOTFUL=true` makes them run podman as root, as the CI
does. This needs sudo without a password prompt. If package installs fail during the image build,
for example behind a proxy, set `PODMAN_BUILD_OPTS=--network=host`. The containers publish their
sshd on 127.0.0.1, on the `ansible_port` values in `hosts.yml`. These ports must be free.

### Run the hosts in parallel

A parallel run gives each host its own `molecule test --all` with `MOLECULE_DISTRO`, its own git
worktree and its own `ANSIBLE_HOME`. With ansible-core 2.22 and `PODMAN_ROOTFUL=true`, it takes
about 7 minutes for all hosts. el10 is the slowest host and sets this time.

Each host needs its own worktree and its own `ANSIBLE_HOME`, because every scenario installs the
collection into the checkout and keeps its state below `ANSIBLE_HOME`. Keep `ANSIBLE_HOME` short,
for example `/tmp/ah/el9`, because ssh limits the path of a ControlPath socket to 108 bytes.

Run these commands for each host of `extensions/molecule/inventory/hosts.yml`, each host in its
own shell and all at the same time. The worktree checks out `HEAD`, so commit the changes to test
first. For el9:

```sh
git worktree add --detach ../hardening-el9 HEAD
cd ../hardening-el9
export ANSIBLE_HOME=/tmp/ah/el9
ansible-galaxy collection install -r extensions/molecule/requirements.yml
MOLECULE_DISTRO=el9 molecule test --all > ../el9.log 2>&1
```

### Change the tested ansible-core series

CI tests only the lowest and the highest supported ansible-core series. When a new series comes
out, replace the highest series with it in both matrices of `.github/workflows/ansible-test.yml`, in
"Tested with Ansible" in `README.md` and in the install command in this file. Then change
`.github/requirements/publish.in` and `.github/requirements/docs.in` as their comments describe.
When the lowest series reaches end of life, replace it with the next series in both matrices and in
`README.md`. Then also raise `requires_ansible` in `meta/runtime.yml` and the version in
`roles/sshd_crypto/README.md` under Requirements.

## Releasing

Merging to `main` makes release-please open or update a release pull request that bumps
`version` in `galaxy.yml` and `.release-please-manifest.json` and updates `CHANGELOG.md`. Merging
that pull request tags the release and publishes the collection to Ansible Galaxy via
`.github/workflows/publish.yml`.

If the automatic run fails, run `publish.yml` by hand from `main`, with the tag as `ref`.
