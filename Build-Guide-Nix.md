# Nix Build Guide

This guide covers building WeMod Launcher directly as a Nix package. This provides the most flexible and reproducible build environment for development and system integration.

## Overview

The Nix build creates a native package that integrates with the Nix package manager and can be installed system-wide or used in development environments. It's the foundation for all other packaging methods (AppImage, Flatpak).

## Prerequisites

- **Nix** with flakes enabled
- **Linux x86_64** system
- Basic familiarity with Nix concepts

## Quick Start

```bash
# Clone the repository
git clone https://github.com/DeckCheatz/wemod-launcher.git
cd wemod-launcher

# Build the package
nix build --option builders ''

# Run directly
./result/bin/wemod-launcher --version

# Or install to your profile
nix profile install .
```

## Available Packages

The flake provides several package variants:

### Production Package

```bash
# Standard release build
nix build .#wemod-launcher --option builders ''
nix run .#wemod-launcher --option builders ''
```

### Development Package

```bash
# Development build with extra tools
nix build .#wemod-launcher-dev --option builders ''
nix run .#wemod-launcher-dev --option builders ''
```

### Build Environment

```bash
# Development environment with all tools
nix run .#build-env --option builders ''
```

## Package Structure

### Dependencies

The Nix package includes:

- **Python 3.12**: Modern Python runtime
- **PyQt6**: Qt6 bindings for GUI
- **Core Libraries**: requests, pyxdg, click for functionality
- **Development Tools**: pytest, black, flake8, mypy (dev variant)
- **Build Tools**: setuptools, pyinstaller for packaging

### Environment Setup

The package automatically configures:

- **Qt Plugin Paths**: Proper Qt6 plugin discovery
- **Library Paths**: LD_LIBRARY_PATH for Qt6 libraries
- **Python Paths**: PYTHONPATH for package imports
- **Wrapper Scripts**: Environment setup for execution

## Build Methods

### Method 1: Direct Build

```bash
# Build and create result symlink
nix build --option builders ''

# Run the built application
./result/bin/wemod-launcher

# Check the build outputs
ls -la result/
```

### Method 2: Development Shell

```bash
# Enter development environment
nix develop --option builders ''

# Build manually
python -m build
pip install dist/*.whl

# Run from source
python -m wemod_launcher.cli
```

### Method 3: Profile Installation

```bash
# Install to user profile
nix profile install . --option builders ''

# Run from anywhere
wemod-launcher --version

# List installed packages
nix profile list

# Remove from profile
nix profile remove wemod-launcher
```

## Configuration

### Build Options

The Nix package supports these customizations:

```nix
# Custom package with specific Python version
nix build .#wemod-launcher --override-input nixpkgs github:NixOS/nixpkgs/python311

# Build with specific Qt version
nix build --option builders '' --arg qtVersion "6.5"

# Development build with all tools
nix build .#wemod-launcher-dev --option builders ''
```

### Environment Variables

The package respects these variables:

- `QT_QPA_PLATFORM`: Qt platform backend (xcb, wayland)
- `QT_SCALE_FACTOR`: UI scaling factor
- `PYTHONPATH`: Additional Python module paths
- `DEBUG`: Enable debug output

## Usage

### Direct Execution

```bash
# Run with default settings
./result/bin/wemod-launcher

# Run with specific arguments
./result/bin/wemod-launcher --debug --version

# Run GUI mode
./result/bin/wemod-launcher --gui
```

### System Integration

```bash
# Install system-wide (NixOS)
# Add to configuration.nix:
environment.systemPackages = [
  (pkgs.callPackage ./. {})
];

# Install in user environment
nix-env -f . -iA wemod-launcher

# Create a shell with the package
nix-shell -p '(callPackage ./. {})'
```

### Development Workflow

```bash
# Enter development shell
nix develop --option builders ''

# Make changes to source code
# edit src/wemod_launcher/...

# Test changes
python -m wemod_launcher.cli --version

# Run tests
pytest tests/

# Build and test package
nix build --option builders ''
./result/bin/wemod-launcher --version
```

## Technical Details

### Build Process

1. **Source Preparation**: Copies source code to Nix store
2. **Dependency Resolution**: Downloads and builds all Python dependencies
3. **Python Package Build**: Uses setuptools/build to create wheel
4. **Installation**: Installs wheel to package output
5. **Wrapper Creation**: Creates wrapper scripts with proper environment
6. **Qt Integration**: Sets up Qt6 plugin and library paths

### Package Metadata

