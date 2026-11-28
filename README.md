# catppuccin-mocha for Prism

A [quickshell](https://quickshell.outfoxxed.me) theme for my [rice](https://github.com/ForeverAlkash/rice) — a Prism fork (Hyprland shell) with a JSON theme engine.

Soft pastel: flat opaque rounded panels, a lavender→blue→mauve gradient, the official Catppuccin Mocha palette verbatim. It restyles Hyprland's windows to match: 8 px rounding, a mauve active border. No wallpaper dependency — the shell looks identical on any background.

| | |
|---|---|
| ![Home tab](screenshots/hometab.png) | ![Drawer](screenshots/drawer.png) |
| ![System search](screenshots/search.png) | ![Wallpaper picker](screenshots/wallpapers.png) |

Home tab · drawer · system search · wallpaper picker

## Install

Requires the shell from [ForeverAlkash/rice](https://github.com/ForeverAlkash/rice) (it carries the theme engine, `common/Themes.qml`).

```bash
qs ipc call theme install https://raw.githubusercontent.com/ForeverAlkash/catppuccin-mocha/main/catppuccin-mocha.json
```

That one command downloads the theme into `~/.config/quickshell/themes/`, checks it, and it shows up in dashboard → Settings → Theme — pick it there, or:

```bash
qs ipc call theme use catppuccin-mocha
```

## Credits

- [Catppuccin](https://github.com/catppuccin/catppuccin) — the Mocha palette (from the official `palette.json`)
