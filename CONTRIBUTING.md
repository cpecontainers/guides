# Contributing

A guide here is worth what its evidence is worth. A change that adds a
claim about a firmware says which build it was seen on and how: the
command, and what came back.

Write only about:

- firmware whose source is public, such as OpenWrt, prplOS and RDK-B;
- behaviour reachable through a standard interface: USP, TR-069,
  TR-181 `SoftwareModules`, OCI;
- Linux itself.

Do not describe a vendor's firmware internals: its package formats, its
tools, its container definitions, its private data model paths, its
firewall rules. If you learned it from a gateway you had access to
through an operator, it is not yours to publish, however useful. General
advice that names no vendor and would hold on anyone's firmware is fine.

Never include an operator's name, a serial number, an address or a
credential.

Plain words, short sentences, no hype. Pull requests are squash-merged,
so the title becomes the commit subject: `type(area): summary`.
