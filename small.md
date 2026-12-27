# Keeping an app small

For app developers. A gateway is a networking appliance with a little
room left over. The smallest app container we know of gives everything
in it sixteen megabytes of memory and a few of storage, and a gateway
may run more than one app. A few hundred kilobytes each is the size to
aim at, and it is reachable.

## What the samples weigh

All built the same way. Binaries are the 32-bit Arm build of each app's
latest release on 27 December 2026. Memory is resident on prplOS 5.2.1, to
the nearest ten kilobytes, from each app's compatibility record.

| App | What it carries | Binary | Memory |
|---|---|---:|---:|
| The template's heartbeat | An HTTP POST | 364 KB | 340 KB |
| [probe](https://github.com/cpecontainers/app-sample-probe) | DNS, a ping socket, HTTP | 385 KB | 360 KB |
| [portal](https://github.com/cpecontainers/app-sample-portal) | A USP client and an HTTP server | 406 KB | 340 KB |
| [usp-metrics](https://github.com/cpecontainers/app-sample-usp-metrics) | A USP Service | 407 KB | 390 KB |
| [device-identity](https://github.com/cpecontainers/app-sample-device-identity) | A USP Service and a client | 427 KB | 420 KB |
| [bufferbloat](https://github.com/cpecontainers/app-sample-bufferbloat) | DNS, HTTP and several threads | 442 KB | 440 KB |
| [parental-control](https://github.com/cpecontainers/app-sample-parental-control) | A USP client, HTTP and a JSON parser | 452 KB | 420 KB |
| [inventory](https://github.com/cpecontainers/app-sample-inventory) | A Service, and the gateway's package list | 477 KB | 1,060 KB |
| [lmap](https://github.com/cpecontainers/app-sample-lmap) | A Service with a tree of tables, a client | 558 KB | 940 KB |
| [iot-guard](https://github.com/cpecontainers/app-sample-iot-guard) | The same, and the home's connections | 578 KB | 1,150 KB |
| [dns-filter](https://github.com/cpecontainers/app-sample-dns-filter) | The same, and a DNS server | 627 KB | 760 KB |

The floor is about 360 KB: that is a Rust program that does almost
nothing, statically linked. Everything an app does on top of it costs
tens of kilobytes, not hundreds, as long as it brings no large library.

For scale, [reflex](https://github.com/ispx-limited/reflex), a full
measurement agent with TLS, is 1.43 MB.

## The image is the binary

One static binary in an empty image.

- **Link statically** against musl. The binary then needs nothing from
  the gateway but its kernel.
- **Start the image from nothing** (`FROM scratch`). No shell, no C
  library, no base layer. What the image holds is what the gateway
  stores, unpacks and loads.
- **Build for the architectures gateways have:** 32-bit Arm, 64-bit
  Arm, big-endian 64-bit MIPS, and x86-64 for testing. A 64-bit chip often runs 32-bit
  userland, so the 32-bit build matters most.

The consequence is that the app cannot run anything it did not bring.
No `ping`, no `curl`, no resolver library worth using. What it needs,
it implements, and that turns out to be small: a DNS lookup is about
150 lines, an HTTP POST about 40.

## Build settings

In `Cargo.toml`:

```toml
[profile.release]
opt-level = "z"     # optimise for size
lto = true          # across every crate
codegen-units = 1
panic = "abort"     # no unwinding tables
strip = true
```

## What a dependency costs

Count it before adding it. Measured here, on the 32-bit Arm build:

| Added | Cost |
|---|---:|
| A USP Service, hand-written (codec, socket transport, the conversation) | about 35 KB |
| TLS (`rustls` with bundled roots, as reflex links it) | about 900 KB |

TLS is the one that decides things. It costs more than twice a whole
sample. So:

- An app that talks only to the gateway's Broker needs none.
- An app that reports to a collector over plain HTTP sends its
  credential in the clear. That is acceptable on a management network
  and not on the internet. Decide which the app is for, and say so.
- If the app needs TLS, link it and state the cost. Do not strip
  security to meet a size.

A generated protobuf codec and an async runtime are the other two that
arrive without being asked for. Neither is needed at this size: USP
uses a few dozen simple messages that can be written field by field,
and a handful of blocking threads does what an event loop would.

## Memory

A small binary can still use a lot of memory. What keeps most of
the samples under half a megabyte, and all of them near one:

- **Fixed buffers.** One 16 KB buffer per stream, reused. Nothing
  received is kept.
- **Totals, not samples.** Keep a count, a sum, a minimum and a
  maximum. Where percentiles are needed, cap the samples kept.
- **Bounded input.** Every read from the network has a size limit and a
  timeout: 4 KB for a request's head, 64 KB for a policy document.
- **Small thread stacks.** A thread's default stack is megabytes of
  address space. Ask for what it needs: 96 KB was enough for a stream.
- **Few threads.** One where one will do, and one more for each thing the
  app waits on.
- **No state on disk,** beyond the settings a Controller wrote, and those
  only when they change. Flash wears, and an app's writes share it with
  the gateway's configuration.

## Make it a test

A size that is not enforced grows. The template fails CI when a binary
passes its budget, and an app states its budget in `app.yaml`. Raising
it is a deliberate change with a reason in the pull request: what was
added, and binary size and resident memory before and after.

Measure memory on a gateway, not on a workstation. The numbers above
are from the firmware, read from `/proc/<pid>/status` on the gateway
while the app ran.

## What to leave out

- A second process. Supervising one costs more than what it saves.
- A local database, a log file, a cache on disk.
- A web framework, for an app that answers three paths.
- Anything that polls quickly. A gateway's CPU is busy forwarding.
