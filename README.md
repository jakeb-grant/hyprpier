# hyprpier

> **No longer maintained.** This is the final release and the repository is archived.
> Forks are welcome.
>
> I now do this in [Strand](https://strand.jacobgrant.dev): [monitors.strand](https://github.com/jakeb-grant/dotfiles/blob/main/dot_config/strand/monitors.strand). It is a personal config to copy from, not a packaged replacement.

Hyprland monitor profile manager with Thunderbolt dock detection.

[![AUR](https://img.shields.io/aur/version/hyprpier-git?label=AUR&logo=archlinux)](https://aur.archlinux.org/packages/hyprpier-git)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Hyprland doesn't know what a dock is. Plug in a Thunderbolt dock and your monitors light up, but workspaces scatter, scales reset, and your carefully arranged layout is gone. Hyprpier saves monitor profiles, detects your dock by UUID, and switches everything back automatically — including workspace assignments and lid behavior.

## Features

- **Monitor Profiles** - Save and restore complete monitor configurations (resolution, refresh rate, position, scale, transform)
- **Dock Detection** - Automatically detect Thunderbolt docks by UUID
- **Auto-Switching** - Switch profiles automatically when docking/undocking
- **TUI Manager** - Interactive terminal UI for managing profiles
- **Workspace Assignment** - Configure which workspaces belong to which monitors
- **Lid Switch** - Configure laptop lid behavior per profile

## Installation

### AUR (recommended)

```bash
yay -S hyprpier-git
```

### Prebuilt binary

Download from [GitHub Releases](https://github.com/jakeb-grant/hyprpier/releases):

```bash
tar -xzf hyprpier-v*.tar.gz
sudo mv hyprpier /usr/local/bin/
```

### From source

```bash
git clone https://github.com/jakeb-grant/hyprpier.git
cd hyprpier
cargo build --release
sudo cp target/release/hyprpier /usr/local/bin/
```

## Quick Start

```bash
# Launch the TUI manager
hyprpier mgr

# Or use CLI commands
hyprpier list              # List all profiles
hyprpier current           # Show active profile
hyprpier apply <profile>   # Apply a profile
```

## CLI Commands

| Command | Description |
|---------|-------------|
| `hyprpier mgr` | Launch TUI manager |
| `hyprpier apply <name>` | Apply a profile by name |
| `hyprpier apply --auto` | Auto-detect dock and apply linked profile |
| `hyprpier apply --no-runtime` | Generate config only, don't apply via hyprctl |
| `hyprpier list` | List all profiles |
| `hyprpier current` | Show currently active profile |
| `hyprpier thunderbolt --list` | List Thunderbolt devices |
| `hyprpier thunderbolt --status` | Show Thunderbolt security mode |
| `hyprpier setup` | Install udev rules for auto-switching |
| `hyprpier setup --uninstall` | Remove udev rules |
| `hyprpier setup --resume` | Install resume fix service (resets Thunderbolt and USB on wake) |
| `hyprpier setup --resume --uninstall` | Remove resume fix service |
| `hyprpier daemon` | Start the background daemon |

## TUI Keybindings

### Profile List
| Key | Action |
|-----|--------|
| `n` | New profile |
| `e` / `Enter` | Edit profile |
| `d` | Delete profile |
| `a` | Apply profile |
| `u` | Set as undocked fallback |
| `t` | Thunderbolt manager |
| `j/k` | Navigate |
| `q` | Quit |

### Profile Editor
| Key | Action |
|-----|--------|
| `d` | Detect current monitors |
| `a` | Arrange monitors |
| `l` | Link/unlink dock |
| `s` | Save profile |
| `Tab` | Next field |
| `Esc` | Back |

### Monitor Arrangement
| Key | Action |
|-----|--------|
| `h/l` | Move monitor left/right |
| `d` | Toggle monitor enabled |
| `x` | Remove monitor |
| `0-9` | Assign workspace |
| `s` | Save changes |
| `Esc` | Cancel |

### Thunderbolt Manager
| Key | Action |
|-----|--------|
| `x` | Unlink dock |
| `s` | Toggle auto-switch setup |
| `r` | Toggle resume fix service |
| `Tab` | Switch sections |

## Auto-Switching Setup

To enable automatic profile switching when docking/undocking:

```bash
# Install udev rules (requires sudo)
sudo hyprpier setup
```

Alternatively, press `s` in the Thunderbolt Manager (TUI) to toggle auto-switch setup.

**Note:** The udev rule stores the absolute path to the binary. If you move or rebuild hyprpier, re-run `sudo hyprpier setup` to update the path.

Then start the daemon using one of the methods below.

### Hyprland (Recommended)

Add to `~/.config/hypr/hyprland.conf`:

```bash
exec-once = hyprpier daemon
```

The daemon starts with Hyprland and stops when the session ends.

### Systemd (Alternative)

For non-Hyprland setups or if you prefer systemd management:

Create `~/.config/systemd/user/hyprpier.service`:

```ini
[Unit]
Description=Hyprpier Monitor Profile Daemon
PartOf=graphical-session.target

[Service]
Type=simple
ExecStart=%h/.local/bin/hyprpier daemon
Restart=on-failure

[Install]
WantedBy=graphical-session.target
```

Then:

```bash
systemctl --user enable --now hyprpier
```

## Configuration

Profiles are stored in `~/.config/hyprpier/`:

```
~/.config/hyprpier/
├── .metadata.json      # Active profile, dock links, undocked profile
├── laptop.json         # Profile files
├── docked.json
└── ...
```

Hyprland config is written to `~/.config/hypr/monitors.lua` (Hyprland 0.55+ Lua format). Require it from your main `hyprland.lua`:

```lua
-- hyprland.lua
pcall(require, "monitors")
```

`pcall` keeps the config loading cleanly if hyprpier hasn't generated a profile yet.

## How It Works

1. **Profile Creation** - Detect current monitors via `hyprctl`, save their configuration
2. **Dock Linking** - Associate a profile with a Thunderbolt dock's UUID
3. **Auto-Detection** - When dock connects, daemon detects it via udev and applies the linked profile
4. **Fallback** - When no dock is detected, applies the "undocked" profile if set

Monitor descriptions (hardware names) are stored to handle port name changes across reconnections.

**Note:** Currently only one dock at a time is supported. If multiple docks are connected, the first one with a linked profile is used.

## Security Considerations

**Thunderbolt Auto-Authorization:** When you run `hyprpier setup`, it installs udev rules that automatically authorize ALL Thunderbolt devices on connection. This bypasses Thunderbolt security to enable seamless dock detection.

This is convenient for personal use but has security implications:
- Any Thunderbolt device plugged in is automatically trusted
- Potential for DMA attacks in high-security environments

If you require Thunderbolt security, do not use `hyprpier setup`. You can still use Hyprpier for manual profile management.

## Troubleshooting

**Dock or USB peripherals not working after resume from sleep:**

Some Thunderbolt controllers fail to wake from D3hot sleep state, and USB devices behind the dock (keyboards, mice, etc.) may fail to re-enumerate even when displays recover. Install the resume fix service for automatic recovery:

```bash
sudo hyprpier setup --resume
```

Or press `r` in the Thunderbolt Manager (TUI). This installs a systemd service that:
1. Resets the Thunderbolt PCI controller on wake
2. Rescans the PCI bus to re-enumerate downstream devices
3. Rebinds xHCI (USB) host controllers behind the Thunderbolt bridge to recover USB peripherals

Only USB controllers downstream of the Thunderbolt bridge are affected — built-in laptop USB ports are untouched.

The udev rules also include reactive fixes (PCI rescan, force power via WMI) but these only work if the controller can generate events. The resume service is more reliable.

If you still have issues, try manually rescanning:
```bash
sudo sh -c 'echo 1 > /sys/bus/pci/rescan'
```

Then replug the dock. If this consistently fails, the controller may need a reboot to recover.

**Daemon not receiving events:**
```bash
# Check if daemon is running
pgrep -f "hyprpier daemon"

# Check udev rules are installed
cat /etc/udev/rules.d/99-hyprpier.rules

# Test manually
hyprpier notify
```

**Profile not applying:**
```bash
# Check Hyprland is running
hyprctl monitors

# Apply with verbose output
hyprpier apply --auto
```

**Multiple notifications on dock:**
- This is normal - udev fires multiple events
- The daemon debounces and only applies once
- Duplicate notifications are suppressed if profile is already active

## License

MIT
