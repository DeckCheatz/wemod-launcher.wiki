# PDM Build Guide

This guide covers building WeMod Launcher using PDM (Python Dependency Manager) for development and local testing. PDM provides modern Python project management with PEP 621 support.

## Overview

PDM is the recommended tool for development workflows. It provides virtual environment management, dependency resolution, and build automation while following modern Python packaging standards (PEP 621).

## Prerequisites

- **Python 3.12+** installed on your system
- **PDM** installed (`pip install pdm` or via system package manager)
- **Qt6** development libraries (for PyQt6)
- **Git** for version control

## Quick Start

```bash
# Clone the repository
git clone https://github.com/DeckCheatz/wemod-launcher.git
cd wemod-launcher

# Install dependencies and create virtual environment
pdm install

# Run the application
pdm run wemod-launcher --version

# Or activate the environment and run directly
pdm shell
wemod-launcher --version
```

## PDM Configuration

The project uses `pyproject.toml` for configuration:

```toml
[project]
name = "wemod-launcher"
version = "1.503"
description = "Tool to launch WeMod with games on Steam Deck/Linux"
dependencies = [
    "PyQt6>=6.6.0",
    "requests>=2.31.0",
    "pyxdg>=0.28",
    "click>=8.1.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.4.0",
    "black>=23.0.0",
    "flake8>=6.0.0",
    "mypy>=1.5.0",
]
build = [
    "setuptools>=68.0.0",
    "pyinstaller>=5.13.0",
]
```

## Installation Methods

### Method 1: Development Install

```bash
# Install in development mode (editable)
pdm install

# Install with optional dependencies
pdm install -G dev
pdm install -G build
pdm install -G all  # All optional groups
```

### Method 2: Production Install

```bash
# Install for production use
pdm install --prod

# Install specific groups
pdm install --group main,qt
```

### Method 3: From Source

```bash
# Build wheel package
pdm build

# Install the built wheel
pip install dist/wemod_launcher-*.whl
```

## Development Workflow

### Environment Setup

```bash
# Create and activate virtual environment
pdm install
pdm shell

# Check environment info
pdm info
pdm list

# Show dependency tree
pdm list --tree
```

### Running the Application

```bash
# Run via PDM script
pdm run wemod-launcher

# Run with arguments
pdm run wemod-launcher --debug --version

# Run Python module directly
pdm run python -m wemod_launcher.cli

# Activate shell and run
pdm shell
wemod-launcher --help
```

### Code Quality Tools

```bash
# Run code formatter
pdm run black src/ tests/

# Run linter
pdm run flake8 src/ tests/

# Run type checker
pdm run mypy src/

# Run tests
pdm run pytest tests/

# Run all quality checks
pdm run black src/ && pdm run flake8 src/ && pdm run mypy src/ && pdm run pytest
```

## Build and Package

### Wheel Building

```bash
# Build distribution packages
pdm build

# Build only wheel
pdm build --wheel

# Build only source distribution
pdm build --sdist

# Check built packages
ls -la dist/
```

### PyInstaller Executable

```bash
# Install build dependencies
pdm install -G build

# Build executable with PyInstaller
pdm run pyinstaller wemod-launcher.spec

# Run the built executable
./dist/wemod-launcher/wemod-launcher --version
```

### Installation Testing

```bash
# Test installation in clean environment
python -m venv test-env
source test-env/bin/activate
pip install dist/wemod_launcher-*.whl
wemod-launcher --version
deactivate
rm -rf test-env
```

## Configuration

### PDM Scripts

The project defines these PDM scripts in `pyproject.toml`:

```toml
[tool.pdm.scripts]
wemod-launcher = "wemod_launcher.cli:main"
test = "pytest tests/"
lint = "flake8 src/ tests/"
format = "black src/ tests/"
typecheck = "mypy src/"
build-exe = "pyinstaller wemod-launcher.spec"
```

Usage:

```bash
pdm run wemod-launcher    # Run the application
pdm run test             # Run tests
pdm run lint             # Run linter
pdm run format           # Format code
pdm run typecheck        # Type checking
pdm run build-exe        # Build executable
```

### Environment Variables

PDM respects these environment variables:

- `PDM_PYTHON`: Python interpreter to use
- `PDM_VENV_IN_PROJECT`: Create .venv in project directory
- `PDM_IGNORE_SAVED_PYTHON`: Ignore saved Python interpreter

```bash
# Use specific Python version
PDM_PYTHON=/usr/bin/python3.12 pdm install

# Create .venv in project directory
PDM_VENV_IN_PROJECT=true pdm install
```

## Dependencies Management

### Adding Dependencies

```bash
# Add runtime dependency
pdm add requests

# Add development dependency
pdm add -dG dev pytest

# Add build dependency
pdm add -dG build setuptools

# Add with version constraints
pdm add "PyQt6>=6.6.0,<7.0"
```

