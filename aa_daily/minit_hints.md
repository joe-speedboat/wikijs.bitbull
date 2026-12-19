---
title: Mint Hints
description: Some useful notes about my Mint Desktops
published: true
date: 2026-12-19T10:38:52.000Z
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

### Restore the monitor layout after power saving

**Linux Mint · Cinnamon · X11**

Before locking the screen, all monitors have the right resolution, position and primary display. After power saving, some monitors wake up late or stay dark. Even when all screens are back, the desktop layout can be wrong.

#### 1. Save the working layout

Wake **all** monitors. In **System Settings → Display**, arrange them, set the resolutions and primary display, then apply. Run the following in a Bash terminal on that desktop. Only the package installation needs `sudo`.

```bash
echo "$XDG_SESSION_TYPE"    # x11
sudo apt install autorandr libglib2.0-bin
autorandr --list
```

Use a new profile name, e.g. `office`. If you already have the correct profile, skip `--save`. Never save the broken layout over the good one.

```bash
autorandr --save office
autorandr --detected
autorandr --current
```

Both lists should include `office`. If several profiles match the same monitors, `--change` picks the first match. Resolve that ambiguity before automating.

#### 2. Try the fix after the monitors go to sleep

Lock the screen, wait for the monitors to enter power saving, then unlock. If the layout is wrong, run:

```bash
/usr/bin/autorandr --change --force ; sleep 3 ; /usr/bin/autorandr --change --force
```

On my setup some monitors only wake up **after the first call**. The second call detects the outputs again and reapplies the matching profile. That is why the pause goes **between** calls. If this does not restore the layout, check `autorandr --detected` and `xrandr --query` before adding the hook.

#### 3. Run it automatically on unlock

Paste both blocks as your desktop user. The first creates the hook. It waits for Cinnamon's screensaver to go from active to inactive, so starting it does not change the displays. With delayed locking, dismissing the screensaver can also trigger it.

```bash
(
  set -eC
  mkdir -p ~/.local/bin
  cat > ~/.local/bin/screensaver-hook <<'HOOK'
#!/bin/bash
exec 9<"$0"
flock -n 9 || exit 0
armed=no
stdbuf -oL gdbus monitor --session --dest org.cinnamon.ScreenSaver \
  --object-path /org/cinnamon/ScreenSaver |
while IFS= read -r line; do
  case "$line" in
    *'org.cinnamon.ScreenSaver.ActiveChanged (true,)') armed=yes ;;
    *'org.cinnamon.ScreenSaver.ActiveChanged (false,)')
      [[ $armed == yes ]] || continue
      armed=no
      /usr/bin/autorandr --change --force ; sleep 3 ; /usr/bin/autorandr --change --force
      logger -t screensaver-hook "Second autorandr exit: $?"
      ;;
  esac
done
HOOK
  chmod 700 ~/.local/bin/screensaver-hook
)
```

The second adds the hook to Cinnamon's startup applications. Both blocks refuse to overwrite existing files.

```bash
(
  set -eC
  mkdir -p ~/.config/autostart
  cat > ~/.config/autostart/screensaver-hook.desktop <<EOF
[Desktop Entry]
Type=Application
Name=Restore monitor layout on unlock
Exec="$HOME/.local/bin/screensaver-hook"
OnlyShowIn=X-Cinnamon;
EOF
)
```

#### 4. Compare before and after

Log out and back in once to start the hook. With the layout correct, capture the active outputs, primary flag, resolutions and positions:

```bash
before=$(xrandr --query | grep ' connected ')
printf '%s\n' "$before"
```

Lock the screen, wait for power saving, unlock and let both calls finish. In the **same terminal**:

```bash
journalctl -t screensaver-hook --since '5 minutes ago'
autorandr --current
diff -u <(printf '%s\n' "$before") <(xrandr --query | grep ' connected ')
```

Expect `Second autorandr exit: 0`, the saved profile and **no diff**. Check that every panel is actually awake. An unchanged X11 layout alone cannot tell you that.

**Undo:** Remove only the two files created above and log out and back in. Keep the saved profile for manual use.

```bash
rm -i ~/.config/autostart/screensaver-hook.desktop ~/.local/bin/screensaver-hook
```