<h1 align="center">Paperland <sup>Alpha</sup></h1>

<p align="center"><b>Hyprland scrolls. Paperland shows you where you are.</b></p>

<p align="center">
A minimap, a searchable overview and an Alt+Tab switcher for Hyprland's scrolling layout, folded neatly into your Omarchy desktop.
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#what-you-get">Features</a> ·
  <a href="#requirements">Requirements</a> ·
  <a href="https://getpaper.sh/mac?ref=gh-paperland">PaperMac for macOS</a>
</p>

https://github.com/user-attachments/assets/4c7c005b-25ab-4ab6-b89d-409c08c5576a

<p align="center"><sub>86 seconds, no sound. Recorded on Paperland 0.2.0. The people, chats and emails on screen are made up.</sub></p>

Hyprland lays your windows side by side on a canvas that runs past the edge of the screen. Paperland adds the view from above: a small map of the strip, an overview you can search, and a switcher that shows what is in each window. Hyprland still owns layout, scrolling, focus and workspaces. Paperland reads that state and calls Hyprland's own actions.

## What you get

- **Minimap.** A slim strip of window cards and Desktop pills, with a marker for the part of the canvas on screen. Click a card to focus it, click a pill to switch Desktop. Pin it open, or let Peek show it while you move and tuck it away after. On a portrait display it becomes a vertical rail.
- **Attention marks.** A red mark on a Desktop pill tells you a window there wants you.
- **Overview with search.** A full-screen view with a search box and a window list. Type an app or window name and jump straight to it (`paperland search`).
- **Alt+Tab switcher.** Recent windows with a screenshot of each. Start typing to filter windows, or Desktops by name. Opt in with one line in your Hyprland config.
- **Omarchy bar pills.** Desktop pills on the Omarchy bar with hover previews of their windows and a Scratchpad pill.
- **Move windows your way.** Right-click any window preview and choose **Send to**. Super-click several minimap cards and drag them to another Desktop (needs the input bridge, built at install when a C++ compiler and Hyprland headers are present; without it, the rest of the minimap still works). Remove a Desktop and choose where its windows go, with no window closed. A small card names the Desktop you just switched to.
- **Settings and a CLI.** Every option in one searchable Settings window with a live preview of the strip, plus a `paperland` command for setup, toggling and more.

<!-- Stills are hosted on the `assets` branch, outside the release tree. -->
<table>
  <tr>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/getpapersh/paperland/assets/readme/03-overview-search.png" alt="The Paperland overview with a search box and a window list"><br><sub>Overview with search</sub></td>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/getpapersh/paperland/assets/readme/02-alt-tab-switcher.png" alt="The Alt+Tab switcher with window screenshots and a search field"><br><sub>Alt+Tab switcher</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/getpapersh/paperland/assets/readme/06-attention-marks-bar.png" alt="Omarchy bar pills reading 1 Browsing, 2, 3 testing and S Scratchpad, with red attention marks"><br><sub>Desktop pills, attention marks and the Scratchpad pill</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/getpapersh/paperland/assets/readme/08-multi-select-drag.png" alt="Two selected minimap cards being dragged to the Desktop 2 pill"><br><sub>Super-click several cards, drop them on a Desktop</sub></td>
  </tr>
</table>

<sub>Screenshots come from test runs with placeholder windows, so window names are not real applications.</sub>

## Install

On a machine running Omarchy, in a terminal inside your Omarchy session:

```sh
curl -fsSL https://getpaper.sh/install | sh
```

The installer shows what it will do and asks before changing anything. It clones this repository at a pinned release commit, checks every file against the pin, installs it as the Omarchy plugin `json.paperland`, and adds one marked include to your Hyprland config after backing it up. On a first install it also binds **Super+M** to the minimap (replacing any existing Super+M binding) and starts Paperland hidden at login. To update, run the same command again. Paperland never updates itself.

Omarchy plugins run with your user's permissions and are not sandboxed, so install only if you trust the source. You can read the installer first at [getpaper.sh/install](https://getpaper.sh/install).

If your Hyprland config is a symlink into a dotfiles repo, add `--edit-dotfiles` to write to the linked file:

```sh
curl -fsSL https://getpaper.sh/install | sh -s -- --edit-dotfiles
```

**Turn on the Alt+Tab switcher** (optional; setup never binds Alt+Tab). First turn off any other Alt+Tab switcher and its bindings, and keep a backup of your config. Then opt in with one line in your Hyprland Lua config (use your own home path):

```lua
dofile("/home/you/.local/share/paperland/native/switcher.lua")
```

To turn it off again, remove that line and reload Hyprland.

### Uninstall

```sh
curl -fsSL https://getpaper.sh/install | sh -s -- --uninstall
```

This removes Paperland's shortcuts and autostart, detaches its include from your Hyprland config and removes the Omarchy plugin. A copy of the plugin, your settings and your config backups are kept, and the installer prints where.

### Requirements

- [Omarchy](https://omarchy.org) 4 or newer
- Hyprland 0.56 or newer
- Quickshell
- Python 3
- `git` and `jq`
- Optional, for Super-click: a C++ compiler and the Hyprland and Lua headers, so the installer can build the input bridge

Do not run the installer as root.

## First steps

| Command | What it does |
| --- | --- |
| `paperland setup` | Pick shortcuts (such as **Super+M** for the minimap), column resizing, startup at login and the Omarchy bar widget |
| `paperland toggle` | Show or hide the minimap |
| `paperland search` | Open the overview |
| `paperland settings` | Open Settings |
| `paperland whats-new` | Read the release notes |
| `paperland version` | Print the installed version |

## Alpha

Paperland is an alpha, so things move and some rough edges are expected. If something breaks, please [open an issue](https://github.com/getpapersh/paperland/issues). This repository is generated from a private source tree on each release, so pull requests can't be merged here.

## On the Mac: PaperMac

Paperland's sibling, [PaperMac](https://getpaper.sh/mac?ref=gh-paperland), is a scrolling window manager for macOS 27, now in public beta. Its core window management is free with no time limit.

## License

[GPL-3.0](LICENSE)
