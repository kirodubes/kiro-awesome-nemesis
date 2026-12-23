# Changelog

## 2026.12.23

### What Changed
- **The volume icon in the tray is now pasystray; volctl and snixembed are gone.** volctl 1.x could only show its icon
  through snixembed, and snixembed crashed after some hours, which took the icon away until the next login.
  Scroll on the icon changes the volume, a right click opens the menu. An existing home folder keeps its old start
  lines: refresh the config with `skell` to get the new icon.

### Technical Details
- The start block waits up to 10 s until PipeWire's default sink is in the sink list. pasystray never repaints its
  icon when it only learns the default sink later, so starting too early left its blue "not connected" logo.
- `run pasystray` keeps its own line, so the Startup apps page of the TWM tool Premium can switch it on and off.
- kiro-system-files hides the XDG autostart entry pasystray ships (second icon in XFCE, early start in leftwm).
- The package now depends on `pasystray` and `libpulse` (`pactl`).
- No `-S` (symbolic icons) here: awesome's tray announces no icon colours, so GTK drew the speaker black on black.

### Files Modified
- `etc/skel/.config/awesome/autostart.sh`

## 2026.12.20

### What Changed
- **Super+Ctrl+Shift+G opens the Gaming Tweak Tool.** The key runs `gaming-tweak-tool`; when the paid Premium is installed the same command opens Premium. It sits next to Super+Ctrl+S (kiro-keybindings) and is listed in the keybindings cheatsheet.

### Technical Details
- Added in the same syntax as the existing `kiro-keybindings` (Super+Ctrl+S) binding, directly after it; no existing Super+Ctrl+Shift+G binding was present. Cheatsheet line: `super + ctrl + shift + g  gaming-tweak-tool (Steam, GameMode, game tweaks)`.

### Files Modified
- `etc/skel/.config/awesome/keybindings.txt`, `etc/skel/.config/awesome/rc.lua`

## 2026.12.11

### What Changed
- **The media keys work out of the box.** Play/pause, next, previous and stop call `playerctl`, which nothing
  installed; on the KiroTux awesome ISO and on awesome-only installs those keys did nothing. The package now depends
  on `playerctl`.
- **The brightness keys use `brightnessctl -c backlight`** instead of `xbacklight`. xbacklight only works where the
  X driver exposes a backlight property; on most laptops with the modesetting or amdgpu driver it does nothing.
  Same tool the chadwm editions use since 2026-12-06. New installs only: an existing `~/.config/awesome/rc.lua` keeps
  the old lines.
  Kept in step with production kiro-awesome (same change, same day).

### Technical Details
- `rc.lua` XF86MonBrightnessUp/Down: `brightnessctl -c backlight set +10%` / `set 10%-`. `-c backlight` keeps it
  off keyboard LEDs (the device brightnessctl picks first on some laptops). `keybindings.txt` follows.
- Found by comparing the KiroTux awesome ISO's package list with the Wayland KiroTux ISOs (all ship both tools).

### Files Modified
- `etc/skel/.config/awesome/rc.lua`, `etc/skel/.config/awesome/keybindings.txt`

## 2026.12.10

### What Changed
- **The installer starts by itself on the live ISO.** A awesome-only ISO built with KIB has no XFCE to launch
  Calamares, so the live session had nothing to install with. The session now starts it, the same way ohmychadwm
  and kiro-chadwm do.
  Kept in step with production kiro-awesome (same change, same day).
- Removed the floating window rule for `Arcolinux-calamares-tool.py`, an ArcoLinux tool Kiro never ships.
- **Ctrl+Alt+H opens the new Kiro TWM Tweak Tool** (resolution, wallpaper, theme, gaps, borders). It used to
  shrink the gap between windows; Ctrl+Alt+J still grows it, and the tool sets any gap. The package now depends
  on `kiro-twm-tweak-tool`.
- **rc.lua loads `~/.config/awesome/kiro-settings.lua`**, the gap and border width the tool saves.
- **Fixed the "Oops, an error happened!" popup from the volume widget** (`theme.lua:203: attempt to concatenate a
  nil value (field 'level')`). It appeared now and then on the multicolor, blackburn and powerarrow themes.
  Kept in step with production kiro-awesome (same change, same day).

### Technical Details
- Right after the polkit agent: `[ -d /run/archiso/bootmnt ] && ! pgrep -x calamares >/dev/null && calamares_polkit -d -style kvantum`.
  The bootmnt folder exists only in the live session, so on an installed system the line does nothing; nothing has
  to remove it after the install. After the polkit agent, because `calamares_polkit` asks for the password through
  pkexec. The `pgrep` guard keeps a reload of the autostart from opening a second installer.
