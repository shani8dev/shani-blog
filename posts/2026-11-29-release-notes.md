---
slug: 2026-11-29-release-notes
title: 'Shanios 2026.11.29 — Release Notes'
excerpt: 'The 2026.11.29 stable release is live for Niri, Plasma, and GNOME: a fuller Kundali Panchang window, an East Indian chart style, a smaller base image, KeePassXC, and Chronoa split into three packages.'
date: '2026-11-29'
tag: 'Release'
readTime: '6 min'
cover: /assets/images/blog/2026-11-29-release-notes.webp
series: 'Shani OS Releases'
author: 'Shrinivas Vishnu Kumbhar'
author_role: 'Founder & Lead Developer, Shani OS'
author_bio: 'Shrinivas is the creator of Shani OS.'
author_initials: 'SK'
author_linkedin: 'https://linkedin.com/in/shrinivasvkumbhar'
author_github: 'https://github.com/shrinivasvkumbhar'
author_website: 'https://shani.dev'
featured: true
draft: false
keywords: 'shanios, release notes, niri, plasma, gnome, kundali panchang, keepassxc, chronoa, stable, immutable linux'
---

> The **2026.11.29** release is Stable on all three profiles: Niri, Plasma, and GNOME. For current images, use the [downloads page](https://downloads.shani.dev/).

Shanios **2026.11.29** is now live on the Stable channel for every profile. Niri gets a much fuller Kundali Panchang window, an East Indian chart style, and KeePassXC. AI models have moved into their own layer, making the base image smaller. Chronoa is now three packages.

> 🗓️ **Release:** 2026.11.29
> 🧱 **Profiles:** Niri, Plasma, GNOME
> 🔁 **Update model:** Atomic blue/green updates via `shani-deploy`

---

## Images and channels

Base images and signed ISOs use these names, where `<profile>` is `niri`, `plasma`, or `gnome`:

```text
shanios-20261129-<profile>.zst
signed_shanios-<profile>-2026.11.29-x86_64.iso
```

On the [downloads page](https://downloads.shani.dev/), both Stable pointers — `stable.txt` and `iso-stable.txt` — read `20261129`. All three profiles are on the same Stable build.

For the Niri desktop itself, see the [November Niri release](/post/2026-11-29-niri-release). This post covers the release that is now Stable across all three profiles.

---

## Niri: a fuller Kundali Panchang

The **Kundali Panchang** window in Shani Shell now shows:

- Sunrise and sunset, and moonrise and moonset
- When tithi, nakshatra, yoga, and karana end
- Muhurtas, including **Amrit Kaal** and **Varjyam**
- **Choghadiya** and planetary hours, with timeline bars

Saved charts warn before hard days. The window also includes **Match**, **Doshas**, **KP**, **Varshaphal**, and **Lal Kitab**.

An **East Indian (Bengali)** chart style has been added. The **North**, **South**, and **East** chips switch between chart styles.

**KeePassXC** is in the Niri Flatpak list, and a `.kdbx` file opens with it.

---

## A smaller base image

AI models have moved out of the base image into a separate `aimodelsfs.zst` layer. The compressed base image drops from about **4.37 GiB** to **2.74 GiB**.

---

## Chronoa split into three packages

Chronoa ships as `shani-chronoa-engine`, `shani-chronoa-gtk`, and `shani-chronoa-tui`. The `chronoa` command is the terminal CLI/TUI. The [November Niri release](/post/2026-11-29-niri-release) shows the desktop side of Chronoa.

---

## GNOME and Plasma

The GNOME and Plasma images are refreshed with current packages. Both are on the same `20261129` Stable pointer as Niri.

---

## Verification before promotion

Every profile passed the full promotion gate: **fresh install, upgrade, rollback, slot-tests, desktop, and first-login**, on real firmware/TCG.

---

## Download and verify

Get the current signed ISO from the [downloads page](https://downloads.shani.dev/). Example verification for the Niri ISO:

```bash
PROFILE=niri
sha256sum -c signed_shanios-$PROFILE-2026.11.29-x86_64.iso.sha256
gpg --verify signed_shanios-$PROFILE-2026.11.29-x86_64.iso.asc signed_shanios-$PROFILE-2026.11.29-x86_64.iso
```

See [Getting Started with Shani OS](/post/shani-os-getting-started) for verification and USB instructions, and [docs.shani.dev](https://docs.shani.dev) for the full installation guide.

---

## Resources

- [November Niri release](/post/2026-11-29-niri-release) — Shani Shell on Niri
- [Meet Shani Shell](/post/meet-shani-shell) — the desktop and its apps
- [Getting Started with Shani OS](/post/shani-os-getting-started) — download, verify, install
- [docs.shani.dev](https://docs.shani.dev) — full technical documentation
- [shani.dev](https://shani.dev) — download, overview, and feature details

> **Built in India 🇮🇳 · Immutable · Atomic · Zero Telemetry**