```nix
{
  pname = "wemod-launcher";
  version = "1.503";
  description = "Tool to launch WeMod with games on Steam Deck/Linux";
  homepage = "https://github.com/DeckCheatz/wemod-launcher";
  license = lib.licenses.mit;
  maintainers = [ lib.maintainers.shymega ];
  platforms = lib.platforms.linux;
}
```

### Dependencies

Core runtime dependencies:

- `python312`
- `python312Packages.pyqt6`
- `python312Packages.requests`
- `python312Packages.pyxdg`
- `python312Packages.click`
- `qt6.qtbase`
- `qt6.qtwayland`

Build-time dependencies:

- `python312Packages.setuptools`
- `python312Packages.build`
- `python312Packages.pyinstaller`

## Benefits of Nix Build

1. **Reproducible**: Identical builds across different machines
2. **Declarative**: All dependencies explicitly specified
3. **Isolated**: No interference with system packages
4. **Rollback**: Easy to revert to previous versions
5. **Multi-Version**: Can have multiple versions simultaneously
6. **Cross-Platform**: Works on any Linux with Nix

## Integration Examples

### NixOS System Configuration

```nix
# /etc/nixos/configuration.nix
{ config, pkgs, ... }:

{
  environment.systemPackages = [
    (pkgs.callPackage /path/to/wemod-launcher {})
  ];
  
  # Optional: Enable for all users
  programs.wemod-launcher.enable = true;
}
```

### Home Manager Configuration

```nix
# ~/.config/nixpkgs/home.nix
{ config, pkgs, ... }:

{
  home.packages = [
    (pkgs.callPackage /path/to/wemod-launcher {})
  ];
  
  # Optional: Desktop integration
  xdg.desktopEntries.wemod-launcher = {
    name = "WeMod Launcher";
    exec = "wemod-launcher";
    icon = "wemod-launcher";
    categories = [ "Game" "Utility" ];
  };
}
```

### Development Overlay

```nix
# overlays/wemod-launcher.nix
final: prev: {
  wemod-launcher = prev.callPackage ./wemod-launcher.nix {};
  wemod-launcher-dev = prev.callPackage ./wemod-launcher.nix {
    withDevTools = true;
  };
}
```

## Troubleshooting

### Build Issues

If the Nix build fails:

```bash
# Clean build artifacts
nix store gc

# Build with verbose output
nix build --option builders '' --verbose

# Check for dependency issues
nix flake check --option builders ''

# Update flake inputs
nix flake update
```

### Runtime Issues

If the built application won't start:

```bash
# Check the wrapper script
cat result/bin/wemod-launcher

# Run with debug output
DEBUG=1 ./result/bin/wemod-launcher

# Check Qt plugin paths
QT_DEBUG_PLUGINS=1 ./result/bin/wemod-launcher

# Verify dependencies
ldd result/bin/.wemod-launcher-wrapped
```

### Qt6 Issues

For Qt-related problems:

```bash
# Set Qt platform explicitly
QT_QPA_PLATFORM=xcb ./result/bin/wemod-launcher

# For Wayland
QT_QPA_PLATFORM=wayland ./result/bin/wemod-launcher

# Check Qt installation
nix-shell -p qt6.qtbase --run "qmake -query"
```

### Python Issues

For Python-related problems:

```bash
# Check Python path
PYTHONPATH=$(pwd)/src ./result/bin/wemod-launcher

# Verify imports
python -c "import wemod_launcher; print(wemod_launcher.__file__)"

# Check installed packages
nix-shell -p python312 --run "python -m pip list"
```

## Advanced Usage

### Custom Builds

Create custom variants:

```nix
# custom-wemod-launcher.nix
{ pkgs, withCustomFeature ? false }:

pkgs.callPackage ./. {
  # Custom build options
  propagatedBuildInputs = pkgs.python312Packages.callPackage ./requirements.nix {};
  
  # Custom phases
  postInstall = ''
    # Additional installation steps
  '';
}
```

### Cross-Compilation

For different architectures:

```bash
# Build for ARM64 (if supported)
nix build .#wemod-launcher --system aarch64-linux

# Check available systems
nix flake show --json | jq '.packages'
```

### Caching and Substituters

For faster builds:

```bash
# Use binary cache
nix build --option substituters "https://cache.nixos.org https://nix-community.cachix.org"

# Build your own cache
nix copy ./result --to ssh://cache-server
```

## Related Documentation

- **[[Build-Guide-AppImage]]**: AppImage building via Nix
- **[[Build-Guide-Flatpak]]**: Flatpak building via Nix
- **[[Build-Guide-PDM]]**: Development building via PDM
- **[[Dev-documentation]]**: Development and architecture overview
