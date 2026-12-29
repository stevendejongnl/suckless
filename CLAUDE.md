# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a suckless X11 utilities build repository containing three minimal, single-header-file configured tools:
- **dwm** (Dynamic Window Manager) - Window tiling manager (~2.8k LOC)
- **dmenu** (Dynamic Menu) - Lightweight application launcher (~800 LOC)
- **slock** (Simple Lock) - Screen locker (~400 LOC)

All tools follow the suckless philosophy: code-based configuration with no external config files.

## Build Commands

```bash
# Always run from the suckless repo root (the root Makefile wraps `sudo make -C …`).
# Sudo is required; it will prompt for password or fingerprint.
make all          # Build + install all tools
make dwm          # Window manager
make dmenu        # Menu system
make slock        # Screen locker
make overlay      # Hotkey overlay (cargo build of dwm-hotkey-overlay-rs, installs to /usr/local/bin)
```

Each target removes existing `config.h`, regenerates from `config.def.h`, and runs `sudo make -C ./[tool] clean install`. Do **not** run `make` inside a tool subdirectory for install — the root Makefile is the canonical entry point.

### Applying dwm changes (hot reload)

`dwm` has the `restartsig` + `restoreafterrestart` patches, so after installing a new binary:

| Keybind                            | Action                                 |
|------------------------------------|----------------------------------------|
| `Super + Ctrl + Shift + Q`         | Restart dwm in place (session preserved) |
| `Super + Shift + Q`                | Quit dwm entirely                      |

The restart keybind picks up the new `/usr/local/bin/dwm` and keeps open windows/tags/layouts via `/tmp/dwm-session`.

From a shell, restart the same way with `kill -HUP $(pgrep -x dwm)`. Never use `SIGUSR1`: dwm has no handler, it just dies, nothing is saved and every window falls back to tag 1.

### Media and volume keys

dwm binds the `XF86Audio*` keys in `config.def.h`. Bluetooth headphones send their buttons as the same keys, through an AVRCP input device.

| Key                | Command                      |
|--------------------|------------------------------|
| `XF86AudioPlay`    | `playerctl play-pause`       |
| `XF86AudioPause`   | `playerctl pause`            |
| `XF86AudioNext`    | `playerctl next`             |
| `XF86AudioPrev`    | `playerctl previous`         |
| Volume up / down   | `pamixer --increase/--decrease 5` |
| Mute               | `pamixer --toggle-mute`      |

`playerctl` controls any MPRIS player, for example Spotify. Check the headphone buttons with `evtest` on the `(AVRCP)` device in `/dev/input`.

### Tag 9: YouTube or Spotify

Tag 9 holds YouTube (a Chromium app window) or Spotify, never both.

- `Mod+9` runs `~/.local/bin/tag9-media`: it jumps to the open YouTube or Spotify window, or shows a yad popup (class `claude-git-guard`, so dwm floats it) with a Spotify and a YouTube button when neither is open.
- When one of them opens, dwm closes the other (`closesharedtagapps`). The class is read again on `WM_CLASS` changes, because Spotify sets it after the window is mapped.
- The tag is green while Spotify plays and red while a YouTube window is open. It looks normal when neither is active.
- Spotify's play state comes from `~/.dwm/statusbar/shared-tag-playing.sh`. It writes `playing` or `stopped` to `~/.local/state/dwm-shared-tag-playing`, and dwm reads the file on each status update (once per second).
- The apps, their tag colours and the playing requirement are the `sharedtagapps` table in `config.def.h`.

Moving a window to another monitor (`Mod+Shift+,` and `Mod+Shift+.`) goes through `sendmon`:

- A fullscreen window is resized to the new monitor. `showhide` skips fullscreen clients, so without this the window stays drawn on the old monitor.
- A YouTube or Spotify window keeps tag 9, and the target monitor switches to tag 9 (`viewonmonitor`) so the window stays visible. Other windows take the tags the target monitor shows.

### Status bar clicks

