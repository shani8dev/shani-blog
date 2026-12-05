---
slug: 2026-11-29-niri-release
title: 'Shanios November release: Shani Shell on Niri'
excerpt: 'See Shani Shell’s Quick Settings sidebar, Layout Switcher, Ring, and on-screen keyboard on desktop and phone-sized screens. Includes a first-boot capture from the November 29 Niri ISO.'
date: '2026-11-29'
tag: 'Release'
readTime: '5 min'
cover: /assets/images/blog/2026-11-29-niri-release/sidebar-cover.webp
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
---

The **November 29 Niri ISO** is available on **Stable**. See the [full release notes](/post/2026-12-05-release-notes) for changes across all three editions. Shani Shell is the desktop we build on Niri and Quickshell. The desktop, phone, and keyboard screenshots below come from development sessions. The first-boot screenshot comes from the signed ISO.

[Download the November 29 Niri ISO](https://downloads.shani.dev/niri/20261129/signed_shanios-niri-2026.11.29-x86_64.iso) · [SHA-256](https://downloads.shani.dev/niri/20261129/signed_shanios-niri-2026.11.29-x86_64.iso.sha256) · [GPG signature](https://downloads.shani.dev/niri/20261129/signed_shanios-niri-2026.11.29-x86_64.iso.asc)

For the current Stable and Latest builds of Niri, GNOME, and KDE Plasma, use the [downloads page](https://downloads.shani.dev/).

## Quick Settings and layouts

The cover shows the **Quick Settings sidebar** on a desktop. Open it with **Super + ,** for brightness, volume, screen capture, power, and other controls. On a phone-sized screen it opens as a shade from the top.

Open **Screen and layout** to preview a layout before applying it. The November changes keep the layout previews reachable on short screens and make more room for app controls in narrow windows. See the [compact layout changes](https://github.com/shani8dev/shani-shell/commit/66ccfd6).

![The desktop Layout Switcher with layout previews and the Use this layout button](/assets/images/blog/2026-11-29-niri-release/layout-switcher.webp)

![At 412 × 915, Quick Settings fills the screen and the Layout Switcher shows Phone and Touch options](/assets/images/blog/2026-11-29-niri-release/phone-sidebar-layout.webp)

## Find things and act from where you are

**Super + Space** opens the launcher. Search apps, files, actions, and clipboard history, or type a conversion like `5 km in miles`. Files also supports Quick Look. Press **Space** on a file to preview it.

![The launcher converting 5 km to miles](/assets/images/blog/2026-11-29-niri-release/launcher.webp)

**Super + X** opens the **Ring**, a menu around the pointer for media, windows, apps, and tools such as Lens. Lens can read text from a region you select.

![The Ring open at the pointer with actions arranged around its center](/assets/images/blog/2026-11-29-niri-release/ring.webp)

## Languages and emoji on the keyboard

Change language or keyboard layout from the on-screen keyboard, or open its emoji and clipboard pages. Press **Super + .** to open emoji from a hardware keyboard. See the [keyboard changes](https://github.com/shani8dev/shani-shell/commit/ebe82d0).

![Close-ups of the keyboard in Hindi and its emoji picker](/assets/images/blog/2026-11-29-niri-release/phone-keyboard-emoji.webp)

## From first boot to your account

Choose your language and keyboard, configure the system, create your account, and review the Chronoa choices before finishing setup. The welcome screen includes controls for large text, high contrast, and the screen reader. Niri’s settings now include the update, storage, and boot controls users previously reached through Cassini on this edition.

![First setup after installing the signed November 29 Niri ISO in a UEFI VM](/assets/images/blog/2026-11-29-niri-release/niri-20261129-setup.webp)

The screenshot run installed the ISO and captured the welcome screen. A subsequent [ISO gate and promotion run](https://github.com/shani8dev/shani-builder/actions/runs/46299715426) completed successfully.

## Chronoa in the desktop and terminal

Open Chronoa with **Super + A** on Shani Shell. You can type, speak, or ask for help with a desktop task. Model choice matters. A configured local model can run inference on your machine, while cloud features can send requests to the services you select.

Chronoa is now packaged as an engine, a GTK client, and a terminal client. The terminal interface adds a command palette, multiple panes, and prompts for approvals. See the [package split](https://github.com/shani8dev/shani-pkgbuilds/commit/ea35ddfdf023091154c56cd3b63811f1070613c3) and [terminal interface changes](https://github.com/shani8dev/shani-chronoa/commit/91c7bd0).

## The same update model

Shanios installs a verified update into the spare system slot while you keep using the desktop. Reboot to switch slots. If a trial slot repeatedly fails to boot, the bootloader can fall back to the previous slot. You can also select the previous slot yourself or use the rollback command. See [how shani-deploy works](https://github.com/shani8dev/shani-deploy#the-blue-green-model-in-short).

[Explore Shanios](https://shani.dev/#desktop) or [download an ISO](https://downloads.shani.dev/). See the [installation guide](/post/shani-os-getting-started) for verification and USB instructions.
