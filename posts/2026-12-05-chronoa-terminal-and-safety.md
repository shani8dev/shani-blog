---
slug: 2026-12-05-chronoa-terminal-and-safety
title: 'Shanios 2026.12.05 Stable: What Changed'
excerpt: 'The December Stable for Niri, GNOME, and KDE Plasma: an inline Chronoa terminal view, destructive tools that ask every time, trash-only file deletion, and refreshed images and ISOs.'
date: '2026-12-05'
updated: ''
tag: 'Release'
readTime: '9 min'
cover: /assets/images/blog/2026-12-05-chronoa-terminal-and-safety.webp
series: 'Shani OS Releases'
author: 'Shrinivas Vishnu Kumbhar'
author_role: 'Founder & Lead Developer, Shani OS'
author_bio: 'Shrinivas is the creator of Shani OS.'
author_initials: 'SK'
author_linkedin: 'https://linkedin.com/in/shrinivasvkumbhar'
author_github: 'https://github.com/shrinivasvkumbhar'
author_website: 'https://shani.dev'
featured: false
draft: true
keywords: 'shanios, release notes, niri, plasma, gnome, chronoa, terminal, trash, approvals, stable, atomic updates'
---

<!-- PUBLISH GATE: turn draft:false and remove this comment after all three image and ISO promotions pass. Fill the gate table below from the promotion runs. -->

Shanios **2026.12.05** is being released for **Niri, KDE Plasma, and GNOME** with `shani-chronoa` **0.1.0-85**. This note follows the same shape as the [November 29 release notes](/post/2026-11-29-release-notes) and covers what changed in the month since. The short version: the terminal assistant now fits normal terminal scrollback, and the actions that cannot be safely undone are held to a higher standard.

