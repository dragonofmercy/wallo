<p align="center">
  <img src="src-tauri/icons/128x128@2x.png" alt="Wallo" width="96" height="96">
</p>

<h1 align="center">Wallo</h1>

<p align="center">A lightweight wallpaper manager for Windows 10 and 11 with multiple monitors.</p>

<p align="center">
  <a href="https://github.com/dragonofmercy/wallo/releases/latest"><img src="https://img.shields.io/github/v/release/dragonofmercy/wallo?color=2563eb&label=version" alt="Version"></a>
  <a href="https://github.com/dragonofmercy/wallo/releases"><img src="https://img.shields.io/github/downloads/dragonofmercy/wallo/total?color=f59e0b&label=downloads" alt="Downloads"></a>
  <a href="https://www.microsoft.com/windows"><img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D7" alt="Windows 10 and 11, x64"></a>
  <a href="https://tauri.app/"><img src="https://img.shields.io/badge/Tauri-2-24C8DB?logo=tauri&logoColor=white" alt="Tauri 2"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-16a34a" alt="License: MIT"></a>
  <a href="https://github.com/dragonofmercy/wallo/stargazers"><img src="https://img.shields.io/github/stars/dragonofmercy/wallo?style=flat&color=eab308" alt="Stars"></a>
  <a href="https://ko-fi.com/dragonofmercy"><img src="https://img.shields.io/badge/Donate-Ko--fi-ff5e5b?logo=kofi&logoColor=white" alt="Donate on Ko-fi"></a>
</p>

![Wallo](.github/screenshot.webp)

Wallo does what the Windows settings can't: put a different image on each screen, stretch one image across all of them, and fine-tune how each image is placed. Pick your settings, click **Apply**, and Wallo tucks itself into the notification area, where switching profiles takes one click.

## Features

- **Profiles** - save several wallpaper setups and switch between them in one click.
- **Three modes**
  - one image spanned across all monitors
  - a different image on each monitor
  - the same image repeated on every monitor
- **Sizing** - Center, Stretch, Fit (with or without cropping), Fit Width, Fit Height, Tile, plus an option to never enlarge small images.
- **Per-monitor adjustments** - scale, rotation, horizontal and vertical offset, blur, horizontal and vertical mirror.
- **Align** - snap the image to any edge, corner or the center of the screen in one click, even after scaling or rotating it.
- **Live preview** of every monitor, laid out like your real screens.
- **Tray icon** - right-click it to apply any profile instantly, left-click to open Wallo. The window is fully unloaded when closed, so Wallo stays light in the background.
- **Start with Windows** (optional) - Wallo starts in the tray at logon.
- **Automatic updates** - when a new version is out, a banner offers to install it when you open the window. Nothing is installed without your click, and no network means no banner.

## Usage

1. Choose a profile at the top, or create one with **New**.
2. Pick a background mode.
3. In "Use a different image for each monitor" mode, click a monitor in the preview to select it.
4. Click **Load Image** (it opens in the folder of the current image), then adjust sizing and settings. Use the **Align** pad to snap the image to an edge after scaling it. The preview updates as you go.
5. Click **Apply** to set the wallpaper, or **OK** to apply and close.

**Cancel** closes the window without saving your changes. Wallo keeps running in the tray; use **Quit** in the tray menu to exit it.

## Where things are stored

- Profiles: `%APPDATA%\com.wallo.app\profiles.json`
- Generated wallpapers: `%APPDATA%\com.wallo.app\rendered\`
- Window position: `%APPDATA%\com.wallo.app\.window-state.json`

Your original images are never modified.

## Requirements

- Windows 10 or 11
- Microsoft Edge WebView2 Runtime (already included in Windows 11 and up-to-date Windows 10)

## Building from source

Requires [Rust](https://rustup.rs) and [Node.js](https://nodejs.org).

```
npm ci
npm run tauri build -- --no-sign
```

The MSI and NSIS installers are written to `src-tauri\target\release\bundle\`. The `--no-sign` option skips signing the update files, which needs the maintainer's private key.

For development: `npm ci`, then `npm run tauri dev`.

## AI disclaimer

This application is developed with the help of [Claude Code](https://claude.com/claude-code),
an AI coding assistant. I decide what gets built and review the changes, and every
feature is tested by hand by me before it is released.

## Support

If this project helps to increase your productivity, you can give me a cup of coffee :)

<a href="https://ko-fi.com/dragonofmercy"><img src="https://cdn.ko-fi.com/cdn/kofi2.png?v=3" alt="Donate" width="160"></a>

## License

MIT
