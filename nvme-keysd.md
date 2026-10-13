# nvme-keysd

nvme-keysd loads TLS PSKs for NVMe/TCP into the kernel's `.nvme` keyring. It
reads the keys from encrypted systemd credentials. Because of this, the keys do
not appear in plain text in `nvme-fabrics.conf`. The kernel finds the key in the
keyring when `nvme connect` or nvme-discoverd connects with TLS.

nvme-keysd is a **technology preview**. It is disabled by default. Build with
`-Dnvme-keysd=enabled` to try it. It requires the `fabrics` build option,
OpenSSL, libkeyutils and libsystemd 257 or later. At runtime it needs systemd
257 or later.

The design is discussed in
[issue #3719](https://github.com/linux-nvme/nvme-cli/issues/3719). Comments
there are welcome.

## Why does it exist?

TLS for NVMe/TCP uses a pre-shared key (PSK). The kernel reads the PSK from the
`.nvme` keyring. Without nvme-keysd, there are two ways to get a PSK there (see
[How to set up TLS for NVMe-TCP](How-to-set-up-TLS-for-NVMe‐TCP)):

- Write the PSK in plain text into `/etc/nvme/tls-keys`. A udev rule imports
  this file when the `nvme_tcp` module loads.
- Write the PSK in plain text as `tls-key` in `nvme-fabrics.conf`.

In both cases the key is stored in plain text on disk. Anyone who can read the
file or a backup of it has the key.

With nvme-keysd, the PSK is stored encrypted on disk. systemd decrypts it with
the TPM2 chip or a host key. `nvme-fabrics.conf` contains only the name of the
credential, not the key itself.

The plain-text methods keep working. Nothing changes for existing
configurations.

## How it works

`nvme-keysd.service` is a oneshot unit. At boot, it does the following:

1. It runs `nvme-keysd --should-start`. If no entry in `nvme-fabrics.conf` has
   a `key-source` other than `inline`, the unit stops here. It does not load
   any module.
2. It loads the `nvme_keyring` module. This module creates the `.nvme` keyring.
3. nvme-keysd reads `nvme-fabrics.conf`. For each entry with
   `key-source = systemd-creds`, it decrypts the named credential through
   systemd-creds.
4. It writes the PSK into the keyring. The key identity contains the host NQN
   and the subsystem NQN, as with `nvme connect`.
5. It exits.

Later, a connection with TLS finds the key in the keyring. The connection does
not use the `tls-key` value. The kernel searches the keyring by host NQN and
subsystem NQN.

## Usage

Create a PSK in the NVMe PSK interchange format
(`NVMeTLSkey-1:<hmac>:<base64 data>:`). `nvme keys gen-tls-psk` creates keys in
this format. See [The `nvme keys` Plugin](nvme-keys-Plugin).

Encrypt the key into the credential directory:

```bash
systemd-creds encrypt psk.txt /etc/nvme/creds/vol1-psk
shred -u psk.txt
```

The file name is the credential name. systemd-creds stores this name in the
credential. When nvme-keysd decrypts the file, systemd-creds checks that the
stored name matches the file name. So do not rename the file after you encrypt
it. If you use `--name`, it must match the file name.

Name the credential in `nvme-fabrics.conf`:

```ini
[Subsystem]
nqn        = nqn.2024-01.com.example:storage.vol1
controller = transport=tcp;traddr=192.0.2.10;trsvcid=4420
tls        = true
key-source = systemd-creds
tls-key    = vol1-psk
```

`key-source` accepts these values:

| Value | Meaning |
|---|---|
| `inline` | Default. `tls-key` contains the key itself. |
| `systemd-creds` | `tls-key` contains the name of a credential in `/etc/nvme/creds/`. |

nvme-keysd writes the key into the keyring that `keyring` names. The default is
`.nvme`.

Enable the service:

```bash
systemctl enable --now nvme-keysd.service
```

nvme-keysd runs once and exits. Restart it after you add or change a
credential:

```bash
systemctl restart nvme-keysd.service
```

Check the log:

```bash
journalctl -u nvme-keysd.service
```

## Replacing a key

Replace the credential file with a new key. Then restart nvme-keysd. It imports
the new key. Then it revokes every other key for the same host NQN and subsystem
NQN. Because of this, the kernel always finds exactly one key.

Existing connections are not affected. TLS uses the PSK only during the
handshake. New connections use the new key.

A key that is already in the keyring is not written again.

## Failure behavior

nvme-keysd never logs key material.

If nvme-keysd cannot decrypt a credential, it logs an error. It imports the
other keys.

nvme-keysd never revokes a key because you removed its entry from
`nvme-fabrics.conf`. Because of this, it cannot break a live connection by
mistake. Use `nvme keys revoke` to remove a key by hand.

## Configuration

nvme-keysd has its own optional file, `/etc/nvme/nvme-keysd.conf`:

```ini
[Global]
debug-level = info
```

`debug-level` is one of `err`, `warn`, `info` or `debug`. The default is
`info`. `--debug` on the command line overrides it. A missing file or key keeps
the default.

| Option | Meaning |
|---|---|
| `-c`, `--config=<FILE>` | Use `<FILE>` instead of `/etc/nvme/nvme-keysd.conf`. |
| `--fabrics-config=<FILE>` | Use `<FILE>` instead of `/etc/nvme/nvme-fabrics.conf`. |
| `--creds-dir=<DIR>` | Use `<DIR>` instead of `/etc/nvme/creds`. |
| `--should-start` | Exit with 0 if an entry has a `key-source` other than `inline`. Otherwise exit with 1. |
| `-d`, `--debug` | Enable debug logging for nvme-keysd and libnvme. |

## Security

nvme-keysd runs as uid 0, because the kernel checks access to the `.nvme`
keyring by uid. The unit removes all capabilities. A system call filter
restricts it further. Core dumps are disabled.

The unit does not use `PrivateNetwork=`. A PSK belongs to the network namespace
of the process that adds it. The kernel deletes the key when this namespace goes
away. In a private namespace, every key would be deleted when nvme-keysd exits.

`/etc/nvme/creds/` has mode 0700. A copy of an encrypted credential is useless
on another machine, if the credential is bound to the TPM2 chip or the host
key.

root can still read a PSK from the keyring. This is also true without
nvme-keysd.

## Current limits

- Only TLS PSKs. KX-HMAC-CHAP secrets still need `dhchap-secret` in plain text.
  The kernel cannot read them from a keyring yet.
- Only systemd credentials as key source. Support for an external key server
  over KMIP is planned.
- No status command yet. A new `nvme keys` subcommand is planned. It shows which
  keys nvme-keysd manages and where they come from.
- No live re-keying. This depends on work in the NVM Express organization.

## See also

- `nvme-keysd(8)`, `nvme-fabrics.conf(5)`, `systemd-creds(1)`
- [How to set up TLS for NVMe-TCP](How-to-set-up-TLS-for-NVMe‐TCP)
- [The `nvme keys` Plugin](nvme-keys-Plugin)
- [How to configure NVMe-oF connections](How-to-configure-NVMe-oF-connections)
- [nvme-discoverd](nvme‐discoverd)
- [nvme-keysd's own README](https://github.com/linux-nvme/nvme-cli/blob/master/keysd/README.md)
- [Issue #3719: How to deal with secrets/keys?](https://github.com/linux-nvme/nvme-cli/issues/3719)
