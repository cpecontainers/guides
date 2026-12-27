# guides

What we have learned putting applications on broadband gateways,
written down for the two groups who decide whether it works: the people
who build a gateway's firmware, and the people who put an app on it.

| Guide | For | |
|---|---|---|
| [What runs on gateways in production](production.md) | Everyone | The kinds of app ISPs deploy, what each needs from the gateway, and what follows for a runtime |
| [What a gateway should give an app](runtime.md) | Gateway vendors | The runtime an installed app needs, as a list to build against and to be asked for |
| [Before you promise an app on a gateway](integrating.md) | ISPs and integrators | What to find out about a model and its firmware, in the order that saves time |
| [Reaching the gateway's data model](data-model.md) | App developers | The ways firmware lets an app read and change the data model, and what each one trusts |
| [Keeping an app small](small.md) | App developers | What a few hundred kilobytes takes, with what each choice cost |
| [Three ecosystems compared](ecosystems.md) | Everyone | How prplOS, OpenWrt and RDK-B differ for the same app |
| [Apps on gateways with no app runtime](legacy.md) | Gateway vendors, ISPs and integrators | Delivering an app as a static binary or a script: what the vendor builds in once, whose key it is, and how an ISP rolls it out |
| [Release, recipe and report formats](formats.md) | Everyone building one | The signed release manifest, the recipe of what to collect, and the report sent home. A draft |

## Where this comes from

Every statement about a firmware here was observed by running an app on
it, and names the build. The apps are the samples in the
[cpecontainers](https://github.com/cpecontainers) organisation; the
gateways are prplOS, OpenWrt and RDK-B, emulated in the
[cpe-labs](https://github.com/ispx-limited/cpe-labs) harnesses, which
anyone can run again.

That is also the limit. The harnesses are emulated and patched, and say
what they patch. Nothing about apps in containers was measured on hardware,
and nothing describes a vendor's own firmware. The two guides on gateways
with no app runtime were proven on OpenWrt as a stand-in for the closed
firmware they are for, and say so. Where a guide gives general
advice that goes beyond those three, it says so.

Two things hold across all of it:

- **What an app can do is a property of a firmware build, not of a
  model.** The same hardware under another operator may run a build
  with a different app runtime, or none.
- **A gateway's data model can accept a setting and not act on it.**
  Check by what the app does, seen from outside the gateway, not by
  what the gateway's tables say.

## Contributing

Corrections and results from firmware not covered here are welcome, by
pull request. See [CONTRIBUTING.md](CONTRIBUTING.md) for the one rule
that matters: write only what is public or reachable through a standard
interface.

The guides are licensed CC BY 4.0.
