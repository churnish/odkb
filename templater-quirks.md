---
title: Templater quirks
description: What the Templater community plugin does to files that newly appear in a vault — files moved in from outside Obsidian and moves delivered by sync count as new — how its Excluded folders list matches, and which of its settings are kept per device.
author: 🤖 Generated with Claude Code
updated: 2026-12-14
---
# Templater quirks

Templater is a community plugin that renders templates and runs scripts written in its own command syntax. These entries cover what it does to files that appear in a vault, which matters to any vault that keeps Templater code — templates, startup templates, scripts — in notes.

## The new-file trigger fires on files that only look new

**Observed**: 2026-12-13 to 2026-12-14, Templater 2.27.0, Obsidian 1.16.1, macOS and Android (Pixel 8a)

With "Trigger Templater on new file creation" on, Templater acts on every Markdown file that newly appears outside its Excluded folders and its template folder:

- **It runs the file's own commands**: the Templater commands inside the file run, and the file is rewritten with their output.
- **It fills an empty file**: with Template matching mode on Folder templates, a file with nothing after its properties gets its folder's template.
- **A file moved in from outside Obsidian counts as new**: Obsidian reads such a move as a create (see "A move made outside Obsidian is a delete plus a create" in `obsidian-api-quirks.md`).
- **So does a move synced from another device**: a move made inside Obsidian on one device arrives on another device that syncs the vault (iCloud Drive, Syncthing) as new files.
- **What it looks like**: startup templates moved to an archive folder came back empty, since their commands ran and produced no output, and a template moved there came back rendered.
- **The other matching setting stops the command run**: in Folder templates or File regex templates mode, "Only trigger for files matching a template rule" keeps Templater from running the commands in a new file that is not empty, while empty files still get their template (from Templater 2.27.0's source; not measured).

## Excluded folders

**Observed**: 2026-12-13 to 2026-12-14, Templater 2.27.0, Obsidian 1.16.1

- **Matched by path prefix**: an entry covers every file whose path starts with it, so `Scripts` also covers `Scripts-old/`.
- **The template folder is skipped too**: Templater leaves alone a new file whose path contains its template folder's path, with no Excluded folders entry needed.
- **A synced list waits for a reload**: an Excluded folders list changed in Templater's `data.json` — synced in from another device, say — takes effect on a device only once Templater reloads there.

## Settings kept per device

**Observed**: 2026-12-14, Templater 2.27.0 (from its source; not measured)

- **The trigger is set per device**: "Trigger Templater on new file creation", "Enable startup templates" and "Enable system commands" live in each device's local storage for the vault, off by default, not in `data.json`.
- **The rest syncs**: Template matching mode, folder templates and the Excluded folders list live in `data.json`, so every device that syncs the vault shares them, while the trigger can be on for one device and off for another.