### Updating Dependencies

```bash
# Update all dependencies
pdm update

# Update specific package
pdm update requests

# Update development dependencies
pdm update -G dev

# Show outdated packages
pdm outdated
```

### Removing Dependencies

```bash
# Remove dependency
pdm remove requests

# Remove development dependency
pdm remove -dG dev pytest

# Remove and update lock file
pdm remove requests && pdm lock
```

## Virtual Environment Management

### Environment Information

```bash
# Show current environment info
pdm info

# Show environment location
pdm info --env

# List installed packages
pdm list

# Show dependency tree
pdm list --tree
```

### Environment Operations

```bash
# Create new environment
pdm install

# Remove environment
pdm venv remove

# Recreate environment
pdm venv remove && pdm install

# Activate shell
pdm shell

# Run command in environment
pdm run python --version
```

## Cross-Platform Notes

### Linux (Recommended)

```bash
# Install system Qt6 development packages
# Ubuntu/Debian:
sudo apt install qt6-base-dev qt6-wayland-dev

# Fedora:
sudo dnf install qt6-qtbase-devel qt6-qtwayland-devel

# Arch:
sudo pacman -S qt6-base qt6-wayland
```

### macOS

```bash
# Install Qt6 via Homebrew
brew install qt6

# Set environment variables
export PATH="/opt/homebrew/opt/qt6/bin:$PATH"
export PKG_CONFIG_PATH="/opt/homebrew/opt/qt6/lib/pkgconfig:$PKG_CONFIG_PATH"
```

### Windows

```bash
# Install Qt6 via chocolatey or direct download
# PyQt6 wheels should work out of the box

# For development
choco install qt6
```

## Testing

### Running Tests

```bash
# Run all tests
pdm run pytest

# Run with coverage
pdm run pytest --cov=wemod_launcher

# Run specific test file
pdm run pytest tests/test_cli.py

# Run with verbose output
pdm run pytest -v
```

### Test Configuration

Tests are configured in `pyproject.toml`:

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
python_files = ["test_*.py"]
python_classes = ["Test*"]
python_functions = ["test_*"]
addopts = [
    "--strict-markers",
    "--strict-config",
    "--disable-warnings",
]
```

### Test Structure

```
tests/
├── __init__.py
├── test_cli.py          # CLI functionality tests
├── test_core.py         # Core logic tests
├── test_gui.py          # GUI tests (if applicable)
└── conftest.py          # Test configuration and fixtures
```

## Troubleshooting

### Installation Issues

If PDM installation fails:

```bash
# Clear PDM cache
pdm cache clear

# Reinstall dependencies
rm -rf .venv pdm.lock
pdm install

# Check Python compatibility
pdm info --python

# Use specific Python version
pdm use /usr/bin/python3.12
```

### Qt6 Issues

For PyQt6 installation problems:

```bash
# Install system Qt6 development packages first
# Then reinstall PyQt6
pdm remove PyQt6
pdm add PyQt6

# Check Qt installation
pdm run python -c "import PyQt6.QtCore; print(PyQt6.QtCore.PYQT_VERSION_STR)"
```

### Virtual Environment Issues

If virtual environment is corrupted:

```bash
# Remove and recreate environment
pdm venv remove
pdm install

# Or manually remove
rm -rf .venv
pdm install
```

### Build Issues

If PyInstaller build fails:

```bash
# Clean build artifacts
rm -rf build/ dist/

# Rebuild with verbose output
pdm run pyinstaller wemod-launcher.spec --clean --verbose

# Check for missing modules
pdm run pyinstaller --collect-all wemod_launcher wemod-launcher.spec
```

## IDE Integration

### VS Code

Install the Python extension and configure:

```json
// .vscode/settings.json
{
    "python.defaultInterpreterPath": ".venv/bin/python",
    "python.terminal.activateEnvironment": true,
    "python.linting.enabled": true,
    "python.linting.flake8Enabled": true,
    "python.formatting.provider": "black"
}
```

### PyCharm

1. File > Settings > Project > Python Interpreter
2. Add Interpreter > Existing Environment
3. Select `.venv/bin/python`

## Performance Tips

### Faster Installs

```bash
# Use faster dependency resolver
export PDM_USE_VENV=1

# Parallel installation
pdm install --no-lock

# Use local cache
pdm config cache_dir /path/to/cache
```

### Lock File Management

```bash
# Generate lock file
pdm lock

# Install from lock file only
pdm sync

# Update lock file
pdm lock --update

# Check lock file consistency
pdm lock --check
```

## Related Documentation

- **[[Build-Guide-Nix]]**: Nix package building (most reliable)
- **[[Build-Guide-AppImage]]**: AppImage building via Nix
- **[[Build-Guide-Flatpak]]**: Flatpak building via Nix
- **[[Dev-documentation]]**: Development and architecture overview
