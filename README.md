# PFG Radar Overlay

A **transparent, always-on-top** [Ore Radar Signatures](https://surveyor.peacefroggaming.com/radar/) window for Star Citizen — the game stays visible *through* the table while you fly.

## Download

**[⬇ Latest release](https://github.com/PeaceFrog71/radar-overlay-releases/releases/latest)** — pick the file for your system. Every file carries its version in the name, so you can always tell which build you have.

| System | File | Install |
|---|---|---|
| Windows 10 / 11 | `PFG-Radar-Overlay-Setup-<version>.exe` | One click, no wizard. Unsigned: SmartScreen warns once — **More info → Run anyway**. |
| Fedora / openSUSE | `PFG-Radar-Overlay-<version>.rpm` | `sudo dnf install ./PFG-Radar-Overlay-*.rpm` |
| Ubuntu / Mint / Pop!_OS / Debian | `PFG-Radar-Overlay-<version>.deb` | `sudo apt install ./PFG-Radar-Overlay-*.deb` |

On Linux, install from a **terminal** with the commands above rather than double-clicking the file: a package-manager GUI can launch the app before the install has finished, and a half-installed app crashes on start. Other distros have no native package yet.

## Requirements

- Windows 10 / 11, or Linux with an X11 or XWayland session (Fedora / Ubuntu families)
- **Star Citizen in borderless windowed mode** (Options → Graphics → Window Mode). Exclusive fullscreen draws over every overlay — this is true of all SC overlay tools.

## Using it

| Control | What it does |
|---|---|
| Drag the gold **ORE RADAR SIGNATURES** title | Move the window |
| Any edge or corner | Resize |
| **⚙** (top right) | Font size (Small / Normal / Large) + Background slider — fully transparent ↔ solid |
| **✕** | Close |
| `Ctrl+Alt+R` | Toggle **click-through**: clicks pass to the game, the overlay never steals focus. Toggle back to interact. |
| `Ctrl+Alt+Q` | Quit from anywhere (works while click-through) |

The overlay shows the **live** hosted radar page — ore data and features update automatically; you only ever need a new installer when the window itself changes.

### Linux notes

- **KDE Plasma:** every Linux desktop keeps a *focused fullscreen* window above everything else, and Wine reports a borderless game as fullscreen, so the overlay would vanish the moment you click into the game. On first launch the overlay asks *"Keep the overlay above the game?"* — choose **Add rule** and it writes one KWin window rule, reloads KWin and restarts itself. Add or remove the rule later from the ⚙ panel, or under System Settings → Window Management → Window Rules.
- **GNOME:** there are no window rules — run the game in **Windowed** mode and maximise it.
- `Ctrl+Alt+R` back to interactive also brings the overlay to the front so the game releases the cursor. If a hotkey does nothing, your desktop or another app owns that combo — launch from a terminal to see the warning.
- Launching from a terminal? `pfg-radar-overlay` relaunches itself once as an X11 window; that's expected.

## About

Made by [PeaceFrog Gaming](https://www.peacefroggaming.com). The radar tool also runs in any browser at [surveyor.peacefroggaming.com/radar](https://surveyor.peacefroggaming.com/radar/) — this app adds the transparency and always-on-top that browsers can't do. This repository hosts release binaries only.
