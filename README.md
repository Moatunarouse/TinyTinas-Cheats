# TinyTinas‑Cheats

<div align="center">
 <a href="https://github.com/varnishscreenretort5/DSDD/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-65a30d?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-16a34a?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-d97706?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-0369a1?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-0891b2?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
</div>

*Your lightweight, open‑source companion for enhancing the gameplay experience in Tiny Tina’s Wonderlands.*

---

## ⚠️ Disclaimer

The purpose of this repository is to provide a **utility** that offers quality‑of‑life improvements and optional visual customisations for **Tiny Tina’s Wonderlands**. It does **not** modify the core game files, alter network traffic, or provide any form of unauthorized access to paid content.

- The software interacts only with data that the game already exposes to the operating system (e.g., configuration files, memory that is publicly readable, and standard input devices).
- Use is entirely at your own risk. The author assumes no responsibility for any unintended side‑effects, loss of progress, or account‑related issues that may arise from employing the utility.
- This tool is intended for **single‑player** sessions or for **co‑op** play where all participants have consented to its usage.

By cloning, building, or running TinyTinas‑Cheats you acknowledge that you have read and understood this disclaimer and agree to comply with the game’s End‑User License Agreement (EULA).

---

## ✨ Feature Overview

TinyTinas‑Cheats is designed to be **minimalistic**, **fast**, and **transparent**. Below is a non‑exhaustive list of the capabilities that the current release offers:

| Category | Feature | Description |
|----------|---------|-------------|
| **UI Enhancements** | HUD scaling | Dynamically adjust the size of on‑screen HUD elements without restarting the game. |
| | Custom crosshair | Choose from a set of pre‑designed crosshairs or import your own PNG image. |
| | Minimalist inventory overlay | Show a compact overlay with item counts, rarity colour‑coding, and quick‑drop hotkeys. |
| **Gameplay Tweaks** | Adjustable camera sensitivity | Fine‑tune mouse/joystick sensitivity on a per‑axis basis while the game is running. |
| | Auto‑reloader | Bind a key to instantly reload the currently equipped weapon, utility the standard animation delay. |
| | Sprint toggle | Turn sprint into a toggle instead of a hold‑action for players who prefer that style. |
| **Utility Functions** | Real‑time FPS counter | Display an unobtrusive FPS readout that can be moved to any screen corner. |
| | Frame‑step mode | Pause the world and advance a single frame with a hotkey – useful for capturing precise screenshots. |
| | Log exporter | Export the in‑game console log to a timestamped text file for easier debugging or sharing. |
| **Quality‑of‑Life** | Quick‑save shortcut | Bind a key to trigger the game's native quick‑save function, even when the UI is hidden. |
| | Auto‑accept quests | When a quest dialog appears, a single press can accept it without navigating the UI tree. |
| | Dynamic resolution switcher | Change resolution on‑the‑fly (supported resolutions listed below) without a full restart. |

All features are **optional** and can be toggled on or off via the built‑in configuration UI or a simple JSON file (`config.json`). The utility respects the user’s preferences and will never force a change without explicit consent.

---

## ⌨️ Hotkey Reference

The following table enumerates the default key bindings. They can be customised in `config.json` or through the in‑app settings menu.

