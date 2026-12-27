# Reaching the gateway's data model

For app developers. A gateway already knows a great deal: its
interfaces, the devices in the home, its Wi-Fi, every connection it
forwards. An app that can read that needs no drivers of its own, and an
app that can add to it needs no reporting path of its own.

**On all three firmwares these guides cover, an app can do both, over
USP.** The same code does it on each. What differs is how the app gets to
the sockets, and which tables are there when it does. This guide is those
differences, and what to know before relying on them.

Checked on 27 December 2026 against prplOS 5.2.1, OpenWrt 24.10.8 with
the iopsys stack, and RDK-B 2026Q1, all emulated in
[cpe-labs](https://github.com/ispx-limited/cpe-labs).

## Two sockets, two jobs

A gateway that implements TR-369 runs a USP Broker, which listens on Unix
domain sockets for programs on the gateway.

| Socket | The app is | It can |
|---|---|---|
| `broker_controller_path` | a USP Service | Add an object of its own to the gateway's data model. Controllers read it, set it and subscribe to its events through the gateway's agent |
| `broker_agent_path` | a USP client, acting as a Controller | Read, set, add, delete and run commands in the gateway's own data model |

The first gives an app settings, results and events over the management
session the gateway already has: no collector, no credential. The second
is how an app uses what the gateway knows, and how it changes the
gateway.

TR-369 recommends `/var/run/usp/` for both. In a container they are
usually at `/run/usp/`. Look in both places.

All three firmwares run the same Broker,
[obuspa](https://github.com/BroadbandForum/obuspa), the Broadband Forum's
reference agent. OpenWrt itself ships no USP agent: it comes with the
iopsys feed.

### Samples to start from

| Sample | Service | Client |
|---|---|---|
| [usp-metrics](https://github.com/cpecontainers/app-sample-usp-metrics) | The smallest one | - |
| [portal](https://github.com/cpecontainers/app-sample-portal) | - | Reads only |
| [device-identity](https://github.com/cpecontainers/app-sample-device-identity) | A table of devices | Reads the hosts and DHCP |
| [parental-control](https://github.com/cpecontainers/app-sample-parental-control) | - | Writes access control |
| [dns-filter](https://github.com/cpecontainers/app-sample-dns-filter) | Tables a Controller adds rows to | Writes firewall rules and DHCP |
| [iot-guard](https://github.com/cpecontainers/app-sample-iot-guard) | Events | Reads connections, blocks devices |

The [usp](https://github.com/cpecontainers/usp) library does both jobs
with no dependencies.

## How the sockets reach an app

| | prplOS | OpenWrt, iopsys stack | RDK-B |
|---|---|---|---|
| The Broker offers both sockets | Yes | Not as shipped. Its configuration has no setting for them. They can be added to obuspa's own database | Yes |
| They get into the container | The install asks, with `HostObject` | An app installed as a bundle tar mounts them in its `config.json`. One installed as an image cannot ask | The bundle mounts them in its `config.json` |
| Tried by | Every sample below, and lmap and inventory | usp-metrics, parental-control, dns-filter, iot-guard | Every sample below, and lmap, inventory, bfd and ipoe-health |

On prplOS the install argument is:

```
HostObject=[{Source="/var/run/usp", Destination="/run/usp", Options="type=mount,bind,create=dir"}]
```

**cpe-labs makes OpenWrt easier than it is.** Its harness adds both
sockets to the Broker and mounts them into every container, so an image
installed there has them without asking. On a gateway running the iopsys
stack, ask its vendor for the sockets, or check.

## What is in the data model

The path is standard and the table may still not be there.

| | prplOS | OpenWrt, iopsys stack | RDK-B |
|---|---|---|---|
| The devices in the home, `Device.Hosts.Host.` | Yes | Yes, with the `hostmngr` package | Yes |
| Block a device, `Device.Hosts.AccessControl.` | Yes. One row for each MAC address, and a second is refused | Yes, with `hostmngr` | No. Its own `Device.X_Comcast_com_ParentalControl.ManagedDevices.` does the job |
| Firewall rules, `Device.Firewall.Chain.` | Yes | Yes, with `firewallmngr` | No. Its parental control blocks sites and services |
| Send the home's DNS to an app | By a port forward at install | By changing the DHCP pool's DNS server | By XDNS, `Device.X_RDKCENTRAL-COM_XDNS.` |
| Every connection being forwarded | `Device.X_PRPLWARE-COM_ConnectionTrackingQuery.RetrieveFlows()` | Not in the data model. `/proc/net/nf_conntrack` on the gateway's network | Not in the data model. The same file |

RDK-B's USP agent, as shipped, shows only the switches and counts of the
parental control tables, so nothing can add a row over USP. The build has
to list their rows. cpe-labs does.

Write an app to try the standard path, then the firmware's own, then to
say plainly that it can do neither. iot-guard and parental-control both
do.

## Writing an app that lasts

Each of these cost a sample a bug.

- **Use an endpoint ID for each connection.** An app that opened two
  connections under one ID had the second fail, and went on without the
  data it was for.
- **Expect the gateway to be there after you.** At boot an app can be
  running before the Broker is, and before the tables are filled. When
  the USP agent on prplOS restarted, the host table read as empty for a
  while. Keep what you knew, and ask again.
- **Send a list in one message.** The gateway applies each message as one
  change. On the iopsys stack one that touches the firewall takes about
  eight seconds. dns-filter's 17 rules took one reload in one message, and
  36 reloads sent a row at a time.
- **Keep an answer under about 200 KB.** On prplOS an answer of 207 KB
  arrived and a longer one came back empty, with no error.
- **Check a count and a filter before trusting them.** `RetrieveFlows()`
  asked for 200 connections gives 199, and its `SourceIP` filter finds
  nothing for a device in the home.
- **Undo what you did when you are stopped, quickly.** RDK-B's Dobby, as
  shipped, kills an app half a second after asking it to stop. iot-guard
  keeps a connection open while it has a device blocked, so that letting
  the device go takes one message.
- **Mark your rows.** Give each an `Alias` that starts with your app's
  name, and never touch one that does not. After a crash that is how you
  find what you left.

## What the client socket trusts

None of the three asked the samples who they were. A program that opens
the unauthenticated client socket can read and write what the Broker
allows any Controller, which here was everything the samples tried:
access control, firewall rules, DHCP settings. prplOS also lists
authenticated sockets, which no sample has used.

- **If you install apps:** mounting the client socket grants the gateway.
  Give it to apps you would give the gateway to.
- **If you write one:** say in the README which paths the app reads and
  which it writes, and keep to it.

## Accepting a setting is not acting on it

A write that succeeds has been stored. Whether the gateway does anything
is a separate question, answered only by watching the home.

On all three firmwares a blocked device lost the internet within seconds,
as seen from the device. But the first version of parental-control wrote
its blocked hours under `AccessPolicy` `Deny`, where TR-181 says a
schedule is ignored. The rows read back exactly as written, and the
device was blocked all day. The harnesses can put a device in the home
for this: `HOME_DEVICE=1`.

## Where there is no Broker

- **`/proc` and `/sys`** describe whatever the container can see. CPU and
  memory are usually the whole gateway's. Interfaces and connections are
  the container's own, unless it shares the gateway's network.
- **A client the firmware lends the app** for a bus of its own ties the
  app to that firmware. Keep it at the edge: a command named in the
  configuration.
- **Nothing.** The app carries its own path out: a collector's address, a
  credential for it, and a way to be given settings. For gateways that
  cannot run a container at all, see
  [Apps on gateways with no app runtime](legacy.md).

## Finding out what a gateway has

1. `Device.LocalAgent.` answers if the gateway speaks USP.
2. `Device.UnixDomainSockets.UnixDomainSocket.` lists the Broker's
   sockets, and whether each asks for authentication.
3. Install an app that uses them. A socket in a table is not a socket the
   app can use. portal shows what the client socket can read, on a page.
4. For each table you rely on, read it on that build, then watch what a
   write does.
