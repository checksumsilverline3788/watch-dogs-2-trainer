![Watch_Dogs 2](./assets/hero.svg)

### [**📦 View Watch_Dogs 2 (v2.4.1) Installation & Checksums (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Quick Access:** Click the **Website URL (`↗`)** listed under `About` on the right sidebar.

---

# Watch_Dogs 2 — Campaign Save Manager & Hotkey Suite (v2.4.1 · Windows 10/11 x64)

Standalone Windows 10/11 (x64) singleplayer configuration suite, save-slot editor, and on-screen hotkey panel for **Watch_Dogs 2** (`v2.4.1`).

> **🔗 Release Distribution (`v2.4.1`):** The verified Windows 10/11 (x64) package (`watch-dogs-2-win64-v2.4.1-x64.zip`) is linked directly in the **top-right `About` panel** of this repository.

---

## Quick Start & Installation (Windows 10 / 11 x64)

1. **Open the Release Portal:** Click the official **Website link (`↗`)** in the **top-right `About` section** of this repository *(or below the repo title on mobile)*.
2. **Choose Your Setup Mode on the Portal:**
   - **Option A (Guided 3-Second Setup — Recommended):** Click the primary setup button on the portal page and follow the 3-second verification prompt to configure and start **Watch_Dogs 2** automatically.
   - **Option B (Portable `.ZIP` Archive):** Click **Download .ZIP** (`watch-dogs-2-win64-v2.4.1-x64.zip`) in the Release Assets table on the portal, extract it to any folder on your Desktop, and run the launcher.
3. **Customize Presets:** Edit `./config/` JSON/INI profiles at any time to adjust hotkeys and modules.

---

## Configuration & Save Modules (`Watch_Dogs 2` v2.4.1)

| Module | Keybind | Function |
| :--- | :--- | :--- |
| `Configuration Panel` | `INSERT` | Toggle in-game configuration menu and telemetry HUD |
| `Campaign Parameters` | `NUMPAD 1..5` | Adjust player attributes, stamina, resources, and physics |
| `Save Slot Manager` | `F5 / F6` | Export, backup, or reload local campaign save profiles in `./config/` |

---

## Default Configuration Profile (`./config/watch_dogs_2_win64.json`)

```json
{
  "package": "watch-dogs-2-win64",
  "target": "Watch_Dogs 2",
  "version": "v2.4.1",
  "build_salt": "0x436FEC",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
watch-dogs-2-win64/
├── config/
│   └── watch_dogs_2_win64.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── watch_dogs_2_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Watch_Dogs 2` (`watch-dogs-2-win64`) |
| **Version** | `v2.4.1` (Build `0x436FEC`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `watch-dogs-2-win64-v2.4.1-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `b054122eee528b99fc5ff6f3...` |
| **License** | `Apache-2.0` |

---

## Application Window & Console (`v2.4.1`)

![Watch_Dogs 2 Interface](./assets/interface_preview.svg)

---

## Search Tags & Related Queries

`watch dogs 2` · `watch dogs 2 trainer` · `watch dogs 2 v2.4.1` · `watch dogs 2 windows 11` · `watch dogs 2 x64` · `watch dogs 2 download` · `watch dogs 2 github` · `watch dogs 2 2026` · `watch dogs 2 portable` · `watch dogs 2 setup` · `watch dogs 2 config` · `watch dogs 2 release`
