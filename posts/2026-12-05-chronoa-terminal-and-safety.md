---
slug: 2026-12-05-chronoa-terminal-and-safety
title: 'Shanios 2026.12.05: Safer Delete, Inline Chronoa, Three Editions'
excerpt: 'December Stable brings a Chronoa terminal view that stays in scrollback, destructive tools that ask every time, trash-only file deletion, and refreshed images and ISOs for Niri, KDE Plasma, and GNOME.'
date: '2026-12-05'
updated: ''
tag: 'Release'
readTime: '7 min'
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
keywords: 'shanios, chronoa, terminal, inline view, delete, trash, approvals, niri, plasma, gnome, release, stable'
---

<!-- PUBLISH GATE: turn draft:false and remove this comment after all three promotions (image + ISO, gnome/plasma/niri) pass. -->

Shanios **2026.12.05** refreshes Niri, KDE Plasma, and GNOME with `shani-chronoa` **0.1.0-85**. This update is about two things that matter in daily use: a terminal assistant that fits the way you already use a terminal, and a hard line on actions that cannot be undone.

If you last installed in November, use the [downloads page](https://downloads.shani.dev/) to pick your edition. The signed ISOs and compressed update images are built and released separately, and each is gated and promoted for its own edition.

## The terminal view now lives in your scrollback

Chronoa's default terminal interface is now an **inline view**. Finished blocks print once and stay in scrollback; only the live area — the streaming reply, an approval question, the spinner, the slash-command menu, the prompt, and the status line — is redrawn. The redraw uses synchronized output so the cursor does not flicker while it happens.

The practical result: you can scroll back through a conversation the same way you scroll through any other terminal output. Approval questions appear where you are working, number keys answer them once the options have settled, Tab completes slash commands and `@` paths, and a multi-line paste arrives as one message instead of being sent line by line. Type while a turn is running and your next message waits instead of being lost.

The full multi-pane interface still exists. Run `chronoa --fullscreen` for it. `chronoa --simple` is unchanged, and a dumb terminal falls back to the plain prompt.

[Inline view commit](https://github.com/shani8dev/shani-chronoa/commit/975f950) · [Terminal polish commit](https://github.com/shani8dev/shani-chronoa/commit/3ede3de)

## Destructive tools ask every time

A consent switch says an action is available. It is not a standing "yes". Previously, turning on a destructive key meant the tool ran without asking. Now a destructive call — deleting files, stopping processes, changing services or mounts, running commands — is asked about every time, even with its switch on. If nobody is there to answer, it is refused.

Remote turns are held to the same line. A message from a phone or chat gateway cannot use a session grant from earlier at the desk; it asks on screen, and refuses when nobody is at the computer.

[Approval commit](https://github.com/shani8dev/shani-chronoa/commit/79bdd9c) · [Remote-turn tests](https://github.com/shani8dev/shani-chronoa/commit/c0bb8cd)

## Deleting a file means moving it to Trash

`delete_file` no longer has a permanent option. It used to call `shutil.rmtree` and `unlink`; its own documentation argued that a tool an AI can call is not a human, which answered the wrong question. The question that matters is whether a mistaken delete can be undone — and the person who finds the mistake is often not the one who made it.

Measured on this machine, moving a 20,000-file directory to Trash is one `rename(2)`: 79 MB in 0.066 seconds, with a `.trashinfo` restore record. There is no cost at the scale where a mistake hurts. A mount with no Trash of its own is refused rather than quietly falling back to permanent deletion.

The verification step was changed with it. A refusal used to report success because the file was gone; now a delete is verified only when the path is gone **and** a fresh `.trashinfo` record and its file are in the Trash. A mutation suite restores the old permanent-delete behaviour in a copy of the tree and requires this file to go red, so the claim is measured rather than written down.

[Trash-only delete commit](https://github.com/shani8dev/shani-chronoa/commit/8c92258) · [Mutation witnesses](https://github.com/shani8dev/shani-chronoa/commit/2d1255f)

## Smaller engine fixes

- The status line now names the model the local server actually loaded, not just the configured tier.
- "Time here" uses the local clock instead of being geocoded to a place with a similar name.
- Mascot sounds follow the Settings switch, and the setup fallback matches the shipped table.
- The security sense no longer says the seccomp filter is off by default. An on-by-default switch is now described as on.
- Tool and eval inventories follow the skills that moved into the extras and sysadmin repos.

## Packages and images

The package pin is `shani-chronoa` **0.1.0-85**, built from commit `7c9ab6d`. Niri, GNOME, and Plasma each get a new compressed system image and a signed installer ISO. Both artifacts go through the release gate before the Stable pointer moves.

[Package repin](https://github.com/shani8dev/shani-pkgbuilds/commit/6bd1bc5) · [Downloads](https://downloads.shani.dev/) · [Documentation](https://docs.shani.dev/)
