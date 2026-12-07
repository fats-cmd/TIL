### Today I Learned

A running log of small tips, tricks, and fixes I discover daily. 

### 2026-08-20

### Git: Undo the Most Recent Commit Locally

If you accidentally commit code to the wrong branch, you can undo it while keeping your changes staged. 

bash

git reset --soft HEAD~1

Use code with caution.

* **Tags:** #git #cli

### Python: Clean Dictionary Merging (Python 3.9+)

Instead of using .update(), you can use the merge operator (|) to combine two dictionaries into a new one. 

python

dict_a = {'a': 1}
dict_b = {'b': 2}
merged = dict_a | dict_b  # {'a': 1, 'b': 2}

Use code with caution.

* **Tags:** #python #coding

### 08-24-2026

### Linux: Change password on ubuntu 

Well i've known that changing passwords on a linux machine was no big deal. 
but now, i can actually do it. you first of all restart your computer then hit the esc or shift key(hold the shift key) then it takes you the GRUN/GRUB menu select advance --> recovery mode --> root. 
When inside root you unmount the file system, make it writable then change your password using the **passwd** program. 
[mount -o remount,rw /]
[ls /home]
[passwd <result of ls /home>]

* **Tags:** #linux, #bash #ubuntu, #programming


# TIL: Custom charger plug/unplug sounds on Fedora + GNOME (and why unplug was lying to me)

