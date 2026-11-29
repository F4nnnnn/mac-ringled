# Mac Ringlight

A macOS-inspired ringlight extension for GNOME Shell. Illuminate the edges of your desktop with a customizable, rounded rectangular light overlay.

[![Get it on GNOME Extensions](https://img.shields.io/badge/GNOME%20Extensions-Install-4A86CF?logo=gnome&logoColor=white)](https://extensions.gnome.org/extension/11912/mac-ringled/)

![Mac Ringlight preview](screenshots/image.png)

## Features

- macOS-inspired rounded rectangular ringlight overlay.
- Adjustable color temperature and brightness.
- Smooth preferences controls.
- Overlay designed to remain visible above the dock.
- Persistent top-panel indicator for convenient access.
- Native GNOME Shell integration.

## Compatibility

| Component | Requirement |
|---|---|
| Desktop | GNOME Shell 50 |
| Extension UUID | `mac-ringlight@satria.local` |
| Settings schema | `org.gnome.shell.extensions.mac-ringlight` |

Other GNOME Shell versions may require adjustments.

## Installation

### Option 1: GNOME Extensions (Recommended)

Install Mac Ringlight directly from the official GNOME Extensions website:

**[Install Mac Ringlight](https://extensions.gnome.org/extension/11912/mac-ringled/)**

### Option 2: Install from source

#### Requirements

- Linux with GNOME Shell 50
- Git
- GNOME Shell extension utilities
- GLib schema compiler

Clone the repository and run the installer:

```bash
git clone https://github.com/F4nnnnn/mac-ringled.git
cd mac-ringled
chmod +x install.sh
./install.sh
```

If GNOME does not immediately recognize the extension, log out and log back in.

## Usage

Use the extension's panel indicator and preferences to control the ringlight and customize its appearance.

You can also manage the extension from the terminal:

```bash
gnome-extensions enable mac-ringlight@satria.local
gnome-extensions disable mac-ringlight@satria.local
gnome-extensions prefs mac-ringlight@satria.local
```

## Project structure

```text
mac-ringled/
├── extension.js
├── prefs.js
├── metadata.json
├── install.sh
├── schemas/
└── screenshots/
```

## Uninstallation

```bash
gnome-extensions disable mac-ringlight@satria.local
rm -rf ~/.local/share/gnome-shell/extensions/mac-ringlight@satria.local
```

Log out and log back in if the extension remains visible.

## Contributing

Issues, feature requests, and pull requests are welcome.

When reporting a problem, include your GNOME Shell version, Linux distribution, and steps to reproduce the issue.

## Acknowledgments

Mac Ringlight is an independent GNOME Shell extension inspired by the visual design of macOS. It is not affiliated with or endorsed by Apple.

---

<p align="center">
  **Mac Ringlight** · Made for GNOME Shell
</p>
