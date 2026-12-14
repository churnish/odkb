---
title: Obsidian CLI quirks
description: How the Obsidian CLI (`obsidian`) reads `vault=`, what its `move` command does to links, and what `eval code=` returns.
author: 🤖 Generated with Claude Code
updated: 2026-12-14
---
# Obsidian CLI quirks

The Obsidian CLI, `obsidian`, comes with the Obsidian app and runs its commands in a running instance. These entries cover how it reads its arguments and what some of its commands do.

## `vault=` goes before the command

**Observed**: 2026-12-13 to 2026-12-14, Obsidian 1.16.1

- **Before the command, it selects the vault**: `obsidian vault=Dev eval code=…` runs in the vault named `Dev`.
- **After the command, it is ignored**: `obsidian eval vault=Dev code=…` runs in the active vault instead.

## `move` keeps links

**Observed**: 2026-12-13 to 2026-12-14, Obsidian 1.16.1

- **Files only**: `move` takes the file as `path=` or `file=` and the destination as `to=`, and works on files, not folders.
- **It renames through `renameFile`**: it goes through `app.fileManager.renameFile`, so with "Automatically update internal links" on it rewrites links to the file. In a test it rewrote wikilinks by name and by path, Markdown links and embeds.
- **A shell move does not**: a file moved with `mv` is a delete plus a create to Obsidian, and its links keep the old path (see "A move made outside Obsidian is a delete plus a create" in `obsidian-api-quirks.md`).

## What `eval code=` returns

**Observed**: 2026-12-13 to 2026-12-14, Obsidian 1.16.1

- **An async IIFE returns its resolved value**: `code="(async () => { const files = app.vault.getFiles(); return files.length; })()"` prints the count.
- **Top-level `await` across several statements returns nothing**: wrap such code in an async IIFE and `return` the value.
- **A bare `return` is a syntax error**: a `return` outside a function fails before anything runs.
