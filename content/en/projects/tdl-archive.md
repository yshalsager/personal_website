+++
title = "tdl-archive"
description = "A tdl extension that syncs Telegram messages and media into tg-archive."
date = "2026-07-29"
group = "telegram"
weight = 140
tags = ["Go", "Telegram"]
images = ["https://opengraph.githubassets.com/1/yshalsager/tdl-archive"]
+++

## Highlights

- Syncs Telegram chats with [tdl](https://github.com/iyear/tdl) into the SQLite format used by [tg-archive](https://github.com/knadh/tg-archive) to build static archive websites.
- Optional media downloads filtered by type, and resumable syncing from where it stopped.
- Works with existing tg-archive `config.yaml` files and stores each message's raw Telegram JSON.

[Source code](https://github.com/yshalsager/tdl-archive)
