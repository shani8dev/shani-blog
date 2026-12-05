---
slug: 2026-12-05-release-notes
title: 'Shanios 2026.12.05 Stable: What Changed'
excerpt: 'The December 2026 stable release for Niri, KDE Plasma, and GNOME: an inline Chronoa terminal, destructive tools that ask every time, trash-only deletion, and the history from May carried forward.'
date: '2026-12-05'
updated: ''
tag: 'Release'
readTime: '12 min'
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
draft: true
pinned: true
keywords: 'shanios, release notes, niri, plasma, gnome, saturn, chronoa, terminal, trash, approvals, installer, stable, atomic updates'
---

<!-- PUBLISH GATE: turn draft:false and remove this comment after all three image and ISO promotions pass. Fill the gate table below from the promotion runs. This post replaces the earlier 2026-11-29 release notes at the same URL. -->

Shanios **2026.12.05** is available on Stable for **Niri, KDE Plasma, and GNOME** with `shani-chronoa` **0.1.0-85**. This note replaces the November 29 release notes at the same address and carries their history forward, from May through December 5.

If you last installed in November, use the [downloads page](https://downloads.shani.dev/) to choose your edition. The previous Stable images were **November 29 for all three editions**.

![The welcome screen after installing the signed November 29 Niri ISO in a UEFI VM](/assets/images/blog/2026-11-29-niri-release/niri-20261129-setup.webp)

## Pick your edition

| Edition | Compressed update image | Package inventory |
|---|---:|---|
| Niri | [Niri image](https://downloads.shani.dev/niri/20261205/shanios-20261205-niri.zst) | [Niri packages](https://downloads.shani.dev/niri/20261205/shanios-20261205-niri.packages.txt) |
| KDE Plasma | [Plasma image](https://downloads.shani.dev/plasma/20261205/shanios-20261205-plasma.zst) | [Plasma packages](https://downloads.shani.dev/plasma/20261205/shanios-20261205-plasma.packages.txt) |
| GNOME | [GNOME image](https://downloads.shani.dev/gnome/20261205/shanios-20261205-gnome.zst) | [GNOME packages](https://downloads.shani.dev/gnome/20261205/shanios-20261205-gnome.packages.txt) |

These are the compressed system updates. The signed USB ISOs also contain the live installer and edition-specific layers. Configured AI model payloads are built as a separate layer from the system root. [Image layering changes](https://github.com/shani8dev/shani-install-media/commit/50037a5)

## What changed on December 5

- **Chronoa's terminal view lives in scrollback.** Finished blocks print once and stay put; only the live area — streaming reply, approvals, spinner, completion menu, prompt and status — is redrawn inside synchronized output. Type during a turn and the next message waits. Approval options answer by number, Tab completes commands and `@` paths, and a multi-line paste arrives as one message. `chronoa --fullscreen` keeps the panel view; `chronoa --simple` is unchanged, and a dumb terminal gets the plain prompt. [Inline view](https://github.com/shani8dev/shani-chronoa/commit/975f950) · [Terminal polish](https://github.com/shani8dev/shani-chronoa/commit/3ede3de)
- **Destructive tools ask every time.** A switch says an action is available, not that this call was approved. Deleting files, stopping processes, changing services or mounts, and running commands are asked about whether the switch is on or off, and refused when nobody can answer. A remote message cannot reuse an approval given earlier at the desk. [Approvals](https://github.com/shani8dev/shani-chronoa/commit/79bdd9c) · [Remote turns](https://github.com/shani8dev/shani-chronoa/commit/c0bb8cd)
- **Deleting a file means moving it to Trash.** The permanent option is gone. A whole directory tree moves as one `rename(2)` with a `.trashinfo` restore record; measured here, 20,000 files and 79 MB took 0.066 seconds. A mount with no Trash is refused rather than falling back to permanent deletion, and the post-condition verifies the restore record instead of reading an absent path as success. [Trash-only delete](https://github.com/shani8dev/shani-chronoa/commit/8c92258) · [Mutation witnesses](https://github.com/shani8dev/shani-chronoa/commit/2d1255f)
- **Engine fixes people notice.** The status line names the model the local server actually loaded, “time here” uses the local clock instead of geocoding a similarly named place, mascot sounds follow the Settings switch, and the security sense no longer calls the seccomp filter off by default. [Engine fixes](https://github.com/shani8dev/shani-chronoa/commit/9c9a49c) · [Settings wording](https://github.com/shani8dev/shani-chronoa/commit/fe6439f)
- **Packaging follows the split.** `shani-chronoa-engine`, `shani-chronoa-gtk`, and `shani-chronoa-tui` are built from one pinned tree at `0.1.0-85`. Dependency readers understand the split and build checks find the programs the adapters call. [Package repin](https://github.com/shani8dev/shani-pkgbuilds/commit/6bd1bc5)

## What changed since May

- **May to July · Boot and update scheduling.** May work focused on boot-time mounts and services. July added an update timer and corrected how the installer carries the selected keyboard layout into the installed system. [Boot service changes](https://github.com/shani8dev/shani-deploy/commit/06a1375) · [Update timer](https://github.com/shani8dev/shani-deploy/commit/48c1ef9) · [Installer keyboard layout](https://github.com/shani8dev/os-installer-config/commit/017e572)
- **August · Download ahead and inspect system health.** The updater gained a download-only mode that verifies a system image before staging it, plus an opt-in prefetch timer. It can use zsync2 to reuse data from an eligible cached image and falls back to a full download. All three November update images publish zsync control files. `shani-health --verify --json` adds a machine-readable health report. [Prefetch timer](https://github.com/shani8dev/shani-deploy/commit/d0fe5f8) · [Differential downloads](https://github.com/shani8dev/shani-deploy/commit/70c36c8) · [Health reporting](https://github.com/shani8dev/shani-deploy/commit/2bc9bd5)
- **September · Cassini, Chronoa, and release gates.** Cassini brought system management into a graphical app. The updater gained a read-only JSON status interface that reports slot and recovery state. The testbed became its own repository, and the release pipeline added gates for the base images and signed installer ISOs. Chronoa and the backup tool also began appearing in desktop builds. [Update status interface](https://github.com/shani8dev/shani-deploy/commit/26bc028) · [Desktop image integration](https://github.com/shani8dev/shani-install-media/commit/c76edbe) · [Release gate](https://github.com/shani8dev/shani-testbed/commit/9259713)
- **October and November · Home recovery and the Niri desktop.** Shani Backup added daily Btrfs home snapshots and restic-backed directory backups. Shani Shell expanded into the Niri desktop with the Ring, Layout Switcher, on-screen keyboard, and Settings integration. [Home snapshots](https://github.com/shani8dev/shani-backup/commit/08a9eee) · [Early Shani Shell](https://github.com/shani8dev/shani-shell/commit/4300c98) · [Niri Settings integration](https://github.com/shani8dev/shani-install-media/commit/ed976f6)

## Niri and Shani Shell

Niri remains the AI desktop and the shipped default. The November tour covered the Quick Settings sidebar, Ring, launcher, Layout Switcher, and phone keyboard. December adds web apps in Settings and the launcher, cron schedules written in plain words, and further compact-screen and rendering fixes. [Niri desktop tour](/post/2026-11-29-niri-release) · [Shani Shell changes](https://github.com/shani8dev/shani-shell/compare/f4afeb358784db94e408f556509c83277730921e...92413ffae78c4e5f7ef8bc132a3b1eadea9327ec)

## GNOME and KDE Plasma

**GNOME** keeps its focused desktop and **KDE Plasma** its configurable gaming desktop. November brought Cassini's Overview, Updates and Rollback page, and the Saturn looks on Plasma: Dark files directly in the package, Light with a clearer file view, and Twilight pairing dark shell surfaces with a light application palette. December corrected theme and menu rendering across Dark, Light, and Twilight, including context menus and terminal contrast. [Cassini updates and repair](https://github.com/shani8dev/shani-cassini/commit/4ea07fb) · [Saturn packaging](https://github.com/shani8dev/shani-pkgbuilds/commit/4bf7512) · [Desktop changes](https://github.com/shani8dev/shani-pkgbuilds/compare/304ec3918e1b5fcf25348cc662caa4d308704ad9...6bd1bc5a0e4f690bc12b1371ebade4de407bb469)

## Installing, updating, and recovering

The installer, blue/green update slots, trial boots, and recovery path are unchanged from November. The live installer adds Wi-Fi setup, Hindi and Marathi localization, clearer progress, and repair or reinstall options for an existing installation; the retain-data option is explicit, so back up anything you need first. Updates still stage in the spare system slot, and on images that support trial counting, systemd-boot can fall back after repeated failures. [Installer changes](https://github.com/shani8dev/os-installer/commit/7d76911eaf46c94cdb0b48eb6c7c96eebde5fa77) · [Boot counting](https://github.com/shani8dev/shani-deploy/commit/57e684d)

## Chronoa in the terminal and desktop

Chronoa is split into an engine, a GTK client, and a terminal client. The **engine and terminal client** are in all three inventories; the GTK client is a separate package. Run `chronoa` for the inline terminal view, or `chronoa --fullscreen` for the earlier multi-pane interface with its command palette and approval dialogs. On Niri, Shani Shell exposes its own Chronoa interface. Local inference depends on the model you configure, and cloud features use the providers you select. The December change is not a new panel: it is that a destructive call is asked about every time, a remote message cannot reuse an earlier desk approval, and a file delete moves to Trash with a restore record instead of removing it permanently.

## What the release gates covered

The base images and signed ISOs have separate gates. The image gate covers update paths for a fresh user and an existing installation, including rollback. The ISO gate covers installing the signed media and booting the installed system, with edition-specific setup and desktop checks. Open the jobs for their individual results.

| Edition | Base image gate | Signed ISO gate |
|---|---|---|
| Niri | [Image build](https://github.com/shani8dev/shani-builder/actions/runs/47473999113) | [ISO gate — pending]() |
| KDE Plasma | [Image build](https://github.com/shani8dev/shani-builder/actions/runs/47473996479) | [ISO gate — pending]() |
| GNOME | [Image build](https://github.com/shani8dev/shani-builder/actions/runs/47473992040) | [ISO gate — pending]() |

<!-- Replace the pending gate links with the promotion job URLs once the three Promote Latest to Stable runs finish. -->

## Download and verify

Download the ISO, its `.sha256` checksum, and its `.asc` signature from the [downloads page](https://downloads.shani.dev/). Save them together. For the December 5 Niri ISO:

```bash
iso='signed_shanios-niri-2026.12.05-x86_64.iso'
sha256sum -c "$iso.sha256"
gpg --keyserver keys.openpgp.org --recv-keys 7B927BFFD4A9EAAA8B666B77DE217F3DA8014792
gpg --verify "$iso.asc" "$iso"
```

See the [installation guide](/post/shani-os-getting-started) for USB and UEFI instructions.

## Full Git review

The review covers the default branches of the active Shanios repositories from **May 1 to December 5, 2026**. The links compare the last default-branch commit before May 1 with the reviewed revision, and the package inventories above show what was installed in the December 5 builds.

- **Desktop and apps** · [shani-shell](https://github.com/shani8dev/shani-shell/compare/46f831c04f1f3a3670326b48de6e02d73aa3b677...92413ffae78c4e5f7ef8bc132a3b1eadea9327ec) · [shani-chronoa](https://github.com/shani8dev/shani-chronoa/compare/c8c05b45088788683be9fc147e110d0dd3ea5d82...7c9ab6d310c5a3620fffcb2ba9116bfb93ac1999) · [shani-chronoa-extras](https://github.com/shani8dev/shani-chronoa-extras/compare/59cf0cf7105734bca86783b25f93fb4609e28e65...aaf1ae3bd750db0bdad750393715f71b4afb2f9b) · [shani-link](https://github.com/shani8dev/shani-link/compare/71027fe448600f75cfe25ceb8d2077a31f6e8304...93bec34797e456a9b7477691dc086141470d99f0) · [shani-cassini](https://github.com/shani8dev/shani-cassini/compare/875c9e3bda130dcb1ac78b21aeba700ae53818d6...326bda946ed890cdad0e3e5cb90bfc0906da956f) · [shani-settings](https://github.com/shani8dev/shani-settings/compare/4979fd6184203876e51a9e01003fa74a1f3e07f3...24ad10eb84454c5c86cd955aebe60ad79ed54971) · [shani-backup](https://github.com/shani8dev/shani-backup/compare/1475a20903c677a773d455a16994540dd8b498f8...1f16d45786377f68fd0a21384bbb97c9fa4ba593)
- **Installer and updates** · [os-installer](https://github.com/shani8dev/os-installer/compare/ba5b74d06899959f98022a03c4ec2abe5d90e186...7d76911eaf46c94cdb0b48eb6c7c96eebde5fa77) · [os-installer-config](https://github.com/shani8dev/os-installer-config/compare/b6125b5db9489a2d3cd88ceb77aa7da902eb6c0f...08732dcb3d0d2ef7dadebb874d33d082523669d9) · [shani-deploy](https://github.com/shani8dev/shani-deploy/compare/e899c60c23c499dd99cccad7e8bc48fceb035e43...7c738c35b344a5782141514cd42250cadbf40cf6) · [shani-install-media](https://github.com/shani8dev/shani-install-media/compare/b2e6d9b89dc4e0e517b7b8f530a44a553921d36f...e8cb33b16ca2450eaf253608557fe94dc3f97bf8) · [shani-pkgbuilds](https://github.com/shani8dev/shani-pkgbuilds/compare/2660e49d752c7137ed631ee618933a32a8c74d3a...6bd1bc5a0e4f690bc12b1371ebade4de407bb469) · [shani-keyring](https://github.com/shani8dev/shani-keyring/compare/97d4aeea6705ffbdd034bf93ad616fc6e698b125...e9068a58a3d9de28682cd2717c83c118c83edd92)
- **Builds and testing** · [shani-builder](https://github.com/shani8dev/shani-builder/compare/ec835d48f68f0e613376798400e85a5d29659e51...185c57c403283bdb4843eb18e9e6d1aa89e6a276) · [shani-testbed](https://github.com/shani8dev/shani-testbed/compare/398cedce340d4a34039cf0c9bf50bb1fa3316b93...405c893b68479260a7b0d7be73f182555c885f25) · [shani-ci-commons](https://github.com/shani8dev/shani-ci-commons/compare/cb76792130c88f887caa4d2ada51bc7b0e8f9b64...2e2fa65c4f2439be674f8c12255bb6ec7029b4c5)
- **Sites and docs** · [shani-website](https://github.com/shani8dev/shani-website/compare/8e451c7954da47cefee3afc6dddab43beb38ec5f...cd70aa29593285caa2412a0a07850eb5840fda68) · [shani-blog](https://github.com/shani8dev/shani-blog/compare/8e7409515cc77c66e38b2251a780d262514fcc9a...9d6029902814f4b701490c5909e25625126f571c) · [shani-docs](https://github.com/shani8dev/shani-docs/compare/37b014670708a80766997328c4c437c05b7ec947...77d0d7d0e3fb713eb3933772315f1cf9e4af9071) · [shani-wiki](https://github.com/shani8dev/shani-wiki/compare/cbe59e3b8800a8cf22dc1b19dcede437e3d8c4e1...004dfaff2a059f69a6ba7bfbaf8db3c168b2d4a8)