**Date:** 2026-11-02
**System:** Fedora (btrfs), GNOME, PipeWire
**Status:** ⚠️ Working, but via a **brute-force fix**, not a proper custom theme solution. See [Known limitations](#known-limitations).

---

## TL;DR

- GNOME plays event sounds through **libcanberra**, which looks them up by **event name** in a sound theme (`~/.local/share/sounds/<theme>/` first, then `/usr/share/sounds/`).
- My custom theme worked for **charger plug-in** (`power-plug`) but not unplug.
- Unplugging my charger **does not request `power-unplug`**. It plays **`device-removed`**, and whatever plays it goes **straight to `/usr/share/sounds/freedesktop/stereo/device-removed.oga`** and ignores my user theme.
- I found that out by watching file access with `inotifywait`, not by guessing. **Observe first, theorise second.**
- Final fix: overwrite the system `device-removed.oga` (with a backup). That's brute force: a package update can undo it, and every USB device removal now plays my charger sound too.

---

## Architecture: from unplugging the cable to sound coming out

```mermaid
flowchart TD
    A[Charger cable unplugged] --> B[Hardware: EC / USB-C PD controller detects loss of power]
    B --> C[Linux kernel<br/>ACPI AC adapter driver + power_supply class<br/>USB-C: typec / UCSI subsystem]
    C -->|uevent: power_supply change| D[systemd-udevd]
    C -->|uevent: USB-C partner / device remove| D
    D -->|netlink broadcast| E[UPower daemon<br/>system D-Bus: OnBattery = true]
    D -->|device events| F[Desktop listeners for device add/remove]
    E --> G[gnome-settings-daemon gsd-power<br/>reacts to power state]
    G -->|plug-in: event id power-plug| H[libcanberra]
    F -->|event device-removed<br/>→ opened from /usr/share directly ⚠️| H
    H --> I{Sound theme lookup}
    I -->|1| J[~/.local/share/sounds/THEME/]
    I -->|2| K[Inherited theme: /usr/share/sounds/freedesktop/]
    J --> L[Decode Ogg Vorbis]
    K --> L
    L --> M[PipeWire via pipewire-pulse<br/>sample cache]
    M --> N[WirePlumber: routes to the output device]
    N --> O[ALSA → kernel sound driver → speakers]
```

### Layer by layer

1. **Hardware.** The embedded controller (or the USB-C Power Delivery controller on USB-C chargers) notices the power source disappeared.
2. **Kernel.** The ACPI AC adapter driver updates the `power_supply` class (`/sys/class/power_supply/AC*/online` goes `1 → 0`). On USB-C, the **typec/UCSI** subsystem also sees the charger as a *partner device* that just got **removed**. That second event is the important one.
3. **udev.** The kernel emits **uevents**. `systemd-udevd` processes them and rebroadcasts them to userspace listeners over netlink. You can watch this live with `udevadm monitor`.
4. **Power management.** **UPower** listens to udev's `power_supply` events and publishes the state on the **system D-Bus** (`OnBattery: true/false`).
5. **Desktop.** GNOME's `gsd-power` reacts to UPower and plays `power-plug` on plug-in. Separately, a device-removal event triggers `device-removed`. **I haven't identified which process plays that one yet** (see [Open questions](#open-questions)).
6. **libcanberra.** It turns an event name (for example `power-plug`) into a file:
   - Theme name comes from `gsettings get org.gnome.desktop.sound theme-name`.
   - It searches `~/.local/share/sounds/<theme>/` first, then follows `Inherits=` down to `freedesktop` in `/usr/share/sounds/`.
   - It tries these extensions in order: `.disabled`, `.oga`, `.ogg`, `.wav`.
   - It decodes the file (**Vorbis or WAV only**) and **uploads it to the PipeWire sample cache**. Later plays reuse the cached copy, so replacing the file on disk doesn't take effect until the cache is cleared.
7. **Audio stack.** PipeWire (via `pipewire-pulse`) plays the sample, WirePlumber routes it to the right output, and ALSA plus the kernel sound driver send it to the speakers.

---

## The sound theme layout that works

```
~/.local/share/sounds/__custom/
├── index.theme
└── stereo/
    ├── power-plug.oga
    ├── power-unplug.oga
    ├── device-removed.oga
    └── message-new-instant.oga
```

`index.theme`:

```ini
[Sound Theme]
Name=__custom
Inherits=freedesktop
Directories=stereo

[stereo]
OutputProfile=stereo
```

> ❗ My first version had the files in the theme root with `Directories=.` and **no matching `[.]` section**. After clearing the cache, lookups failed with `Failed to play sound: File or data not found`. Switching to the standard `stereo/` layout above fixed it.

---

## Scripts (in the order I used them)

### 1. Create the custom theme

```bash
#!/usr/bin/env bash
# setup-theme.sh: create a user sound theme that inherits from freedesktop
set -euo pipefail

THEME="__custom"
DIR="$HOME/.local/share/sounds/$THEME"

mkdir -p "$DIR/stereo"

cat > "$DIR/index.theme" << EOF
[Sound Theme]
Name=$THEME
Inherits=freedesktop
Directories=stereo

[stereo]
OutputProfile=stereo
EOF

echo "Theme created at $DIR"
echo "Drop .oga files named after events into $DIR/stereo/"
```

### 2. Activate the theme in GNOME

```bash
#!/usr/bin/env bash
# activate-theme.sh
set -euo pipefail

gsettings set org.gnome.desktop.sound theme-name '__custom'
gsettings set org.gnome.desktop.sound event-sounds true

gsettings get org.gnome.desktop.sound theme-name
```

> The theme name in `gsettings` must **exactly** match the folder name. I lost time because my folder was `__custom` (two underscores) and I kept typing `_custom`.

### 3. Convert / clean up audio files

```bash
#!/usr/bin/env bash
# convert-sound.sh <input> <event-name>
# e.g. ./convert-sound.sh ~/Downloads/beep.mp3 power-unplug
set -euo pipefail

IN="$1"
EVENT="$2"
OUT="$HOME/.local/share/sounds/__custom/stereo/$EVENT.oga"

# - strip leading silence (otherwise the sound feels late)
# - trim to 2 s with a 0.5 s fade-out
# - Ogg *Vorbis* at 48 kHz (libcanberra can't decode Opus)
ffmpeg -y -i "$IN" \
  -af "silenceremove=start_periods=1:start_threshold=-50dB,atrim=0:2,afade=t=out:st=1.5:d=0.5" \
  -c:a libvorbis -q:a 4 -ar 48000 "$OUT"

file "$OUT"
```

Notes:
- `.oga` is just Ogg audio, but **it has to be Vorbis**. `file x.oga` should say `Vorbis audio`. Ogg **Opus** plays fine in `pw-play` but **not** through libcanberra.
- My originals were 192 kHz, which is pointless for a 2-second alert. 48 kHz is plenty.

### 4. Diagnose the theme

```bash
#!/usr/bin/env bash
# diagnose.sh [event-name]
EVENT="${1:-power-unplug}"
T="$HOME/.local/share/sounds/$(gsettings get org.gnome.desktop.sound theme-name | tr -d "'")"

echo "== theme dir: $T"
ls -la "$T" "$T/stereo"
echo "== index.theme"
cat "$T/index.theme"
echo "== file types"
file "$T"/stereo/*.oga
echo "== play raw file (bypasses theme)"
canberra-gtk-play -f "$T/stereo/$EVENT.oga"; echo "exit: $?"
echo "== play via theme lookup"
canberra-gtk-play -i "$EVENT"; echo "exit: $?"
```

How to read the results:

| Raw file (`-f`) | Theme lookup (`-i`) | Meaning |
|---|---|---|
| ✅ custom | ✅ custom | Theme is fine. If the real event still sounds wrong, the trigger uses a **different event name** or **bypasses the theme**. |
| ✅ custom | ❌ default | Stale **cache** or broken theme layout/name. |
| ❌ error | — | Bad file (wrong codec, renamed mp3, Opus). |
| — | `File or data not found` | Theme isn't being parsed (layout or `index.theme` problem). |

> `canberra-gtk-play` comes from `sudo dnf install libcanberra-gtk3`.

### 5. Clear the sound cache

```bash
#!/usr/bin/env bash
# clear-sound-cache.sh
pactl list samples short          # what's cached right now
systemctl --user restart pipewire pipewire-pulse wireplumber
sleep 2                           # testing too early gives "File or data not found"
```

Logging out and back in also works, and it restarts `gsd-power` too, which a PipeWire restart doesn't.

### 6. Find which sound file an event actually opens ⭐ (the step that found the bug)

```bash
#!/usr/bin/env bash
# watch-sound-files.sh: run this, trigger the event (unplug charger), read the output
sudo dnf install -y inotify-tools
inotifywait -m -r -e open /usr/share/sounds ~/.local/share/sounds
```

Result for unplugging my charger:

```
/usr/share/sounds/freedesktop/stereo/ OPEN device-removed.oga
```

Two discoveries in one line:
1. The event is **`device-removed`**, not `power-unplug`.
2. It's opened from **`/usr/share`** with **no lookup in `~/.local/share`**, so the process playing it ignores the user theme. Copying my sound to `~/.local/share/sounds/__custom/stereo/device-removed.oga` had **no effect**.

### 7. Find which process plays it (unfinished)

```bash
#!/usr/bin/env bash
# who-plays-it.sh
# fatrace on btrfs fails with "Invalid cross-device link" when watching everything,
# so watch only the current mount with -c
cd /usr/share/sounds
sudo fatrace -c -f O | grep sounds
# then: ps -o user,cmd -p <PID>
```

Alternative: ask the audio server while the sound is playing (a 3–4 s clip gives you time):

```bash
watch -n 0.5 'pactl list sink-inputs | grep -E "application.name|process.binary|process.user"'
```

### 8. Brute-force fix: overwrite the system file ⚠️

```bash
#!/usr/bin/env bash
# apply-bruteforce.sh
set -euo pipefail

SYS=/usr/share/sounds/freedesktop/stereo/device-removed.oga
MINE="$HOME/.local/share/sounds/__custom/stereo/power-unplug.oga"

[ -f "$SYS.bak" ] || sudo cp "$SYS" "$SYS.bak"   # keep the original once
sudo cp "$MINE" "$SYS"
systemctl --user restart pipewire pipewire-pulse wireplumber
echo "Applied. Unplug the charger to test."
```

### 9. Check whether an update reverted it, and how to undo it

```bash
#!/usr/bin/env bash
# check-bruteforce.sh
# rpm -V lists files that differ from the package.
# A line for device-removed.oga  → my sound is still in place
# No output                      → an update restored the original; re-run apply-bruteforce.sh
rpm -V sound-theme-freedesktop
```

```bash
#!/usr/bin/env bash
# revert-bruteforce.sh
sudo cp /usr/share/sounds/freedesktop/stereo/device-removed.oga.bak \
        /usr/share/sounds/freedesktop/stereo/device-removed.oga
# or: sudo dnf reinstall sound-theme-freedesktop
```

### 10. (Not needed in the end) Play a sound on UPower's OnBattery signal

Before I found the real event name, I wrote this as a workaround for "GNOME doesn't play unplug". It's useful if you want a sound that only fires for the **charger**, not for every USB removal:

```bash
#!/usr/bin/env bash
# ~/.local/bin/unplug-sound.sh
gdbus monitor --system --dest org.freedesktop.UPower --object-path /org/freedesktop/UPower |
while read -r line; do
  case "$line" in
    *"'OnBattery': <true>"*) canberra-gtk-play -i power-unplug ;;
  esac
done
```

```ini
# ~/.config/systemd/user/unplug-sound.service
[Unit]
Description=Play sound on charger unplug
After=graphical-session.target

[Service]
ExecStart=%h/.local/bin/unplug-sound.sh
Restart=on-failure

[Install]
WantedBy=default.target
```

```bash
systemctl --user daemon-reload
systemctl --user enable --now unplug-sound.service
```

---

## Debugging timeline (what actually happened)

1. Created `~/.local/share/sounds/__custom/` and replaced `power-plug.oga`. ✅ Plug-in worked.
2. Replaced `power-unplug.oga`. ❌ Unplug still played the default sound.
3. Mistyped the theme name (`_custom` vs `__custom`). Diagnostics failed for the wrong reason.
4. `pw-play power-unplug.oga` played my sound, so the file was fine.
5. `canberra-gtk-play -i power-unplug` played the **default**. Suspected the cache.
6. Cleared the cache and got `File or data not found`. The cache had been hiding a **broken theme layout** (`Directories=.`). Moved the files into `stereo/` and fixed `index.theme`.
7. `canberra-gtk-play -i power-unplug` now played my sound, but real unplugging still played the default, even after a reboot.
8. Ran `inotifywait` and found the real event: **`device-removed`**, opened directly from `/usr/share`.
9. Copied my sound to `device-removed.oga` in my theme. No effect, because the player bypasses the user theme.
10. `fatrace` failed on btrfs (`Invalid cross-device link`). Ran out of patience and **brute-forced the system file**.

**Lesson:** I spent steps 2–7 assuming which event fires. One `inotifywait` at step 2 would have pointed straight at the real problem.

---

## Known limitations

This is **not** a full custom-theme solution:

- 🔁 **Updates can revert it.** Reinstalling or updating `sound-theme-freedesktop` restores the original `device-removed.oga`. Check with `rpm -V sound-theme-freedesktop`.
- 🔌 **It applies to every device removal.** Unplugging a flash drive, mouse or other USB device now plays the charger sound too.
- 👥 **It's system-wide.** Every user on the machine gets this sound, not just me.
- ❓ **Root cause unknown.** I don't yet know which process plays `device-removed` or why it skips the user theme.

## Open questions

- [ ] Which process plays `device-removed`? (`cd /usr/share/sounds && sudo fatrace -c -f O`, then `ps -o user,cmd -p <PID>`.)
- [ ] Does it run as `root`/`gdm` (which would explain ignoring `~/.local/share`), or does it hardcode the freedesktop path?
- [ ] Can it be pointed at a user theme, or disabled so script #10 handles the charger sound instead?
- [ ] Optional: automate re-applying after updates with a dnf post-transaction hook.

## Useful commands reference

| Command | What it's for |
|---|---|
| `udevadm monitor --udev --property` | Watch kernel/udev events live while plugging and unplugging |
| `upower --monitor-detail` | Watch UPower power-state changes |
| `gsettings get org.gnome.desktop.sound theme-name` | Current sound theme |
| `canberra-gtk-play -i <event>` | Play an event the way the desktop would |
| `canberra-gtk-play -f <file>` | Test whether libcanberra can decode a file |
| `pactl list samples short` | Show the PipeWire sample cache |
| `inotifywait -m -r -e open <dirs>` | See which sound file actually gets opened |
| `rpm -V sound-theme-freedesktop` | Check whether the system sound files were modified |
| `file x.oga` | Confirm the codec is Vorbis (not Opus) |


##HOW TO ACTIVATE WINDOWS
Open powershell and type this command (irm https://get.activated.win | iex )
