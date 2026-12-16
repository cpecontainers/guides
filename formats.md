# Release, recipe and report formats

The three files an app on a gateway with no app runtime is built from:
the ISP's signed release manifest, the recipe of what to collect, and
the report sent home. For what they are for, read
[Apps on gateways with no app runtime](legacy.md) first.

This is a draft, version 1 of each format. The reference loader, runner
and receiver are in
[script-template](https://github.com/cpecontainers/script-template), and
what running them on firmware changed is written in below.

All three are plain text, UTF-8, with LF line endings: one item per
line, its words separated by single spaces. That is deliberate. A
loader in busybox shell has to read the manifest, and a
shell reads lines with `read`; it has no JSON parser. A line whose first
word a reader does not know is ignored, so a later version can add
lines. Blank lines and lines starting with `#` are ignored.

## The release manifest

Written and signed by the ISP. It names the files a gateway may run, by
hash.

```
cpecontainers-manifest 1
app wifi-stats
sequence 1797206400
expires 1797811200
report https://collector.isp.example/v1/reports
file binary linux/arm64 9f8a...e1 412544 https://updates.isp.example/wifi-stats/0.2.0/wifi-stats-aarch64
file binary linux/arm/v7 1c2d...07 398112 https://updates.isp.example/wifi-stats/0.2.0/wifi-stats-armv7
file script any 3a5b...9c 18234 https://updates.isp.example/wifi-stats/0.2.0/wifi-stats.sh
recipe 77aa...10 2210 https://updates.isp.example/wifi-stats/recipes/nl80211-1.recipe
```

| Line | Meaning |
|---|---|
| `cpecontainers-manifest 1` | First line, always. The format and its version |
| `app NAME` | The app, as named in its `app.yaml` |
| `sequence N` | A whole number that only grows. A loader refuses a manifest whose sequence is lower than one it has run since it started |
| `expires SECONDS` | Seconds since the epoch. A loader refuses the manifest after it. Keep it short, a week or two, since it is what bounds a replay after a reboot. Seconds, because busybox `date` cannot be relied on to read a calendar date |
| `report URL` | Where the app sends its reports |
| `file FORM PLATFORM SHA256 BYTES URL` | A file the gateway may run. `FORM` is `binary` or `script`. `PLATFORM` is an OCI platform such as `linux/arm64` for a binary, and `any` for a script. `SHA256` is lower-case hex |
| `recipe SHA256 BYTES URL` | The recipe the app runs, for an app that takes one |

A manifest with no `file` line stops the app and runs nothing. That is
the kill switch.

The loader chooses one file: a binary whose platform matches the
gateway, if there is one and the gateway has the room for it, and
otherwise the script. The platform comes from `uname -m`:

| `uname -m` | Platform |
|---|---|
| `x86_64` | `linux/amd64` |
| `aarch64` | `linux/arm64` |
| `armv7l` | `linux/arm/v7` |
| `mips` | `linux/mips`, or `linux/mipsle` on a little-endian CPU |
| `mips64` | `linux/mips64`, or `linux/mips64le` on a little-endian CPU |

A MIPS kernel reports the same `uname -m` for both byte orders, so the
loader reads the order from the ELF header of `/bin/sh`.

### Signatures

A signature covers the manifest's exact bytes and sits beside it under
the manifest's URL with a suffix. A release carries one or both, and a
gateway checks the one its firmware has the tool for:

| Suffix | Algorithm | Checked with |
|---|---|---|
| `.sig` | ed25519, in `usign`'s format | `usign -V -p KEY -m manifest` |
| `.p256` | ECDSA P-256 over SHA-256, DER | `openssl dgst -sha256 -verify KEY.pem -signature manifest.p256 manifest` |

A gateway holds two public keys, the one in use and its replacement,
and accepts a signature by either.

## The recipe

What a collecting app runs and reads, and how often. It is data, not
code, and it is the complete list: an app that takes a recipe runs
nothing that is not in it. Because the recipe is named by hash in a
signed manifest, changing what a fleet collects is a new manifest, not
a new app.

```
cpecontainers-recipe 1
name nl80211
each IF match /sys/class/net/*/phy80211 4
run iw.station.${IF} 60 10 iw dev ${IF} station dump
run iw.survey.${IF} 300 10 iw dev ${IF} survey dump
run iw.info.${IF} 300 10 iw dev ${IF} info
read net.dev 60 /proc/net/dev
read loadavg 60 /proc/loadavg
```

| Line | Meaning |
|---|---|
| `cpecontainers-recipe 1` | First line, always |
| `name NAME` | The recipe's name, reported with every report |
| `each VAR list WORD...` | `VAR` takes each of the words in turn |
| `each VAR match GLOB N` | `VAR` takes the `N`th `/`-separated part of each path matching `GLOB`, counting the empty part before the first `/` as 0 |
| `run ID EVERY TIMEOUT COMMAND ARG...` | Run the command every `EVERY` seconds and kill it after `TIMEOUT` seconds |
| `read ID EVERY PATH` | Read the file every `EVERY` seconds |
| `limit BYTES` | The most output kept from one item; the rest is cut. 65536 when absent |

`${VAR}` in a line is replaced by each value of an `each` line, and the
line is used once for each value. An `ID` holding `${VAR}` stays unique.

A runner never passes a command to a shell. It runs the command with
its arguments as given, and refuses a recipe line with any of
`` ; | & ` $( ) < > `` or a newline left after replacing `${VAR}`.

What a recipe may hold is the publisher's responsibility and the ISP's
check. The rules for one in the cpecontainers index:

- Read-only commands only, that change nothing on the gateway.
- Never anything that starts a WiFi scan or a test that loads the line:
  both are felt by the people in the home.
- Every command named after a public source for what it does.

## The report

What a collecting app sends home, by HTTP `POST` to the manifest's
`report` URL:

- `Authorization: Basic`, with the gateway's device ID as the user and
  its own credential as the password. A runner sends it with every
  request: some clients, `uclient-fetch` among them, do not answer a
  challenge to a POST.
- The body compressed with gzip when the gateway can send it whole. A
  receiver recognises gzip by its first two bytes, `1f 8b`, not by a
  header, since not every client can set one. busybox `wget` sends a
  file only up to its first NUL byte, so a report sent with it is never
  compressed.
- A receiver accepts the body whole or chunked: `uclient-fetch` sends a
  file chunked.

```
cpecontainers-report 1
app wifi-stats 0.2.0 script
recipe nl80211 77aa...10
device SN0123456789
model Example Networks|EX-1000
firmware 2.14.3
tools curl gzip usign iw
time 1797206400 1797206460
section iw.station.wlan0 1797206401 84 0 1532
<1532 bytes of what the command printed>
section net.dev 1797206401 1 0 1024
<1024 bytes of the file>
```

| Line | Meaning |
|---|---|
| `cpecontainers-report 1` | First line, always |
| `app NAME VERSION FORM` | The app and whether it ran as a `binary` or a `script` |
| `recipe NAME SHA256` | The recipe it ran |
| `device ID` | The gateway's serial number, as it reports it. The credential, not this line, is what identifies the gateway to the receiver |
| `model MANUFACTURER\|MODEL` | As the gateway names itself |
| `firmware VERSION` | The firmware build |
| `tools NAME...` | Which of the tools the app looked for were there |
| `time START END` | The window the report covers, in seconds since the epoch |
| `section ID TIME MS EXIT BYTES` | One item: its ID from the recipe, when it ran, how long it took in milliseconds (whole seconds from a shell runner, which has no finer clock), its exit status, and how many bytes follow |

After a `section` line come exactly `BYTES` bytes, the item's output as
it was, then one LF. The output is not parsed or changed on the gateway:
parsing happens where the report is received, so a new metric or a fix
to a parser needs no change on any gateway. A section whose command was
missing has exit status 127 and no bytes, and one that was killed at
its timeout has exit status 124.

A receiver answers 2xx when it has the report. A gateway keeps at most
one report it could not send, and drops the older when it has two:
memory on a gateway is not a queue.
