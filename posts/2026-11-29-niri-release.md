---
slug: 2026-11-29-niri-release
title: 'Shanios November release: Shani Shell on Niri'
excerpt: 'Try the November 29 Niri ISO. See the first-boot wizard, a desktop that adapts to smaller screens, a revamped on-screen keyboard, and the new Chronoa terminal client.'
date: '2026-11-29'
tag: 'Release'
readTime: '5 min'
cover: /assets/images/blog/2026-11-29-niri-release.webp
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

The **November 29 Niri ISO** is available on the **Latest** channel. This build puts Shani Shell, the desktop we build on Niri and Quickshell, front and center. The biggest changes are things you can feel on a small screen. Media controls fit better, layout previews stay reachable, and you can switch languages or open emoji directly from the on-screen keyboard.

Choose [Niri on the downloads page](https://downloads.shani.dev/#niri) and select **Latest** for this build. The **Stable** channel carries the November 15 Niri ISO at the time of publication. GNOME and KDE Plasma are also available.

![Shani Shell running on Niri with its top bar, dock, and Saturn wallpaper](/assets/images/blog/2026-11-29-niri-release/shanios-desktop.webp)

*Shani Shell running in a development session captured for this release.*

## A desktop that fits the screen

Open the launcher with **Super + Space** to find apps, files, actions, and simple calculations. Shani Shell also includes Files with Quick Look, a document viewer, Media Player, and Settings. On short screens, panels and dialogs now make better use of the space. The layout switcher keeps previews within reach, and Media Player keeps playback controls available on narrow displays.

![Shani Files showing the home folder and the places sidebar](/assets/images/blog/2026-11-29-niri-release/shanios-files.webp)

*Files at 1920 × 1080 in a Shani Shell development session.*

![Shani Settings showing personalization options in a narrow phone layout](/assets/images/blog/2026-11-29-niri-release/shanios-phone.webp)

*Settings at 412 × 915 in a Shani Shell development session. This demonstrates the layout at that size.*

The on-screen keyboard brings language and keyboard layout switching, emoji, and clipboard access into the keyboard itself. Try **Super + .** for emoji on a hardware keyboard. See the [compact layout changes](https://github.com/shani8dev/shani-shell/commit/66ccfd6) and [keyboard changes](https://github.com/shani8dev/shani-shell/commit/ebe82d0).

## From first boot to your account

Choose your language and keyboard, configure the system, create your account, and review the Chronoa choices before finishing setup. The welcome screen includes controls for large text, high contrast, and the screen reader. Niri’s settings now include the update, storage, and boot controls users previously reached through Cassini on this edition.

![The Shanios welcome screen from the November 29 Niri ISO, with language and accessibility controls](/assets/images/blog/2026-11-29-niri-release/niri-20261129-setup.webp)

*Captured after installing and booting the signed November 29 ISO in a UEFI VM.*

The VM run verified installation and showed the welcome screen. The remaining first-login and desktop release checks are tracked separately. See the [ISO test run](https://github.com/shani8dev/shani-builder/actions/runs/46291851287).

## Chronoa in the desktop and terminal

Open Chronoa with **Super + A** on Shani Shell. You can type, speak, or ask for help with a desktop task. Model choice matters. A configured local model can run inference on your machine, while cloud features can send requests to the services you select.

Chronoa is now packaged as an engine, a GTK client, and a terminal client. The terminal interface adds a command palette, multiple panes, and prompts for approvals. See the [package split](https://github.com/shani8dev/shani-pkgbuilds/commit/ea35ddfdf023091154c56cd3b63811f1070613c3) and [terminal interface changes](https://github.com/shani8dev/shani-chronoa/commit/91c7bd0).

## The same update model

Shanios installs a verified update into the spare system slot while you keep using the desktop. Reboot to switch slots. If a trial slot repeatedly fails to boot, the bootloader can fall back to the previous slot. You can also select the previous slot yourself or use the rollback command. See [how shani-deploy works](https://github.com/shani8dev/shani-deploy#the-blue-green-model-in-short).

[Explore Shanios](https://shani.dev/#desktop) or [download an ISO](https://downloads.shani.dev/). See the [installation guide](/post/shani-os-getting-started) for verification and USB instructions.
