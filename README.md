<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1f6feb,16:58a6ff,100:a371f7&height=160&section=header&text=jak21117-maker&fontSize=44&fontColor=ffffff&animation=fadeIn&desc=networking%20tools%20that%20just%20work&descSize=18" width="100%"/>

## About me

Indie developer focused on making awkward networking problems disappear. I build small, self-contained tools that run entirely on your own hardware — no cloud, no accounts, no telemetry in the data path.

- Currently building **[LinkHelm](https://github.com/jak21117-maker/LinkHelm)** — share an Android phone's connection over Wi-Fi Direct to a Windows PC, then re-share it as a normal Wi-Fi hotspot or Ethernet.
- Interests: data-plane engineering (native lwIP, Wintun), SOCKS5, Android VPN services, Wi-Fi Direct, reproducible builds.
- I care about verifiable software: pinned binary hashes, CI-built releases, published checksums.

## Spotlight: LinkHelm

[![Release](https://img.shields.io/github/v/release/jak21117-maker/LinkHelm?include_prereleases&label=release&color=2ea44f)](https://github.com/jak21117-maker/LinkHelm/releases/latest)
[![License](https://img.shields.io/github/license/jak21117-maker/LinkHelm?color=blue)](https://github.com/jak21117-maker/LinkHelm/blob/main/LICENSE)
[![Stars](https://img.shields.io/github/stars/jak21117-maker/LinkHelm?style=flat&color=yellow)](https://github.com/jak21117-maker/LinkHelm/stargazers)
[![Platform](https://img.shields.io/badge/platform-Android%20%7C%20Windows-lightgrey)](https://github.com/jak21117-maker/LinkHelm)

> **Turn one Android phone's shared connection into a normal network for your other devices — over Wi-Fi Direct, locally, with nothing in the cloud.**

- **Unified lwIP engine** (HevSocks5Tunnel 2.19.1) — one kernel handles TCP/UDP/DNS on both Android and Windows; measured in-game round-trip down from 60–70 ms to 20–30 ms on the developer's test setup
- **Zero client configuration** — devices join a normal hotspot or Ethernet network, no proxy settings anywhere
- **Local file transfer** between the phone and the PC over the same link
- **Trustable binaries** — SHA-256-verified engine files, GitHub Actions builds, checksum manifest on every release
- **English / Chinese UI**

## Contact

- Email: **jak21117@gmail.com**
- Issues and bug reports for LinkHelm are welcome at the [issue tracker](https://github.com/jak21117-maker/LinkHelm/issues).

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1f6feb,16:58a6ff,100:a371f7&height=100&section=footer" width="100%"/>
