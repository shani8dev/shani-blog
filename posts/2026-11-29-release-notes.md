---
slug: 2026-11-29-release-notes
title: 'Shanios 2026.11.29 Stable: What Changed'
excerpt: 'What has changed in Shanios since May, from differential updates and home snapshots to the new Niri desktop, Cassini controls, and Chronoa. See what ships in November Stable.'
date: '2026-11-29'
updated: '2026-11-30'
tag: 'Release'
readTime: '9 min'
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

These release notes follow the project from **May through November 30**. If you last installed an ISO in October or November, the previous Stable images were **October 30 for GNOME and Plasma** and **November 15 for Niri**. Use the [downloads page](https://downloads.shani.dev/) to choose your edition.

![The welcome screen after installing the signed November 29 Niri ISO in a UEFI VM](/assets/images/blog/2026-11-29-niri-release/niri-20261129-setup.webp)

## Pick your edition

| Edition | Compressed update image | Package inventory |
|---|---:|---|
| Niri | 2.74 GiB | [Niri packages](https://downloads.shani.dev/niri/20261129/shanios-20261129-niri.packages.txt) |
| KDE Plasma | 3.33 GiB | [Plasma packages](https://downloads.shani.dev/plasma/20261129/shanios-20261129-plasma.packages.txt) |
| GNOME | 2.75 GiB | [GNOME packages](https://downloads.shani.dev/gnome/20261129/shanios-20261129-gnome.packages.txt) |

These are sizes of the compressed system updates. The signed USB ISOs also contain the live installer and edition-specific layers. Configured AI model payloads are built as a separate layer from the system root. [Image layering changes](https://github.com/shani8dev/shani-install-media/commit/50037a5)

## What changed since May

- **May to July · Boot and update scheduling.** May work focused on boot-time mounts and services. July added an update timer and corrected how the installer carries the selected keyboard layout into the installed system. [Boot service changes](https://github.com/shani8dev/shani-deploy/commit/06a1375) · [Update timer](https://github.com/shani8dev/shani-deploy/commit/48c1ef9) · [Installer keyboard layout](https://github.com/shani8dev/os-installer-config/commit/017e572)
- **August · Download ahead and inspect system health.** The updater gained a download-only mode that verifies a system image before staging it, plus an opt-in prefetch timer. It can use zsync2 to reuse data from an eligible cached image and falls back to a full download. All three November update images publish zsync control files. `shani-health --verify --json` adds a machine-readable health report. [Prefetch timer](https://github.com/shani8dev/shani-deploy/commit/d0fe5f8) · [Differential downloads](https://github.com/shani8dev/shani-deploy/commit/70c36c8) · [Health reporting](https://github.com/shani8dev/shani-deploy/commit/2bc9bd5)
- **September · Cassini, Chronoa, and release gates.** Cassini brought system management into a graphical app. The updater gained a read-only JSON status interface that reports slot and recovery state. The testbed became its own repository, and the release pipeline added gates for the base images and signed installer ISOs. Chronoa and the backup tool also began appearing in desktop builds. [Update status interface](https://github.com/shani8dev/shani-deploy/commit/26bc028) · [Desktop image integration](https://github.com/shani8dev/shani-install-media/commit/c76edbe) · [Release gate](https://github.com/shani8dev/shani-testbed/commit/9259713)
- **October and November · Home recovery and the Niri desktop.** Shani Backup added daily Btrfs home snapshots and restic-backed directory backups. Daily snapshots can help recover files on the same disk, while restic can keep copies in a separate repository. Shani Shell began taking shape in late October and expanded in November into the Niri desktop featured below. [Home snapshots and directory backups](https://github.com/shani8dev/shani-backup/commit/08a9eee) · [Early Shani Shell](https://github.com/shani8dev/shani-shell/commit/4300c98)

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

The review covers the default branches of all 24 active Shanios repositories from **May 1 to November 30, 2026**. For repositories that already existed in May, the links compare the last default-branch commit before May 1 with the reviewed revision. Repositories started during the period link to their history at the reviewed revision. This range includes development and post-build work. The package inventories above show what was installed in the November 29 builds.

If you are coming from an October 30 ISO, see the shorter comparisons for [the installer](https://github.com/shani8dev/os-installer/compare/ba5b74d06899959f98022a03c4ec2abe5d90e186...7d76911eaf46c94cdb0b48eb6c7c96eebde5fa77), [updates and rollback](https://github.com/shani8dev/shani-deploy/compare/e899c60c23c499dd99cccad7e8bc48fceb035e43...1b051d4e9bef3fcd6ca6c32591045db7db36ac21), and [package builds](https://github.com/shani8dev/shani-pkgbuilds/compare/2660e49d752c7137ed631ee618933a32a8c74d3a...304ec3918e1b5fcf25348cc662caa4d308704ad9). For the November 15 Niri baseline, see [Shani Shell](https://github.com/shani8dev/shani-shell/compare/46f831c04f1f3a3670326b48de6e02d73aa3b677...f4afeb358784db94e408f556509c83277730921e) and [Chronoa](https://github.com/shani8dev/shani-chronoa/compare/c8c05b45088788683be9fc147e110d0dd3ea5d82...91c7bd08f8e7313f38f0fd54991b73ee2c70643e).

- **Desktop and apps** · [shani-shell history](https://github.com/shani8dev/shani-shell/commits/f4afeb358784db94e408f556509c83277730921e/), [shani-chronoa history](https://github.com/shani8dev/shani-chronoa/commits/91c7bd08f8e7313f38f0fd54991b73ee2c70643e/), [shani-chronoa-extras history](https://github.com/shani8dev/shani-chronoa-extras/commits/59cf0cf7105734bca86783b25f93fb4609e28e65/), [shani-link history](https://github.com/shani8dev/shani-link/commits/71027fe448600f75cfe25ceb8d2077a31f6e8304/), [shani-cassini history](https://github.com/shani8dev/shani-cassini/commits/875c9e3bda130dcb1ac78b21aeba700ae53818d6/), [shani-settings](https://github.com/shani8dev/shani-settings/compare/4979fd6184203876e51a9e01003fa74a1f3e07f3...0955c126babe48190122a3825694b92ea52f7428), [shani-backup history](https://github.com/shani8dev/shani-backup/commits/1475a20903c677a773d455a16994540dd8b498f8/).
- **Installer and updates** · [os-installer](https://github.com/shani8dev/os-installer/compare/7577c3c7255ba142c4f7838183d2061e287edafa...7d76911eaf46c94cdb0b48eb6c7c96eebde5fa77), [os-installer-config](https://github.com/shani8dev/os-installer-config/compare/b6125b5db9489a2d3cd88ceb77aa7da902eb6c0f...13ed64be63b8ada7abec79bb60927b4c1a012e3e), [shani-deploy](https://github.com/shani8dev/shani-deploy/compare/554ffac9cab1956a5f984b9837a1c3ac51a9844e...1b051d4e9bef3fcd6ca6c32591045db7db36ac21), [shani-install-media](https://github.com/shani8dev/shani-install-media/compare/b2e6d9b89dc4e0e517b7b8f530a44a553921d36f...f0dd9ea47aea39c34f647c2662b321217bb6c0ff), [shani-pkgbuilds](https://github.com/shani8dev/shani-pkgbuilds/compare/c20ec8c284a9c5e8c5cc67c0a49ac2fd543a7cbc...304ec3918e1b5fcf25348cc662caa4d308704ad9), [shani-repo snapshot](https://github.com/shani8dev/shani-repo/commit/65d8a1973e4cde64f131f00a7f959295e0deb7ab), [shani-keyring](https://github.com/shani8dev/shani-keyring/compare/97d4aeea6705ffbdd034bf93ad616fc6e698b125...fb94d16f70ecd81c7e50ef2de8c07c2c3258ef1f).
- **Builds and testing** · [shani-builder](https://github.com/shani8dev/shani-builder/compare/ec835d48f68f0e613376798400e85a5d29659e51...2bfe9a2e4f162fc19c596f0191231b3644a2c8df), [shani-testbed history](https://github.com/shani8dev/shani-testbed/commits/398cedce340d4a34039cf0c9bf50bb1fa3316b93/), [shani-ci-commons history](https://github.com/shani8dev/shani-ci-commons/commits/cb76792130c88f887caa4d2ada51bc7b0e8f9b64/).
- **Sites and docs** · [shani-website](https://github.com/shani8dev/shani-website/compare/8e451c7954da47cefee3afc6dddab43beb38ec5f...c931f1c810628c6891b7828c63d15567c610473a), [shani-blog](https://github.com/shani8dev/shani-blog/compare/8e7409515cc77c66e38b2251a780d262514fcc9a...bc5ccb87da13e08f94e4ec139db9477cd52bb95c), [shani-docs](https://github.com/shani8dev/shani-docs/compare/37b014670708a80766997328c4c437c05b7ec947...b39a1c143383beeb4efa3cc40c5e29877c537d89), [shani-wiki](https://github.com/shani8dev/shani-wiki/compare/cbe59e3b8800a8cf22dc1b19dcede437e3d8c4e1...b0e5035fca4199f5fdca5ebf3805a5c5c0bbc15c).