- Existing users keep their own config (skel is copied once): only new users and fresh installs get the line.
- Settings hook right after the second `beautiful.init()`: `pcall(dofile, …)`, then `beautiful.useless_gap` and
  `beautiful.border_width` through `apply_dpi`. A missing or broken file changes nothing (tested with both). Existing
  users get the same block from the tool's "Add settings hook" button.
- Volume fix in the vendored `lain/widget/alsa.lua`: when `amixer` answers without a level, `update()` now returns
  before calling the theme's `settings()`, the same guard `lain/widget/alsabar.lua` already had (copland uses alsabar
  and never crashed). One fix covers every theme that uses `lain.widget.alsa`. Tested with a mocked empty answer.

### Files Modified
- `etc/skel/.config/awesome/autostart.sh`
- `etc/skel/.config/awesome/rc.lua`
- `etc/skel/.config/awesome/keybindings.txt`
- `etc/skel/.config/awesome/lain/widget/alsa.lua`

## 2026.12.09

### What Changed
- **Bar widgets and wallpaper no longer cut off after a resolution change at login.** With a saved xrandr layout
  (`~/.screenlayout/$USER.sh`) the screen showed only the old 1280x800 part: wallpaper cut off and the right side of the
  bar black (no clock, CPU, memory, systray). Seen 2026-12-09 in the kiro-awesome QEMU VM.

### Technical Details
- rc.lua started `fastcompmgr -c` itself, alongside autostart.sh. It won the race against the xrandr line in
  autostart.sh, kept the old root size and painted only that area. autostart.sh already starts fastcompmgr after the
  layout, so the rc.lua line is gone. Restarting fastcompmgr in the VM fixed the screen, confirming the cause.

### Files Modified
- `etc/skel/.config/awesome/rc.lua`

## 2026.12.06

### What Changed
- **Volume tray: volctl (Kiro's own volctl-kiro) instead of volumeicon.** autostart.sh started `volumeicon`. volumeicon is out: Kiro has its own
  volume app now (Erik, 2026-12-06), and the riker test of 2026-12-06 found volumeicon was never installed, so the
  session had no volume icon at all. ATT and the ISO already install `volctl` for this edition.

### Technical Details
- volctl 1.x only offers a StatusNotifierItem icon and this tray is XEmbed, so `snixembed --fork` starts first
  (guarded: only when installed and not yet running), the same block chadwm, ohmychadwm, dusk and qtile use.

### Files Modified
- `etc/skel/.config/awesome/autostart.sh`

## 2026.12.05

### What Changed
- **App menu icon on the bar** (Erik): a grid icon at the left of the bar opens the app menu of the leftwm edition,
  the same rofi `launcher2.rasi` that Super+D already opened. The bar had no menu icon before.
- **See-through terminal** (Erik): every terminal key (super+Return, super+T, KP_Enter, F12, ctrl+alt+Return/T) starts alacritty at 85% opacity, like bspwm and hlwm. KiroTux ISOs have no Kiro alacritty config, so it was opaque.
- **Terminal keys start plain `alacritty` again** (Erik): `-o window.opacity=0.85` overrode the user's own alacritty config, so an opacity chosen in alacritty-tweak-tool would be ignored. The see-through default now comes from `/etc/alacritty/alacritty.toml` in kiro-system-files, which alacritty reads only when the user has no config.
- **The app menu highlights the selected entry** (Erik: amber). leftwm's launcher2 theme colours it with `@sa`,
  which colors.rasi did not define: rofi warned on every start and drew no highlight.

### Technical Details
- Only in the shipped theme `multicolor` (`themes[3]` in `rc.lua`): a `wibox.widget.textbox` with U+F00A in
  "JetBrainsMono Nerd Font", first in the left widgets, left click spawns the same rofi command as Super+D.
  Not Font Awesome 7: Arch ships it as WOFF2 files, which pango does not use (it drew a "missing glyph" box on
  picard). The recipe depends on `ttf-jetbrains-mono-nerd`.
- `local terminal = "alacritty -o window.opacity=0.85"`; the KP_Enter and F12 keys use `terminal` instead of their own `"alacritty"`; the ctrl+alt+T help text says `alacritty`. fastcompmgr blends it. Tested on picard as newuser.
- colors.rasi: `sa: #ffb30033` (the existing `bga` amber). Checked on picard (labwc): amber block on the selected entry.

### Files Modified
- `etc/skel/.config/awesome/themes/multicolor/theme.lua`, `etc/skel/.config/awesome/rc.lua`
- `etc/skel/.config/awesome/rofi/colors.rasi`

## 2026.12.03

### What Changed
- New testing twin `kiro-awesome-nemesis` (opt-in, not on any ISO), cloned with full history from
  production `655ad72`. First change: a user without the edition's config (made before it was installed, or a
  deleted folder) gets it at login; before, awesome started on its upstream defaults, without Kiro's config.

