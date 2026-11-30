---
slug: 2026-11-29-release-notes
title: 'Shanios 2026.11.29 Stable: What Changed'
excerpt: 'A new installer flow, trial boot recovery, a more adaptable Shani Shell, updated Saturn theming, and the Chronoa terminal client. See what shipped in Niri, KDE Plasma, and GNOME.'
date: '2026-11-29'
updated: '2026-11-30'
tag: 'Release'
readTime: '7 min'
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
keywords: 'shanios, release notes, niri, plasma, gnome, saturn, chronoa, installer, stable, atomic updates'
---

Shanios **2026.11.29** is available on Stable for **Niri, KDE Plasma, and GNOME**. The release brings a new installer flow, safer trial boots and recovery, and a broader Shani Shell desktop on Niri. Plasma keeps the Saturn themes, while GNOME and Plasma both get the refreshed Cassini controls.

The previous Stable ISOs were **November 15 for Niri** and **October 30 for GNOME and Plasma**. This release brings all three to the same build date. Use the [downloads page](https://downloads.shani.dev/) to choose your edition.

![The welcome screen after installing the signed November 29 Niri ISO in a UEFI VM](/assets/images/blog/2026-11-29-niri-release/niri-20261129-setup.webp)

## Pick your edition

| Edition | Compressed update image | Package inventory |
|---|---:|---|
| Niri | 2.74 GiB | [Niri packages](https://downloads.shani.dev/niri/20261129/shanios-20261129-niri.packages.txt) |
| KDE Plasma | 3.33 GiB | [Plasma packages](https://downloads.shani.dev/plasma/20261129/shanios-20261129-plasma.packages.txt) |
| GNOME | 2.75 GiB | [GNOME packages](https://downloads.shani.dev/gnome/20261129/shanios-20261129-gnome.packages.txt) |

These are sizes of the compressed system updates. The signed USB ISOs also contain the live installer and edition-specific layers. Configured AI model payloads are built as a separate layer from the system root. [Image layering changes](https://github.com/shani8dev/shani-install-media/commit/50037a5)

## Niri and Shani Shell

- **More room on compact screens.** The Layout Switcher keeps its previews within reach, Media Player keeps its controls accessible, and Settings and app dialogs adapt to shorter displays.
- **Keyboard, languages, and emoji.** The on-screen keyboard gives you language and layout switching, emoji, and clipboard access. The launcher can search, convert units, and open actions. Press **Super + X** to bring up the Ring.
- **More of the system in Settings.** The Niri image moves update, storage, boot, and other system controls into Shani Shell Settings. Its own apps replace some previously bundled Flatpaks. KeePassXC remains in the Niri Flatpak list for opening `.kdbx` vaults.
- **Kundali and Panchang.** The display adds an East Indian chart style, more daily periods, and a timeline for details such as Amrit Kaal and Varjyam.

The [Niri desktop tour](/post/2026-11-29-niri-release) has fresh screenshots of the Quick Settings sidebar, Ring, launcher, Layout Switcher, and phone keyboard. [Compact layout changes](https://github.com/shani8dev/shani-shell/commit/66ccfd6) · [Keyboard changes](https://github.com/shani8dev/shani-shell/commit/ebe82d0) · [Niri Settings integration](https://github.com/shani8dev/shani-install-media/commit/ed976f6)

## GNOME and KDE Plasma

**GNOME** keeps its focused desktop and **KDE Plasma** its configurable gaming desktop. The Stable inventories list Cassini on both. Cassini’s updated Overview surfaces recent activity and pending restarts. Its Updates and Rollback page explains a fallback boot and offers controls to repair the inactive slot. [Cassini updates and repair](https://github.com/shani8dev/shani-cassini/commit/4ea07fb)

**Plasma** includes the Saturn looks. The November packaging work ships the Dark theme files directly and improves the file view in the Light theme. Twilight pairs dark shell surfaces with a light application palette. The subsequent **pkgrel 43** theme commit keeps the dock translucent with **Dodge Windows** and seeds the Saturn Dark palette for new users. That commit landed after the November 29 image builds. [Saturn packaging changes](https://github.com/shani8dev/shani-pkgbuilds/commit/4bf7512) · [Later Plasma theme commit](https://github.com/shani8dev/shani-pkgbuilds/commit/304ec39)

## Installing, updating, and recovering

- **Installer.** The live installer adds Wi-Fi setup, Hindi and Marathi localization, clearer progress, and repair or reinstall options for an existing installation. The retain-data option is explicit. Back up anything you need before using the installer.
- **Trial boots.** Updates still stage in the spare system slot. On images that support marking a trial boot healthy, systemd-boot counts attempts and can fall back to the previous slot if the trial fails repeatedly.
- **Recovery and persistence.** Installer changes validate the LUKS recovery key before saving it, and derive persistent bind directories from the image’s `fstab`. The updater protects SSH host keys from configuration restore operations and can take a pre-deploy home snapshot when backup support is available.

[Installer changes](https://github.com/shani8dev/os-installer/commit/7d76911) · [Boot counting](https://github.com/shani8dev/shani-deploy/commit/57e684d) · [Persistent directories](https://github.com/shani8dev/os-installer-config/commit/13ed64b) · [Home snapshots](https://github.com/shani8dev/shani-backup/commit/0daa24d)

## Chronoa in the terminal and desktop

Chronoa packaging is split into an engine, a GTK client, and a terminal client. The **engine and terminal client** appear in all three November 29 base inventories. The GTK client is a separate package. Run `chronoa` for the multi-pane terminal interface, which adds a command palette and approval dialogs. On Niri, Shani Shell exposes its own Chronoa interface. Local inference depends on the model you configure, and cloud features use the providers you select. [Package split](https://github.com/shani8dev/shani-pkgbuilds/commit/ea35ddf) · [Terminal interface](https://github.com/shani8dev/shani-chronoa/commit/91c7bd0)

## What the release gates covered

The base images and signed ISOs have separate gates. The image gate covers update paths for a fresh user and an existing installation, including rollback. The ISO gate covers installing the signed media and booting the installed system, with edition-specific setup and desktop checks. Open the jobs for their individual results.

| Edition | Base image gate | Signed ISO gate |
|---|---|---|
| Niri | [Image](https://github.com/shani8dev/shani-builder/actions/runs/46311051486) | [ISO](https://github.com/shani8dev/shani-builder/actions/runs/46299715426) |
| KDE Plasma | [Image](https://github.com/shani8dev/shani-builder/actions/runs/46330949291) | [ISO job](https://github.com/shani8dev/shani-builder/actions/runs/46323071974/job/141535461517) |
| GNOME | [Image](https://github.com/shani8dev/shani-builder/actions/runs/46333066132) | [ISO](https://github.com/shani8dev/shani-builder/actions/runs/46334406034) |

The combined Plasma run reports an overall failure because its **base image promotion step** failed. Its **ISO job passed and promoted the ISO**, and the later Plasma image run completed the base image promotion.

## Download and verify

Download the ISO, its `.sha256` checksum, and its `.asc` signature from the [downloads page](https://downloads.shani.dev/). Save them together. For the November 29 Niri ISO:

```bash
iso='signed_shanios-niri-2026.11.29-x86_64.iso'
sha256sum -c "$iso.sha256"
gpg --keyserver keys.openpgp.org --recv-keys 7B927BFFD4A9EAAA8B666B77DE217F3DA8014792
gpg --verify "$iso.asc" "$iso"
```

See the [installation guide](/post/shani-os-getting-started) for USB and UEFI instructions.

## Full Git review

The review covers the default branches of all 24 active repositories in the Shanios organization, from the start of the October 30 Stable ISO date through the revisions reviewed on November 30. The links below include development, infrastructure, documentation, and changes made after the images were built. Refer to the package inventories above when checking what is installed in the release.

For the shorter window since the previous Niri ISO build on November 15, see [Shani Shell](https://github.com/shani8dev/shani-shell/compare/46f831c04f1f3a3670326b48de6e02d73aa3b677...f4afeb358784db94e408f556509c83277730921e) and [Chronoa](https://github.com/shani8dev/shani-chronoa/compare/c8c05b45088788683be9fc147e110d0dd3ea5d82...91c7bd08f8e7313f38f0fd54991b73ee2c70643e).

- **Desktop and apps** · [shani-shell](https://github.com/shani8dev/shani-shell/compare/93963e0e1145ad0777f34097d05621fd0b1ed17a...f4afeb358784db94e408f556509c83277730921e), [shani-chronoa](https://github.com/shani8dev/shani-chronoa/compare/dbce6918b320c3e665c20d485d63dde3832c078e...91c7bd08f8e7313f38f0fd54991b73ee2c70643e), [shani-chronoa-extras history](https://github.com/shani8dev/shani-chronoa-extras/commits/59cf0cf7105734bca86783b25f93fb4609e28e65/), [shani-link history](https://github.com/shani8dev/shani-link/commits/71027fe448600f75cfe25ceb8d2077a31f6e8304/), [shani-cassini](https://github.com/shani8dev/shani-cassini/compare/734812d7b19e3c07c1451fc9dd62765e14cb9a74...875c9e3bda130dcb1ac78b21aeba700ae53818d6), [shani-settings](https://github.com/shani8dev/shani-settings/compare/51b3757b65c8e6235a6e95fd6704c1a42afabb12...0955c126babe48190122a3825694b92ea52f7428), [shani-backup](https://github.com/shani8dev/shani-backup/compare/3605a0b931e9bea7188396ccefc96defc6f0c4bd...1475a20903c677a773d455a16994540dd8b498f8).
- **Installer and updates** · [os-installer](https://github.com/shani8dev/os-installer/compare/ba5b74d06899959f98022a03c4ec2abe5d90e186...7d76911eaf46c94cdb0b48eb6c7c96eebde5fa77), [os-installer-config](https://github.com/shani8dev/os-installer-config/compare/f01515bc856088faeca515a47ec0cb9b3728327f...13ed64be63b8ada7abec79bb60927b4c1a012e3e), [shani-deploy](https://github.com/shani8dev/shani-deploy/compare/e899c60c23c499dd99cccad7e8bc48fceb035e43...1b051d4e9bef3fcd6ca6c32591045db7db36ac21), [shani-install-media](https://github.com/shani8dev/shani-install-media/compare/6111496ca541b84e8faaf1b67e06c8321439a60f...f0dd9ea47aea39c34f647c2662b321217bb6c0ff), [shani-pkgbuilds](https://github.com/shani8dev/shani-pkgbuilds/compare/2660e49d752c7137ed631ee618933a32a8c74d3a...304ec3918e1b5fcf25348cc662caa4d308704ad9), [shani-repo snapshot](https://github.com/shani8dev/shani-repo/commit/65d8a1973e4cde64f131f00a7f959295e0deb7ab), `shani-keyring` (unchanged).
- **Builds and testing** · [shani-builder](https://github.com/shani8dev/shani-builder/compare/98e54a76851d956f2463b2051d241eb9c7cad69d...2bfe9a2e4f162fc19c596f0191231b3644a2c8df), [shani-testbed](https://github.com/shani8dev/shani-testbed/compare/0d405b36e8b01c8c1db75737a8f11ffa8e4998c5...398cedce340d4a34039cf0c9bf50bb1fa3316b93), `shani-ci-commons` (unchanged).
- **Services, sites, and docs** · [shani-platform](https://github.com/shani8dev/shani-platform/compare/372f91a8b4fff094c24a545a3b86128d690fdca2...e6e43aa0f0fd35348db42f3b09b0768421ff2a57), `shani-fleet` (unchanged), [shani-insights](https://github.com/shani8dev/shani-insights/compare/a0f34a636dbdfc0aa9e7c2cbf9c5c975b994ead0...ba02770fed75b6a4dd5c5a8d9f95e7d89b94ea28), [shani-website](https://github.com/shani8dev/shani-website/compare/8c996addb43143565b628d034de0dfa757085611...c931f1c810628c6891b7828c63d15567c610473a), [shani-blog](https://github.com/shani8dev/shani-blog/compare/bfddbc9bcdbde3be4c1fc998ac4eabfea40c872f...54bdbd559eb6c41bf0bfb0cecdec78dcfd83e21c), [shani-docs](https://github.com/shani8dev/shani-docs/compare/b88b34b5fcd11f978c12963d14a3b7a51045eb3a...b39a1c143383beeb4efa3cc40c5e29877c537d89), [shani-wiki](https://github.com/shani8dev/shani-wiki/compare/77d659b177ad2434b25b039fc60289561a61648f...b0e5035fca4199f5fdca5ebf3805a5c5c0bbc15c).
