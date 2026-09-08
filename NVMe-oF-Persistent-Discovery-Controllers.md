# NVMe-oF Persistent Discovery Controllers (PDC)

A Persistent Discovery Controller (PDC) is a Discovery Controller connection
that the host keeps open after it has read the Discovery Log Page, instead of
disconnecting once the log page has been read. Keeping it open lets the target
push an Asynchronous Event Notification (AEN) to the host whenever its
Discovery Log Page data changes. The host can then react immediately, instead
of relying on someone re-running `nvme discover` or `nvme connect-all` by
hand.

This page explains the mechanism (EPCSD, DUPRETINFO, the `--persistent`
option, and how a change actually reaches a running host), shows how to
configure it in nvme-cli 3.0, and covers where the separate nvme-stas
project fits into the same picture.

## The problem PDC solves

Without PDC, `nvme discover`/`nvme connect-all` do three things and then quit:

1. Connect to the Discovery Controller (DC).
2. Read the Discovery Log Page and connect to the subsystems it lists.
3. Disconnect from the DC. There is nothing left listening for changes.

If the target later adds a subsystem, removes one, or changes a port, the
host has no way to find out. Someone has to re-run discovery, usually on a
timer, and the host lags behind the real topology until then.

PDC fixes this by skipping step 3 for a DC that can support it. The DC
connection stays up, the host keeps a Keep Alive running on it, and the
target can raise a Discovery Log Page Change Notification AEN on that same
connection the moment something changes. See
[How to set up NVMe-oF autoconnect](How-to-set-up-NVMe-oF-autoconnect) for how
an AEN turns into an actual reconnect on the host.

## Two flags decide whether persistence is safe

Not every Discovery Controller can be trusted to hold a connection open and
raise AENs correctly. The NVMe Base Specification defines two flags in each
Discovery Log Page entry's EFLAGS field for this:

- **EPCSD** (Explicit Persistent Connection Support for Discovery): this
  entry's Discovery Controller supports persistent connections and will raise
  an AEN when its log page changes. Without this flag, a host has no
  spec-backed reason to expect the DC to notify it of anything, so keeping
  the connection open is a guess, not a guarantee.
