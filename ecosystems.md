# Three ecosystems compared

The same app on three open gateway firmwares. They implement the same
standard, TR-181 `SoftwareModules`, and agree on less than that suggests.

Everything here was seen running the
[sample apps](https://github.com/cpecontainers), emulated in the
[cpe-labs](https://github.com/ispx-limited/cpe-labs) harnesses, and was
last checked on 27 December 2026.

| | prplOS | OpenWrt | RDK-B |
|---|---|---|---|
| Build | 5.2.1, `r0+32319-24d86c7a82`, x86-64 | 24.10.8, `r29233-443ec4032a`, x86-64, with the iopsys TR-181 stack | 2026Q1 reference image, arm64 |
| USP agent and Broker | obuspa | obuspa, from the iopsys feed. Stock OpenWrt has none | obuspa |
| Software modules | Timingila, Cthulhu, Rlyeh | swmodd | dsm |
| Container runtime | LXC 5.0.3 | crun | Dobby |
| Execution environment | `generic` | `oci`, named by path | `default`, `test`, `user` |

## Read this first: as shipped, or as patched

cpe-labs fixes what would stop an app being tried at all, so an app that
works there can meet a gateway where it does not. The tables below
describe the firmware **as shipped**. This is what the harnesses change:

| | As shipped | In cpe-labs |
|---|---|---|
| **prplOS**: an unprivileged app connects to PacketInterception's socket | Refused | Works |
| **OpenWrt**: the Broker's sockets | Not offered, and an image cannot ask for them | Offered, and mounted in every container |
| **OpenWrt**: settings on a first install | Accepted and dropped | Reach the app |
| **OpenWrt**: `Uninstall()` | Fails | Works |
| **OpenWrt**: access control schedules | Stored, and mostly not acted on | Work |
| **OpenWrt**: time to clean up when stopped | None, the app is killed at once | 30 seconds |
| **OpenWrt**: a ping socket | No | Yes, with a network of its own |
| **RDK-B**: `InstallDU()` over USP | Needs a build option that RDK's apps layer sets | Works |
| **RDK-B**: `Update()` | Not answered | Works |
| **RDK-B**: an app started by its install | No, it is left stopped | Yes |
| **RDK-B**: time to clean up when stopped | Half a second | 30 seconds |
| **RDK-B**: a container's own network survives a firewall restart | No, it is cut off | Yes |
| **RDK-B**: parental control rows over USP | Not exposed | Exposed |

The iopsys and RDK-B rows are faults or gaps at the revisions cpe-labs
pins. A vendor's build may have fixed them. Ask, or try.

## Installing

| | prplOS | OpenWrt | RDK-B |
|---|---|---|---|
| What is installed | An OCI image from a registry | An OCI image from a registry, or a tar of an OCI bundle over HTTP | A tar of an OCI bundle, over plain HTTP only |
| Multi-architecture image | No. Needs a tag naming one architecture | Yes | Does not apply |
| Reference by digest | Failed | Not tried | Does not apply |
| Public registry with anonymous tokens | Yes | Yes | Does not apply |
| UUID | Must be version 5 | Version 5 used. Others not tried | Version 5 used. Others not tried |
| Settings | `EnvVariable` on the install | `EnvVariable` on the install for an image. Built into a bundle | Built into the bundle |
| Installing the same URL again | Not looked at | Not looked at | The copy it already has. A new build needs a new URL |

**On OpenWrt the choice of package decides what the app may do.** swmodd
gives an image a network of its own and default privileges. A bundle tar
brings its own `config.json`, and swmodd runs it as written: on the
gateway's network, with whatever it mounts and whatever capabilities it
asks for. RDK-B's bundles are the same. The tar made by the
[app template](https://github.com/cpecontainers/app-template)'s
`rdkb/bundle.sh` installs on both.

It also means that on those two **a package chooses its own privileges**.
Nothing in the install path was seen to check them. Install only a bundle
you built or have read.

## What the app gets

| | prplOS | OpenWrt, an image | OpenWrt and RDK-B, a bundle |
|---|---|---|---|
| Network | Loopback only, until the install names `Lan` and `Wan` | An address on the LAN bridge, by DHCP | The gateway's own, unless the bundle asks for one of its own |
| Measures from | Behind the gateway, on a container bridge | Behind the gateway, on the LAN | The gateway itself |
| Resolver | `/etc/resolv.conf` provided | No file. The default gateway answers | The gateway's file, if the bundle mounts it |
| Ping socket | No | No | On RDK-B, yes. OpenWrt not tried |
| Extra capabilities | Not tried | No way to ask | As the bundle says |
| USP Broker sockets | When the install asks, with `HostObject` | No way to ask | When the bundle mounts them |
| The home's connections | By asking, with `RetrieveFlows()` | No | `/proc/net/nf_conntrack`, with no added capability |
| stdout | Discarded. An app that logs to `/dev/log` is kept in `/lcm/cthulhu/syslog/` | In the system log | RDK-B: not kept. OpenWrt: not looked at |

A bundle for RDK-B can also ask Dobby for a network behind the gateway,
with NAT. An app installed that way sees only its own connections.

What an app finds in the data model once it has the sockets is in
[Reaching the gateway's data model](data-model.md).

## Staying and going

| | prplOS | OpenWrt | RDK-B |
|---|---|---|---|
| Back after a reboot | Yes, in about a minute | Yes | No. Installed, but idle until `SetRequestedState()` starts it |
| Stopped by an uninstall | Yes | Not as shipped, the uninstall fails | Yes |
| Can clean up before it stops | Yes | Not as shipped | Barely: half a second |
| `Update()` | Replaces the image, and the app comes back with no network | No such command | Not as shipped |
| Several apps side by side | Yes | Yes, four | Yes, four |

Since `Update()` cannot be relied on anywhere, upgrade by uninstalling
and installing again, and keep nothing in the container that the app
needs afterwards.

## Failing without saying so

Each of these left the app reported as installed:

- **prplOS:** no `NetworkConfig`, so no network, for an app that needs
  one. `NetworkConfig` written as a list, so accepted and ignored. `Lan`
  without `Wan`, so the gateway reachable and nothing beyond it.
- **OpenWrt:** settings accepted and not passed on. No resolver file. An
  image that wants the gateway's connections, and reads its own empty
  table.
- **RDK-B:** a download that failed, reported `Installed` with nothing
  running. An app installed while the gateway was still starting, stopped
  when Dobby restarted.

And some that do say so: on prplOS a version 4 UUID and an image it cannot
pull are both fault 7002. On some first boots its execution environment
never appears, and installs fail with 7223 until a reboot.

So check an install by what the app does, seen from outside the gateway.
A table that says `Active` has told you a process exists.

**One about the lab.** RDK-B restarts itself when it cannot reach the
internet for a while. On an isolated network it rebooted after 50 minutes
and gave the reason as `PING_Connectivity_Test_Failure`. Rule that out
before blaming an app.

## What was not covered

- Hardware, and any vendor's firmware. Every run here was emulated.
- Hardware acceleration. The emulated gateways forward in software.
- What prplOS does with `Privileged`, `RequiredRoles` and
  `RequiredUserRoles`.
- RDK-B on 32-bit Arm. The armv7 bundle has run only on the 64-bit
  reference image, as a 32-bit process.