| Action | Default Key | Description |
|--------|-------------|-------------|
| Toggle HUD scaling menu | **F1** | Opens a small overlay where you can increase or decrease HUD size. |
| Cycle crosshair style | **F2** | Switches to the next crosshair in the list. |
| Open minimalist inventory overlay | **F3** | Shows/hides the compact inventory window. |
| Adjust camera sensitivity (X‑axis) | **Ctrl + Mouse Wheel** | Scroll up/down while holding `Ctrl` to raise or lower sensitivity. |
| Adjust camera sensitivity (Y‑axis) | **Shift + Mouse Wheel** | Same as above but for vertical movement. |
| Instant reload | **R** | Performs an immediate reload, skipping the animation. |
| Sprint toggle | **CapsLock** | Enables/disables sprint as a toggle. |
| Show FPS counter | **Alt + F** | Toggles the FPS readout on the screen. |
| Frame‑step (single‑frame advance) | **Pause/Break** | Pauses the game; press again to advance one frame. |
| Export console log | **Ctrl + L** | Writes the current console output to `logs/YYYYMMDD_HHMMSS.txt`. |
| Quick‑save | **F5** | Triggers the built‑in quick‑save slot. |
| Auto‑accept quest | **Enter** (when dialog is active) | Accepts the highlighted quest without extra clicks. |
| Resolution switcher (next) | **Ctrl + Alt + Right Arrow** | Moves to the next supported resolution. |
| Resolution switcher (previous) | **Ctrl + Alt + Left Arrow** | Moves to the previous supported resolution. |

> **Tip:** If a hotkey conflicts with an existing in‑game binding, the utility will automatically detect the clash on startup and prompt you to choose an alternative key.

---

## 📦 Installation Guide

### 1. Prerequisites

| Requirement | Minimum Version | Why it matters |
|-------------|----------------|----------------|
| Operating System | Windows 10 (64‑bit) or later | The game and the utility rely on modern DirectX and Win32 APIs. |
| .NET Runtime | .NET 6.0 Runtime | The compiled binary targets .NET 6.0 LTS; the runtime can be installed via the official Microsoft website. |
| Visual C++ Redistributable | 2019 (x64) | Required for certain low‑level graphics hooks. |
| Game Installation | Steam or Epic Games version of Tiny Tina’s Wonderlands (latest patch) | The utility reads the game's process ID and memory layout; mismatched versions may cause incompatibility. |

### 2. Clone the Repository

```bash
git clone https://github.com/yourusername/TinyTinas-Cheats.git
cd TinyTinas-Cheats
```

### 3. Build the Project

The solution uses the **dotnet CLI**. Run the following command from the repository root:

```bash
dotnet build -c Release
```

The compiled executable (`TinyTinasCheats.exe`) will appear in `bin/Release/net6.0-windows/`.

### 4. Configure (Optional)

A default `config.json` is shipped with sensible defaults. Open it in any text editor to adjust hotkeys, enable/disable features, or change UI colours. Example snippet:

```json
{
 "hotkeys": {
    "toggleHud": "F1",
    "instantReload": "R"
 },
 "features": {
    "fpsCounter": true,
    "autoReload": true,
    "sprintToggle": false
 },
 "ui": {
    "crosshairPath": "Assets/Crosshairs/default.png",
    "hudScale": 1.0
 }
}
```

### 5. Run the Utility

Start the game **first**, then launch `TinyTinasCheats.exe`. The utility will automatically attach to the running process and display a small status icon in the system tray. Right‑click the icon for quick access to the settings window or to quit the program.

### 6. Updating

When a new release is published, simply replace the old executable with the newer one. The configuration file is preserved across updates, so you won’t lose your custom settings.

---

## 🕹️ Supported Game Versions

| Game Build | Supported? | Notes |
|------------|------------|-------|
| 1.0.0 – 1.0.5 (Initial launch) | ✅ | Fully tested; all features functional. |
| 1.1.0 – 1.1.3 (First major patch) | ✅ | Minor adjustments to memory offsets; no breaking changes. |
| 1.2.0 – 1.2.7 (Content expansion) | ✅ | Added support for new UI elements introduced in the expansion. |
| 1.3.0 – 1.3.2 (Hotfix series) | ✅ | Fixed a rare crash on resolution switching. |
| 1.4.0 (Future patch) | ❓ | The repository will be updated promptly after verification. |

If you are using a **beta** or **preview** build, some features may behave unexpectedly. Please open an issue (see the “Troubleshooting” section) with your exact build number if you encounter problems.

---
