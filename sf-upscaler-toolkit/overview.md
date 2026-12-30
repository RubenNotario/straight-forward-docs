# SF Upscaler Toolkit - Overview

**SF Upscaler Toolkit** (`SFUpscaler`) is a complete graphics settings menu for Unreal Engine: display, quality and upscaling options in one screen, with Epic TSR, NVIDIA DLSS and AMD FSR behind one Blueprint API and saved user settings.

---

## 🎯 Key Features

- 🖥️ **Ready-made Settings Menu:** `USFGraphicsSettingsWidget` builds a PC-game style options screen with tabs (Display, Graphics, Upscaling), titled sections and one `< value >` row per setting. Style it, no Blueprint code needed.
- 🧭 **Clear Upscaling Tab:** only the options of the selected upscaler are listed, under its own section (NVIDIA DLSS, AMD FSR or Epic TSR). Anti-aliasing is greyed out while an upscaler replaces it.
- ⚙️ **Every Typical Option:** window mode, resolution, VSync, frame rate limit, quality preset (Low to Cinematic) and the 10 Unreal scalability groups, plus Auto Detect (hardware benchmark) and Reset to Defaults.
- 🖼️ **One API, Three Upscalers:** `SetAndApplyUpscalerMode(Type, Mode)` for TSR, DLSS and FSR, including Native AA (called DLAA with NVIDIA DLSS).
- ✨ **NVIDIA Ray Reconstruction and Multi Frame Generation:** only the multipliers the GPU supports are offered, and Reflex is enabled automatically.
- 🧠 **DLSS Preset:** pick the DLSS AI model (Auto, or transformer presets K, J and the DLSS 4.5 second generation M, L).
- 💡 **Lighting Method:** Off (screen space), Lumen (software) or Lumen (hardware ray tracing), switched at runtime. Locked to Off while Global illumination or Reflections are on Low, the same rule Unreal applies.
- 🔴 **AMD FSR 4 / FSR 3:** built on the official AMD FSR Upscaling plugin 4.x. FSR 4 (ML) is used on Radeon RX 7000 / 9000 (and RX 6000 with AMD plugin 4.1.2 or newer) and FSR 3 on any other GPU; FSR Frame Generation turns on Radeon Anti-Lag 2 when its plugin is installed.
- 🔄 **DLSS and FSR Frame Generation in the Same Game:** with both vendor plugins installed, players switch between them from the menu without restarting (exclusive fullscreen needs a restart).
- 📊 **Performance Overlay:** FPS and frame times (game, render, GPU) in their own viewport layer: they stay on screen while the menu is hidden. With Frame Generation it shows the frames presented on screen (what the NVIDIA / AMD overlays count) and the rendered ones below.
- 💾 **Persistent Settings, No Setup:** every choice (except the performance overlay) is saved in `GameUserSettings.ini` with the rest of your options, with no ini line to add. It works alongside any Game User Settings class; `USFUpscalerSettings` is an optional class for projects that want it.
- 🧩 **Configuration Profile:** one Data Asset for first-launch defaults, TSR / FSR tuning, Lumen reflections, ray tracing, menu layout, extra console variables and startup commands, picked in Project Settings and cooked automatically. See [Configuration Profile](configuration-profile.md).
- 🎚️ **Settings That Stick:** every option is applied with `SetByCode` priority, so values in `DefaultEngine.ini` or device profiles no longer override the player's choice.
- 🔗 **No Hard Dependency:** the NVIDIA DLSS and AMD FSR plugins are optional (free from their vendors, not included) and detected at runtime. DLSS is driven through NVIDIA's own Blueprint libraries via reflection; the plugin compiles and runs without them and unsupported rows are simply disabled.

---

## 📦 Included Example Content

| Asset | Description |
| :--- | :--- |
| `Levels/HowToUse` | Demo level with the SETTINGS menu. Controls: TAB menu, V first / third person, P pause, ESC quit (packaged demo). |
| Comparison room | Inside `HowToUse`: mirror, glass, thin fence, fast spinner, particles and small text, the cases where upscalers differ. |
| `Widgets/Splash/WBP_SFSplash` | Boot logo sequence of the demo. Click or Space skips to the next logo. |
| `Widgets/UI/WBP_SFDemoMenu` | The settings screen: child of `SFGraphicsSettingsWidget`, SF style. |
| `Widgets/UI/WBP_SFOptionRow` | One `Label  < Value >` row: child of `SFOptionRowWidget`. |
| `Blueprints/HowToUse/BP_SFDemoMenuController` | Creates the menu and toggles it with TAB, pauses with P. |
| `Settings/DA_SFUpscaler_Default` | Default Configuration Profile (all overrides off). |

**Supported engine versions:** Unreal Engine 5.8 and 5.9. **Platform:** Windows (Win64). DLSS and FSR appear when their vendor offers a plugin for your engine version (see [Installation & Setup](installation-setup.md)).

> Not affiliated with NVIDIA or AMD. DLSS and FSR are trademarks of their respective owners.