### Technical Details
- its own session entry "Kiro Awesome" (`usr/share/xsessions/kiro-awesome.desktop` → `usr/bin/kiro-awesome-session`)
  seeds `.config/awesome` with `kiro-seed-config`, exports `DESKTOP_SESSION=awesome` and runs `awesome`; the upstream
  entry is hidden (`kiro-awesome-hide-upstream-session` + pacman hook; the recipe's `.install` hides on install, un-hides
  on removal). The recipe depends on what the session needs to start, instead of leaving it to ATT's install list.

### Files Modified
- `usr/bin/kiro-awesome-session`
- `usr/bin/kiro-awesome-hide-upstream-session`
- `usr/share/xsessions/kiro-awesome.desktop`
- `usr/share/libalpm/hooks/kiro-awesome-hide-upstream-session.hook`
- `CLAUDE.md`, `README.md`, `CHANGELOG.md`

## 2026.10.22

### Power menu key calls kiro-powermenu

**What Changed.** Super+Shift+X now runs `kiro-powermenu` instead of the old name `edu-powermenu`, and the keybindings cheatsheet says so. The package now depends on `kiro-powermenu`, so the menu is always installed with this desktop.

**Technical Details.** Plain rename of the command. `kiro-powermenu` still ships `edu-powermenu` as a second command, so configs users already have in `~/.config` keep working.

**Files Modified.** `etc/skel/.config/awesome/rc.lua`, `etc/skel/.config/awesome/keybindings.txt`

## 2026.10.19

### What Changed
- Added the new ohmychadwm keybindings (added to ohmychadwm today) so they work the same here:
  - Super+Ctrl+A opens pavucontrol
  - Super+Ctrl+Shift+A opens an AI agent (`alacritty -e claude`); Claude Code is not part of Kiro, so without it the terminal closes straight away
  - Super+Shift+F opens thunar
  - Super+Shift+B opens vivaldi
  - Super+Shift+M opens spotify
  - XF86AudioMicMute mutes the microphone
- Left out because the key already does something else here: Super+K (focus up); Super+Ctrl+L (decrease columns); Super+Shift+N (add tag); Alt+volume (the plain volume keys already step 1% via amixer).

### Technical Details
- Propagated with `kiro-update-keybindings.py`, then checked by hand: the engine does not expand sxhkd `{h,j,k,l}` braces, i3 `$down`-style variables, or the WM-native configs, so it proposed some keys that were already taken.
- Super+W (close) and Super+Up/Down (focus) were not ported; they are window-manager actions, native per WM.
- `ctrl+alt+x` → `oma` was not ported: oma is ohmychadwm Appearance and only works there.
- Added the new keys to the cheatsheet and bumped its Generated date.

### Files Modified
- `etc/skel/.config/awesome/rc.lua`
- `etc/skel/.config/awesome/keybindings.txt`

## 2026.09.27

### What Changed
- Reworded the `keybindings.txt` header: dropped "DO NOT EDIT BY HAND" and the generator name, added a line telling users it lists the default bindings and they can edit it to match their own. A user changed a binding, expected the file to update itself, and went looking for a generator that isn't part of Kiro.

### Technical Details
- `Generated:` now carries only the date, so the kiro-keybindings HTML/PDF footer (which prints everything after `Generated:`) shows a clean date. The new line is a `#` comment, which both kiro-keybindings parsers skip. Bindings unchanged.

### Files Modified
- `etc/skel/.config/awesome/keybindings.txt`

## 2026.06.30

### What Changed
- Removed the `update-system` keybinding (`ctrl + alt + shift + F1` and `super + ctrl + shift + F1`). `update-system` is a personal maintenance script that had slipped into ohmychadwm and propagated across every Kiro environment; it is not part of the shipped desktop, so the binding is gone. The cheatsheet `keybindings.txt` was updated to match.
- Deleted the generated `keybindings.html` / `keybindings.pdf` cheatsheets — these will be regenerated by a different process.
- **Grouped the `super + F1`–`F12` app-launchers into one contiguous ascending block** in the cheatsheet (they were scattered among the other launchers), per the new ordering rule in `/kiro-create-keybindings`.
- **Guardrail against shipping generated cheatsheets:** added a `.gitignore` rule for `keybindings.html`/`keybindings.pdf` plus an `up.sh` commit-guard that aborts the push if either is ever tracked — they are generated on demand by the kiro-keybindings app, never committed.

### Technical Details
- Removed the two `awful.key(... awful.util.spawn("update-system"))` blocks from `rc.lua`.

