# Flatpak Build Guide

This guide covers building WeMod Launcher as a Flatpak using Nix. Flatpaks provide sandboxed applications with consistent runtime environments across Linux distributions.

## Overview

The Flatpak build creates a sandboxed application package that integrates seamlessly with desktop environments and Steam. It's particularly well-suited for Steam Deck usage due to its security model and integration capabilities.

## Prerequisites

- **Nix** with flakes enabled
- **Flatpak** installed on your system
- **flatpak-builder** (usually included with Flatpak)
- Internet connection for dependencies

## Quick Start

```bash
# Clone the repository
git clone https://github.com/DeckCheatz/wemod-launcher.git
cd wemod-launcher

# Build the Flatpak manifest (generates org.deckcheatz.WemodLauncher.json)
nix build .#flatpak-manifest --option builders ''

# Build the Flatpak using the generated manifest
flatpak-builder build-dir ./result/org.deckcheatz.WemodLauncher.json --install --user --force-clean

# Run the Flatpak
flatpak run org.deckcheatz.WemodLauncher
```

## What's Included

### Flatpak Package

The build produces:

- **Application Bundle**: Complete wemod-launcher with dependencies
- **Python Runtime**: Python 3.12 from Freedesktop SDK
- **Qt6 Libraries**: Qt6 from KDE runtime extensions
- **Desktop Integration**: .desktop file, icons, and mime types
- **Sandbox Configuration**: Proper permissions for Wine/gaming use
- **Steam Integration**: Access to Steam directories and processes

### Manifest Structure

The generated `org.deckcheatz.WemodLauncher.json` includes:

```json
{
  "app-id": "org.deckcheatz.WemodLauncher",
  "runtime": "org.freedesktop.Platform",
  "runtime-version": "23.08",
  "sdk": "org.freedesktop.Sdk",
  "command": "wemod-launcher",
  "finish-args": [
    "--share=network",
    "--share=ipc",
    "--socket=x11",
    "--socket=wayland",
    "--device=dri",
    "--filesystem=xdg-data/Steam:rw",
    "--filesystem=~/.steam:rw",
    "--filesystem=~/.local/share/Steam:rw"
  ]
}
```

## Build Methods

### Method 1: Via Nix (Recommended)

```bash
# Generate the Flatpak manifest
nix build .#flatpak-manifest --option builders ''

# Build and install the Flatpak
flatpak-builder build-dir ./result/org.deckcheatz.WemodLauncher.json --install --user --force-clean

# Alternative: Build without installing
flatpak-builder build-dir ./result/org.deckcheatz.WemodLauncher.json --force-clean
```

### Method 2: Direct Flatpak Build

```bash
# Use the pre-existing manifest
flatpak-builder build-dir org.deckcheatz.WemodLauncher.json --install --user --force-clean

# Or build from the Nix-generated manifest
nix build .#flatpak-manifest --option builders ''
flatpak-builder build-dir ./result/org.deckcheatz.WemodLauncher.json --install --user --force-clean
```

## Usage

### Running the Application

```bash
# Run via Flatpak command
flatpak run org.deckcheatz.WemodLauncher

# Run with arguments
flatpak run org.deckcheatz.WemodLauncher --version

# Run with debug output
flatpak run org.deckcheatz.WemodLauncher --debug
```

### Desktop Integration

The Flatpak automatically integrates with:

- **Application Menu**: Shows up in desktop application launchers
- **File Associations**: Registers for supported file types
- **Steam**: Can be launched from Steam as external tool
- **Desktop Files**: Creates proper .desktop entries

### Steam Integration

For Steam Deck and desktop Steam:

```bash
# Add to Steam as external tool
# Steam Settings > Controller > Desktop Configuration > Add Application
# Browse to: ~/.local/share/flatpak/exports/bin/org.deckcheatz.WemodLauncher

# Or use in game launch options:
flatpak run org.deckcheatz.WemodLauncher && %command%
```

## Permissions and Sandbox

### Current Permissions

The Flatpak has these permissions:

- **Network Access**: For downloading WeMod and updates
- **Graphics**: X11 and Wayland display access
- **Steam Directories**: Read/write access to Steam game folders
- **Home Directory**: Limited access for configuration files
- **IPC**: Inter-process communication for integration

### Security Benefits

1. **Sandboxed Environment**: Application runs in isolated container
2. **Limited File Access**: Only has access to necessary directories
3. **Permission Model**: Explicit permissions for each capability
4. **Runtime Isolation**: Uses standard Freedesktop runtime

## Technical Details

### Runtime Information

