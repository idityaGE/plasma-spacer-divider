# Plasma Spacer with Divider

A KDE Plasma 6 panel widget that provides a flexible spacer with a configurable vertical divider line in the center. Useful for visually separating groups of widgets in your panel.

## Screenshots

<!-- Add your screenshots here -->
![Screenshot 1](screenshots/img1.png)

![Screenshot 2](screenshots/img2.png)

## Features

- Flexible spacer that expands to fill available space
- Vertical divider line centered in the spacer
- Fully configurable through the widget settings:
  - Minimum and preferred spacer width
  - Toggle flexible/fixed size mode
  - Full height or percentage-based divider height
  - Divider thickness (1-10 pixels)
  - Divider opacity (10-100%)
- Works on both horizontal and vertical panels
- Pixel-perfect rendering using Canvas (no subpixel blur)
- Follows your Plasma theme colors

## Requirements

- KDE Plasma 6.0 or later
- Qt 6

## Installation

### Manual Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/plasma-spacer-divider.git
   cd plasma-spacer-divider
   ```

2. Copy the plasmoid to your local Plasma directory:
   ```bash
   cp -r org.kde.plasma.spacerdivider ~/.local/share/plasma/plasmoids/
   ```

3. Restart Plasma:
   ```bash
   plasmashell --replace &
   ```

### One-liner Installation

```bash
git clone https://github.com/YOUR_USERNAME/plasma-spacer-divider.git && cp -r plasma-spacer-divider/org.kde.plasma.spacerdivider ~/.local/share/plasma/plasmoids/ && plasmashell --replace &
```

## Usage

1. Right-click on your panel
2. Select "Add Widgets..."
3. Search for "Spacer with Divider"
4. Drag the widget to your panel

### Configuration

Right-click the widget and select "Configure..." to access settings:

| Setting | Description |
|---------|-------------|
| Minimum width | Smallest width the spacer can shrink to (in pixels) |
| Preferred width | Fixed width when flexible mode is disabled |
| Flexible | When enabled, spacer expands to fill available space |
| Full height | Stretch divider from top to bottom of panel |
| Height | Divider height as percentage (when full height is off) |
| Thickness | Divider line thickness in pixels |
| Opacity | Divider transparency level |

## Uninstallation

```bash
rm -rf ~/.local/share/plasma/plasmoids/org.kde.plasma.spacerdivider
plasmashell --replace &
```