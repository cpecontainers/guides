# Apps on gateways with no app runtime

For gateway vendors, ISPs and integrators with a fleet that cannot run a
container: how an app still gets onto it, what the vendor builds into
firmware once, and what the ISP does after that.

Most gateways in service today have no container runtime and no USP
Broker for apps. They still have a shell, an HTTP client and the
chipset's own tools, and that is enough for an app that reads and
reports. Such an app is delivered in one of two forms:

| Form | What runs | Needs | Fits |
|---|---|---|---|
| Binary | One static binary, fetched into memory | A CPU and kernel the binary is built for | Gateways with the room for it: it carries its own HTTP client and signature check, so it depends on nothing else in firmware |
| Script | A POSIX shell script and the gateway's own tools | busybox `sh`, and `curl` or `wget` | Almost any gateway: nothing is built for its CPU |

Both are worse than a container on the same gateway and better than
nothing. A container is isolated, sized and installed through the
gateway's own software module management; these run as a process of
the firmware, usually as root. Prefer a container wherever the gateway
has a runtime ([What a gateway should give an app](runtime.md)), and the
gateway's data model where that already holds what the app would
collect ([Reaching the gateway's data model](data-model.md)).

The formats named below are specified in
[Release, recipe and report formats](formats.md), and a reference loader,
runner, signing tool and receiver are in
[script-template](https://github.com/cpecontainers/script-template). They
have run on OpenWrt in [cpe-labs](https://github.com/ispx-limited/cpe-labs)
as a stand-in, because it is open and anyone can run it again. The
gateways this is for are closed vendor firmware. On one of those, a gateway
with a Broadcom Wi-Fi chipset, the runner and its recipe have been run by
hand and every command returned. The loader has not run on one.

## What the vendor builds in, once per model

As little as possible, so that it never has to change:

- **The ISP's public key**, and a second one for when the first is
  replaced. Two keys from the first release is the difference between
  rotating a key and respinning firmware.
- **A loader** in POSIX shell, under 200 lines: fetch the ISP's
  release manifest, check its signature, fetch the file for this
  gateway, check its hash, start it. It writes only to memory (tmpfs),
  never to flash.
- **A start hook** in whatever the firmware uses (an init script,
  procd, systemd) that runs the loader after the WAN is up and restarts
  it if it exits.
- **Two settings an ACS can write**: the manifest URL and a device
  credential. On TR-069 or USP these are two parameters under the
  vendor's own prefix, so the ISP sets them per gateway from its ACS.
  With them empty the loader does nothing.

Everything else, the app itself and every later version of it, arrives
as a signed file the vendor never has to ship.

## Whose key it is

The key in firmware belongs to the ISP, not to the app's author.

An app's author publishes signed releases (cpecontainers releases carry
checksums, a build attestation and, for images, a signature). The ISP
checks a release, then writes and signs its own manifest naming the
files by hash. The gateway trusts only the ISP's signature. So the ISP
decides what runs in its subscribers' homes, can serve different
manifests to different groups of gateways, and can stop everything at
once, and an author whose release is compromised cannot reach a
gateway the ISP has not chosen to update.

This is remote code execution as root in every home on the fleet. The
signing key is the whole of the security story, and the first question
an ISP's security team will ask:

- Keep it offline or in a hardware security module. Signing is a
  deliberate release step, never a CI job.
- Sign with a key the firmware's own tools can check. `usign` (ed25519)
  is on OpenWrt-derived firmware; `openssl` with ECDSA P-256 and SHA-256
  is on almost everything else, down to OpenSSL 1.0.
- Write down how the key is replaced before the first firmware ships,
  because the public key is baked in.

## What the loader refuses

- A manifest whose signature does not check.
- A manifest older than one it has already run: each manifest carries a
  sequence number, and a lower one is refused, so an old release cannot
  be replayed while the gateway is up.
- A manifest past its expiry. A gateway forgets the sequence numbers it
  has seen when it reboots, so the expiry bounds how long an old,
  validly signed manifest can be replayed. A gateway whose clock is not
  set yet waits for it.
- A file whose hash is not the one the manifest names.

A manifest that names no file is the kill switch: the loader stops what
it started and runs nothing until a later manifest says otherwise.

The firmware's HTTP client may have weak TLS or no certificate checks.
The signature on the manifest and the hashes it carries are what
protect the download, so TLS adds privacy but is not relied on.

## Rolling it out

1. **One gateway, by hand.** Set the two parameters on a gateway you
   own, and see the app's reports arrive. Then clear them and see it
   stop.
2. **A canary group.** Set the parameters from the ACS on a small group,
   by whatever selection the ACS has for firmware rollouts. Watch the
   gateways' own health as well as the reports: memory, CPU, and that
   the gateway still does its job.
3. **The fleet**, in steps, the way firmware goes out.

The manifest URL is the ISP's, so the ISP can serve one manifest to the
canary group and another to the rest, and move gateways between them by
changing one parameter.

Spread the load the gateways put on the servers. The loader checks for
a new manifest once a day at a time chosen at random per gateway, and an
app that reports does so on an interval with a random offset. A fleet
that acts on the same second is a load test nobody asked for.

## Where reports go

To an endpoint the ISP chooses, given to the app with its settings. The
usual choice is a collector on the ISP's side, which forwards what it
should to anyone else: management networks often have no route to the
internet, and an ISP would rather have one outbound connection from its
core than every gateway calling a third party.

The collector is also where subscriber data is handled. A WiFi report
holds the MAC addresses of the devices in the home, which are personal
data. Pseudonymise them there, with a key the ISP holds, before
anything leaves the ISP.

Each gateway authenticates with its own credential, set by the ACS, so
one leaked credential is one gateway. Never reuse the gateway's TR-069
or USP credentials for it.

## Finding out whether a model can do it

Ask the vendor, or read it from a unit you own, before promising
anything. Each answer can end the work.

| Find out | Why |
|---|---|
| Will the vendor put a loader and key in a firmware release for this model | Without it, nothing here happens. Models past their end of life will not get one |
| CPU architecture, userland width and kernel version | The binary form needs a build for exactly this. Many older gateways are MIPS, which Rust supports only as a tier 3 target, and the Rust standard library needs Linux 3.2 or newer |
| Free memory with everything running, and the size of tmpfs | The app and its downloads live in memory. A gateway with 64 MB of RAM may have no room |
| The shell | busybox `ash` is the norm. Scripts are written for POSIX `sh`, never for bash |
| `curl` or `wget`, and whether either does TLS | The script form needs one. The binary form needs neither |
| Where the gateway's own processes can reach, and on which ports | Often not where the subscriber's traffic goes: a gateway may route its own traffic over the operator's management network, and let it out on ports 80 and 443 only. The ISP's update server and the report receiver have to sit where the gateway can reach them, on one of those ports. Test from a process on the gateway, never from anywhere else |
| `usign` or `openssl`, and the OpenSSL version | Decides which signature the loader can check |
| The WiFi chipset and the tools that read it | The same data comes from different tools per chipset: `iw` on drivers that use the kernel's nl80211, the chipset vendor's own tools on others |
| What reading those tools costs | Read-only queries only. Never anything that starts a scan, which interrupts the devices connected |

## What it cannot do

- **A firmware release per model is still needed**, once, for the loader
  and the key. The calendar is the vendor's.
- **It runs as part of the firmware.** There is no container around it,
  so a bug in it is a bug in the gateway. Small, read-only and signed is
  the only safe shape.
- **It cannot change the gateway.** Nothing here writes configuration;
  changes still go through the ACS.
