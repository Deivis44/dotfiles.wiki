# Dotfiles - Personalized Configurations

Welcome to the documentation for my dotfiles repository. This project contains personalized configurations for various development tools and desktop environments on Linux. It is designed to be modular, user-friendly, and adaptable to different setups.

## 🚀 Quick Start

### Full Installation

Follow these steps to set up the entire system automatically:

```bash
git clone --branch main https://github.com/Deivis44/dotfiles.git ~/dotfiles
cd ~/dotfiles
chmod +x Scripts/full_installer_v2.sh
./Scripts/full_installer_v2.sh
```

### Symbolic Links Only

If you only need to set up symbolic links for the dotfiles:

```bash
chmod +x Scripts/stow-links.sh
./Scripts/stow-links.sh
```

## 📁 Project Structure

The repository is organized as follows:

- **[Config/](Structure.md#config)**: Configurations for specific tools like `git`, `nvim`, `tmux`, etc.
- **[Resources/](Structure.md#resources)**: Visual resources such as fonts, wallpapers, and screenshots.
- **[Scripts/](Structure.md#scripts)**: Scripts for installation, configuration, and dotfile management.
- **[Workflow/](Structure.md#workflow)**: Backups and additional configurations for workflows.

## 🔧 Prerequisites

Before using this repository, ensure you have the following:

- **Bash 4+**: Required for associative arrays.
- **Git**: To clone the repository.
- **Linux Environment**: Tested on Arch Linux but adaptable to other distributions.
- **Permissions**: Read access to `~/dotfiles/Config` and execution permissions for scripts.

## ✨ Features

This project offers:

- **Modular Configurations**: Easily adapt settings to your needs.
- **Cross-System Compatibility**: Maintain consistent configurations across multiple systems.
- **Interactive Scripts**: User-friendly scripts for managing symbolic links and installations.
- **Visual Customization**: Includes themes, wallpapers, and fonts for a personalized experience.

## 🛠️ Main Scripts

### [`stow-links.sh`](Scripts/stow-links.md)

This script manages symbolic links for dotfiles interactively. It is ideal for maintaining consistent configurations across different systems.

**Features:**
- ✅ Verify the status of existing links.
- 🔗 Interactive creation of symlinks.
- 🧪 Dry-run mode for testing without applying changes.
- 📊 Visual status with emojis for better understanding.

**Usage Example:**
```bash
./Scripts/stow-links.sh apply
```

### [`full_installer_v2.sh`](Scripts/full_installer.md)

This script automates the installation and configuration of the entire system, including packages, symbolic links, and additional scripts.

**Features:**
- 📦 Automatic installation of essential packages.
- 🔗 Symbolic link setup using `stow-links.sh`.
- ⚙️ Execution of custom scripts for advanced customization.

**Usage Example:**
```bash
./Scripts/full_installer_v2.sh
```

## 🖼️ Expanded Screenshots

| Window Manager | Terminal | Music Player |
|----------------|----------|--------------|
| ![WM](../Resources/Screenshots/2_windows.png) | ![Terminal](../Resources/Screenshots/3_editor.png) | ![Music](../Resources/Screenshots/4_music.png) |

| File Manager | Browser | Lock Screen |
|--------------|---------|-------------|
| ![Files](../Resources/Screenshots/6_files.png) | ![Browser](../Resources/Screenshots/5_browser.png) | ![Lock](../Resources/Screenshots/7_hyprlock.png) |

## 📖 Documentation

Explore the complete documentation to better understand the project:

- **[Project Structure](Structure.md)**: Detailed description of folders and files.
- **[Usage Guide](Usage.md)**: Step-by-step instructions for using the scripts.
- **[Scripts](Scripts/)**: Specific documentation for each script.
- **[FAQ](FAQ.md)**: Frequently asked questions and troubleshooting.
- **[Contributing](Contributing.md)**: Guide for contributing to the project.

## 🎨 Included Configurations

This project includes optimized configurations for:

- **Shell**: Zsh with Starship prompt for a modern experience.
- **Editor**: Neovim with plugins and custom settings.
- **Terminal**: Kitty with themes and custom shortcuts.
- **Multiplexer**: Tmux with productivity-focused configurations.
- **Window Manager**: Hyprland (Wayland) for a minimalist graphical environment.
- **File Explorer**: Ranger with file preview.
- **PDF Viewer**: Zathura, minimalist and fast.

## 🛠️ Support

If you encounter issues or have questions, you can:

- **Check the [FAQ](FAQ.md)**: Find answers to common questions.
- **Open a GitHub Issue**: Report bugs or request features [here](https://github.com/Deivis44/dotfiles/issues).
- **Contact the Maintainer**: Reach out via the repository's contact information.

## 🤝 Contributing

Want to improve this project? Check out the [contribution guide](Contributing.md) to learn how to collaborate. All contributions are welcome, from reporting bugs to proposing new features.

## 📄 License

This project is licensed under the MIT License. See [LICENSE](../LICENSE) for more details.

---

**Note**: This documentation is designed to be compatible with GitHub Wiki. To migrate to Wiki, copy the content of these files to the corresponding pages in your repository's Wiki tab.