A byte `0x10`-`0x1F` in the status text marks a clickable segment (it is not drawn). A left click on the segment makes dwm run `~/.dwm/statusbar/click.sh <byte> <button>`, with the byte as a decimal number.

| Byte | Segment          | Left click opens                          |
|------|------------------|-------------------------------------------|
| 17   | date (`0x11`)    | popup, Calendar tab                       |
| 18   | updates (`0x12`) | popup, Packages tab                       |
| 19   | Keito (`0x13`)   | popup, Keito tab                          |
| 20   | Claude (`0x14`)  | popup, Claude tab                         |
| 21   | bell (`0x15`)    | popup, Notifications tab                  |

The date, Keito and Claude segments are chips (a background colour) that sit next to each other like tabs. They open one drawer, `~/.dwm/statusbar/dwm-popup.py`, with a tab for each. The drawer slides down from the bar over the full width of the monitor of the click (a key press: the monitor of the focused window) and has a tab strip of its own (the chips in the bar open the same tabs). A click on another chip while the drawer is open switches the tab, and a click on the same chip closes it. The drawer also closes on Escape, or when it lost the focus and the pointer is away from it and from the bar. Left and Right or the keys 1-7 switch tab. It is a GTK3 window with the class `claude-git-guard`, so dwm floats it, and a transparent (RGBA) background: the window has its final size from the start and a revealer slides the drawer down inside it, because a window that changes size makes dwm move it. The window has a fixed size (the scroll areas of the tabs do not pass the content width up, long text ends in "..."). The panels keep a fixed width (`PANEL_WIDTH`) and sit in the middle of the drawer. The class is in `fixedposclasses` (`config.def.h`): dwm puts such a window on the monitor that holds the position it asks for, ignores later position requests of it and, when its size changes, shifts it back into the monitor instead of centring it. The position is set before the window is shown, because dwm reads the start position as absolute but adds the monitor origin to a later move.

- **Keito tab**: hours logged today against 8 hours, a timeline of the day, the running timer (Stop) and today's entries (the play button restarts one).
- **Claude tab**: a card per account (work `CS`, personal `PH`) with rings for the 5 hour and weekly window, reset times, pace and extra-usage credits. The data is the cache of `claude-usage-collect`, the same file the Claude Code status line reads. The Claude chips show the worse of the two windows, grey below 60%, yellow from 60%, orange from 80%, and grey when the data is stale.
- **Packages tab**: an update advice on top: a score from 0 to 100 for how urgent the update is (security issues the updates fix: critical 40, high 25, medium 10, low 3, at most 60; days since the last full upgrade: over 3 days 4, over 7 days 10, over 14 days 20; a newer kernel installed than running 5) and a verdict: UP TO DATE, NO RUSH (below 25), UPDATE SOON (25), UPDATE NOW (60), or READ THE NEWS FIRST when an Arch news item since the last upgrade asks for manual intervention (feed cached 6 hours). Cautions follow that do not change the score: a large update, a reboot afterwards, little free disk space. Then: waiting updates (repository and AUR), the last full upgrade, whether a reboot is needed (now, when the running kernel is older than the installed one, or after the updates, when they hold a kernel, microcode, systemd, glibc, dbus or nvidia package), security issues from the Arch Security Tracker feed (the ones the waiting updates fix, and the open ones without a fix; the feed is cached 6 hours in `~/.cache/dwm-packages/`), and statistics (installed, chosen and dependencies, AUR, disk use, orphans, package cache and what `paccache` can remove, `.pacnew` and `.pacsave` files, the largest packages). It runs `popup/packages_data.py` in a thread (about 10 seconds) and keeps the result for 30 minutes in `$XDG_RUNTIME_DIR/dwm-packages.json`.
- **Calendar tab**: today's meetings from Google Calendar on a timeline and as a list, with a Join button for every meeting with a Google Meet link. It runs `popup/calendar_fetch.py` through `uv` and reuses the OAuth token of the gcal skill. The result is cached for two minutes in `$XDG_RUNTIME_DIR/dwm-calendar.json`.
- **Notifications tab**: the dunst history as cards grouped by day (app tile, title, body, age), with dismiss, Clear all and a do-not-disturb switch. `Mod+n` opens this tab (`notifcmd` in `config.def.h`), and pressing it again closes it. Without a click position (a key press) the drawer opens on the monitor of the focused window. The bell chip after the Keito chip counts the notifications that were not seen yet: the tab writes the highest id it showed to `$XDG_RUNTIME_DIR/dwm-notifications-seen`. The chip is yellow while something is new and grey otherwise, and the bell is crossed while dunst is paused.
- A tab only appears when its data exists on the machine (Keito `.env`, Claude cache, gcal credentials).
- To check the layout without opening the popup: `dwm-popup.py png <dir> [tab ...]` writes a PNG per tab. Run it on `Xvfb` to keep it off the screen.

