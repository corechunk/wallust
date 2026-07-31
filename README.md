<div align="center">

# 🌈 corechunk / wallust
### *A High-Performance Wallust Template & Installer*

---

[![Version](https://img.shields.io/badge/version-1.0.0.0-blue?style=for-the-badge&logo=gitbook&logoColor=white)](https://github.com/corechunk/wallust)
[![Shell](https://img.shields.io/badge/shell-bash-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)](https://www.gnu.org/software/bash/)
[![Linux](https://img.shields.io/badge/platform-linux-lightgrey?style=for-the-badge&logo=linux&logoColor=white)](https://www.kernel.org/)
[![Template](https://img.shields.io/badge/template-dotfile-A371F7?style=for-the-badge&logo=github)](https://github.com/corechunk/wallust)
[![License](https://img.shields.io/badge/license-MIT-red?style=for-the-badge)](https://github.com/corechunk/wallust)

[📦 Installation](#-installation) • [🚀 Usage](#-usage) • [🛠️ Features](#-features) • [📂 Structure](#-project-structure)

---

</div>

## 📖 Overview

Welcome to the **corechunk** wallust configuration. This repository provides a modular setup for `wallust`, allowing you to dynamically generate color schemes from your wallpapers and apply them to various system components, including Quickshell.

---

## 🛠️ Features

- **🚀 Smart Installer**: A feature-rich bash script that automates the deployment of your wallust configuration and templates.
- **🔄 Version Control**: Intelligent version comparison to track updates to your color schemes and templates.
- **💾 Automatic Backups**: Safely backups your existing `~/.config/wallust` before applying new changes.
- **🎨 Subfolder Templates**: Organizes templates into logical subfolders (e.g., `templates/quickshell/`) for better maintainability.
- **🛡️ Quickshell Integration**: Includes a specialized `Colors.qml` template to sync your UI colors with your wallpaper.

---

## 📂 Project Structure

A clean and organized layout for easy navigation:

```bash
.
├── .version                    # Current version of the config
├── installer_wallust_dots.sh   # The core management script
├── wallust.toml                # Main wallust configuration
├── templates/                  # Template directory
│   └── quickshell/             # Quickshell-specific templates
│       └── Colors.qml          # Dynamic QML color container
└── README.md                   # This documentation
```

---

## 📦 Installation

To get started, clone the repository and run the installer:

```bash
git clone https://github.com/corechunk/wallust.git
cd wallust
chmod +x installer_wallust_dots.sh
./installer_wallust_dots.sh
```

### 🔨 Interactive Menu
- `0` - Install `wallust` (if not already present).
- `1` - Install configuration (with update status).
- `2` - Backup existing configuration.
- `3` - Restore from a previous backup.
- `x` - Exit.

---

## 🚀 Usage

For automation or silent deployments, the script supports several flags:

| Command | Description |
| :--- | :--- |
| `./installer_wallust_dots.sh backup+install+app` | Full setup: Install app, backup old config, install new one. |
| `./installer_wallust_dots.sh backup+install` | Backup existing config and install new configuration. |
| `./installer_wallust_dots.sh installForce` | Overwrite current config without backup. |
| `./installer_wallust_dots.sh backup` | Manually trigger a backup. |
| `./installer_wallust_dots.sh restore` | Restore from the latest backup. |

### 🖼️ Applying a Wallpaper
To generate colors from a wallpaper:
```bash
wallust run /path/to/your/wallpaper.jpg
```

---

## 📐 Versioning System

The installer uses a sophisticated left-to-right traversal algorithm to compare versions:
`[Major].[Minor].[Patch].[Hotfix]` (e.g., v1.0.0.0)

---

<div align="center">

### 🖌️ color follows form
Built with ❤️ by [netchunk](https://github.com/netchunk)

[Back to Top](#-corechunk--wallust)

</div>

<!--
Alternative footer vibes:
- ⚡ sync the shades
- 🖌️ painted by wallpapers
-->

