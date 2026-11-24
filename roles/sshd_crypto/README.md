# hoeze.hardening.sshd_crypto

The role restricts the algorithms that sshd offers and accepts. None of them
uses NIST curves, SHA-1 or CBC. On each host, the role asks the ssh client
which of the allowed algorithms OpenSSH supports, and writes only those. If
anything fails, it restores the previous configuration.

## Requirements

- One of these systems: RHEL 9 or 10 and rebuilds such as AlmaLinux and
  Rocky Linux, Debian 12 or 13, Ubuntu 22.04, 24.04 or 26.04. On other
  systems, the role fails before it changes anything.
- ansible-core 2.20 or later, and a Python on the host that this
  ansible-core supports.
- Root privileges (`become: true`).
- systemd manages sshd. The service is `sshd` on RHEL and `ssh` on Debian
  and Ubuntu.
- The D-Bus system bus runs (`dbus.service`), because the role runs
  `sshd -t` and `sshd -T` with `systemd-run`. On Debian and Ubuntu, install
  the package `dbus` if it is missing. Without D-Bus, the role fails before
  it changes anything, also in check mode.
- The ssh client is installed: `openssh-clients` on RHEL, `openssh-client`
  on Debian and Ubuntu. The role asks it which algorithms OpenSSH supports,
  and needs it for the connection checks. Without it, the role fails before
  it changes anything.

## Example playbook

```yaml
- name: Harden sshd
  hosts: all
  become: true
  roles:
    - hoeze.hardening.sshd_crypto
```

Ansible runs no more tasks on a host after a task fails there. Run the role
in its own play at the end of the playbook, so that a failure of the role
skips no other tasks.

## Role variables