Every item after the update count is a **chip**: a rounded box inset from the top and bottom of the bar (`chipinset` and `chipradius` in `config.def.h`), as wide as its text, with a plain gap between chips. A chip is `<click byte><badge escape> <icon> text <0x01> `. The badge escape sets the colour and also makes dwm draw the chip (`drw->chipinset` in `drw_text`).

| Escape | Chip colour                                  |
|--------|----------------------------------------------|
| `0x02` | yellow (`SchemeStatusBadgeMedium`)           |
| `0x03` | orange (`SchemeStatusBadgeHigh`)             |
| `0x04` | cyan, the chip of the open popup tab (`SchemeStatusBadgeSel`) |
| `0x05` | red (`SchemeBadgeRed`)                       |
| `0x0D` | green (`SchemeStatusBadgeOn`)                |
| `0x0E` | grey (`SchemeStatusBadgeOff`)                |

Keep `SchemeStatusBadgeMedium`, `SchemeStatusBadgeHigh` and `SchemeStatusBadgeSel` last in the scheme enum, in this order, because `0x02`-`0x04` are mapped by offset. The chip of the open drawer tab is not highlighted (`0x04` stays free). The drawer writes its tab name to `$XDG_RUNTIME_DIR/dwm-popup-tab`.

Chips are grouped by category. `statusbar.sh` joins the items of a category into one chip with a thin divider between them (`group()`): work (Claude, Keito), network (wifi, VPN, drive time home), sound (volume, bell). The chip takes the colour of its most urgent item. dwm draws the box once and a divider (`col_chip_divider`) at every click byte inside the chip (`chipgroupwidth`, `inpill`). An item without a click byte gets `0x1b`, which `click.sh` ignores. The clock must stay last in the status text, because dwm cuts the text at the clock.

The Keito chip is green at first, yellow after 2h and orange after 4h. The Claude chip is grey below 60%, yellow from 60%, orange from 80% and red from 95%. The update count is a chip when 5 or more updates wait: yellow, orange from 20, red from 50.

To check the bar without touching the session, build a copy of `dwm/` in a scratch directory, run it on `Xephyr` with a fake `HOME` (so autostart and the window memory file stay untouched), set the text with `xsetroot -name "$(~/.dwm/statusbar/statusbar.sh)"` and crop the top 30px with `import`.

`drw_text` puts all glyphs on the baseline of the first font, so the Nerd Font icons line up with the text.

### Launcher

`Mod+Space` opens `nothing-launcher apps` and `Mod+Alt+Space` opens `nothing-launcher windows`. It is a full screen GTK3 window (`~/.local/bin/nothing-launcher`, source in the `arch-config` repo under `dotfiles/.local/bin`) on the monitor of the pointer. The window has no frame (override redirect), so dwm does not manage it, and it grabs the keyboard. The left side holds a large dot-matrix query, the time and the battery. The right side lists numbered results with a red selected pill.