- **Base Runtime**: org.freedesktop.Platform 23.08
- **SDK**: org.freedesktop.Sdk 23.08
- **Python Version**: 3.12 (from runtime)
- **Qt Version**: 6.6+ (from KDE extensions)
- **Size**: ~100-200MB total (including runtime dependencies)

### Build Process

1. **Manifest Generation**: Nix creates the Flatpak manifest with proper dependencies
2. **Runtime Setup**: Downloads Freedesktop runtime and SDK
3. **Dependency Resolution**: Installs Python packages and Qt6 components
4. **Application Build**: Compiles and installs wemod-launcher
5. **Sandbox Configuration**: Sets up permissions and finish-args
6. **Desktop Integration**: Installs .desktop files and icons

## Benefits of Flatpak

1. **Sandboxed Security**: Isolated from system for security
2. **Consistent Runtime**: Same environment across all distributions
3. **Steam Integration**: Excellent compatibility with Steam and gaming
4. **Automatic Updates**: Can be updated through package managers
5. **Desktop Integration**: Proper integration with desktop environments

## Troubleshooting

### Build Issues

If flatpak-builder fails:

```bash
# Clean previous builds
rm -rf build-dir .flatpak-builder

# Check for required runtimes
flatpak list --runtime

# Install missing runtimes
flatpak install flathub org.freedesktop.Platform//23.08
flatpak install flathub org.freedesktop.Sdk//23.08

# Rebuild with verbose output
flatpak-builder build-dir manifest.json --force-clean --verbose
```

### Runtime Issues

If the application won't start:

```bash
# Check Flatpak installation
flatpak list --app | grep WemodLauncher

# Run with debug output
flatpak run --verbose org.deckcheatz.WemodLauncher

# Check permissions
flatpak info --show-permissions org.deckcheatz.WemodLauncher
```

### Steam Deck Specific

For Steam Deck issues:

```bash
# Install in user mode (not system)
flatpak-builder build-dir manifest.json --install --user --force-clean

# Check if visible in game mode
ls ~/.local/share/flatpak/exports/bin/

# Ensure desktop integration
flatpak run --command=update-desktop-database org.deckcheatz.WemodLauncher
```

### Permission Issues

If the app can't access Steam or games:

```bash
# Grant additional filesystem access
flatpak override org.deckcheatz.WemodLauncher --user --filesystem=home

# Check current permissions
flatpak info --show-permissions org.deckcheatz.WemodLauncher

# Reset permissions to default
flatpak override --user --reset org.deckcheatz.WemodLauncher
```

## Advanced Usage

### Custom Permissions

To add additional permissions:

```bash
# Allow access to additional directories
flatpak override org.deckcheatz.WemodLauncher --user --filesystem=/path/to/games

# Enable additional device access
flatpak override org.deckcheatz.WemodLauncher --user --device=all

# Allow system bus access (if needed)
flatpak override org.deckcheatz.WemodLauncher --user --system-talk-name=org.freedesktop.NetworkManager
```

### Development Mode

For development and testing:

```bash
# Build without installing
flatpak-builder build-dir manifest.json --force-clean

# Run from build directory
flatpak-builder --run build-dir manifest.json wemod-launcher

# Shell into the sandbox
flatpak-builder --run build-dir manifest.json bash
```

### Creating Repositories

To create a Flatpak repository for distribution:

```bash
# Create a repository
ostree init --mode=archive-z2 --repo=repo

# Build and export to repository
flatpak-builder --repo=repo build-dir manifest.json --force-clean

# Install from local repository
flatpak remote-add --user local-repo repo
flatpak install local-repo org.deckcheatz.WemodLauncher
```

## Distribution

### Flathub Submission

To submit to Flathub:

1. Fork the [Flathub repository](https://github.com/flathub/flathub)
2. Add the manifest as `org.deckcheatz.WemodLauncher.json`
3. Submit a pull request
4. Follow Flathub review process

### Custom Repository

For private distribution:

```bash
# Create and serve a repository
ostree init --mode=archive-z2 --repo=wemod-repo
flatpak-builder --repo=wemod-repo build-dir manifest.json --force-clean

# Serve via HTTP
python3 -m http.server 8000 --directory wemod-repo

# Users can add the repository
flatpak remote-add wemod-launcher http://your-server:8000/
```

## Related Documentation

- **[[Build-Guide-AppImage]]**: AppImage building via Nix
- **[[Build-Guide-Nix]]**: Direct Nix package building  
- **[[Build-Guide-PDM]]**: Development building via PDM
- **[[Steam-Flatpak-Usage]]**: Steam integration with Flatpaks