| Variable | Default | Description |
|---|---|---|
| `sshd_crypto_allowed` | see [Policy](#policy) | The allowed algorithms per sshd keyword. The role writes the ones that sshd supports. |
| `sshd_crypto_required` | `[curve25519-sha256]` | The role fails if sshd does not support one of these. |
| `sshd_crypto_host_keys` | `[/etc/ssh/ssh_host_ed25519_key, /etc/ssh/ssh_host_rsa_key]` | The only host keys that sshd loads. |
| `sshd_crypto_required_rsa_size` | `2048` | The smallest RSA key, in bits, that sshd accepts for user keys (`RequiredRSASize`). The RSA host keys must have at least this size. It must be 1024 or more. See [RSA key size](#rsa-key-size). |
| `sshd_crypto_check_user` | `sshd-hardening-check` | The user for the login check after the role applied the configuration. It does not need to exist. See the note on `PerSourcePenalties` in [Running the role](#running-the-role). |
| `sshd_crypto_check_weak_kex` | `ecdh-sha2-nistp256` | A key exchange that the policy does not allow. The connection checks use it to read the lists that the running sshd offers, without a login. It must not be in `KexAlgorithms` of `sshd_crypto_allowed`. |

The defaults are in
[defaults/main.yml](https://github.com/hoeze-org/ansible-collection-hardening/blob/main/roles/sshd_crypto/defaults/main.yml).
The role validates the variables against
[meta/argument_specs.yml](https://github.com/hoeze-org/ansible-collection-hardening/blob/main/roles/sshd_crypto/meta/argument_specs.yml).

`sshd_crypto_allowed` accepts the keywords `KexAlgorithms`, `Ciphers`, `MACs`,
`HostKeyAlgorithms`, `PubkeyAcceptedAlgorithms` and `CASignatureAlgorithms`.
`KexAlgorithms` is required. Any other keyword that is missing keeps the
value of the distribution. Ansible replaces a dictionary variable as a whole,
so an override must list every keyword that the role should set. This
example sets only `KexAlgorithms` and `Ciphers`, without the AES-CTR ciphers:

```yaml
sshd_crypto_allowed:
  KexAlgorithms:
    - mlkem768x25519-sha256
    - sntrup761x25519-sha512
    - sntrup761x25519-sha512@openssh.com
    - curve25519-sha256
    - curve25519-sha256@libssh.org
  Ciphers:
    - chacha20-poly1305@openssh.com
    - aes256-gcm@openssh.com
    - aes128-gcm@openssh.com
```

To keep the role's lists for the other keywords, copy them from
[defaults/main.yml](https://github.com/hoeze-org/ansible-collection-hardening/blob/main/roles/sshd_crypto/defaults/main.yml)
into the override.

## Policy

| Keyword | Allowed |
|---|---|
| `KexAlgorithms` | `mlkem768x25519-sha256`, `sntrup761x25519-sha512`, `sntrup761x25519-sha512@openssh.com`, `curve25519-sha256`, `curve25519-sha256@libssh.org` |
| `Ciphers` | `chacha20-poly1305@openssh.com`, `aes256-gcm@openssh.com`, `aes128-gcm@openssh.com`, `aes256-ctr`, `aes192-ctr`, `aes128-ctr` |
| `MACs` | `hmac-sha2-512-etm@openssh.com`, `hmac-sha2-256-etm@openssh.com`, `umac-128-etm@openssh.com` |
| `HostKeyAlgorithms` | `ssh-mldsa44-ed25519-cert`, `ssh-ed25519-cert-v01@openssh.com`, `rsa-sha2-512-cert-v01@openssh.com`, `rsa-sha2-256-cert-v01@openssh.com`, `ssh-mldsa44-ed25519`, `ssh-ed25519`, `rsa-sha2-512`, `rsa-sha2-256` |
| `PubkeyAcceptedAlgorithms` (user keys) | `ssh-mldsa44-ed25519-cert`, `ssh-ed25519-cert-v01@openssh.com`, `sk-ssh-ed25519-cert-v01@openssh.com`, `rsa-sha2-512-cert-v01@openssh.com`, `rsa-sha2-256-cert-v01@openssh.com`, `ssh-mldsa44-ed25519`, `sk-ssh-ed25519@openssh.com`, `ssh-ed25519`, `rsa-sha2-512`, `rsa-sha2-256` |
| `CASignatureAlgorithms` (CA of user certificates) | `ssh-mldsa44-ed25519`, `ssh-ed25519`, `sk-ssh-ed25519@openssh.com`, `rsa-sha2-512`, `rsa-sha2-256` |

- The `-cert-v01@openssh.com` names and `ssh-mldsa44-ed25519-cert` are
  certificates for the same key types: host certificates (`HostCertificate`)
  in `HostKeyAlgorithms`, and user certificates (`TrustedUserCAKeys`) in
  `PubkeyAcceptedAlgorithms`.
- `CASignatureAlgorithms` restricts the signature of the CA on user
  certificates. Clients check host certificates with their own
  `CASignatureAlgorithms`.
- ML-KEM in `mlkem768x25519-sha256` is a NIST standard. The hybrid stays as
  strong as X25519, even if ML-KEM is broken. The same holds for ML-DSA-44
  in `ssh-mldsa44-ed25519` (OpenSSH 10.6 and later) and ed25519.

### RSA key size

The role writes `sshd_crypto_required_rsa_size` as `RequiredRSASize` where
sshd knows it. OpenSSH added it in 9.1, and RHEL 9.1 to 9.6 have it in
OpenSSH 8.7p1 through a backport. Ubuntu 22.04 (OpenSSH 8.9p1) lacks it and
keeps the limit of 1024 bits. RHEL 9 and 10 already have 2048 from the crypto
policy. On Debian 12 and 13 and on Ubuntu 24.04 and 26.04, the limit rises
from 1024 to 2048 bits. Users with a smaller RSA key, or with a certificate
from a CA with a smaller RSA key, can no longer log in. On every system, the
RSA host keys in `sshd_crypto_host_keys` need at least this size, or the
role fails before it changes anything. Its message says how to replace a
key.

## What sshd supports

The written lists follow the OpenSSH version of each host, also within a
major release. For example, RHEL 9.0 to 9.6 (OpenSSH 8.7p1) lack
`mlkem768x25519-sha256`, and RHEL 9.7 (9.9p1) has it. OpenSSH 10.6 added
the `ssh-mldsa44-ed25519` names. No supported system has them yet.

The role reads the supported algorithms from `ssh -Q`. It assumes that
`/usr/bin/ssh` and `/usr/sbin/sshd` come from the same OpenSSH build, as in
the packages of each supported system. If the ssh client lists a name that
sshd does not know, `sshd -t` rejects the new drop-in, and the role changes
nothing. A name that only sshd knows stays out of the drop-in.

### After an OpenSSH upgrade

The drop-in lists the algorithms that sshd supported when the role ran. A
package upgrade restarts sshd. If the new OpenSSH removed one of these
names, sshd fails at the start, and the host is no longer reachable over
SSH. Before an upgrade, read "Future deprecation" in the release notes of
each OpenSSH release up to the new version. If a name of the policy goes
away, remove it from `sshd_crypto_allowed`, and run the role before the
upgrade. Run it again after each upgrade.

## How the role applies the configuration

The role writes `/etc/ssh/sshd_config.d/10-hardening.conf`. sshd reads this
drop-in only if `/etc/ssh/sshd_config` has the line
`Include /etc/ssh/sshd_config.d/*.conf`. sshd uses the first value of each
keyword. So three places win over the drop-in: a line before the `Include`,
a file in `sshd_config.d` that sorts before `10-hardening.conf`, and a `-o`
option in `/etc/sysconfig/sshd` (RHEL) or `/etc/default/ssh` (Debian,
Ubuntu). If the `Include` is missing, or one of these places sets a keyword
of the role, the check with `sshd -T` fails. The role then restores its
drop-in.

`HostKey` is the exception: sshd loads the `HostKey` lines of all files.
Suppose sshd would also load a host key outside `sshd_crypto_host_keys`, for
example through an active ECDSA `HostKey` line in `/etc/ssh/sshd_config`.
Then the role fails before it reloads sshd, and restores its drop-in. Its
message says which `HostKey` lines to remove. The same happens if another
file also has a `HostKey` line for a key in `sshd_crypto_host_keys`, because
sshd would then load this key twice. Besides its drop-in, the role changes no
configuration file.

### What fails before any change

Before it writes its drop-in, the role checks the system, the variables,
`systemd-run`, the size of the RSA host keys, and the algorithms that sshd
supports. If a check fails, the role changes nothing, and its message says
what to do. If the ssh client is missing, `ssh -Q` fails, and the role
changes nothing either.

### What the rescue rolls back

If a check fails after the role wrote its drop-in, the role restores the
drop-in as it was before the run, or removes it if it did not exist. A
symlinked drop-in comes back as a regular file with the content, mode, owner
and group of its target, and a dangling symlink is removed. If the
role already reloaded sshd, or the reload failed, it reloads sshd again with
the restored drop-in. If `sshd -t` rejects the restored files, it skips this
reload, so a running sshd keeps the configuration that it runs, and a
stopped sshd stays stopped. Then it fails with the original error. If sshd no
longer listens, the rescue reaches the host only over the `ControlPersist`
master connection of the ssh connection of Ansible. `ControlPersist` is on
by default.
With the paramiko connection or with `ControlMaster=no`, no rollback runs on
such a host.

### If sshd does not come back

sshd stays down if it also fails to start with the restored files, for
example because of a port conflict, SELinux, or a failing `ExecStartPre`
(`sshd -t` on Debian and Ubuntu). It also stays down if Ansible loses its
connection during the run, because then no rescue runs. Existing SSH
sessions stay open, but new logins fail.

So run the role on one host first, and then with `serial` in the play.
During the first run, keep an SSH session or a console open on the host.
If sshd stays down, [undo the role](#undo-the-role) from there.

### Undo the role

The role keeps no backup on the host. To undo the role, delete
`/etc/ssh/sshd_config.d/10-hardening.conf`. Then reload sshd:
`systemctl reload sshd` on RHEL, `systemctl reload ssh` on Debian and
Ubuntu. If sshd is stopped, run `systemctl start` with the same unit.

### Connection checks

On every run, the role connects from the host to its own sshd with
`sshd_crypto_check_weak_kex`, and reads the lists that the running sshd
offers. sshd still runs an old configuration if its key exchange, cipher or
MAC list differs from the role's list, or if it offers a host key type that
the role does not allow. The role then reloads sshd, even if no file
changed. After the reload, the lists must match, and a new connection must
complete the key exchange.

## Verify

On the host, run these commands as root. They pass the options of the
systemd unit, as the role does. On Debian and Ubuntu:

```sh
systemd-run --quiet --wait --pipe --collect -p EnvironmentFile=-/etc/default/ssh /usr/sbin/sshd '$SSHD_OPTS' -T | grep -iE '^(kexalgorithms|ciphers|macs|hostkeyalgorithms|pubkeyaccepted[a-z]+|casignaturealgorithms|requiredrsasize|hostkey) '
```

On RHEL:

```sh
systemd-run --quiet --wait --pipe --collect -p EnvironmentFile=-/etc/sysconfig/sshd /usr/sbin/sshd '$OPTIONS' -T | grep -iE '^(kexalgorithms|ciphers|macs|hostkeyalgorithms|pubkeyaccepted[a-z]+|casignaturealgorithms|requiredrsasize|hostkey) '
```

The running sshd shows its lists to a client with `-vv`, also if the key
exchange fails:

```sh
ssh -vv -o KexAlgorithms=ecdh-sha2-nistp256 <host> 2>&1 | grep -A 6 'peer server KEXINIT proposal'
```

From a client, a weak algorithm must fail with "no matching key exchange
method found", "no matching cipher found", "no matching MAC found" or "no
matching host key type found". The MAC test forces a non-AEAD cipher,
because AEAD ciphers use no MAC:

```sh
ssh -o KexAlgorithms=diffie-hellman-group14-sha256 <host>
ssh -o Ciphers=aes128-cbc <host>
ssh -o Ciphers=aes128-ctr -o MACs=hmac-sha2-256 <host>
ssh -o HostKeyAlgorithms=ecdsa-sha2-nistp256 <host>
```

An ECDSA user key must fail with "Permission denied (publickey)". Where
sshd knows `RequiredRSASize`, an RSA user key below
`sshd_crypto_required_rsa_size` bits must fail in the same way.

## Before the rollout

- Users with an ECDSA or `sk-ecdsa` key, or with a certificate for one, can
  no longer log in. They need an ed25519, `sk-ssh-ed25519` or RSA key. Where
  sshd knows `RequiredRSASize`, an RSA key also needs at least
  `sshd_crypto_required_rsa_size` bits (see [RSA key size](#rsa-key-size)).
  This lists the size and type of the keys in the `authorized_keys` files of
  all hosts, for example `3072 (RSA)` or `256 (ECDSA)`, without the keys and
  their comments. A CA key on a `cert-authority` line shows like a user key:

  ```sh
  ansible all -b -m shell -a "cat /root/.ssh/authorized_keys /home/*/.ssh/authorized_keys 2>/dev/null | ssh-keygen -l -f - | sed 's/ .* / /' | sort | uniq -c"
  ```

- A CA with an ECDSA key signs user certificates that sshd no longer
  accepts. The SSH CA of step-ca, for example, has an ECDSA key by default.
  Re-key such a CA to ed25519 or RSA, and issue new certificates, before the
  rollout. The role fails before it reloads sshd if the `TrustedUserCAKeys`
  file has such a CA key. It does not check `cert-authority` lines in
  `authorized_keys` files, and it does not check a `TrustedUserCAKeys` line
  in a `Match` block. A CA with an RSA key must sign with `rsa-sha2-512` or
  `rsa-sha2-256`, not with `ssh-rsa` (SHA-1). `ssh-keygen` does so since
  OpenSSH 8.2.

- sshd no longer offers its ECDSA host key. A client whose `known_hosts` has
  only the ECDSA key of a host asks about the host key again, or fails in
  batch mode. This also applies to Ansible itself and to a jump host
  (`ProxyJump`, `ssh -J`). Check that `known_hosts` has an ED25519 or RSA
  entry for each host:

  ```sh
  ssh-keygen -F <host>
  ```

- A client that trusts a host only through `@cert-authority` in
  `known_hosts` needs a host certificate for the ed25519 or RSA host key
  (`HostCertificate`). A certificate for the ECDSA host key no longer works.
  This lists the certificate settings of sshd on all hosts:

  ```sh
  ansible all -b -m shell -a "grep -riE '^[[:space:]]*(TrustedUserCAKeys|HostCertificate)' /etc/ssh/sshd_config /etc/ssh/sshd_config.d 2>/dev/null"
  ```

- Both files in `sshd_crypto_host_keys` must exist on the host. The role
  does not check this. If one is missing, sshd offers only the other key
  type. A client that knows only the missing type then asks about the host
  key again, or fails in batch mode.

- The RSA host key needs at least `sshd_crypto_required_rsa_size` bits, or
  the role fails before it changes anything. This lists its size on all
  hosts. A new key changes the fingerprint, and the message of the role
  says how to replace the key:

  ```sh
  ansible all -b -m command -a "ssh-keygen -l -f /etc/ssh/ssh_host_rsa_key.pub"
  ```

### Clients

- Clients must support `curve25519-sha256` (OpenSSH 7.4 or later) or
  `curve25519-sha256@libssh.org` (OpenSSH 6.5 or later). They also need one
  of the ciphers, and `ssh-ed25519` or `rsa-sha2-*` for the host key
  (OpenSSH 7.2 or later). With an AES-CTR cipher, they need one of the EtM
  MACs. Old SSH libraries in other tools may fail to connect.
- chacha20-poly1305 and the EtM MACs are only safe against the Terrapin
  attack (CVE-2023-48795) with strict key exchange
  (`kex-strict-s-v00@openssh.com`). In the test containers (November 2026),
  sshd offers it on every system. The client must support it as well
  (OpenSSH 9.6 or later, or a patched version).
- RHEL in FIPS mode has no curve25519. FIPS clients cannot connect, and on
  a FIPS host the role fails before it changes anything.

## What the role does not cover

- On RHEL, crypto-policies no longer control the keywords of this role. The
  other keywords of the crypto policy still apply, for example
  `GSSAPIKexAlgorithms`. On every system, the role keeps the value of the
  distribution for `HostbasedAcceptedAlgorithms`. In the test containers,
  that value contains ECDSA names (NIST curves). If you use GSSAPI key
  exchange or host-based authentication, check these keywords yourself.
- Of the keywords that the role sets, sshd allows only
  `PubkeyAcceptedAlgorithms`, `CASignatureAlgorithms` and `RequiredRSASize`
  in a `Match` block. It allows `TrustedUserCAKeys` there too. For the
  connections that match, such a line overrides the value outside the
  block. `sshd -T` without `-C` does not apply `Match` blocks, so the checks
  of the role do not see such a line.
  The role warns if `/etc/ssh/sshd_config` or a file
  `/etc/ssh/sshd_config.d/*.conf` sets one of these four keywords after a
  `Match` line in the same file, also `PubkeyAcceptedAlgorithms` under its
  old name `PubkeyAcceptedKeyTypes`. The warning names the file, the line
  and the keyword. The role does not follow `Include` lines. So it misses
  such a keyword in a file outside `sshd_config.d`, and in a file that an
  `Include` line in a `Match` block reads. To see the values for one
  connection, run `sshd -T -C user=<user>,host=<host>,addr=<address>` with
  the options of the systemd unit (see [Verify](#verify)).
- The role knows the `EnvironmentFile` and `ExecStart` lines of the stock
  systemd unit of each system. It does not read the unit, so it misses a
  drop-in for the unit that changes these lines.

## Running the role

- From OpenSSH 9.8, sshd adds a penalty to the source address of each
  connection that ends without a login (`PerSourcePenalties`). Once the
  penalty of an address exceeds 15 seconds, sshd refuses the address until
  the penalty runs out. This also holds for the loopback address. The
  penalty runs down in real time, and a reload or restart of sshd clears
  it. Each connection with `sshd_crypto_check_weak_kex` adds 1 second.
  After a reload, the role makes a second such connection and a normal
  connection. The normal connection adds 1 second up to OpenSSH 10.2. From
  10.3 it adds 5 seconds, because `sshd_crypto_check_user` does not exist.
  So the checks of the role stay below the limit. Other failed connections
  from the loopback address count as well, for example from monitoring. An
  existing user as `sshd_crypto_check_user`, or the loopback addresses in
  `PerSourcePenaltyExemptList`, leaves more room. The role does not change
  `PerSourcePenaltyExemptList`.
- On Debian and Ubuntu, the role creates `/run/sshd` if it is missing, and
  sets its owner to root and its mode to 0755, also in check mode. Without
  it, `sshd -t` fails.
- In check mode, the role skips the checks with `sshd -T`, the reload and
  the connection checks after it. It still reads the lists of the running
  sshd, so it reports a change if sshd runs an old configuration.
- The role sees an old configuration of the running sshd only in the lists
  of [Connection checks](#connection-checks), not in
  `PubkeyAcceptedAlgorithms`, `CASignatureAlgorithms` or the loaded host
  keys. Suppose a run wrote the drop-in but did not reload sshd, for example
  because it was interrupted. Then later runs may report no change, while
  sshd still uses the old values of these keywords. In that case, reload
  sshd as in [Undo the role](#undo-the-role).
- To undo the role by hand, follow [Undo the role](#undo-the-role).

## License

GNU General Public License v3.0 or later. See [LICENSE](https://github.com/hoeze-org/ansible-collection-hardening/blob/main/LICENSE).

## Author

Florian R. Hölzlwimmer ([@hoeze](https://github.com/hoeze))
