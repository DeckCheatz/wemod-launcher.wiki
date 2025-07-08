# AppImage Build Guide

This guide covers building WeMod Launcher as a true AppImage using Nix. The resulting `.AppImage` file is a single, portable executable that runs on any Linux distribution.

## Overview

The `wemod-launcher-appimage` target creates a **true `.AppImage` file** - a single executable that contains all dependencies and can run on any Linux distribution. This is built entirely through Nix using deterministic, reproducible methods.

## Prerequisites

- **Nix** with flakes enabled
- **Linux x86_64** system
- Internet connection (for first build only)

## Quick Start

```bash
# Clone the repository
git clone https://github.com/DeckCheatz/wemod-launcher.git
cd wemod-launcher

# Build the AppImage
nix build .#wemod-launcher-appimage --option builders ''

# Run the AppImage
./result --version
```

## What's Included

### True AppImage File

The build produces a single `wemod-launcher.AppImage` file that contains:

- **Application Binary**: The wemod-launcher executable
- **Python Runtime**: Python 3.12 interpreter and libraries  
- **Qt6 Libraries**: libQt6Core, libQt6Gui, libQt6Widgets, libQt6WaylandClient
- **Qt6 Plugins**: Platform plugins, themes, and input methods
- **Desktop Integration**: .desktop file and application icon
- **AppRun Script**: Launcher that sets up the runtime environment

### Internal Structure (SquashFS)

```
usr/
├── bin/
│   ├── wemod-launcher    # Main executable
│   └── python*           # Python interpreter
├── lib/
│   ├── libQt6*.so.6      # Qt6 libraries
│   ├── qt6/plugins/      # Qt6 plugins
│   └── python*/          # Python packages
└── share/
    ├── applications/
    │   └── wemod-launcher.desktop
    └── icons/hicolor/256x256/apps/
        └── wemod-launcher.png
```

## Usage

### Direct Execution

```bash
# Build the true AppImage
nix build .#wemod-launcher-appimage --option builders ''

# Run the AppImage directly
./result

# Make it executable and move to a convenient location
chmod +x ./result
cp ./result ~/Desktop/wemod-launcher.AppImage
~/Desktop/wemod-launcher.AppImage

# Via nix run
nix run .#appimage --option builders ''
```

### Steam Integration

Add to game launch options:

```bash
/absolute/path/to/wemod-launcher.AppImage && %command%
```

### Desktop Integration

```bash
# Make the AppImage available system-wide
sudo cp ./result /usr/local/bin/wemod-launcher.AppImage

# Or for single user
mkdir -p ~/.local/bin
cp ./result ~/.local/bin/wemod-launcher.AppImage

# The AppImage will automatically register its .desktop file when first run
```

## Benefits of True AppImage

1. **Single File**: Just one executable file to distribute
2. **No Installation**: Double-click to run, no package managers needed  
3. **Cross-Distribution**: Runs on Ubuntu, Fedora, Arch, SteamOS, etc.
4. **Deterministic**: Built reproducibly through Nix
5. **Self-Contained**: All dependencies bundled inside
6. **Desktop Integration**: Automatically provides .desktop file when run

## Technical Details

- **Format**: ELF executable with embedded SquashFS filesystem
- **Runtime**: Official AppImage runtime from AppImageKit
- **Compression**: gzip-compressed SquashFS for optimal size
- **Size**: Approximately 14MB (compact due to efficient packaging)
- **Compatibility**: Requires glibc 2.31+ (most modern Linux distributions)

## Build Process Details

The Nix build process:

1. **Fetches AppImage Runtime**: Downloads the official runtime from AppImageKit
2. **Creates AppDir Structure**: Builds the standard AppImage directory layout
3. **Copies Dependencies**: Includes Python, Qt6, and all required libraries
4. **Creates SquashFS**: Compresses the AppDir into a filesystem
5. **Combines Runtime + SquashFS**: Creates the final executable AppImage

## Why This Approach?

1. **True Portability**: Works exactly like a traditional AppImage
2. **Nix Reproducibility**: Built deterministically without network access during build
3. **Steam Deck Ready**: Perfect for gaming mode and Deck constraints
4. **Distribution-Friendly**: Single file is easy to share and deploy

## Verification

```bash
# Check the file type
file ./result
# Output: ./result: ELF 64-bit LSB executable, x86-64...

# Check AppImage signature
xxd ./result | head -1
# Should show ELF magic bytes: 7f45 4c46...

# Test execution
./result --version
# Should show: wemod-launcher X.Y.Z

# Test help
./result --help
# Should show command-line options
```

## Troubleshooting

### AppImage Won't Run

If the AppImage doesn't execute:

```bash
# Check if it's executable
chmod +x wemod-launcher.AppImage

# Run with appimage-run if available
nix-shell -p appimage-run --run "appimage-run wemod-launcher.AppImage"

# Check system compatibility
ldd --version  # Should show glibc 2.31 or higher
```

### Qt6 Issues

If you see Qt-related errors:

```bash
# Set Qt platform explicitly
QT_QPA_PLATFORM=xcb ./wemod-launcher.AppImage

# For Wayland systems
QT_QPA_PLATFORM=wayland ./wemod-launcher.AppImage

# Debug Qt plugins
QT_DEBUG_PLUGINS=1 ./wemod-launcher.AppImage
```

### Build Issues

If the Nix build fails:

```bash
# Clear the Nix store cache
nix store gc

# Rebuild with verbose output
nix build .#wemod-launcher-appimage --option builders '' --verbose

# Check for network issues
ping github.com
```

### Steam Deck Specific

For Steam Deck gaming mode:

1. Copy the AppImage to a persistent location (e.g., `/home/deck/Applications/`)
2. Add as a non-Steam game in Steam
3. Use the full path in launch options: `/home/deck/Applications/wemod-launcher.AppImage && %command%`

## Distribution

The generated AppImage can be distributed by:

1. **GitHub Releases**: Upload as a release asset
2. **Direct Download**: Host on any web server
3. **Package Repositories**: Submit to AppImageHub
4. **Steam Workshop**: Include in game mod collections

## Advanced Usage

### Custom Icons

To use a custom icon:

```bash
# Extract the AppImage
./wemod-launcher.AppImage --appimage-extract

# Replace the icon
cp your-icon.png squashfs-root/wemod-launcher.png
cp your-icon.png squashfs-root/usr/share/icons/hicolor/256x256/apps/wemod-launcher.png

# Rebuild the AppImage
wget https://github.com/AppImage/AppImageKit/releases/download/continuous/appimagetool-x86_64.AppImage
chmod +x appimagetool-x86_64.AppImage
./appimagetool-x86_64.AppImage squashfs-root wemod-launcher-custom.AppImage
```

### Environment Variables

The AppImage respects these environment variables:

- `QT_QPA_PLATFORM`: Qt platform (xcb, wayland)
- `QT_SCALE_FACTOR`: UI scaling factor
- `APPIMAGE_EXTRACT_AND_RUN`: Extract and run (useful for debugging)

## Related Documentation

- **[[Build-Guide-Nix]]**: Direct Nix package building
- **[[Build-Guide-Flatpak]]**: Flatpak building via Nix
- **[[Build-Guide-PDM]]**: Development building via PDM
- **[[Steam-Flatpak-Usage]]**: Steam Deck integration guides
