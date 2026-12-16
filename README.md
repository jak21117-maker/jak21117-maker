<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1f6feb,16:58a6ff,100:a371f7&height=160&section=header&text=jak21117-maker&fontSize=44&fontColor=ffffff&animation=fadeIn&desc=networking%20tools%20that%20just%20work&descSize=18" width="100%"/>

## About me

Indie developer focused on making awkward networking problems disappear. I build small, self-contained tools that run entirely on your own hardware — no cloud, no accounts, no telemetry in the data path.

- Currently building **[LinkHelm-exp](https://github.com/jak21117-maker/LinkHelm-exp)** — transparent proxying without a virtual adapter: WinDivert + SOCKS5 reflection, sharing an Android phone's connection over Wi-Fi Direct to a Windows PC.
- Also iterating on **[LinkHelm-WFP](https://github.com/jak21117-maker/LinkHelm-WFP)** — the same phone-to-PC sharing taken into the kernel: a self-built WFP connect-redirect callout replaces WinDivert, with no virtual adapter, no route or DNS changes. **v0.3.0** (stable, no beta) passed a VM acceptance run (30/30 driver load-unload cycles, zero blue screens, real-traffic data plane verified) — still experimental, so run it in a VM or on a spare machine; the test-signed driver needs a one-time self-sign setup on each machine.
- Newest branch: **[LinkHelm-UM](https://github.com/jak21117-maker/LinkHelm-UM)** — the driver-free answer: a pure user-mode active proxy. A local SOCKS5 gateway (TCP CONNECT + UDP ASSOCIATE) relays explicitly-proxied apps through the same phone host; **no kernel component at all** — no .sys, no WinDivert/WFP, no virtual adapter, no admin rights, standard Winsock only. Trade-off by design: only proxy-aware apps are covered. **beta0.2.0** VM-verified end-to-end (TCP data plane + real DNS answers through the UDP tunnel, selftest 12/12).
- Interests: data-plane engineering (WinDivert, native lwIP, Wintun), SOCKS5, Android VPN services, Wi-Fi Direct, reproducible builds, native C++ on Win32.
- I care about verifiable software: pinned binary hashes, CI-built releases, published checksums.

## Spotlight: LinkHelm-UM — the no-driver branch

[![Release](https://img.shields.io/github/v/release/jak21117-maker/LinkHelm-UM?include_prereleases&label=release&color=2ea44f)](https://github.com/jak21117-maker/LinkHelm-UM/releases)
[![License](https://img.shields.io/github/license/jak21117-maker/LinkHelm-UM?color=blue)](https://github.com/jak21117-maker/LinkHelm-UM/blob/main/LICENSE)
[![Platform](https://img.shields.io/badge/platform-Android%20%7C%20Windows-lightgrey)](https://github.com/jak21117-maker/LinkHelm-UM)

> **Same phone-to-PC sharing, zero kernel involvement: the Windows side stops capturing traffic and asks apps to cooperate instead.**

- **Pure user-mode** — a local SOCKS5 listener on `127.0.0.1:1080`; apps with a proxy setting connect voluntarily; nothing is intercepted, injected or hooked
- **TCP + UDP** — RFC 1929 authenticated TCP CONNECT plus RFC 1928 UDP ASSOCIATE (FRAG 0, loopback-only, idle-reclaimed)
- **Domains resolved by the phone** — targets stay `ATYP 0x03` end-to-end; the PC never calls the system resolver, so DNS/routes/system proxy are untouched
- **Honest states** — `LISTEN_READY / AUTH_OK / TCP_DATA_OK / UDP_DATA_OK / STOPPED`; a handshake is never shown as "online" without a real egress probe
- **beta0.2.0 verified** — selftest 12/12, live TCP data plane green, real DNS answers through the UDP tunnel; statically linked EXE, SHA-256 manifest on the release

---

## Spotlight: LinkHelm-exp — now at v1.0.0

[![Release](https://img.shields.io/github/v/release/jak21117-maker/LinkHelm-exp?label=release&color=2ea44f)](https://github.com/jak21117-maker/LinkHelm-exp/releases/latest)
[![License](https://img.shields.io/github/license/jak21117-maker/LinkHelm-exp?color=blue)](https://github.com/jak21117-maker/LinkHelm-exp/blob/main/LICENSE)
[![Stars](https://img.shields.io/github/stars/jak21117-maker/LinkHelm-exp?style=flat&color=yellow)](https://github.com/jak21117-maker/LinkHelm-exp/stargazers)
[![Platform](https://img.shields.io/badge/platform-Android%20%7C%20Windows-lightgrey)](https://github.com/jak21117-maker/LinkHelm-exp)

> **The same phone-to-PC sharing, but the Windows side proxies traffic in place — no virtual adapter, no TUN device, no driver-stack lwIP.**

What makes the exp branch different:

- **No virtual adapter** — a WinDivert NETWORK-layer filter captures TCP/UDP in flight and reflects it to a local SOCKS5 listener; the phone-side SOCKS5 host keeps the same RFC 1929 authenticated endpoint
- **One data plane (dial + IO)** — the serial SOCKS5 handshake is the only handshake implementation; six shared WSAPoll workers on Windows, NIO Selector groups on Android, one bounded dial executor on each end
- **Clean machine, clean exit** — no route table changes, no NCSI probe changes, no registry surgery; a confirmed link loss requests one manager-owned stop and **never auto-reconnects**
- **Hardened in v1.0.0** — generation-tagged IO tickets, bounded DNS executor, per-IP brute-force guards that release resources, HTTP bodies validated and streamed with a 32 MiB cap, one documented UDP lifetime ladder on both ends
- **Verified** — 9 Windows suites green (including a new real file-transfer loopback test), 19/19 Android JVM regression groups, APK signed with the same developer identity as the mainline app, checksum manifest on every release

---

## LinkHelm (mainline) — now at stable 1.1.3

[![Release](https://img.shields.io/github/v/release/jak21117-maker/LinkHelm?label=release&color=2ea44f)](https://github.com/jak21117-maker/LinkHelm/releases/latest)
[![License](https://img.shields.io/github/license/jak21117-maker/LinkHelm?color=blue)](https://github.com/jak21117-maker/LinkHelm/blob/main/LICENSE)
[![Stars](https://img.shields.io/github/stars/jak21117-maker/LinkHelm?style=flat&color=yellow)](https://github.com/jak21117-maker/LinkHelm/stargazers)
[![Platform](https://img.shields.io/badge/platform-Android%20%7C%20Windows-lightgrey)](https://github.com/jak21117-maker/LinkHelm)

> **Turn one Android phone's shared connection into a normal network for your other devices — over Wi-Fi Direct, locally, with nothing in the cloud.**

Highlights:

- **Native C++ desktop edition** — the Windows app rewritten in C++17 on raw Win32: same UI, one ~0.9 MB executable, instant startup, ~40 MB package
- **Measured, version-over-version gains** — throughput from ~30% (beta1.0.0) to **70–80% of the host line speed**, typical latency from 100–200 ms down to **20–70 ms**
- **Smart store accelerator** — auto proxy/port detection, multi-domain panel failover, accurate per-node latency test, any subscription format
- **Wintun + lwIP data plane** — the battle-tested path the exp branch replaced; both apps can be installed side by side
- **Fully bilingual UI** (English / 中文), node names included
- **Resumable local file transfer** — SHA-256 verified, up to 10 GB, real file names
- **Trustable binaries** — SHA-256-verified engine files, GitHub Actions builds, checksum manifest on every release

## Contact

- Email: **jak21117@gmail.com**
- Issues and bug reports: [LinkHelm issues](https://github.com/jak21117-maker/LinkHelm/issues) · [LinkHelm-exp issues](https://github.com/jak21117-maker/LinkHelm-exp/issues) · [LinkHelm-UM issues](https://github.com/jak21117-maker/LinkHelm-UM/issues)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1f6feb,16:58a6ff,100:a371f7&height=100&section=footer" width="100%"/>
