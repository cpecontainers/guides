# Before you promise an app on a gateway

For an ISP or an integrator about to put an app on a gateway model for
the first time. What to find out, in the order that costs least: each
step can end the work, and the cheap ones come first.

The unit of all of it is the **firmware build**. The same model on
another build may have a different app runtime, or none. Write the
build down with every finding.

## 1. What can be read without touching anything

All of this is reading parameters, harmless on a subscriber's gateway.

- `Device.SoftwareModules.ExecEnv.`: is there an execution environment,
  is it `Up`, and what `Type` is it.
- `AvailableMemory` and `AvailableDiskSpace` on it. Compare them with
  what the app declares it needs. Some firmware reports -1 for a limit
  it does not enforce; that is an answer too.
- `DeploymentUnit.` and `ExecutionUnit.`: what is installed already and
  whether it runs. An app already there and failing says something
  about the environment as well as about that app.
- `Device.DeviceInfo.`: hardware and software version, and the memory
  and processor figures under `MemoryStatus.` and `ProcessStatus.`. The
  gateway's total memory is not what an app gets, but a gateway with
  little free has little to give.
- Whether the gateway speaks USP, and whether its Broker offers apps a
  socket. That decides which apps are possible at all: see
  [Reaching the gateway's data model](data-model.md).

One check on the data model itself. Ask which parameters are writable
and look at ones the standard makes read-only, such as a deployment
unit's `Status` or `UUID`. If the gateway says those are writable, then
"writable" means nothing on this firmware and nothing below can be
taken from the data model without trying it.

## 2. The hardware, enough to choose a build

| Find out | Why |
|---|---|
| CPU architecture and whether userland is 32 or 64 bit | A 64-bit processor often runs 32-bit userland. The app must match userland, not the chip |
| Number of cores and what they already do | An app that loads the line competes with forwarding. On a small gateway the app, not the line, can be the limit |
| Memory free with everything running, not total | That, less headroom, is the most a runtime could give apps |
| Storage, and whether apps get a filesystem of their own | Flash wears. An app that writes logs to shared storage is a fault waiting |
| Kernel version | A static binary still depends on the kernel's system calls |

## 3. How a package gets installed

Try in this order, on one unit, with its owner's agreement for each.

1. The standard call: `InstallDU()` over USP, `ChangeDUState` over
   TR-069. A "not supported" fault is a clear answer.
2. Whatever the firmware documents in its place.

Three things to hold on to while doing it:

- **A failed download may not be reported.** Before deciding an install
  path does not work, prove from the gateway that it can fetch the
  package: the right port open, the name resolving, the registry
  answering. A blocked download and a missing install path look the
  same from outside.
- **"The package installs" is not "the fleet can be installed on".**
  One unit, by hand, proves the package. Say which of the two is known.
- **The package format is the runtime's.** An image by reference on
  one, a bundle file on another. Get an example of something already
  installed and match it, in preference to working from a description.

## 4. What the app may do on the network

This decides what a measuring app can measure, and it is not visible
from the management system.

- Does the app share the gateway's network or get its own, behind the
  gateway? Shared means it measures the line and is subject to the
  gateway's own outbound firewall. Its own means it measures from
  inside the home.
- What does the gateway's firewall let out from where the app sits? A
  default-deny with a short allow list is normal. Find out which
  protocols and ports before choosing where a collector or a test
  server listens.
- Test reachability **from the gateway**, never from anywhere else. A
  server reachable from your desk proves nothing about the gateway.
- "Operation not permitted" on a send is a local rule refusing the
  packet. A connection dropped the same way only times out, and looks
  exactly like a network fault.

Have the app say what it found. An app that reports its own interface,
address, resolver and which sockets it could open tells you more than
any configuration file read.

## 5. The runtime's permissions

For the container the app will actually run in:

- Is it unprivileged? Which capabilities does it keep? Without
  `CAP_NET_RAW` or a ping socket there is no ICMP, and the app must
  measure another way and say so.
- Who chose that: the install, or the package's own `config.json`? Where
  it is the package, read the file before installing it.
- What is mounted in from the gateway: the Broker's sockets, a
  resolver file, tools?
- What limits apply: memory, CPU share, storage?
- Is its `/proc` the gateway's or the container's own? It changes what
  CPU and memory figures mean.
- Where do stdout and stderr go?

## 6. Does it stay, and does it go

Check each by what the app does, seen from outside the gateway: its
reports arriving, or stopping.

- **Start it the way the runtime starts it**, not from a shell. A
  process started by hand in a session often dies with the session.
- **Reboot the gateway.** Does the app come back without help?
- **Remove it.** Do its reports stop? A removed entry in a table is not
  a stopped process.
- **Leave it a day.** Read its memory and whether it dropped anything.

Give each build of the app something that tells it apart in its
reports. Then an old process still running after an upgrade is seen at
once.

## 6a. Watch what it does to the home

An app that changes the gateway, or serves the home, is checked from a
device in the home: a phone that loses the internet when it should, a
page that loads from the living room. Reading the data model shows what
was written, not what it did. All three cpe-labs harnesses can put one
device on the gateway's LAN for this (`HOME_DEVICE=1`).

Then remove the app while it is doing something, and look again from the
device. An app that blocks a device, or answers the home's DNS, has to give
back what it took. How long it gets for that is the runtime's decision,
and can be half a second.

## 7. Test without deploying anything

A first test on a real gateway needs no production system:

- A receiver is any HTTP server that prints what it is sent. Put it
  where the gateway can reach it, on a port the gateway may use.
- One install, with the receiver's address as the app's setting.
- Everything on the management side can be proved separately, in a lab.

The [cpe-labs](https://github.com/ispx-limited/cpe-labs) harnesses run
prplOS, OpenWrt and RDK-B firmware in containers, and the app
template's
[testing guide](https://github.com/cpecontainers/app-template/blob/main/docs/testing.md)
is this procedure written out. Do it there first: most of what goes
wrong on a real gateway goes wrong there too, for free. The harnesses also
fix some of what they found wrong, so read
[what they change](ecosystems.md)
before taking a pass there as a pass on a gateway.

## Rules for a subscriber's gateway

- Reads are free. Every write, install and reboot is agreed with the
  gateway's owner first, one at a time, with what it changes and how it
  is undone.
- Read and record the old value before every write.
- Keep a list of what the gateway carries that it did not before, and
  hand it back by that list.
- A credential found on a gateway stays where it was found.

## What to write down

For each firmware build: the build identifier, the runtime and its
type, how the app was installed, and each behaviour as pass, fail or
not tested, with a line on how it was seen. That is a compatibility
record, and the catalogue takes it as `compatibility.yaml`. A result
nobody wrote down has to be found again.