| Key                  | Action                                  |
|----------------------|-----------------------------------------|
| Up, Down, Ctrl+p/n   | Move the selection                      |
| Tab, Shift+Tab       | Change mode: APPS, WINDOWS, RUN         |
| Enter                | Open (a window mode entry focuses it with `_DWM_FOCUS_CLIENT`) |
| Alt+1 to Alt+9       | Open that row                           |
| Esc                  | Close                                   |

Apps used more often rank higher (counts in `~/.local/state/nothing-launcher.json`). `rofi-rbw` (`Mod+Ctrl+Shift+Space`) still uses the rofi theme in `~/.config/rofi/config.rasi`.

### Nothing look

The bar follows the Nothing OS style: near black, white ink, one red (`#D71921`) for the live or critical thing.

- The bar floats: `barsidepad` (8, the same as the window gaps, so bar and window edges line up) and `barvertpad` leave a gap round it, `barheight` is 34. picom rounds it with `corner-radius-rules` in `~/.config/picom/picom.conf` (17px for the bar, 13px for the tray). A window shape would be jagged, so dwm does not shape the bar.
- Tags are round discs. The selected tag is a white disc, an occupied tag has a small dot. The numbers use Doto (`dotfonts`), the text uses Space Mono Nerd Font (family name `SpaceMono Nerd Font`). Doto lives in `~/.local/share/fonts/doto/`.
- Text is centred on the cap height of the first font (`Fnt.capheight` in `drw.c`), so icons and text line up in every chip.
- The tray is a chip inside the bar (`chipinset` from the top and bottom, colour of `SchemeStatusBadgeOff`). picom greys its icons with `~/.config/picom/tray.frag`. Set `systrayignore` for icons you do not want.
- The clock is the text after escape `0x0F` in the status text. It is drawn in Doto at the right end, outside any chip, right of the tray (`splitclock`, `clockwidth`). The byte before `0x0F` (`0x11`) makes it clickable.
- Window corners are 12px (`corner-radius` in picom). The active-monitor notch is a plain red window that reaches below the monitor, so picom rounds its top corners (`corner-radius-rules`, class `dwm-notch`).
- The yad popups (git guard, Bitwarden unlock, tag 9 choice) load `~/.config/yad/nothing.css` through `--css`: card `#101010`, a Doto headline in Pango markup (`--text`), uppercase Space Mono button labels, the first button a white pill and the last one a red pill, red timeout bar. picom rounds the class `claude-git-guard` (18px). A new yad call needs `--css="$HOME/.config/yad/nothing.css"` to match.
- The bar popup (`~/.dwm/statusbar/popup/colors.py` and `theme.py`) and the dunst notifications (`~/.config/dunst/dunstrc`, 16px cards, red frame when critical, offset 8x50 so they line up with the bar) use the same palette. The lock screen, the screensaver and dmenu are not part of this look.
- Wallpaper: `wallpaper.sh` darkens the picture by the percentage in `~/.config/wallpaper/dim` (default 55, 0 turns it off). The lock screen blur still uses the original picture.

### Drag and drop in the tiling

`Mod + left drag` makes a tiled window float and moves it. `Mod + middle click` on a floating window puts it back in the tiling on the place it was dropped: it takes the slot of the tiled window under its centre (the nearest one when it is over a gap), so you swap windows left and right or top and bottom (`retileatposition`).

### Window memory

dwm remembers the last tag and monitor per window class + instance in `~/.local/state/dwm-windows` (`MEMORY_FILE`). A new window with no rule tag opens there, also after logout. Rules win, terminals are skipped, and popups are skipped too (window type dialog, utility or splash, or a window with a transient-for hint). Moving the pointer onto a window or onto another monitor makes that monitor and window active (`enternotify`, `motionnotify`), so `selmon` is the cursor's monitor. A popup opens on the monitor and tags of the cursor (`selmon`) and is never saved. If the saved monitor is gone the first monitor is used (monitors are matched by their x,y origin).

## slock

