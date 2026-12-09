---
title: Mint Hints
description: Some useful notes about my Mint Desktops
published: true
date: 2026-12-09T05:24:29.394Z
tags: mint
editor: markdown
dateCreated: 2026-12-09T05:24:29.394Z
---

# UI
## Mint Screensaver
UI In screensaver does only allow 1h, but for my fixed thin client, i like to only lock when I am out of home, so:
```bash
joe@thin:~$ gsettings get org.cinnamon.desktop.screensaver lock-delay
uint32 0
joe@thin:~$ gsettings get org.cinnamon.desktop.session idle-delay
uint32 3600
joe@thin:~$ gsettings set org.cinnamon.desktop.session idle-delay 14400
joe@thin:~$ gsettings get org.cinnamon.desktop.session idle-delay
uint32 14400
```