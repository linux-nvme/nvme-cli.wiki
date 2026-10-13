# Privilege Separation

Privilege separation is a planned change to how nvme-cli runs. Only a small
helper process keeps root privileges. All other code runs without them.

This is a **design draft**. Nothing on this page is implemented yet. It is
planned for a 3.x release after 3.0. The design is discussed in
[issue #3879](https://github.com/linux-nvme/nvme-cli/issues/3879). Comments
there are welcome.

## Why does it exist?

Today, nvme-cli runs as one process. This process usually runs as root. It does
two kinds of work:

- It talks to the kernel. It issues passthru ioctls and writes to
  `/dev/nvme-fabrics`. This needs root.
- It parses arguments and `nvme-fabrics.conf`, decodes the data that the drive
  returns, and prints it as text or JSON. All vendor plugins do this too. This
  does not need root.

The second part is much larger. A bug there runs with full root privileges. A
drive that returns crafted or broken data can trigger such a bug.

Privilege separation moves the second part out of the root process.

## How it works

At startup, nvme-cli forks into two processes. They talk over a socket pair.

- **The parent** does all parsing, decoding and printing. It drops to the real
  user and group ID right after the fork.
- **The child** is the privileged helper. It does exactly one thing: it issues
  the ioctl or the fabrics connect write. It returns the raw result to the
  parent. It does not interpret the data.

The helper is hardened:

- It only opens `/dev/nvme<N>`, `/dev/nvme<N>n<M>` or `/dev/nvme-fabrics`.
- It drops all capabilities except `CAP_SYS_ADMIN`.
- A seccomp filter allows only `ioctl`, `read`, `write`, `close` and
  `exit_group`.

The helper exists only while the nvme-cli command runs. It is not a daemon.

## What changes for users

Nothing changes by default. Privilege separation is off unless your
distribution enables it.

A distribution enables it with the installation. It installs the helper with
file capabilities or setuid root. This choice is not decided yet.

When privilege separation is not enabled, nvme-cli uses the direct ioctl path
as today. This also applies when you already run nvme-cli as root.

Privilege separation does not limit what you can do with the drive. A user who
can run nvme-cli can still run `sanitize`, `format`, `security-send` or
firmware commands. It only limits which code runs with root privileges.

## What changes for plugin authors

Nothing, for most plugins. All passthru commands go through
`libnvme_exec_admin_passthru()` and `libnvme_exec_io_passthru()`. These
functions send the command to the helper.

Do not call `ioctl()` directly on the file descriptor from
`libnvme_transport_handle_get_fd()`. With privilege separation, this function
returns `LIBNVME_INVALID_FD`. Two plugins do this today:

- `plugins/sed/sedopal_cmd.c` (SED Opal ioctls)
- `plugins/scaleflux/sfx-nvme.c` (vendor and block ioctls)

These two plugins will get new request types in the helper.

## What changes for libnvme users

Nothing. The change adds new symbols only. The existing API and ABI do not
change. The library SONAME does not change.

## Current limits

- Not implemented yet.
- The packaging method (file capabilities, setuid root or polkit) is not
  decided.
- Large transfers, for example telemetry logs, need a larger buffer limit. The
  limit is not decided yet.

## See also

- [Issue #3879: Privilege Separation](https://github.com/linux-nvme/nvme-cli/issues/3879)
- [Building nvme‐cli](Building-nvme‐cli)
