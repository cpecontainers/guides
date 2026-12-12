# Reaching the gateway's data model

For app developers. A gateway already knows a great deal: its
interfaces, the devices in the home, its Wi-Fi. An app that can read
that needs no drivers of its own, and an app that can add to it needs
no reporting path of its own. Whether it can do either is the
firmware's decision, and there are only a few ways firmware makes it.

## The ways

### 1. The USP Broker's sockets

A gateway that implements TR-369 runs a USP Broker, and the Broker
listens on Unix domain sockets for programs on the gateway. There are
two, and they do opposite jobs.

| Socket | The app is | It can |
|---|---|---|
| `broker_controller_path` | a USP Service | Add an object of its own to the gateway's data model. Controllers then read it, set it and subscribe to it through the gateway's agent |
| `broker_agent_path` | a USP client, acting as a Controller | Read, set, add and delete in the gateway's own data model |

On all three firmwares these guides cover, the agent and the Broker are
[obuspa](https://github.com/BroadbandForum/obuspa), the Broadband
Forum's open-source reference USP agent (BSD 3-Clause). It publishes
its TP-469 conformance results, and prplWare and RDK-B both build it
in. OpenWrt itself ships no USP agent: neither its own repository nor
its official feeds carry one. The OpenWrt build here adds obuspa from
the iopsys feed, and a stock OpenWrt image needs the same before any of
this applies. An app written against these sockets is written against
the agent prplOS and RDK-B already run.

TR-369 recommends `/var/run/usp/` for both. A runtime that passes them
to an app usually mounts them at `/run/usp/` in the container.

The first is how an app gets settings, results and events carried over
the management session the gateway already has: no collector, no
credential.
[app-sample-usp-metrics](https://github.com/cpecontainers/app-sample-usp-metrics)
is the smallest example.

The second is how an app uses what the gateway knows.
[app-sample-portal](https://github.com/cpecontainers/app-sample-portal)
reads with it and
[app-sample-parental-control](https://github.com/cpecontainers/app-sample-parental-control)
writes with it.

The [usp](https://github.com/cpecontainers/usp) library does both, in
about 1,500 lines with no dependencies.

### 2. A data model client the firmware lends the app

Some firmware has its own internal bus for the data model, older than
USP or beside it, and puts a client for it inside the app's container:
a command-line tool, a library, a socket.

It works, and it ties the app to that firmware. Keep it at the edge:
have the app run a command named in its configuration and read the
answer, so the binary is the same everywhere and only the configuration
knows the firmware. Do not compile a vendor's protocol into an app
meant for more than one gateway.

### 3. The Linux underneath

`/proc`, `/sys` and netlink describe whatever the container is allowed
to see. Two cautions:

- Unless the runtime virtualises it, `/proc` is the gateway's, so CPU
  and memory figures describe the whole gateway. Check, because it
  changes what the numbers mean.
- A container with its own network sees its own interfaces, not the
  gateway's. Counters read there are the container's.

### 4. Nothing

Many runtimes give an app none of the above. The app then measures what
it can from where it sits, and carries its own path out: a collector's
address, a credential for it, and a way to be given settings. That is
three things to design, deliver and keep secret per gateway, and it is
the common case on gateways without USP.

## Which one a gateway has

Find out, in this order:

1. Does the gateway speak USP at all? `Device.LocalAgent.` answers.
2. Which sockets does its Broker listen on?
   `Device.UnixDomainSockets.UnixDomainSocket.` lists them, with
   whether each asks for authentication.
3. Does the runtime put them in the container? On some it is automatic
   and on others the install asks for it.
4. Try it. Register an object, or read one path. A socket in a table is
   not a socket the app can use.

What the three open firmwares did, with the sample apps:

| | prplOS 5.2.1 | OpenWrt 24.10.8, iopsys stack, as cpe-labs builds it | RDK-B 2026Q1 |
|---|---|---|---|
| Socket for Services | Yes | Yes | Not tried with these samples |
| Socket for clients | Yes | No | Not tried |
| Reaches the container | When the install asks, with `HostObject` | Always | The package mounts what it wants |
| `Device.Hosts.` to read | Yes | Not in the data model | Not tried |

## What the client socket trusts

On prplOS 5.2.1 a program that opened the unauthenticated client
socket was not asked who it was. It read every path it asked for, and
it added, changed and deleted rows of `Device.Hosts.AccessControl.`.
The same Broker also lists authenticated sockets, which these samples
did not use.

So a gateway that mounts that socket into an app's container is
trusting the app with its data model, whatever the app says about
itself. Two consequences:

- **For whoever installs apps:** mounting the client socket is a grant
  of the gateway, not a convenience. Give it to apps you would give the
  gateway to.
- **For an app's author:** say in the README exactly which paths the
  app reads and which it writes, and keep to it. The portal sample
  reads four objects and has no code that writes. The parental control
  sample writes one table, and only rows it made. Nobody can check a
  promise that is not written down.

## Accepting a setting is not acting on it

A write that succeeds has been stored. Whether the gateway then does
anything is a separate question, answered only by watching.

On prplOS 5.2.1, with a device on the gateway's LAN to watch, a row in
`Device.Hosts.AccessControl.` became a firewall rule on that device's
MAC address within seconds, and the device lost the internet and kept
the gateway. A row for an address the gateway had never seen produced no
rule until the device appeared.

The same test caught an app getting the standard wrong. Under
`AccessPolicy` `Deny`, TR-181 says a schedule is ignored and the device
is blocked at all hours. A schedule means something only under `Allow`,
where each row is a time the device may be online. The parental control
sample wrote its blocked hours under `Deny`, read back exactly as
written, and blocked the device all day. Reading the table would never
have shown it. Watching the device did.

So an app that changes the gateway reports what it wrote, and its
compatibility record says separately whether the effect was seen.

## Choosing

- The app only has results to report: be a **Service** where there is a
  Broker, and carry a collector path for where there is not.
- The app needs what the gateway knows: it needs the **client** socket,
  which limits it to gateways that offer one. Say so, and have it serve
  something useful and honest where it cannot read.
- The app changes the gateway: all of the above, and treat every write
  as unproven until its effect has been watched on that build.
