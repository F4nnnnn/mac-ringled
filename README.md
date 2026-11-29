# Mac Ringled

A macOS-inspired screen-edge lighting extension for GNOME Shell. Bring an elegant illuminated frame to your Linux desktop with customizable colors, brightness, glow, and rounded corners.

<p align="left">
  <a href="https://extensions.gnome.org/extension/11912/mac-ringled/">
    <img src="https://img.shields.io/badge/GNOME%20Extensions-Install-4A86CF?logo=gnome&logoColor=white" alt="Get it on GNOME Extensions">
  </a>
  <img src="https://img.shields.io/badge/GNOME%20Shell-50-4A86CF?logo=gnome&logoColor=white" alt="GNOME Shell 50">
  <img src="https://img.shields.io/badge/Version-17-blue" alt="Version 17">
</p>

![Mac Ringled Preview](screenshots/image.png)

## Features

- **macOS-inspired design** — Elegant rounded rectangular lighting frame around your desktop.
- **Three color modes** — White, Warm, and Natural.
- **Adjustable intensity** — Fine-tune brightness from 35% to 150%.
- **Frame thickness** — Customize the illuminated border width from 4% to 12%.
- **Glow control** — Adjust the outer glow strength from 0% to 100%.
- **Corner radius** — Customize the roundness of the frame from 10% to 25%.
- **Top inset control** — Adjust the distance between the frame and GNOME's top panel.
- **Dock overlay** — The illuminated frame stays visually above the dock while allowing mouse interactions to pass through.
- **Panel integration** — Access the extension directly from the GNOME top panel.
- **Responsive preferences** — Smooth adjustment controls with optimized settings updates.

## Preview

Mac Ringled brings a distinctive macOS-inspired lighting effect to GNOME Shell, designed to complement customized Linux desktops.

## Compatibility

| Component | Requirement |
|---|---|
| Desktop Environment | GNOME Shell |
| Supported GNOME Version | 50 |
| Extension UUID | `mac-ringled@satria.local` |
| Settings Schema | `org.gnome.shell.extensions.mac-ringled` |
| Platform | Linux |

## Installation

### Option 1 — GNOME Extensions (Recommended)

Install Mac Ringled directly from the official GNOME Extensions website.

<p>
  <a href="https://extensions.gnome.org/extension/11912/mac-ringled/">
    <img src="https://img.shields.io/badge/Install%20Mac%20Ringled-GNOME%20Extensions-4A86CF?style=for-the-badge&logo=gnome&logoColor=white" alt="Install Mac Ringled">
  </a>
</p>

**[Visit Mac Ringled on GNOME Extensions](https://extensions.gnome.org/extension/11912/mac-ringled/)**

### Option 2 — Install from Source

Clone the repository:

```bash
git clone https://github.com/F4nnnnn/mac-ringled.git
cd mac-ringled
```

Build the extension package:

```bash
glib-compile-schemas --strict schemas

gnome-extensions pack --force \
  --out-dir="$HOME/Downloads"
```

Install the generated package for local testing:

```bash
gnome-extensions install --force \
  "$HOME/Downloads/mac-ringled@satria.local.shell-extension.zip"
```

Log out and log back in if GNOME Shell does not immediately recognize the newly installed extension.

Then enable it:

```bash
gnome-extensions enable mac-ringled@satria.local
```

## Usage

Access Mac Ringled through its indicator in the GNOME top panel.


### Available Settings

| Setting | Description | Range |
|---|---|---|
| Color Mode | White, Warm, Natural | 3 modes |
| Intensity | Lighting brightness | 35–150% |
| Thickness | Frame width | 4–12% |
| Glow | Outer glow strength | 0–100% |
| Radius | Corner roundness | 10–25% |
| Top Inset | Distance from top panel | 1–8% |

## Terminal Commands

Manage Mac Ringled through the GNOME Extensions CLI:

```bash
# Enable
gnome-extensions enable mac-ringled@satria.local

# Disable
gnome-extensions disable mac-ringled@satria.local

# Open preferences
gnome-extensions prefs mac-ringled@satria.local

# View extension information
gnome-extensions info mac-ringled@satria.local
```

## Uninstallation

```bash
gnome-extensions disable mac-ringled@satria.local
gnome-extensions uninstall mac-ringled@satria.local
```

## Contributing

Contributions, bug reports, and feature requests are welcome.

When reporting an issue, please include:

- GNOME Shell version.
- Linux distribution.
- Steps to reproduce the issue.
- Relevant error messages or logs.

## Acknowledgments

Mac Ringled is an independent GNOME Shell extension inspired by the visual design language of macOS.

It is not affiliated with, endorsed by, or sponsored by Apple.

---

<p align="center">
  <b>Mac Ringled</b><br>
  Made for GNOME Shell.
</p>
