# Hardening collection for Ansible
[![CI](https://github.com/hoeze-org/ansible-collection-hardening/actions/workflows/ansible-test.yml/badge.svg)](https://github.com/hoeze-org/ansible-collection-hardening/actions/workflows/ansible-test.yml)

This collection provides roles that harden Linux services. Its first role,
`hoeze.hardening.sshd_crypto`, restricts the algorithms of the OpenSSH server to ones
without NIST curves, SHA-1 and CBC. It checks the result on each host, and
restores the previous configuration if a check fails.

## Code of Conduct

This project follows the Ansible Code of Conduct. See [CODE_OF_CONDUCT.md](https://github.com/hoeze-org/ansible-collection-hardening/blob/main/CODE_OF_CONDUCT.md).

## Communication

* Report bugs and request features in the [issue tracker](https://github.com/hoeze-org/ansible-collection-hardening/issues).
* Report security vulnerabilities privately, as described in [SECURITY.md](https://github.com/hoeze-org/ansible-collection-hardening/blob/main/SECURITY.md).

## Contributing to this collection

Read [CONTRIBUTING.md](https://github.com/hoeze-org/ansible-collection-hardening/blob/main/CONTRIBUTING.md) first. It explains the commit message format, the tests and the releases.

## Tested with Ansible

CI tests this collection against ansible-core 2.20 and 2.22 on each pull request, on each push to main and once a week. These are the lowest and the highest supported ansible-core series.

The integration tests are Molecule scenarios. They run each role against systemd containers of all supported systems. See [CONTRIBUTING.md](https://github.com/hoeze-org/ansible-collection-hardening/blob/main/CONTRIBUTING.md#tests).

## External requirements

The collection needs nothing on the controller besides ansible-core.

The `sshd_crypto` role supports these target systems:

- RHEL 9 and 10, and rebuilds such as AlmaLinux and Rocky Linux
- Debian 12 and 13
- Ubuntu 22.04, 24.04 and 26.04

On other systems, the role fails before it changes anything. On the target, systemd must manage sshd. D-Bus must run (package `dbus`), because the role runs `sshd -t` and `sshd -T` with `systemd-run --wait --pipe`. The ssh client must be installed. The role asks it which algorithms OpenSSH supports, and connects with it from the host to its own sshd. The role installs neither.

## Included content

### Roles

| Name | Description |
| ---- | ----------- |
| [hoeze.hardening.sshd_crypto](https://github.com/hoeze-org/ansible-collection-hardening/blob/main/roles/sshd_crypto/) | Restrict the sshd algorithms to ones without NIST curves, SHA-1 and CBC |

## Using this collection

### Installing the Collection from Ansible Galaxy

Before using this collection, you need to install it with the Ansible Galaxy command-line tool:
```bash
ansible-galaxy collection install hoeze.hardening
```

You can also include it in a `requirements.yml` file and install it with `ansible-galaxy collection install -r requirements.yml`, using the format:
```yaml
---
collections:
  - name: hoeze.hardening
```

To upgrade the collection to the latest version, run:
```bash
ansible-galaxy collection install hoeze.hardening --upgrade
```

See [using Ansible collections](https://docs.ansible.com/ansible/devel/user_guide/collections_using.html) for more details.

## Usage of the `sshd_crypto` role

```yaml
---
- name: Harden sshd
  hosts: all
  become: true
  roles:
    - hoeze.hardening.sshd_crypto
```

Ansible runs no more tasks on a host after a task fails there. Run the role in its own play at the end of the playbook, so that a failure of the role skips no other tasks.

Before the first run, check the list in [Before the rollout](https://github.com/hoeze-org/ansible-collection-hardening/blob/main/roles/sshd_crypto/README.md#before-the-rollout) of the role README. It names the keys, certificates and clients that stop working after the run.

The [role README](https://github.com/hoeze-org/ansible-collection-hardening/blob/main/roles/sshd_crypto/README.md) explains the policy, the variables, how the role applies the configuration, and how to verify or undo it.

## Release notes

See the [changelog](https://github.com/hoeze-org/ansible-collection-hardening/blob/main/CHANGELOG.md) and the [releases page](https://github.com/hoeze-org/ansible-collection-hardening/releases). release-please generates both from Conventional Commit messages.

## Licensing

GNU General Public License v3.0 or later. See [LICENSE](https://github.com/hoeze-org/ansible-collection-hardening/blob/main/LICENSE) for the full text.
