# Paperland Alpha

**A minimap, an overview and a window switcher for Hyprland's scrolling layout.**
Installs as an Omarchy plugin. Sibling of [PaperMac](https://getpaper.sh/mac).

<p align="center">
  <img src="https://raw.githubusercontent.com/getpapersh/paperland/assets/readme/hero-full-screen.png" alt="Paperland on a full Hyprland screen: Desktop pills on the bar at the top left, a hover preview of the two windows on Desktop 1, and the minimap strip along the bottom with the focused window highlighted" width="860">
</p>

Hyprland scrolls your windows side by side on a canvas that can run past the edge of the screen. That is great until you have a lot of windows and lose track of where things are. Paperland shows you the whole picture: a small map of every Desktop, a full-screen overview with search, and an Alt+Tab switcher that shows what is in each window.

Hyprland still owns layout, scrolling, focus and workspaces. Paperland reads that state and calls Hyprland's own actions. It adds the browsing interface on top and does not replace anything Hyprland already does.

> **Alpha.** Paperland changes quickly and rough edges are expected. It is usable today on Omarchy. It is not at feature parity with PaperMac yet; the aim is to get as close as the differences between macOS and Hyprland allow.

## What it does

### Minimap

A compact strip on each display shows your Desktops as pills and the windows on the active one as cards, with a marker for the part of the canvas you are looking at. Click a card to focus that window. Click a pill to switch Desktop. Pin it open, or use Peek mode to show it while you navigate and hide it again after a short delay.

<p align="center">
  <img src="https://raw.githubusercontent.com/getpapersh/paperland/assets/readme/05-attention-marks-vertical-minimap.png" alt="The minimap as a vertical rail on a portrait display, with red marks on Desktops that need attention" height="420">
</p>

- Works on portrait displays too, as a vertical rail.
- A red mark on a Desktop pill means a window there is asking for attention.
- Super-click several cards and drag them to another Desktop, a new Desktop or Floating.
- Right-click any window preview and choose **Send to** to move it to another workspace.

### Overview

Every display and Desktop on one screen, with a search box and a docked window list. Find a window or app by typing, and jump straight to it. Open it from the strip's search button or with `paperland search`.

<p align="center">
  <img src="https://raw.githubusercontent.com/getpapersh/paperland/assets/readme/03-overview-search.png" alt="The Paperland overview showing lanes for each display and Desktop, a search box and a window list" width="860">
</p>

### Alt+Tab switcher

Recent windows across all Desktops and monitors, with a screenshot of each. Start typing to filter windows or Desktops by name.

<p align="center">
  <img src="https://raw.githubusercontent.com/getpapersh/paperland/assets/readme/02-alt-tab-switcher.png" alt="The Alt+Tab switcher with three window cards, a search field and a key legend" width="860">
</p>

### Omarchy workspace bar

An optional widget for the Omarchy bar. Workspace pills show the Desktop number, window count and name, and can show app icons for the windows on each Desktop. Hover a pill for a live preview of its windows. It also works on a vertical bar.

<table>
  <tr>
    <td align="center" valign="top">
      <img src="https://raw.githubusercontent.com/getpapersh/paperland/assets/readme/04-vertical-bar-hover-preview.png" alt="A vertical Omarchy bar with a hover preview of the windows on Desktop 1" height="420"><br>
      <sub>Hover preview on a vertical bar</sub>
    </td>
    <td align="center" valign="top">
      <img src="https://raw.githubusercontent.com/getpapersh/paperland/assets/readme/06-attention-marks-bar.png" alt="Omarchy bar pills reading 1 Browsing, 2, 3 testing and S Scratchpad, with red attention marks" width="520"><br>
      <sub>Named Desktops and attention marks</sub><br><br>
      <img src="https://raw.githubusercontent.com/getpapersh/paperland/assets/readme/demo-app-icon-pills.gif" alt="Workspace pills on the bar showing small app icons that change as windows open and close" width="520"><br>
      <sub>App icons on the pills</sub>
    </td>
  </tr>
</table>

### Desktops and settings

Remove a Desktop and choose where its windows go; no window is closed. Rename Desktops from the pill menu. Every option lives in a Settings window (`paperland settings`) with search and a preview of the strip.

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/getpapersh/paperland/assets/readme/07-remove-desktop.png" alt="The Remove Desktop dialog asking which Desktop should receive the windows" width="400"></td>
    <td><img src="https://raw.githubusercontent.com/getpapersh/paperland/assets/readme/01-settings-minimap.png" alt="The Paperland Settings window on the Minimap page, with a live preview" width="600"></td>
  </tr>
</table>

On the Displays page you choose which way Desktops grow on each display, horizontally or vertically, and you can set a direction for a single Desktop. Changes are staged, and you review them before they are applied.

<p align="center">
  <img src="https://raw.githubusercontent.com/getpapersh/paperland/assets/readme/settings-displays.png" alt="Paperland Settings on the Displays page: monitor-aware integration switched on, a landscape display set to Horizontal and a portrait display set to Vertical, per-Desktop direction choices, a preview of the displays and Desktops, and one staged change waiting for Review and Apply" width="860">
</p>

Move many windows at once: Super-click cards, then drag them to a Desktop pill.

<p align="center">
  <img src="https://raw.githubusercontent.com/getpapersh/paperland/assets/readme/08-multi-select-drag.png" alt="Two selected cards being dragged to the Desktop 2 pill on the minimap" width="740">
</p>

> Most screenshots and recordings come from test runs with placeholder windows, so the window names are not real applications.

## Install

On a machine running Omarchy, in a terminal inside your Omarchy session:

```sh
curl -fsSL https://getpaper.sh/install | sh
```

The installer shows you what it will do and asks before it changes anything. It:

1. Clones this repository at a pinned release commit and checks every file against the pin.
2. Installs it as the Omarchy plugin `json.paperland` and enables it in your bar.
3. Puts the runtime in `~/.local/share/paperland`, with a `paperland` launcher in `~/.local/bin`.
4. Adds one marked include to your Hyprland config, after backing it up, and offers to set up your shortcuts.

Omarchy plugins run with your user's permissions and are not sandboxed. Install only if you trust the source, and read the installer first if you want to: [getpaper.sh/install](https://getpaper.sh/install).

If `~/.config/hypr/hyprland.lua` is a symlink into a dotfiles repository, the installer prints the lines to add instead. Add `--edit-dotfiles` to have it write them to the file the link points to:

```sh
curl -fsSL https://getpaper.sh/install | sh -s -- --edit-dotfiles
```

To update, run the same command again. Paperland never updates itself.

### Requirements

- Linux with [Omarchy](https://omarchy.org) 4 or newer
- Hyprland 0.56 or newer
- Quickshell
- Python 3
- `git` and `jq`

Do not run the installer as root.

### Uninstall

```sh
curl -fsSL https://getpaper.sh/install | sh -s -- --uninstall
```

Uninstall removes Paperland's shortcuts and autostart, detaches its include from your Hyprland config and removes the Omarchy plugin. A copy of the plugin, your settings and your config backups are kept, and the installer prints where.

## First steps

The first time Paperland starts, a short welcome card lists the shortcuts bound on your system and points to setup.

| Command | What it does |
| --- | --- |
| `paperland setup` | Choose shortcuts (such as **Super+M** for the minimap), column resizing, startup at login and the Omarchy bar widget |
| `paperland toggle` | Show or hide the minimap |
| `paperland search` | Open the overview |
| `paperland settings` | Open the Settings window |
| `paperland whats-new` | Read the release notes |
| `paperland version` | Print the installed version |

**Alt+Tab** opens the switcher once Paperland is running.

## Paperland and PaperMac

Paper is one scrolling workflow on two platforms. [PaperMac](https://getpaper.sh/mac) is the macOS version, and Paperland is the Hyprland version. They share the same ideas: Desktops, a minimap with Desktop pills, a switcher, and named Desktops. Each follows its own platform, so some features exist on one and not yet on the other.

## Status

Paperland is an alpha. Things move and some things break. If you hit a problem, please [open an issue](https://github.com/getpapersh/paperland/issues). This repository is generated from a private source tree on each release, so code changes cannot be taken as pull requests here.

## Links

- Website: [getpaper.sh](https://getpaper.sh)
- PaperMac for macOS: [getpaper.sh/mac](https://getpaper.sh/mac)
- Issues: [github.com/getpapersh/paperland/issues](https://github.com/getpapersh/paperland/issues)

## License

[GPL-3.0](LICENSE)
