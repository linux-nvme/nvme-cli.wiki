# nvme-keysd

nvme-keysd is a planned daemon in the nvme-cli project. It loads TLS PSKs for
NVMe/TCP into the kernel's `.nvme` keyring. It reads the keys from a secure
source, so the keys do not appear in plain text in `nvme-fabrics.conf`. It does
this before a connection needs the keys.

nvme-keysd is a **design draft**. Nothing on this page is implemented yet. The
commands and configuration keys below come from the current design. They can
still change. The design is discussed in
[issue #3719](https://github.com/linux-nvme/nvme-cli/issues/3719). Comments
there are welcome.

## Why does it exist?

TLS for NVMe/TCP uses a pre-shared key (PSK). The kernel reads the PSK from the
`.nvme` keyring. Today, there are two ways to get a PSK there (see
[How to set up TLS for NVMe-TCP](How-to-set-up-TLS-for-NVMe‐TCP)):

- Write the PSK in plain text into `/etc/nvme/tls-keys`. A udev rule imports
  this file when the `nvme_tcp` module loads.
- Write the PSK in plain text as `tls-key` in `nvme-fabrics.conf`.

In both cases the key is stored in plain text on disk. Anyone who can read the
file or a backup of it has the key.

nvme-keysd stores the PSK encrypted on disk. systemd decrypts it with the TPM2
chip or a host key. Only nvme-keysd can read the decrypted key.
`nvme-fabrics.conf` contains only the name of the key, not the key itself.

## Milestones

Milestone 1 supports:

- TLS PSKs for NVMe/TCP.
- One key source: systemd credentials (`systemd-creds`).

Milestone 1 does not support:

- KX-HMAC-CHAP secrets (in-band authentication). The kernel cannot read them
  from a keyring yet.
- An external Key Management Server (KMS) over KMIP. This is milestone 2.
- A new PSK for a live connection (re-keying). This depends on work in the NVM
  Express organization.

The current plain-text methods keep working. Nothing changes for existing
configurations.

## How it works

1. You encrypt the PSK with `systemd-creds encrypt`. You store the file in
   `/etc/credstore.encrypted/nvme-creds/`.
2. You add a `[Subsystem]` entry to `nvme-fabrics.conf`. Its `tls-key` contains
   the name of the credential.
3. systemd starts nvme-keysd. systemd decrypts the credentials for this service
   only.
4. nvme-keysd reads `nvme-fabrics.conf`. It writes each PSK into the `.nvme`
   keyring. Then it clears its copy of the key from memory.
5. `nvme connect --tls`, `nvme connect-all` or nvme-discoverd connects. The
   kernel finds the PSK in the keyring by its identity. The identity contains
   the host NQN and the subsystem NQN.

nvme-keysd runs step 4 at startup and on `SIGHUP`. A key that is already in
the keyring with the same identity and value is not written again.

## Usage

The following steps show the planned usage.

Create a PSK in the NVMe PSK interchange format
(`NVMeTLSkey-1:<hmac>:<base64 data>:`). `nvme keys gen-tls-psk` creates keys in
this format. See [The `nvme keys` Plugin](nvme-keys-Plugin).

Encrypt the key with the TPM2 chip and store it in the credential directory:

```bash
systemd-creds encrypt --with-key=tpm2 psk.txt \
  /etc/credstore.encrypted/nvme-creds/vol1-psk
shred -u psk.txt
```

Use `--with-key=host` on a machine without a TPM2 chip. The encrypted file only
works on the machine that created it.

Name the credential in `nvme-fabrics.conf`. The new key `key-source` says where
the key comes from:

```ini
[Host]
hostnqn    = nqn.2014-08.com.example:host1
key-source = systemd-creds

[Subsystem]
nqn        = nqn.2024-01.com.example:storage.vol1
controller = transport=tcp;traddr=192.0.2.10;trsvcid=4420
tls        = true
tls-key    = cred_vol1-psk
```

`key-source` accepts two values:

| Value | Meaning |
|---|---|
| `inline` | Default. `tls-key` contains the key itself. This is today's behavior. |
| `systemd-creds` | `tls-key` contains the name of a systemd credential. |

Set `key-source` in `[Host]` to apply it to all subsystems of that host. Set it
in a `[Subsystem]` section to change it for one subsystem.

systemd builds the credential name from the file name. It adds the prefix
`cred_`. So the file `/etc/credstore.encrypted/nvme-creds/vol1-psk` becomes the
credential `cred_vol1-psk`.

Enable the service:

```bash
systemctl enable --now nvme-keysd.service
```

A systemd `.path` unit watches the credential directory. It restarts nvme-keysd
when a file changes. Send `SIGHUP` after you change `nvme-fabrics.conf`:

```bash
systemctl kill -s HUP nvme-keysd.service
```

Check the log to see which keys nvme-keysd imported:

```bash
journalctl -u nvme-keysd.service
```

## Replacing a key

Replace the credential file with a new key. nvme-keysd imports the new key. Then
it revokes the old key for the same host NQN and subsystem NQN. Because of this,
the kernel always finds exactly one key.

Existing connections are not affected. TLS uses the PSK only during the
handshake. New connections use the new key.

## Failure behavior

nvme-keysd logs every error. It never logs key material. It logs only the
credential name and the PSK identity.

| Problem | Result |
|---|---|
| A credential does not exist. | Error for this entry. Other entries continue. |
| A credential has a wrong format or checksum. | Error. The keyring is not changed. |
| Writing the keyring fails. | Error. Retried at the next `SIGHUP` or restart. |
| The `.nvme` keyring does not exist (`nvme_tcp` not loaded). | Error. Retried at the next `SIGHUP` or restart. |
| nvme-keysd is not running. | Keys in the keyring stay there. New keys are not added. |

A failure never removes a key from the keyring. nvme-keysd also does not remove
a key when you remove its entry from `nvme-fabrics.conf`. Because of this, it
cannot break a live connection by mistake.

## Security

nvme-keysd runs as uid 0, because the `.nvme` keyring belongs to uid 0. It has
no capabilities and no network access. A system call filter restricts it
further. Core dumps are disabled.

`nvme-fabrics.conf` contains only credential names. A copy of the encrypted
credential file is useless on another machine, if the credential is bound to the
TPM2 chip or the host key.

root can still read a PSK from the keyring. This is also true today.

## Current limits

- Not implemented yet.
- Only TLS PSKs. KX-HMAC-CHAP secrets still need `dhchap-secret` in plain text.
- Only systemd credentials as key source. KMIP follows in milestone 2.
- No status command yet. A new `nvme keys` subcommand is planned. It shows which
  keys nvme-keysd manages and where they come from.
- The minimum systemd version is not decided yet.

## See also

- [How to set up TLS for NVMe-TCP](How-to-set-up-TLS-for-NVMe‐TCP)
- [The `nvme keys` Plugin](nvme-keys-Plugin)
- [How to configure NVMe-oF connections](How-to-configure-NVMe-oF-connections)
- [nvme-discoverd](nvme‐discoverd)
- [Issue #3719: How to deal with secrets/keys?](https://github.com/linux-nvme/nvme-cli/issues/3719)
- [systemd credentials](https://systemd.io/CREDENTIALS/)
