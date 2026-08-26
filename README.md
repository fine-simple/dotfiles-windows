# Windows Dotfiles (chezmoi)

This repository contains my personal Windows dotfiles managed with [chezmoi](https://www.chezmoi.io/).

## Setting Up a New Windows Machine

Open **PowerShell** and install chezmoi via winget:

```powershell
winget install twpayne.chezmoi
winget install Git.Git
$env:Path = [System.Environment]::GetEnvironmentVariable("Path", "Machine") + ";" + [System.Environment]::GetEnvironmentVariable("Path", "User")
chezmoi init https://github.com/fine-simple/dotfiles-windows.git
chezmoi apply
```

## Day-to-Day Usage

| Task                          | Command               |
| ----------------------------- | --------------------- |
| Pull latest changes and apply | `chezmoi update`      |
| Edit a managed file           | `chezmoi edit <file>` |
| Add a new file to be managed  | `chezmoi add <file>`  |
| See pending changes           | `chezmoi diff`        |
| Open the source directory     | `chezmoi cd`          |

## What's Managed

| Path                                                      | Description                          |
| --------------------------------------------------------- | ------------------------------------ |
| `~/.wslconfig`                                            | WSL2 configuration                   |
| `~/Documents/PowerShell/Microsoft.PowerShell_profile.ps1` | PowerShell profile                   |
| `~/.config/yasb/`                                         | YASB status bar config               |
| `~/.glzr/glazewm/`                                        | GlazeWM tiling window manager config |