`slock` is started through `~/.dwm/lock.sh` (the `lock.desktop` launcher), not directly. The script pauses all media (`playerctl -a pause`), mutes the sound and unmutes it after unlock (only when it was on before), builds a blurred copy of the current wallpaper for every monitor in `~/.cache/slock/bg.ppm`, and runs `slock`. `lock.sh --prepare` only builds the image. The image is cached until the wallpaper or the monitors change.

slock reads that image as a raw 8-bit PPM (P6), so the script writes it with `-depth 8`. A 16-bit PPM is silently ignored and the lock screen falls back to the plain colour.

On top of the image slock draws, with Xft, a clock and date on every monitor (`timefmt`, `datefmt`), a state bar (grey idle, cyan while typing, red after a wrong password) and the number of failed attempts. All of it is in `config.def.h`.

After `panicafter` seconds (120) without a key, slock shows an endless fake panic. Any key ends it and shows the lock screen again. That key is not part of the password. Set `panicafter` to 0 to turn it off.

- One start in eight is a Windows bluescreen (sad face, climbing percentage, QR code that scans and leads to a random funny site (Rickroll and friends, `bsodqrrows`), random stop code, starts over at 100%).
- The other starts scroll Linux errors in colour (`panicpalette`): oops, NULL dereference, soft lockup, OOM killer, disk errors, a systemd boot failure and a machine check. When one scenario ends, the next one starts, never the same twice in a row. The scroll speed varies, with short stalls.
- The scenarios are the `sc_*` functions in `slock.c`. Each adds one row per call and sets `panicdone` after its last row.

`SLOCK_PANIC_KIND=bsod` forces the bluescreen and `SLOCK_PANIC_AFTER=3` starts it after 3 seconds. Run `slock` directly with them, because `lock.sh` sets `SLOCK_PANIC_AFTER=0` on machines without a panic.

To test without locking the real session, build a copy with a fixed test hash and no privilege drop, and run it on `Xvfb`.

## Configuration System

All three tools use the **suckless config.h pattern**:

1. Source configuration: `[tool]/config.def.h` (always tracked in git)
2. Generated configuration: `[tool]/config.h` (auto-generated, not tracked)
3. Build settings: `[tool]/config.mk` (compiler flags, paths)

**To modify configuration**:
1. Edit `[tool]/config.def.h`
2. Run `make [tool]` - automatically regenerates config.h and rebuilds

**Example**: Change dwm border from 3px to 5px:
```bash
cd dwm
# Edit line 6: static const unsigned int borderpx = 5;
cd ..
make dwm
```

## dwm Architecture

**Key features applied via patches** (stored in `dwm/patches/`):
- `systray` - System tray support in status bar
- `systray ignore list` - `systrayignore[]` in `config.def.h` refuses tray icons by WM_CLASS (find one with `xprop -id <icon window> WM_CLASS`)
- `pertag` - Per-tag layout settings
- `shift-tools` - Enhanced tool selection
- `autostart` - Run custom startup scripts
- `colorbar` - Additional color scheme support
- `statuscolors` - Dynamic status bar coloring
- `restartsig`, `restoreafterrestart` - Session state preservation
- `focusmonmouse`, `focusonclick` - Mouse input handling

**Status bar color schemes** (config.def.h, lines 23-46):
- `col_status_norm` - Default status text
- `col_status_low` - Teal/cyan for info
- `col_status_medium` - Yellow for medium alerts
- `col_status_high` - Orange for warnings
- `col_status_critical` - Red/pink for critical
- `col_status_success` - Green for success

The status bar is updated via `~/.dwm/statusbar/statusbar.sh` which calls helper scripts:
- `battery.sh` - Battery percentage with color thresholds
- `cpu-usage.sh`, `memory-usage.sh` - System monitoring
- `package-updates.sh` - Update count
- `pipewire.sh`, `bluetooth.sh` - Audio and Bluetooth status

## Patch Management

Patches are organized by date and stored in `dwm/patches/`:
```
dwm/patches/
├── 2024-08-12_1_systray/
│   ├── dwm-systray-6.5.diff (original)
│   └── dwm-systray-6.5-applied.diff (post-application state)
├── 2024-08-13_1_shift-tools/
└── ...
```

