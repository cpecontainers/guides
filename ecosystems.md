# Three ecosystems compared

The same app, installed on three open gateway firmwares. They implement
the same standard, TR-181 `SoftwareModules`, and agree on less than
that suggests: the app needed a different install on each.

Everything here was seen running the
[sample apps](https://github.com/cpecontainers), emulated in the
[cpe-labs](https://github.com/ispx-limited/cpe-labs) harnesses. It
describes these builds and no others.

| | prplOS | OpenWrt | RDK-B |
|---|---|---|---|
| Build | 5.2.1, `r0+32319-24d86c7a82`, x86-64 | 24.10.8, `r29233-443ec4032a`, x86-64, with the iopsys TR-181 stack | 2026Q1 reference image, arm64 |
| USP agent and Broker | obuspa | obuspa, from the iopsys feed. Stock OpenWrt has none | obuspa |
| Software modules | Timingila, Cthulhu, Rlyeh | swmodd | dsm |
| Container runtime | LXC 5.0.3 | crun | Dobby |
| Execution environment | `generic` | `oci`, named by path | `default`, `test`, `user` |

## Installing

| | prplOS | OpenWrt | RDK-B |
|---|---|---|---|
| What is installed | An OCI image from a registry | An OCI image from a registry | A tar of an OCI bundle, fetched over HTTP |
| Multi-architecture image | No. Needs a tag naming one architecture | Yes | Does not apply |
| Reference by digest | Failed | Not tried | Does not apply |
| Public registry with anonymous tokens | Yes | Yes | Does not apply |
| UUID | Must be version 5 | Version 5 used. Others not tried | Version 5 used. Others not tried |
| Settings | `EnvVariable` on the install | `EnvVariable`, but dropped on a first install as shipped | Built into the bundle |

The practical result: one image serves prplOS and OpenWrt, provided the
release tags each architecture by itself. RDK-B needs its own package
around the same binary, built once per configuration.

## What the app gets

| | prplOS | OpenWrt | RDK-B |
|---|---|---|---|
| Network by default | Loopback only | An address on the LAN bridge, by DHCP | The gateway's own, or none if the bundle asks for a namespace |
| To reach the WAN | Name `Lan` and `Wan` at install | Nothing | Nothing |
| Measures from | Behind the gateway, on a container bridge | Behind the gateway, on the LAN | The gateway itself |
| Resolver | `/etc/resolv.conf` provided | No file. The default gateway answers | The gateway's file, if the bundle mounts it |
| Ping socket | No | No | Yes |
| stdout | Discarded | In the system log | Not looked at |
| USP Broker sockets | Both, when the install asks | The one for Services, always | Both, when the bundle binds them in |

RDK-B is the odd one out in a useful way. With no network namespace of
its own the app measures the subscriber's line directly and may use
ICMP. The other two give more isolation and a view from inside the
home. The isolation is the bundle's to choose: a network namespace in
its `config.json` leaves the app only loopback, which is what an app
that talks to nothing but the Broker should ask for.

Every sample's release carries a bundle for 64-bit Arm and one for
armv7, made by the `rdkb/bundle.sh` in the
[app template](https://github.com/cpecontainers/app-template). An
operator who needs other settings makes a bundle around the released
binary with the same script.

## Staying and going

| | prplOS | OpenWrt | RDK-B |
|---|---|---|---|
| Back after a reboot | Yes, in about a minute | Yes | No. Installed, but idle until started |
| Stopped on uninstall | Yes | Yes | Yes |
| Two apps side by side | Yes | Not tried | Not tried |

## Failing without saying so

Each of these left the app reported as installed and running:

- **prplOS:** no `NetworkConfig`, so no network. `NetworkConfig`
  written as a list, so accepted and ignored. `Lan` without `Wan`, so
  the gateway reachable and nothing beyond it.
- **OpenWrt:** settings accepted, stored and not passed to the
  container. No resolver file, so an app that needs one measures
  nothing.
- **RDK-B:** after a reboot the unit is `Installed` and its app is not
  running.

And two that did say so: on prplOS a version 4 UUID is refused with
fault 7002, and so is an image it cannot pull.

One more, about the firmware and not the app: on some first boots of a
new prplOS gateway the execution environment never appeared, and
installs failed with fault 7223 until a reboot.

The rule that follows from all of it is the one these guides start
with. Check an install by what the app does, seen from outside the
gateway. A table that says `Active` has told you a process exists.

## What was not covered

- Hardware. Every run here was emulated.
- Any vendor's firmware.
- RDK-B on 32-bit Arm. The armv7 bundle has run only on the 64-bit
  reference image, as a 32-bit process.
- Updating an installed app, on any of the three.
- Privileged installs, and what each firmware does with
  `RequiredRoles`.
