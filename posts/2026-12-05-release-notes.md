---
slug: 2026-12-05-release-notes
title: 'Shanios 2026.12.05 Stable: An Update You Can Undo'
excerpt: 'A refreshed Stable for Niri, GNOME, and KDE Plasma — with atomic updates, instant rollback, three desktop choices, a local-first assistant, and zero telemetry.'
date: '2026-12-05'
updated: ''
tag: 'Release'
readTime: '7 min'
cover: /assets/images/blog/2026-12-05-release-notes.webp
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
pinned: true
keywords: 'shanios, immutable linux, atomic updates, rollback, niri, plasma, gnome, chronoa, local ai, zero telemetry, release, stable'
---

Shanios **2026.12.05** is a refreshed Stable for **Niri, GNOME, and KDE Plasma**. It is the same idea as every Shanios release: an Arch Linux desktop you can update without fearing the update, with three desktop choices and no account, telemetry, or subscription in the way.

If you last installed on November 29, use the [downloads page](https://downloads.shani.dev/) to pick your edition.

## Why Shanios

**Updates install in a spare slot.** `shani-deploy` verifies a signed image, writes it to the inactive system slot, and lets you reboot into it when you are ready. Your running system is never touched. If the new slot misbehaves, one command — `sudo shani-deploy --rollback` — takes you back. If it cannot boot at all, the previous slot takes over automatically.

**The system root is read-only.** Apps, settings, and personal files live in separate storage. An update cannot corrupt them, and a broken app cannot corrupt the OS. Nix packages, Flatpaks, and Distrobox containers survive updates in their own layers.

**Private by default.** No account, no email, no telemetry, no crash reporting. The full disk is encrypted with LUKS2, Secure Boot verifies the boot chain, and a firewall starts on first boot. The LUKS passphrase prompt is drawn by our own [shani-splash](https://github.com/shani8dev/shani-splash) Plymouth theme, with an on-screen keyboard for touchscreens, so an encrypted install is not keyboard-only. The entire source is public so the claims can be checked rather than trusted.

**It works on ordinary hardware.** Intel, AMD, and NVIDIA drivers ship configured. Wi-Fi, Bluetooth, printers, scanners, fingerprint readers, game controllers, and firmware updates are handled without a weekend of setup.

## Three desktops, one system underneath

- **Niri** is the AI desktop and the shipped default. Shani Shell gives it a scrolling layout, launcher, Ring, on-screen keyboard, and layouts for desktop, tablet, and handheld screens. Chronoa is built in.
- **GNOME** is the focused choice — fewer moving parts, the same update model and tooling underneath.
- **KDE Plasma** is the gaming and power-user choice: Steam, Proton, Heroic, Lutris, nvidia drivers and GameMode ready at first boot, with the Saturn Dark, Light, and Twilight looks.

All three come with the graphical installer and the same signed update path.

## Chronoa: an assistant that fits the desktop

Chronoa is a local-first voice and text assistant with an engine, a desktop panel on Niri, and a terminal client. It runs on the model you configure, and cloud providers are opt-in.

The December refresh makes the terminal client behave like a normal terminal: finished replies stay in scrollback, only the live area redraws, approvals appear where you are working, and multi-line pastes arrive as one message. `chronoa --fullscreen` keeps the earlier panel view.

It also raises the bar on irreversible actions. Destructive tools ask every time, switch on or off, and refuse when nobody is there to answer. A remote message cannot reuse an approval given earlier at the desk. Deleting a file moves it to Trash with a restore record rather than removing it permanently; a mount without Trash is refused. These are product decisions, not switches to learn.

## What the December refresh includes

- Refreshed compressed system images and signed USB ISOs for all three editions.
- `shani-chronoa` **0.1.0-85**: inline terminal view, always-ask approvals, trash-only deletion, and a set of engine fixes.
- Updated package inventories and a release gate for every image and ISO.

For a closer look at the desktop, see the [Niri desktop tour](/post/2026-11-29-niri-release).

## What the release gates covered

Each base image and signed ISO is gated separately. The image gate covers a fresh install and an existing installation, including rollback. The ISO gate covers installing the signed media and booting the installed system, with edition-specific checks.

| Edition | Base image gate | Signed ISO gate |
|---|---|---|
| Niri | [Image build](https://github.com/shani8dev/shani-builder/actions/runs/47473999113) | [ISO gate](https://github.com/shani8dev/shani-builder/actions/runs/47504865625) |
| KDE Plasma | [Image build](https://github.com/shani8dev/shani-builder/actions/runs/47473996479) | [ISO gate](https://github.com/shani8dev/shani-builder/actions/runs/47497259422) |
| GNOME | [Image build](https://github.com/shani8dev/shani-builder/actions/runs/47473992040) | [ISO gate](https://github.com/shani8dev/shani-builder/actions/runs/47497256383) |

The Niri ISO gate was retried once after QEMU crashed in the runner; it passed on retry.

## Download and verify

Download the ISO, its `.sha256` checksum, and its `.asc` signature from the [downloads page](https://downloads.shani.dev/). Save them together. For the December 5 Niri ISO:

```bash
iso='signed_shanios-niri-2026.12.05-x86_64.iso'
sha256sum -c "$iso.sha256"
gpg --keyserver keys.openpgp.org --recv-keys 7B927BFFD4A9EAAA8B666B77DE217F3DA8014792
gpg --verify "$iso.asc" "$iso"
```

See the [installation guide](/post/shani-os-getting-started) for USB and UEFI steps.

## Under the hood

For the technically curious: [Chronoa](https://github.com/shani8dev/shani-chronoa/compare/91c7bd08f8e7313f38f0fd54991b73ee2c70643e...7c9ab6d310c5a3620fffcb2ba9116bfb93ac1999) · [packages](https://github.com/shani8dev/shani-pkgbuilds/compare/304ec3918e1b5fcf25348cc662caa4d308704ad9...6bd1bc5a0e4f690bc12b1371ebade4de407bb469) · [desktop](https://github.com/shani8dev/shani-shell/compare/f4afeb358784db94e408f556509c83277730921e...92413ffae78c4e5f7ef8bc132a3b1eadea9327ec) · [updates](https://github.com/shani8dev/shani-deploy/compare/1b051d4e9bef3fcd6ca6c32591045db7db36ac21...7c738c35b344a5782141514cd42250cadbf40cf6) · [build pipeline](https://github.com/shani8dev/shani-builder/compare/2bfe9a2e4f162fc19c596f0191231b3644a2c8df...185c57c403283bdb4843eb18e9e6d1aa89e6a276)