**To apply a new patch**:
```bash
cd dwm
patch -p1 < patches/[date]_[name]/dwm-*.diff
# Edit config.def.h for any patch-specific settings
cd ..
make dwm
```

**Patch history** shows which patches have been applied and when - useful for tracking cumulative changes to dwm.c.

## Dependencies

**System packages** (Arch Linux):
```bash
# Core X11
libx11 libxinerama libxft libxrandr libfontconfig

# Development headers needed for building
libx11-dev libxinerama-dev libxft-dev libxrandr-dev libfontconfig-dev
```

**Build tools**: gcc/clang, make

**Compiler flags** (from config.mk):
- `-std=c99 -pedantic -Wall` - Strict C99 with warnings
- `-Os` - Size optimization
- `-Wno-deprecated-declarations` - Suppress XSS warnings

## Git Workflow

Repository tracks both:
- **origin** (GitHub fork) - Personal modifications
- **upstream** (suckless.org) - Original source for updates

**Key branches**: `main` tracks active development

**Recent commits** show active patches being applied and indentation standardization (tabs vs spaces).

## Testing & Verification

No formal test suite. Verification through:
1. **Compilation**: `make all` should produce zero errors/warnings
2. **Runtime**: Start X session and test dwm behavior
3. **Git history**: Track which patches are applied and when

Build artifacts (`.o` files, compiled binaries) are ignored via `.gitignore`.

## Project Structure

```
├── dwm/
│   ├── config.def.h        # Configuration template (227 lines)
│   ├── config.mk           # Build settings
│   ├── dwm.c               # Main source (~2800 LOC with patches)
│   ├── drw.c/drw.h         # Drawing utilities (Xft wrapper)
│   ├── util.c/util.h       # General utilities
│   ├── Makefile            # Per-project build rules
│   └── patches/            # Timestamped patch history
│
├── dmenu/
│   ├── config.def.h        # Configuration (31 lines)
│   ├── config.mk
│   ├── dmenu.c             # Main source (~800 LOC)
│   ├── stest.c             # Test utility
│   ├── dmenu_run, dmenu_path  # Helper scripts
│   └── Makefile
│
├── slock/
│   ├── config.def.h        # Configuration (15 lines)
│   ├── config.mk
│   ├── slock.c             # Main source (~400 LOC)
│   ├── explicit_bzero.c    # Secure memory clearing
│   └── Makefile
│
├── Makefile                # Root build orchestrator
├── README.md               # Applied and planned patches
└── .gitignore              # Excludes config.h and build artifacts
```

## Key Implementation Details

**Status bar integration** (recent change):
- Old approach: C program slstatus calling shell scripts
- New approach: Simple `~/.dwm/update-statusbar.sh` wrapper calling `~/.dwm/statusbar/statusbar.sh` every 1 second
- Uses escape sequences in status string for dynamic coloring

**Indentation standardization** (Jan 2026):
- Entire codebase normalized to use tabs instead of mixed indentation

**Session persistence**:
- `restartsig` and `restoreafterrestart` patches enable dwm to save/restore window state across restarts
- Session data stored in `/tmp/dwm-session` (defined in config.def.h line 3)

## Performance Characteristics

All tools are extremely lightweight:
- dwm ~2.8k LOC including patches
- dmenu ~800 LOC
- slock ~400 LOC
- Total compiled size typically <100KB each
- Minimal dependencies (X11 core only, no GTK/Qt)

## Common Issues & Solutions

**Config.h changes not taking effect**:
- Root Makefile always removes config.h before building
- Must run `make [tool]` from repo root, not from tool subdirectory

**Patches failing to apply**:
- Check that dwm source is at expected version (6.8)
- Verify patch file path and format
- Some patches may conflict if applied in different order

**Build requires sudo**:
- All binaries install to `/usr/local/bin` which requires sudo
- Needed for: dwm (exec), dmenu (general bin), slock (for root access)