- **DUPRETINFO** (Duplicate Returned Information): connecting to this entry
  returns the same information as other entries in the same log page that
  also carry this flag. This is what lets a host avoid connecting to every
  port of a multi-port array. See
  [Referral entries and DUPRETINFO](#referral-entries-and-dupretinfo) below.

A third flag, **NCC** (No CDC Connectivity), only applies when talking to a
Centralized Discovery Controller and says whether any Direct Discovery
Controller behind it is currently reachable. It plays no part in the
persistence decision.

`nvme discover` decodes all three in its `eflags:` line:

```
$ nvme discover -t tcp -a 192.168.1.116 -s 8009
Discovery Log Number of Records 2, Generation counter 6
=====Discovery Log Entry 0======
trtype:  tcp
subtype: current discovery subsystem
portid:  3
trsvcid: 8009
subnqn:  nqn.1992-08.com.example:sn.xxxx:discovery
traddr:  192.168.1.116
eflags:  explicit discovery connections, duplicate discovery information
=====Discovery Log Entry 1======
trtype:  tcp
subtype: nvme subsystem
portid:  3
trsvcid: 4420
subnqn:  nqn.1992-08.com.example:sn.xxxx:subsystem.vol1
traddr:  192.168.1.116
eflags:  none
```

Entry 0 has `subtype: current discovery subsystem`. This is the DC describing
*itself*: it is the entry nvme-cli reads EPCSD/DUPRETINFO from when deciding
whether to keep its own connection open. A regular subsystem entry (entry 1
above) can carry EFLAGS too, but they only matter for a referral (see below);
an ordinary I/O subsystem entry's EFLAGS are not consulted for persistence.

## `--persistent[=no|auto|force]`

`nvme discover`, `nvme connect-all`, and `nvme config create --discovery` all
take the same `--persistent` option:

| Value | Meaning |
|---|---|
| (option omitted) | **no** -- never persist. This is the default. |
| `--persistent` (bare) | **auto** -- persist this DC's connection only if its own EPCSD flag says it supports it. Otherwise disconnect, same as `no`, and log a warning. |
| `--persistent=force` | **force** -- persist regardless of what EPCSD reports, for a target whose self-reported EPCSD cannot be trusted. |
| `--persistent=no` | Explicitly never persist. Useful to override a default set elsewhere. |

Because the value is optional, it must be attached directly to the option:
`--persistent=force`, or `-pforce` for the short form. `--persistent force`
as two separate arguments silently drops "force" and falls back to bare
`--persistent` (auto), with no error. Always use the `=` form (or the
attached short form) when you mean anything other than auto.

### What `auto` actually checks

nvme-cli does not know a DC's EPCSD flag until after it has already
connected and read the log page, so `auto` mode optimistically requests a
Keep Alive timeout up front, then decides per DC once the log page is back:

- If this DC's own self entry (`subtype: current discovery subsystem`) is in
  the log page it just read, its EPCSD flag decides the outcome.
- If this DC was reached as a referral from another DC (see below) and has
  no self entry of its own, nvme-cli falls back to the EPCSD flag the
  *referring* entry carried in the parent's log page.
- If neither is available, EPCSD is treated as unset, and the connection is
  torn down.

A DC that loses the `auto` bet is disconnected right after its log page is
read, with a log message naming it:

```
<subnqn>: not persisting, EPCSD=0
```

That is expected behavior, not an error: it means this particular DC doesn't
support persistent connections, so nvme-cli falls back to the pre-PDC
behavior for it.

## Trying it from the command line

```bash
# Read the log page, keep the DC connected if (and only if) it says it
# supports persistence:
nvme discover -t tcp -a 192.168.1.116 -s 8009 --persistent

# Same, but trust this target's persistence unconditionally:
nvme discover -t tcp -a 192.168.1.116 -s 8009 --persistent=force

# connect-all takes the same option, and additionally connects every
# subsystem the log page lists:
nvme connect-all -t tcp -a 192.168.1.116 -s 8009 --persistent
```

A one-off `--persistent` on the command line only affects that single
invocation. If you want it applied automatically, at boot or every time
autoconnect re-runs discovery, record it in the configuration instead.

## Making it permanent: nvme-fabrics.conf

`persistent` is a Discovery Controller setting. It can only be set in a
`[Discovery Controller]` section (one specific DC) or in
`[Discovery Controller Defaults]` (applies to every DC in that file, unless a
specific DC overrides it). It is rejected anywhere else: an
`[I/O Controller Defaults]`/`[Subsystem]` section, or a per-path
`controller =` line. Persistence is a property of the Discovery Controller
connection itself, not of the subsystems it points at. See
[How to configure NVMe-oF connections](How-to-configure-NVMe-oF-connections)
for the format in general.

```ini
# /etc/nvme/nvme-fabrics.conf

[Discovery Controller Defaults]
persistent = auto           # default for every DC below, unless overridden

[Discovery Controller]
controller = transport=tcp;traddr=192.168.1.116;trsvcid=8009

[Discovery Controller]
controller = transport=tcp;traddr=192.168.1.117;trsvcid=8009
persistent = force          # this one's EPCSD reporting isn't trusted
```

Build entries like this with `nvme config create` instead of hand-editing,
the same as any other connection:

```bash
nvme config create --discovery --persistent=auto \
  --transport tcp --traddr 192.168.1.116 --trsvcid 8009
```

`nvme connect-all` (with no arguments, reading the same file) and the
autoconnect services described below then apply `persistent` from the config
automatically. No `--persistent` on the command line is needed once it's in
the file.

## What "persistent" changes on the wire

A persistent DC gets a non-zero Keep Alive timeout (KATO), 30 seconds by
default, the same as any Discovery Controller connection that intends to stay
up. A non-persistent DC gets KATO=0, so the connection does not outlive the
`nvme discover`/`connect-all` process that made it. This KATO is only applied
automatically if you have not already set `keep-alive-tmo` yourself; an
explicit `keep-alive-tmo` (on the command line or in the config) always wins.
See the note on `keep-alive-tmo` in
[How to configure NVMe-oF connections](How-to-configure-NVMe-oF-connections).

## Referral entries and DUPRETINFO

A Discovery Log Page entry can itself be a referral: `subtype: discovery
subsystem` (as opposed to `nvme subsystem`) points at another Discovery
Service to walk, typically another port of the same target. Following every
referral on every port would mean connecting to each port just to read the
same information back.

If a referral entry has DUPRETINFO set, nvme-cli does not follow it. The
target is telling the host that the information behind this referral
duplicates something reachable through another entry that also carries
DUPRETINFO. This is the mechanism that avoids "connecting to every unique
target port" when the ports genuinely serve the same discovery information.
nvme-cli does not have to guess which ports are redundant; the target says so.

## How the host reacts when the discovery log page changes

Keeping the DC connected is only half of PDC. Something on the host still
has to notice the AEN and act on it. nvme-cli 3.0 ships two independent
mechanisms of its own, and a separate project, nvme-stas, provides a third.
See
[How to set up NVMe-oF autoconnect](How-to-set-up-NVMe-oF-autoconnect) for
the full picture of the first two.

**udev/systemd autoconnect (default, enabled unless built without
`nvmf-autoconnect`).** The kernel surfaces the AEN as a uevent on the
persistent DC's device. `70-nvmf-autoconnect.rules` watches for it and starts
`nvmf-connect@.service`, which runs `nvme connect-all --owner=autoconnect
--quiet` again. That re-reads the Discovery Log Page and connects whatever is
new. Anything already connected is left alone; this never disconnects an
existing controller in response to a discovery change.

**nvme-discoverd (experimental, opt-in daemon).** `nvme-discoverd` holds the
persistent DC connections itself and reacts to the same AEN inside its own
event loop, without needing a udev round-trip. It also does one thing the
udev path does not: a DC whose EPCSD came back 0 is disconnected right after
its log page is read. Per spec, such a DC's Keep Alive and AEN support are
reserved, so there is nothing to wait on. Instead, nvme-discoverd reconnects
and re-checks it on a timer, `epcsd-poll-interval-minutes` in
`nvme-discoverd.conf`, default 15 minutes. A DC with EPCSD=1 is never polled
this way; it just stays connected and waits for its AEN.

**nvme-stas** is the third option. It is a separate project, not part of
nvme-cli, and is covered on its own below.

Only run one of these three against the same connections at a time. They are
not meant to be combined on the same DC.

## Where nvme-stas fits

[nvme-stas](https://github.com/linux-nvme/nvme-stas) is a separate project
from nvme-cli. It exists because nvme-cli/libnvme are stateless: they issue a
command and exit, which is enough for PDC as described above, but not enough
for two more NVMe-oF Technical Proposals that need a host to keep running
state indefinitely:

- **TP8009** (zeroconf discovery): find Discovery Controllers on the network
  via mDNS as they appear and disappear, with no configuration at all.
- **TP8010** (Centralized Discovery Controller): register with a CDC, track
  its AENs, and react to Fabric Zoning changes by connecting and
  disconnecting subsystems automatically.

nvme-stas provides these through two daemons: **stafd** discovers Discovery
Controllers and holds their connections open, and **stacd** connects the I/O
subsystems stafd finds. Both read the same libnvme INI format described
above, but nvme-stas keeps its own file, `/etc/nvme/nvme-stas.conf`, instead
of the shared `nvme-fabrics.conf`. That is deliberate: a host can run
nvme-stas alongside nvme-cli's autoconnect or nvme-discoverd, each managing
its own connections, because all of them honor the NVMe-oF ownership
registry and never disconnect a controller they didn't create.

`stafd` is the piece that implements PDC. Its decision algorithm is the same
one described above for `auto` mode: check the DC's own self entry for
EPCSD, fall back to the referring entry's EPCSD if this DC was reached
through a referral, otherwise assume it is unsupported. A DC that turns out
not to support persistence is "parked" (disconnected, but still tracked).
`stafd` reconnects it on a timer to check again:
`epcsd-poll-interval-minutes` under `[Discovery controller connection
management]` in `stafd.conf`, default 15 minutes. That is the same key name
and the same default nvme-discoverd uses.

`nvme-stas.conf` takes the same `persistent = no|auto|force` key, in the same
places, as `nvme-fabrics.conf`:

```ini
# /etc/nvme/nvme-stas.conf

[Discovery Controller Defaults]
keep-alive-tmo = 30
persistent     = auto

[Discovery Controller]
nqn        = nqn.2014-08.org.example:cdc.main
persistent = force
controller = transport=tcp;traddr=192.168.1.11;trsvcid=8009
```

Two differences from nvme-cli are worth knowing if you move between them:

- **The default differs.** With the key entirely absent, nvme-cli/libnvme
  treat a DC as `no` (never persist). stafd treats it as `auto` (hold it
  open wherever EPCSD allows). stafd exists specifically to hold discovery
  connections open, so defaulting to "never persist" would defeat the
  daemon.
- **nvme-discoverd does not yet honor a per-DC override the way stafd
  does.** nvme-discoverd currently parks any DC with EPCSD=0 unconditionally
  and has no equivalent of `persistent = force` to keep such a DC connected
  anyway. `nvme-stas`'s `persistent = force` does that today. If you need to
  force persistence on a target whose EPCSD reporting you don't trust,
  nvme-stas currently gives you that where nvme-discoverd does not.

The EPCSD-aware logic landed in both libnvme/nvme-discoverd and nvme-stas in
the same week around the nvme-cli 3.0 release (late August/early September
2026), from the same author. The algorithm agrees across all three
codebases even though they don't share code.

## Verifying it's working

```bash
# Connect with persistence:
nvme discover -t tcp -a 192.168.1.116 -s 8009 --persistent -v

# Confirm the DC is still connected (it shows up as its own subsystem,
# NQN nqn.2014-08.org.nvmexpress.discovery):
nvme list-subsys

# Or check sysfs directly:
grep -l nvme-discovery /sys/class/nvme/nvme*/subsysnqn
cat /sys/class/nvme/nvme?/state          # expect "live"
```

If the DC dropped instead of staying connected, check the log for the
`not persisting, EPCSD=0` message mentioned above. It means this specific
target does not advertise EPCSD support, and `auto` correctly declined to
persist it. Use `--persistent=force` only if you are sure the target actually
supports staying connected despite not reporting EPCSD. Forcing it on an
incapable target just means a connection nothing will ever wake up.

## Migrating from nvme-cli 2.x

nvme-cli 2.x also had a `--persistent`/`-p` flag on `discover`/`connect-all`,
but it had no EPCSD awareness: it unconditionally kept the DC connected, with
no `auto` mode and no way to distinguish a target that could support it from
one that couldn't. EPCSD/DUPRETINFO decoding in `nvme discover`'s output has
existed since 2023, but nvme-cli did not act on either flag for connection
persistence until 3.0.

Because of that, `nvme config convert` (which migrates a legacy `config.json`
into the new INI format) maps a legacy connection's `"persistent": true` to
`persistent = force`, never to `auto`. This preserves the exact old
behavior of always persisting. It avoids silently switching an existing
always-on setup to best-effort. See
[Migrating from nvme-cli 2.x to 3.0](Migrating-from-nvme‐cli-2.x-to-3.0).

## Current limits

As shipped in nvme-cli 3.0, PDC is opt-in. You decide which DCs persist,
either with `--persistent` on the command line or `persistent =` in
`nvme-fabrics.conf`. There is no behavior yet where `nvme discover` creates a
PDC by default for every unique target port it sees, without being told to.
That specific enhancement was requested so a host automatically stays
current with a target's topology with zero configuration. It is tracked
upstream at <https://github.com/linux-nvme/nvme-cli/issues/3112> and had not
landed as of the 3.0 release.

## See also

- [How to set up NVMe-oF autoconnect](How-to-set-up-NVMe-oF-autoconnect)
- [How to configure NVMe-oF connections](How-to-configure-NVMe-oF-connections)
- [How to connect to a target](How-to-connect-to-a-target)
- [Migrating from nvme-cli 2.x to 3.0](Migrating-from-nvme‐cli-2.x-to-3.0)
- [nvme-stas](https://github.com/linux-nvme/nvme-stas) and its
  [CLI comparison document](https://github.com/linux-nvme/nvme-stas/blob/main/NVME-STAS-CLI_COMPARISON.md)
