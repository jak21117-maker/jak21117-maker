<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1f6feb,16:58a6ff,100:a371f7&height=160&section=header&text=jak21117-maker&fontSize=44&fontColor=ffffff&animation=fadeIn&desc=networking%20tools%20that%20just%20work&descSize=18" width="100%"/>

## About me

Indie developer focused on making awkward networking problems disappear. I build small, self-contained tools that run entirely on your own hardware — no cloud, no accounts, no telemetry in the data path.

- Currently building **[LinkHelm](https://github.com/jak21117-maker/LinkHelm)** — share an Android phone's connection over Wi-Fi Direct to a Windows PC, then re-share it as a normal Wi-Fi hotspot or Ethernet.
- Interests: data-plane engineering (native lwIP, Wintun), SOCKS5, Android VPN services, Wi-Fi Direct, reproducible builds, native C++ on Win32.
- I care about verifiable software: pinned binary hashes, CI-built releases, published checksums.

## Spotlight: LinkHelm — now at stable 1.1.0

[![Release](https://img.shields.io/github/v/release/jak21117-maker/LinkHelm?label=release&color=2ea44f)](https://github.com/jak21117-maker/LinkHelm/releases/latest)
[![License](https://img.shields.io/github/license/jak21117-maker/LinkHelm?color=blue)](https://github.com/jak21117-maker/LinkHelm/blob/main/LICENSE)
[![Stars](https://img.shields.io/github/stars/jak21117-maker/LinkHelm?style=flat&color=yellow)](https://github.com/jak21117-maker/LinkHelm/stargazers)
[![Platform](https://img.shields.io/badge/platform-Android%20%7C%20Windows-lightgrey)](https://github.com/jak21117-maker/LinkHelm)

> **Turn one Android phone's shared connection into a normal network for your other devices — over Wi-Fi Direct, locally, with nothing in the cloud.**

What landed in **1.1.0** (first stable):

- **Native C++ desktop edition** — the Windows app rewritten in C++17 on raw Win32: same UI, one ~0.9 MB executable, instant startup, ~40 MB package
- **Measured, version-over-version gains** — throughput from ~30% (beta1.0.0) to **70–80% of the host line speed**, typical latency from 100–200 ms down to **20–70 ms**
- **Smart store accelerator** — auto proxy/port detection, multi-domain panel failover, accurate per-node latency test, any subscription format
- **Fully bilingual UI** (English / 中文), node names included
- **Resumable local file transfer** — SHA-256 verified, up to 10 GB, real file names
- **Trustable binaries** — SHA-256-verified engine files, GitHub Actions builds, checksum manifest on every release

## Contact

- Email: **jak21117@gmail.com**
- Issues and bug reports for LinkHelm are welcome at the [issue tracker](https://github.com/jak21117-maker/LinkHelm/issues).

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1f6feb,16:58a6ff,100:a371f7&height=100&section=footer" width="100%"/>
