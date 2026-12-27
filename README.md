# Awesome IRL Streaming [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources, tools, guides, and services for IRL (In Real Life) streamers.

IRL streaming means going live outside — on the street, at events, traveling, or anywhere away from your desk. This list covers everything you need to get started and level up your setup.

---

## Contents

- [Getting Started](#getting-started)
- [Relay Services](#relay-services)
- [Streaming Apps](#streaming-apps)
- [Hardware Encoders](#hardware-encoders)
- [Scene Switching](#scene-switching)
- [Overlays](#overlays)
- [Guides & Tutorials](#guides--tutorials)
- [Communities](#communities)

---

## Getting Started

- [How to Start IRL Streaming on Twitch in 2026](https://irlhost.gg/blog/how-to-start-irl-streaming-twitch-2026) — Complete beginner guide.
- [The Best IRL Streaming Setup for Beginners](https://irlhost.gg/blog/best-irl-streaming-setup-beginners-2026) — What to buy (and what to skip).
- [Why Your IRL Stream Keeps Dropping](https://irlhost.gg/blog/why-irl-stream-keeps-dropping-how-to-fix) — Common causes and fixes.

---

## Relay Services

An SRT relay sits between your encoder and your streaming platform, stabilising your connection automatically.

- [IRLHost](https://irlhost.gg) — Private SRT/SRTLA relay with automatic scene switching, chat commands, and real-time stream health monitoring. €12/month + VAT. Works with any SRT-compatible encoder (Moblin, IRL Pro, Belabox, OBS, etc.)
- [Belabox Cloud](https://belabox.net) — Bonding relay optimised for Belabox hardware encoders.
- [IRLServer](https://irlserver.com) — Global SRT relay endpoints.

**Comparison:**

| Service | Hosting | Price | Scene Switching | Affiliate |
|---|---|---|---|---|
| IRLHost | EU, US, Asia (100% green energy) | €12/mo + VAT | Yes (built-in) | Yes (20%) |
| Belabox Cloud | Global | ~$10/mo | No | No |
| IRLServer | Global | Varies | No | No |

---

## Streaming Apps

- [Moblin](https://apps.apple.com/app/moblin/id1662366109) (iOS) — Free, open source, SRT/SRTLA bonding.
- [IRL Pro](https://play.google.com/store/apps/details?id=app.irlpro) (Android) — Free, SRT/SRTLA support.
- [Larix Broadcaster](https://softvelum.com/larix/) (iOS/Android) — Broad protocol support.

Setup guides: [Moblin + IRLHost](https://irlhost.gg/blog/how-to-setup-srtla-moblin-irlhost) · [IRL Pro + IRLHost](https://irlhost.gg/blog/how-to-setup-irl-pro-irlhost)

---

## Hardware Encoders

- [Belabox](https://belabox.net) — Open source software for Orange Pi / Jetson Nano. Excellent SRTLA bonding. Works with IRLHost as relay.
- [LiveU Solo](https://www.liveu.tv/products/solo) — Professional cellular bonding encoder.
- [GoPro](https://gopro.com) — Popular action camera with direct streaming support.

---

## Scene Switching

- [NOALBS](https://github.com/NOALBS/nginx-obs-automatic-low-bitrate-switching) — Automatic OBS scene switching on bitrate drop. Pre-configured on every IRLHost server.
- [StreamKit](https://github.com/saftman/streamkit) - Open-source, local-first IRL/OBS toolkit (MIT, alpha): stream-drop watchdog, BRB scene collections, ingest parsing/masking, and MediaMTX relay config generation.

---

## Overlays

- [Layrs](https://layrs.tv) — Free overlay editor for Twitch and Kick: chat, alerts, goals and a BRB screen as one browser source link, which your mods can edit live while you're out. Made by the IRLHost team.
- [Set up a BRB scene for IRL streams](https://layrs.tv/guides/irl-brb-scene) — A "Be right back" screen with chat and a goal for when the signal drops.

---

## Guides & Tutorials

- [How to Make a Professional Twitch Stream from Your Phone](https://irlhost.gg/blog/professional-twitch-stream-from-phone)
- [How to Go Live on Twitch with Your Phone Using SRT Relay](https://irlhost.gg/blog/how-to-go-live-twitch-phone-srt-relay)
- [How to IRL Stream on Kick from Your Phone](https://irlhost.gg/blog/how-to-irl-stream-kick-phone)
- [IRLHost vs Belabox Cloud](https://irlhost.gg/blog/irlhost-vs-belabox)
- [IRLHost vs IRLServer](https://irlhost.gg/blog/irlhost-vs-irlserver)
- [What Is IRLHost?](https://irlhost.gg/blog/what-is-irlhost)

---

## Communities

- [r/Twitch](https://reddit.com/r/Twitch)
- [r/IRL](https://reddit.com/r/IRL)

---

Maintained by [IRLHost](https://irlhost.gg) — Cloud SRT relay for IRL streamers. €12/month + VAT.