### Files Modified
- `etc/skel/.config/awesome/rc.lua`
- `etc/skel/.config/awesome/keybindings.txt`
- `.gitignore`
- `up.sh`

### Files Removed
- `etc/skel/.config/awesome/keybindings.html`
- `etc/skel/.config/awesome/keybindings.pdf`

## 2026.06.08

### What Changed
- Rebound `Super + F9` from `evolution` (mail client) to `virt-manager`, matching the distro-wide change applied across all Kiro environments.

### Technical Details
- Added a `virtmanager = "virt-manager"` personal variable in `rc.lua` (alongside the existing `virtualmachine`/`mailclient` vars) and pointed the `Super + F9` `awful.key` (and its description) at it. Regenerated the cheatsheet (`keybindings.txt` → `keybindings.html` + `keybindings.pdf` via `kiro-keybindings-html.py`).

### Files Modified
- `etc/skel/.config/awesome/rc.lua`
- `etc/skel/.config/awesome/keybindings.txt`
- `etc/skel/.config/awesome/keybindings.html`
- `etc/skel/.config/awesome/keybindings.pdf`

## 2026.06.02

### What Changed
- Brought `autostart.sh` in line with the canonical [TWM autostart standard](/home/erik/Insync/Kiro/Kiro-HQ/AUTOSTART_TEMPLATE.md). Documented header, `# ──` sections in standard order, no rubbish — same apps awesome already autostarted.
- Removed the dead `#run xrandr …` reference lines above the monitor block and the trailing pile of commented `#run firefox/code/spotify/...` examples.
- Adopted the standard `.fehbg`-restore wallpaper pattern (fallback to the Kiro wallpaper).

### Technical Details
- `function run { … pgrep $1 … }` (loose match) → canonical POSIX `run()` with exact-match `pgrep -x "$(basename "$1" | head -c 15)"` and quoted args.
- Preserved awesome's per-WM facts: **native keybindings in rc.lua** (no sxhkd line), **volumeicon** as the volume applet, fastcompmgr default (super+g toggle), native wibar (no status-bar line), and **no WM-loop tail** (awesome calls this script from rc.lua).
- Validated with `bash -n`.

### Files Modified
- etc/skel/.config/awesome/autostart.sh

## 2026.06.01 

### What Changed
- Regenerated the `keybindings.txt` reference into the current standard cheatsheet format (via `/kiro-keybindings-all-twms`).
- As part of wiring the universal `super + ctrl + s` → `kiro-keybindings` cheatsheet hotkey across the Kiro tiling window managers, **awesome was intentionally left as-is**: no new binding was added. Awesome's native `super + s` already opens its own built-in hotkey popup, so it is not left without a shortcuts viewer.

### Technical Details
- awesome does **not** gain `super + ctrl + s` and does **not** call `kiro-keybindings`; its native `super + s` hotkey popup is the canonical shortcuts viewer for this WM.
- `keybindings.txt` was fully regenerated; no `rc.lua` or keybinding logic changed.

### Files Modified
- etc/skel/.config/awesome/keybindings.txt

## 2026.05.26

### What Changed
- Replaced picom with **fastcompmgr** as the compositor. Boot launch and the toggle now use fastcompmgr, and the compositor-toggle keybind moved to the unified `super + g` (was `super + alt + o`).

### Technical Details
- `rc.lua`: autostart `picom -b --config $HOME/.config/awesome/picom.conf` → `fastcompmgr -c`; toggle key changed from `{ modkey1, altkey }, "o"` to `{ modkey }, "g"`.
- `scripts/picom-toggle.sh` renamed to `fastcompmgr-toggle.sh` (simple on/off toggle — fastcompmgr takes no config file).
- Deleted the now-unused `picom.conf`.

### Files Modified
- etc/skel/.config/awesome/rc.lua
- etc/skel/.config/awesome/scripts/fastcompmgr-toggle.sh (created, replaces picom-toggle.sh)
- etc/skel/.config/awesome/scripts/picom-toggle.sh (deleted)
- etc/skel/.config/awesome/picom.conf (deleted)

## 2026.05.21

### What Changed
- Initial markdown scaffold added per the ecosystem MD-scaffold rule ([HQ/CLAUDE.md](/home/erik/Insync/Kiro/Kiro-HQ/CLAUDE.md#required-markdown-scaffold-every-repo)).
- Stubs created for `CHANGELOG.md`, `CLAUDE.md`, `IDEAS.md`, `TODO.md` (whichever were missing).
- README rewritten with real install/usage content (replaced earlier one-line stub) where applicable.

### Files Modified
- CHANGELOG.md (created)
- CLAUDE.md (created where missing)
- IDEAS.md (created where missing)
- TODO.md (created where missing)
- README.md (rewritten where it was a stub)
