# Vitro Opaque for Omarchy

A fork of [Vitro](https://github.com/DennisJGH/omarchy-vitro) for
[Omarchy](https://omarchy.org/) with **solid surfaces instead of frosted glass**,
plus a Windows 11 dark wallpaper.

Everything else — the macOS-style colors, the rounded windows, the thin light
edge, the soft shadows, the motion, the Inter type scale — comes straight from
Vitro and is unchanged.

![Vitro Opaque desktop](preview.png)

## What this fork changes

- **Popups are opaque.** All bar flyouts (menu, clipboard, emoji picker, OSD,
  volume and brightness) use `background-alpha = 1.0` instead of Vitro's
  translucent material. No more text from the window behind showing through.
- **Menus are opaque.** Menu-kind surfaces — including launchers such as
  `omacast` that draw on `[menu]` — are fully solid too.
- **Windows follow Omarchy's "Opaque Windows" toggle.** Vitro's see-through
  window level is tagged `+transparent-window`, so Omarchy's own toggle can
  override it and make every window fully opaque, instead of the theme always
  winning with 0.96/0.92 opacity.
- **New wallpaper.** `backgrounds/1-windows-11-dark.jpg` is the default
  wallpaper of this fork. Vitro's six original wallpapers are kept, renumbered
  `2-` … `7-`.
- **Everything else is upstream Vitro:** `colors.toml`, `btop.theme`,
  `gum_env.lua`, and the window rules, blur, animations and `hyprland.lua`.

The bar (`0.55`), notifications (`0.82`) and tooltips (`0.98`) keep Vitro's
values; only popups, menus and windows were made solid.

## Requirements

- Omarchy 4.6 or newer.

## Install

### Colors, wallpapers and popups

```bash
omarchy theme install https://github.com/wixisse/omarchy-vitro-opaque.git
omarchy theme set "Vitro Opaque"
```

This is the quick way. Note that Omarchy **removes every `*.lua` file** from a
theme it installs from a repository, so this route gives you the colors,
wallpapers, popups, menus and bar style — but not the window style in
`hyprland.lua`.

### Including the window style

Place the theme in your themes folder yourself, without a `.git` directory
inside it (Omarchy treats a theme directory that contains `.git` as
repo-installed and strips its Lua files):

```bash
git clone https://github.com/wixisse/omarchy-vitro-opaque.git /tmp/omarchy-vitro-opaque
mkdir -p ~/.config/omarchy/themes/vitro-opaque
cp -r /tmp/omarchy-vitro-opaque/. ~/.config/omarchy/themes/vitro-opaque/
rm -rf ~/.config/omarchy/themes/vitro-opaque/.git
omarchy theme set "Vitro Opaque"
```

Now `hyprland.lua` applies too: the rounded corners, the hairline border, the
window shadows and motion, and the `+transparent-window` tag that lets the
Opaque Windows toggle win.

### Opaque windows

Make sure **Opaque Windows** is selected in Omarchy's style settings. With it
on, every window renders at opacity `1` — including its inactive state.

## What this fork does not include

Upstream Vitro ships more than a theme directory: the `vitro` command, the
`install.sh` installer, the app icons, the dock and launcher plugin copies, the
centered `fastfetch` "About This Mac" screen, the pill button wrapper and the
custom alerts. None of that is here; this repository is only the theme itself.

If you want those, install [upstream Vitro](https://github.com/DennisJGH/omarchy-vitro)
and copy the two changed files from this repo into
`~/.config/omarchy/themes/vitro/`:

- `shell.toml` (`[popups]` and `[menu]` set to alpha `1.0`)
- `hyprland.lua` (the `tag = "+transparent-window"` on the opacity rule)

## Credits

- **Vitro** by Dennis Helliar ([DennisJGH](https://github.com/DennisJGH/omarchy-vitro)) —
  MIT License. Every file here except the README, the added wallpaper and the
  three small changes listed above is his work.
- The wallpapers other than `1-windows-11-dark.jpg` are Vitro's own, rendered
  by Vitro's `bin/render-wallpaper.py`.

Vitro is not made by Apple and has no connection to Apple.

## License

MIT. See [LICENSE](LICENSE), which keeps the upstream copyright notice.