If you last installed on November 29, use the [downloads page](https://downloads.shani.dev/) to choose your edition. Each edition has a compressed update image and a signed USB ISO, and both artifacts are gated and promoted separately.

## Pick your edition

| Edition | Compressed update image | Package inventory |
|---|---:|---|
| Niri | [Niri image](https://downloads.shani.dev/niri/20261205/shanios-20261205-niri.zst) | [Niri packages](https://downloads.shani.dev/niri/20261205/shanios-20261205-niri.packages.txt) |
| KDE Plasma | [Plasma image](https://downloads.shani.dev/plasma/20261205/shanios-20261205-plasma.zst) | [Plasma packages](https://downloads.shani.dev/plasma/20261205/shanios-20261205-plasma.packages.txt) |
| GNOME | [GNOME image](https://downloads.shani.dev/gnome/20261205/shanios-20261205-gnome.zst) | [GNOME packages](https://downloads.shani.dev/gnome/20261205/shanios-20261205-gnome.packages.txt) |

The signed ISOs also contain the live installer and edition-specific layers. Configured AI model payloads remain a separate layer from the system root.

## What changed since November 29

- **Chronoa's terminal view moved into your scrollback.** Finished blocks print once and stay put; only the live area — streaming reply, approval, spinner, completion menu, prompt, and status — is redrawn inside synchronized output. Type during a turn and the next message waits. `--fullscreen` still opens the panel view, and `--simple` is unchanged. [Inline view](https://github.com/shani8dev/shani-chronoa/commit/975f950) · [Terminal polish](https://github.com/shani8dev/shani-chronoa/commit/3ede3de)
- **Destructive tools ask every time.** A switch says an action is available, not that this call was approved. Deleting files, stopping processes, changing services or mounts, and running commands are asked about whether the switch is on or off. With nobody to answer, the call is refused. A remote message cannot reuse an approval given earlier at the desk. [Approvals](https://github.com/shani8dev/shani-chronoa/commit/79bdd9c) · [Remote turns](https://github.com/shani8dev/shani-chronoa/commit/c0bb8cd)
- **Deleting a file now means moving it to Trash.** The permanent option is gone. A whole directory tree moves as one `rename(2)` with a `.trashinfo` restore record; measured here, 20,000 files and 79 MB took 0.066 seconds. A mount with no Trash is refused rather than silently falling back to permanent deletion, and the post-condition verifies the restore record instead of reading an absent path as success. [Trash-only delete](https://github.com/shani8dev/shani-chronoa/commit/8c92258) · [Mutation witnesses](https://github.com/shani8dev/shani-chronoa/commit/2d1255f)
- **Smaller engine fixes.** The status line names the model the local server loaded, “time here” uses the local clock instead of geocoding a similarly named place, mascot sounds follow the Settings switch, the security sense stops calling the seccomp filter off by default, and inventories follow the tools that moved into the extras and sysadmin repos. [Engine fixes](https://github.com/shani8dev/shani-chronoa/commit/9c9a49c) · [Settings wording](https://github.com/shani8dev/shani-chronoa/commit/fe6439f)
- **Packaging follows the split.** `shani-chronoa-engine`, `shani-chronoa-gtk`, and `shani-chronoa-tui` are built from one pinned tree at `0.1.0-85`. The dependency readers understand the engine/GTK/TUI split, and build checks find the programs the adapters actually call. [Package repin](https://github.com/shani8dev/shani-pkgbuilds/commit/6bd1bc5)

## Niri and Shani Shell

Niri remains the AI desktop and the shipped default. Shani Shell gained web apps in Settings and its launcher, cron controls written in plain words, and the usual round of compact-screen and rendering fixes. The on-screen keyboard, Ring, and Layout Switcher from November remain part of the desktop. [Shani Shell changes](https://github.com/shani8dev/shani-shell/compare/f4afeb358784db94e408f556509c83277730921e...92413ffae78c4e5f7ef8bc132a3b1eadea9327ec)

## GNOME and KDE Plasma

Both editions keep the shape described in November: GNOME stays focused, Plasma stays configurable. The month's work corrected theme and menu rendering across Dark, Light, and Twilight, including context menus and terminal contrast, so the three looks agree with each other. [Plasma desktop changes](https://github.com/shani8dev/shani-pkgbuilds/compare/304ec3918e1b5fcf25348cc662caa4d308704ad9...6bd1bc5a0e4f690bc12b1371ebade4de407bb469)

## Installing, updating, and recovering

The installer, blue/green update slots, trial boots, and recovery path are unchanged from November 29. See that note for the walkthrough, and the [installation guide](/post/shani-os-getting-started) for USB and UEFI steps. Back up anything you need before using the installer's retain-data option.

## Chronoa in the terminal and desktop

Chronoa is still split into an engine, a GTK client, and a terminal client. The engine and terminal client are in all three inventories; the GTK client is a separate package. The difference this month is how the terminal client behaves: `chronoa` now stays in scrollback, and `chronoa --fullscreen` keeps the earlier multi-pane interface. On Niri, Shani Shell still exposes its own Chronoa interface. Local inference depends on the model you configure, and cloud features use the providers you select.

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

## Full Git review

The review covers the default branches from the November 29 releases to December 5, 2026. Compare links show what landed in that interval; the inventories above show what was installed in the December 5 builds.

- **Desktop and apps** · [shani-shell](https://github.com/shani8dev/shani-shell/compare/f4afeb358784db94e408f556509c83277730921e...92413ffae78c4e5f7ef8bc132a3b1eadea9327ec) · [shani-chronoa](https://github.com/shani8dev/shani-chronoa/compare/91c7bd08f8e7313f38f0fd54991b73ee2c70643e...7c9ab6d310c5a3620fffcb2ba9116bfb93ac1999) · [shani-chronoa-extras](https://github.com/shani8dev/shani-chronoa-extras/compare/59cf0cf7105734bca86783b25f93fb4609e28e65...aaf1ae3bd750db0bdad750393715f71b4afb2f9b) · [shani-link](https://github.com/shani8dev/shani-link/compare/71027fe448600f75cfe25ceb8d2077a31f6e8304...93bec34797e456a9b7477691dc086141470d99f0) · [shani-cassini](https://github.com/shani8dev/shani-cassini/compare/875c9e3bda130dcb1ac78b21aeba700ae53818d6...326bda946ed890cdad0e3e5cb90bfc0906da956f) · [shani-settings](https://github.com/shani8dev/shani-settings/compare/0955c126babe48190122a3825694b92ea52f7428...24ad10eb84454c5c86cd955aebe60ad79ed54971) · [shani-backup](https://github.com/shani8dev/shani-backup/compare/1475a20903c677a773d455a16994540dd8b498f8...1f16d45786377f68fd0a21384bbb97c9fa4ba593)
- **Installer and updates** · [os-installer-config](https://github.com/shani8dev/os-installer-config/compare/13ed64be63b8ada7abec79bb60927b4c1a012e3e...08732dcb3d0d2ef7dadebb874d33d082523669d9) · [shani-deploy](https://github.com/shani8dev/shani-deploy/compare/1b051d4e9bef3fcd6ca6c32591045db7db36ac21...7c738c35b344a5782141514cd42250cadbf40cf6) · [shani-install-media](https://github.com/shani8dev/shani-install-media/compare/f0dd9ea47aea39c34f647c2662b321217bb6c0ff...e8cb33b16ca2450eaf253608557fe94dc3f97bf8) · [shani-pkgbuilds](https://github.com/shani8dev/shani-pkgbuilds/compare/304ec3918e1b5fcf25348cc662caa4d308704ad9...6bd1bc5a0e4f690bc12b1371ebade4de407bb469) · [shani-keyring](https://github.com/shani8dev/shani-keyring/compare/fb94d16f70ecd81c7e50ef2de8c07c2c3258ef1f...e9068a58a3d9de28682cd2717c83c118c83edd92)
- **Builds and testing** · [shani-builder](https://github.com/shani8dev/shani-builder/compare/2bfe9a2e4f162fc19c596f0191231b3644a2c8df...185c57c403283bdb4843eb18e9e6d1aa89e6a276) · [shani-testbed](https://github.com/shani8dev/shani-testbed/compare/398cedce340d4a34039cf0c9bf50bb1fa3316b93...405c893b68479260a7b0d7be73f182555c885f25) · [shani-ci-commons](https://github.com/shani8dev/shani-ci-commons/compare/cb76792130c88f887caa4d2ada51bc7b0e8f9b64...2e2fa65c4f2439be674f8c12255bb6ec7029b4c5)
- **Sites and docs** · [shani-website](https://github.com/shani8dev/shani-website/compare/c931f1c810628c6891b7828c63d15567c610473a...cd70aa29593285caa2412a0a07850eb5840fda68) · [shani-blog](https://github.com/shani8dev/shani-blog/compare/bc5ccb87da13e08f94e4ec139db9477cd52bb95c...45a015f4d414fbc4adb583eeeb5445e09958dc4b) · [shani-docs](https://github.com/shani8dev/shani-docs/compare/b39a1c143383beeb4efa3cc40c5e29877c537d89...77d0d7d0e3fb713eb3933772315f1cf9e4af9071) · [shani-wiki](https://github.com/shani8dev/shani-wiki/compare/b0e5035fca4199f5fdca5ebf3805a5c5c0bbc15c...004dfaff2a059f69a6ba7bfbaf8db3c168b2d4a8)
