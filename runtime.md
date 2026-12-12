# What a gateway should give an app

For the people who build a gateway's firmware. This is the runtime an
app installed by the operator needs, written as a list to build
against, and for an operator to ask a vendor for.

An app here means a small program the operator's management system
installs after the gateway has shipped: a probe, a diagnostic, a status
page. It is not firmware, and its author never sees the gateway.

## The short version

A small Linux container that the management system can install an app
into with the standard call, that has a network the app can use, that
is limited so the app cannot hurt the gateway, and that the gateway
restarts after a reboot and stops on removal. A USP Broker socket
inside it turns a workable integration into a good one.

## The list

Each item is something a sample app in this organisation needed. The
table at the end scores three open firmwares against it.

### 1. A lifecycle the management system drives

- Install, update and remove by the standard call: USP `InstallDU()`,
  `Update()` and `Uninstall()`, or TR-069 `ChangeDUState`.
- The result in `Device.SoftwareModules.DeploymentUnit.` and
  `ExecutionUnit.`, with a fault when something fails. A failure that
  is not reported costs the integrator a day.
- The app starts when installed, starts again after a reboot, and is
  stopped when removed. Send it SIGTERM and give it a few seconds: an
  app that changes the gateway uses them to undo what it did.

### 2. Settings at install

- A way to pass settings with the install. `EnvVariable` on
  `InstallDU()` is enough, and it is what every sample here reads.
- Applied on the first install, not only on a later change.

Without this an app is built once per configuration, and a per-gateway
setting such as a credential means a package per gateway.

### 3. A network, stated

- The app can reach what it is there to reach. For a measuring app that
  is the WAN; for a page served to the home it is the LAN.
- The install says which, and the default is not "none" without saying
  so. A container that starts with a loopback interface only looks
  healthy and does nothing.
- A resolver the app can find: an `/etc/resolv.conf` in the container,
  or the default gateway answering DNS.

Where the app sits decides what it measures. A container that shares
the gateway's network measures the subscriber's line as it is. One
behind the gateway's own NAT measures the line plus the gateway. Either
is fine if it is known; the app should be able to tell which it has.

### 4. Privileges, by asking

- No privileges by default.
- A way to grant one named thing: a ping socket (through
  `net.ipv4.ping_group_range`) or `CAP_NET_RAW` for an app that
  measures with ICMP. `RequiredRoles` and `Privileged` on `InstallDU()`
  exist for this.

Most apps need none. The ones that measure need exactly this one.

### 5. Permission to send what it measures with

- From the app outward: DNS, TCP and whatever the app exists to send.
- Closed by default is right. What is wrong is closed with no supported
  way for an installed app to declare what it needs, visible to the
  operator and undone when the app goes.

A dropped packet looks exactly like a network fault. If the gateway's
firewall is why an app's probe fails, the app cannot tell and neither
can the operator.

### 6. Limits

- A hard memory limit and a share of CPU for each app.
- Storage in a filesystem of its own, so an app cannot fill the
  gateway's.
- The limits readable from the data model
  (`ExecEnv.{i}.AvailableMemory`, `AvailableDiskSpace`), so the
  operator can decide before installing, not after.

The samples here run in 340 to 440 KB of memory and take under half a
megabyte of storage. Sixteen megabytes of memory and a few of storage
holds several such apps.

### 7. A plain image format

- An OCI image by reference, from a registry, including a public one
  that asks for an anonymous token.
- A multi-architecture image. An image index is what every common
  build tool publishes; a puller that cannot read one makes every
  publisher tag each architecture separately.
- A reference by digest. A tag can be moved; a digest cannot.

### 8. Output that goes somewhere

- stdout and stderr in the gateway's log, readable through the data
  model or the management system.

An app that fails at start has nowhere else to say why.

### 9. The USP Broker's sockets

Not required, and the difference between two classes of app.

| | With the Broker in the container | Without |
|---|---|---|
| Settings | Set live by the Controller | Fixed at install, or fetched by the app |
| Results | Read and collected through the gateway's agent | Posted to a collector the app is told about |
| Events | Delivered as they happen | With the next report |
| Identity | The gateway's | A credential placed with the app |
| The gateway's own data | Readable by the app | Not available |

Everything on the right is machinery that exists only because the
gateway cannot carry the app's data itself.

There are two sockets and they are not alike: one for an app to add
objects of its own, one for an app to read or change the gateway's.
[Reaching the gateway's data model](data-model.md) says what each
trusts. Offer the first to every app. Offer the second deliberately.

### 10. The same thing on every build

An app runtime that exists on one operator's build and not another's
of the same hardware is a runtime the app's author cannot plan for. If
the runtime is there, make it part of the standard firmware.

## Beyond the samples

Every item above is what the small sample apps needed. The apps ISPs
deploy in production need more: device identification, the home's DNS
queries, the Wi-Fi driver, a USB radio, the telephone port.
[What runs on gateways in production](production.md) goes through them.

Provide those through the standard install arguments, so the ISP grants
each app what it declares: TR-181 2.22's `InstallDU()` takes
`HostObject`, `NetworkConfig` (with `ShareParentNetwork`,
`AccessInterfaces` and `PortMapping`), `ApplicationData`,
`RequiredRoles`, `Privileged` and `EnableHostNSCapabilities`. A
container type built into the firmware for one partner's app works for
that app on that build, and for nothing else. The
[feature list](https://cpecontainers.io/features/) names each need and
the argument that provides it.

## Three open firmwares against the list

Observed with the sample apps, emulated. The builds are named in
[Three ecosystems compared](ecosystems.md).

| | prplOS 5.2.1 | OpenWrt 24.10.8, iopsys stack | RDK-B 2026Q1 |
|---|---|---|---|
| 1. Lifecycle | Yes | Yes | Not restarted after a reboot |
| 2. Settings at install | Yes | Dropped on a first install, as shipped | No: built into the package |
| 3. A network, stated | Only if asked for, and silent if not | Yes, on the LAN | The gateway's own, or none, as the package says |
| 3. A resolver | Yes | No file; the gateway answers | If the package mounts it |
| 4. Privileges by asking | Not tried | Not tried | The package decides |
| 5. Permission to send | By naming `Wan` at install | Yes | Yes |
| 6. Limits readable | Storage yes, memory reads -1 | Not looked at | Not looked at |
| 7. Image by reference | Yes, one architecture per tag | Yes, multi-architecture | No: a bundle over HTTP |
| 8. Output in the log | No | Yes | Not looked at |
| 9. Broker sockets | Both, if the install asks | The one for Services | Both, if the package binds them in |

"Not tried" and "not looked at" mean exactly that. An empty cell would
have looked like a pass.
