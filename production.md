# What runs on gateways in production

The apps ISPs put on gateways are mostly commercial agents, and almost
every one needs a particular slice of the gateway to do its job. The
[sample apps](https://github.com/cpecontainers) are small open examples of
several of the same kinds, and each section says which. This guide is what those apps are, what each kind needs, and what
that means for anyone building a gateway's app runtime.

Everything here is from the vendors' and operators' own public
material, dated where it matters, and was last checked in December 2026.
It describes no vendor's firmware. ISPs publish which platform they run far
more often than which apps, so an app named here is an example and not a
count.

## It is already at scale

In May 2025 AT&T said it
[runs prplLCM on more than 12 million broadband gateways](https://www.att.com/es-us/sdabout/story/2025/prpl-foundation-life-cycle-management.html).
Its first containerised app was
[ActiveArmor internet security](https://www.sdxcentral.com/news/att-broadband-cpes-gain-powerful-container-management-update/),
which grew to millions of active containers. The framework they ran on used
CPU and memory even where nothing was installed, and by 2022 AT&T needed a
more efficient one.

Others are on their way. A November 2025
[HardenStance report](https://www.hardenstance.com/wp-content/uploads/2025/11/Smart-Home-Security-at-Scale-using-prpl-FINAL.pdf)
has Vodafone running prpl's LCM on RDK-B in the UK and Germany, Orange about
to launch prpl gateways in Morocco with a Bitdefender security app, and
Verizon planning up to 10 million gateways in 2026. In 2026 Orange
[asked startups for apps](https://orangefabfrance.fr/en/news/vivatech-2026-all-aboard-the-journey-continues/)
to run in containers on its Livebox.

In March 2025 Nokia's
[Corteca Marketplace](https://nokia.com/about-us/news/releases/2025/03/26/nokia-expands-collection-of-broadband-applications-for-service-providers-to-monetize-the-connected-home)
listed apps from F-Secure, Netduma, Gryphon, Ookla and M-Lab for
operators to deploy on Nokia gateways, with prpl LCM and TR-369
underneath.

## The kinds of app

Each kind below names the [gateway features](https://cpecontainers.io/features/)
it typically needs. The names are the ones an app lists in its
`app.yaml`.

### Security and parental control

What it does: blocks malicious sites and devices, enforces a family's
rules, warns of compromised devices.

- AT&T's ActiveArmor internet security
  [protects the network through AT&T's own gateways](https://www.att.com/support/article/internet/KM1399140/);
  devices behind a third-party router are not covered. It runs there as a
  container.
- Comcast's xFi Advanced Security was, at its launch in 2019,
  [powered in part by Cujo AI](https://corporate.comcast.com/press/releases/comcast-launches-digital-security-to-protect-wifi-devices),
  built into the gateway. In June 2026 CUJO AI
  [showed its first containerised app](https://cujo.com/newsroom/cujo-ai-unveils-first-rdk-containerized-app/)
  for RDK-B, installed without a firmware release.
- F-Secure sells
  [router security to operators as Sense](https://f-secure.com/en/partners/operators/solutions/connected-home-security),
  embedded in partners' routers.

Needs: `dns-forwarding`, `device-identity`, `dhcp-leases`,
`tr181-hosts-accesscontrol` or `firewall-rules`. To find an infected
device, a view of the home's connections: `host-network`, or the gateway's
answer over USP. To look inside traffic, `traffic-visibility`.

Samples: [dns-filter](https://github.com/cpecontainers/app-sample-dns-filter),
[parental-control](https://github.com/cpecontainers/app-sample-parental-control)
and [iot-guard](https://github.com/cpecontainers/app-sample-iot-guard),
which spots a device that starts to scan or flood and can block it. All
three run on prplOS, OpenWrt and RDK-B.

### Device identification

What it does: says what each device in the home is (a phone, a
television, a camera) from its addresses, its DHCP options, its name and
what it announces.

Fing sells
[an embeddable device recognition SDK](https://get.fing.com/fing-business/devrecog/documentation/Fing_Desktop_Embedded_SDK.pdf),
used by router makers. Security vendors carry their own.

Needs: `dhcp-leases`, `hosts-table`, `mdns`.

This is the kind that should be shared. Security, parental control and
gaming apps all need it, and three apps each identifying every device
is three times the work and three different answers.
[device-identity](https://github.com/cpecontainers/app-sample-device-identity)
is a sample of sharing it: one app works it out and publishes a table the
others read.

### Wi-Fi optimisation and mesh

What it does: chooses channels and bands, steers devices, runs the mesh
between gateway and extenders, and reports Wi-Fi experience to a cloud.

- Plume's [OpenSync](https://www.telecomtv.com/content/wi-fi/samsung-and-plume-open-source-a-cloud-managed-wi-fi-framework-32843),
  open-sourced with Samsung in 2018, is the layer between Plume's cloud
  and the gateway's hardware.
- Airties Edge is
  [Wi-Fi software for gateways and extenders built on Wi-Fi EasyMesh](https://www.lightwaveonline.com/broadband/article/55022424/airties-deploys-wi-fi-easymesh-platform-with-service-providers).
- Lifemote's [agent runs on the gateway](https://lifemote.com/solution)
  and sends Wi-Fi performance data to its cloud.

Needs: `wifi-data-model`, `wifi-driver`, `easymesh`,
`persistent-storage`, `collector`.

Sample: [wifi](https://github.com/cpecontainers/app-sample-wifi), which
collects what the driver's own tools print, for gateways with no app
runtime.

### Experience and speed measurement

What it does: measures the line as the subscriber gets it, for the
operator's support desk, for marketing, or for a regulator.

- Ookla's [Speedtest Embedded](https://www.fierce-network.com/broadband/what-you-see-isnt-always-what-you-get-broadband-speed-ookla)
  is a build for CPE, aimed at ISPs and equipment makers.
- SamKnows measurement is the
  [methodology behind the FCC's Measuring Broadband America](https://www.fcc.gov/page/measuring-broadband-america-open-methodology).
  That programme used a separate measuring device; SamKnows also offers
  an agent for existing routers.
- Domos describes
  [a software module on the router for latency management](https://www.prnewswire.com/news-releases/airties-and-domos-form-strategic-alliance-to-provide-enhanced-latency-management-to-broadband-service-providers-301919833.html),
  which in 2023 it agreed to embed in Airties' software.

Needs: `host-network`, `ping-socket`, `wan-egress-tcp`,
`wan-egress-udp`, `test-server`, `collector`.

Samples: [probe](https://github.com/cpecontainers/app-sample-probe),
[bufferbloat](https://github.com/cpecontainers/app-sample-bufferbloat), and
[lmap](https://github.com/cpecontainers/app-sample-lmap), which runs the
gateway's own speed tests on a schedule the ACS writes once for a fleet.

### Wi-Fi motion sensing

What it does: senses movement in the home from changes in the Wi-Fi
signal, for home monitoring and care of the elderly.

Cognitive Systems' WiFi Motion
[is added as software to home gateways and access points](https://wifinowglobal.com/news-and-blog/breakthrough-in-wi-fi-sensing-37-service-providers-deploy-cognitives-wi-fi-motion/);
37 ISPs offered it in 2021, most through Plume.

Needs: `wifi-sensing`. This is the deepest access any app here asks
for: data from inside the Wi-Fi chipset, which no standard interface
carries.

### Gaming acceleration

What it does: finds gaming traffic and gives it a better path, by
prioritising it at home or routing it over the vendor's own network.

wtfast ships on
[consumer gaming routers](https://www.tp-link.com/uk/support/faq/3734).
Netduma is in Nokia's marketplace for operators.

Needs: `device-identity`, `firewall-rules`, `wan-egress-udp`.

### Smart home

What it does: makes the gateway the home's hub for Matter, Thread or
Zigbee devices.

A [Matter controller and a Thread border router](https://www.nxp.com/company/about-nxp/smarter-world-blog/BL-MATTER-TERMINOLOGY)
are separate roles, often in one box. A gateway without an 802.15.4
radio needs one added, for example a USB Thread radio running
OpenThread Border Router firmware.

Energy is a newer case. In August 2026 Presciense announced
[a smart meter agent](https://pressat.co.uk/releases/presciense-turns-the-broadband-gateway-into-a-smart-energy-platform-57035989a23362d83d97835b8d976d70/)
of under 8 MB, packaged for both prplOS and RDK-B, for gateways with Zigbee.

Needs: `usb-device`, `tun`, `mdns`, `persistent-storage`.

### Voice

What it does: the operator's own voice service on the gateway's
telephone port.

Needs: `voice-hardware`.

## What follows from it

### Production apps are not small isolated containers

Each needs its slice of the gateway: a socket, a device, a table, the
driver. Isolation still matters, so the question for a runtime is not
whether to grant access but how.

### Grant by declaration, not by building a container per vendor

A runtime can meet these needs in two ways.

- **One container type per partner app,** built into the firmware with
  exactly what that app needs. It works, and it ties each vendor to
  each firmware build: a new app, or a new version needing one more
  thing, waits for a firmware release.
- **The standard install arguments.** TR-181 2.22's `InstallDU()` takes
  `HostObject` (a file, socket or device from the gateway, placed in
  the container), `NetworkConfig` with `ShareParentNetwork`,
  `AccessInterfaces` and `PortMapping`, `ApplicationData`,
  `RequiredRoles`, `Privileged` and `EnableHostNSCapabilities`. The app
  declares what it needs, the ISP decides at install whether to grant
  it, and the firmware does not change.

The second is what lets an app reach a second operator without a
firmware release. The [feature list](https://cpecontainers.io/features/)
says, for each need, which install argument provides it.

### Use the data model before the driver

Much of what these apps need is already in TR-181, readable through the
USP Broker's socket for clients: the devices in the home
(`Device.Hosts.`), the DHCP clients, the DNS relay's forwarding, the
firewall, and the Wi-Fi as Data Elements. An app built on those runs on
any gateway that offers the socket. One built on a chipset's driver
runs on that chipset. [Reaching the gateway's data model](data-model.md)
says what the socket trusts.

### Share the services that every app needs

Device identification and DNS are needed by most of these apps. Running
one of each, offered to every app through a socket, costs less memory
and gives one answer. Today they are usually built into each vendor's
agent.

### Hardware acceleration hides packets, not connections

A gateway forwards most packets in hardware, where software never sees
them. The first packet of a connection still goes through the kernel, TCP
and UDP alike, which is how the hardware learns what to do with the rest.
Linux [documents this](https://docs.kernel.org/networking/nf_flowtable.html)
for its own offload, and keeps an offloaded connection in its table.

So an app can see **who a device contacts** without costing the line any
speed. iot-guard works from that alone. What it cannot see is what comes
after: the contents, and often an up-to-date count of bytes. An app that
needs those has to turn acceleration off, or be given a copy by the
chipset. Ask which before installing one.

This is how the kernel is documented to work. The samples have not been run
on a gateway with hardware acceleration.
