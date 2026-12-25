# Omalogimouse

An [Ormus](https://ormus.solutions) plugin for [Omarchy](https://omarchy.org).

Bar widget and panel for Logitech MX Master mice: original, 2S, 3, 3S, and 4
(including for Mac / for Business name variants).

It talks HID++ through Solaar's Python library. The Solaar GUI is not started.
Controls a given model does not expose stay hidden.

No sudo or pkexec is required.

<p align="center">
  <img src="preview.png" width="820" alt="Omalogimouse on Omarchy: Mouse tab and Keybinds tab">
</p>

<p align="center">
  <img src="preview-mouse.png" width="320" alt="Mouse tab: acceleration, MagSpeed, DPI, SmartShift, haptic">
  <img src="preview-keybinds.png" width="320" alt="Keybinds tab: per-button actions for extra MX Master keys">
</p>

## Install

```bash
omarchy plugin add https://github.com/Ormus-Solutions/omalogimouse.git --enable
omarchy pkg add solaar
```

`omarchy plugin add` only clones and enables the plugin. It does not install
Solaar. Without Solaar, `python3 -I mx.py status` fails with a missing
`logitech_receiver` module and the bar stays offline.

Solaar is required for two things: the `logitech_receiver` Python library
(HID++), and the udev rule that grants `uaccess` on Logitech hidraw devices,
including Bluetooth (`KERNELS==0005:046D:*`). The library is required; the
Solaar GUI and daemon are not, and must not run next to this plugin.

After installing Solaar, reconnect the mouse, or reload udev:

```bash
udevadm control --reload-rules
udevadm trigger --subsystem-match=hidraw --action=add
```

Arch's `solaar` package installs `/etc/xdg/autostart/solaar.desktop`
(`solaar --window=hide`). Mask it:

```bash
mkdir -p ~/.config/autostart
printf '%s\n' '[Desktop Entry]' 'Hidden=true' > ~/.config/autostart/solaar.desktop
```

`install.sh` in this repo runs `omarchy pkg add solaar` when the `omarchy` CLI
is present. `omarchy plugin add` does not run it automatically.

The widget lands on the right of the bar. Move it with:

```bash
omarchy bar move omalogimouse --section right
```

## Remove

```bash
omarchy plugin remove omalogimouse
```

That removes the plugin folder. It does not revert Hyprland pointer settings
or delete saved button actions. Those files are safe to delete by hand:

- `~/.local/state/omarchy/omalogimouse-binds.json` — Keybinds tab choices
- marked block in `~/.config/hypr/input.lua` between `-- omalogimouse:begin`
  and `-- omalogimouse:end` — written only if you toggle mouse acceleration

A first-time acceleration change also copies `~/.config/hypr/input.lua` to
`~/.config/hypr/input.lua.bak.omalogimouse`.

## Usage

Left-click the mouse glyph to open the panel.

- **Mouse** tab: acceleration, MagSpeed, ratchet, DPI, SmartShift, haptic
- **Keybinds** tab: extra-button actions (hardware remap or Omarchy/Hyprland)

Middle-click the bar icon to tap haptic on models that have it. Right-click
refreshes. `1` and `2` switch tabs while the panel is focused.

Do not run this next to logiops, OpenLogi, or a live Solaar daemon. Only one
HID++ owner at a time.

## Dependencies

- Omarchy Quattro (`omarchy-shell`, `omarchy` CLI, `hyprctl`)
- `python3`
- `solaar` (provides `logitech_receiver` and Logitech hidraw udev rules; the Solaar GUI is unused)
- A paired MX Master on a Bolt / Unifying receiver or Bluetooth

## What it executes

All helper commands use a fixed argument list. Nothing is interpolated into a
shell string. Nothing elevates privileges.

- `/usr/bin/python3 -I mx.py` — isolated interpreter, HID++ status/settings/binds
- `/usr/bin/timeout` — 8s on status/actions, 6h on the diverted-key listener
- `/usr/bin/hyprctl` — devices, reload, and configerrors after an acceleration
  toggle (output is time- and byte-capped), and `dispatch` for the workspace
  Keybinds actions you pick
- `/usr/bin/omarchy-menu`, `/usr/bin/omarchy-audio-output-volume` and
  `/usr/bin/omarchy-shell` — only for Keybinds actions you pick (menu, volume,
  Exposé, play/pause)
- `/usr/bin/omarchy-capture-screenshot region` — only for the Screenshot region
  Keybinds action
- Optional `~/.local/bin/screenshot-region-clipboard` if it is a user-owned
  regular file (no symlink); runs instead of `omarchy-capture-screenshot region`

Child processes use a closed environment (`PATH=/usr/bin:/bin`, no `PYTHONPATH`).
Commands the helper starts (hyprctl, Keybinds actions) get `/dev/null` as stdin.
Config and binds writes are no-follow, size-capped, and replaced atomically.
A failed Hyprland reload rolls `input.lua` back.

The plugin opens no network sockets and downloads nothing. Acceleration edits
`~/.config/hypr/input.lua` only after you click **Mouse acceleration**. Button
actions are stored only after you pick them on the Keybinds tab.

## License

MIT. See [LICENSE](LICENSE).

Copyright Ormus Solutions — [ormus.solutions](https://ormus.solutions)
