# SF Upscaler Toolkit - Troubleshooting

---

### ❓ `Is DLSS Supported` / `Is FSR Supported` returns false
**Solution:**
Enable the vendor plugin in your project. Hardware support is decided by the vendor plugin itself.

---

### ❓ Resolution, window mode or Frame Generation do nothing in PIE
**Solution:**
Play In Editor renders inside the editor viewport, which keeps its own resolution and screen percentage. Test those options in **Standalone** or a packaged build.

---

### ❓ A Frame Generation multiplier is missing
**Solution:**
Only the multipliers the GPU and driver support are listed (multi frame generation needs newer RTX GPUs). Unsupported rows are disabled instead of failing. A saved multiplier the PC cannot reach is lowered to the highest supported one.

---

### ❓ The menu shows FSR or TSR, but I had saved DLSS
**Solution:**
The PC cannot run DLSS now (another GPU, or an old driver). The plugin then uses AMD FSR, or Epic TSR when FSR is not available, and writes it to `LogSFUpscaler`. The same applies to the default upscaler of the configuration profile.

---

### ❓ Frame Generation shows "(restart)" in the menu
**Solution:**
Only one vendor can generate frames for a window at a time. When the NVIDIA DLSS and AMD FSR plugins are both installed, SF Upscaler Toolkit gives the game window to the selected upscaler, with a brief pause and no restart. That is not possible in **exclusive fullscreen**: the choice is saved and Frame Generation starts the next time the game runs, or as soon as you switch to windowed or borderless and select it again. `Is Frame Generation Restart Required` returns true in that case, for your own menus.

---

### ❓ The FPS counter does not match the NVIDIA / AMD overlay
**Solution:**
With Frame Generation the game only renders part of the frames. The overlay shows the frames presented on screen first (the vendor overlay number) and the rendered ones below. Without Frame Generation both should match.

---

### ❓ The packaged game crashes with FSR on, at startup or after changing the resolution
**Solution:**
If the crash call stack shows `FFXD3D12Backend::GetAvailableVRAM`, it comes from the prebuilt AMD FSR plugin 4.1.1 on Unreal Engine 5.8.4. Rebuilding that plugin from its source fixes it (C++ project required):
1. Copy the `FSR` folder from `Engine/Plugins/Marketplace` to your project's `Plugins` folder.
2. In the copy, delete `Binaries` and `Intermediate`, and set `"Installed": false` in `FSR.uplugin`.
3. Package the project again: Unreal compiles FSR against your engine version.

---

### ❓ The game crashes on exit after using DLSS Frame Generation with the FSR plugin also installed
**Solution:**
The AMD FSR plugin 4.1.1 writes to memory that belongs to NVIDIA Streamline while DLSS Frame Generation is on, even with FSR off. This plugin prevents it when Frame Generation is turned on from the settings menu or with `SetAndApplyFrameGeneration`. Do not turn DLSS Frame Generation on by other means (NVIDIA's own Blueprint nodes or `r.Streamline.DLSSG.Enable`) in a project that also has the FSR plugin.

---

### ❓ A red "NIS Error" message appears on screen when FSR is selected
**Solution:**
It comes from the NVIDIA **NIS** plugin, a spatial upscaler that is part of the DLSS download, warning that FSR is active. SF Upscaler Toolkit does not use NIS: disable that plugin in **Edit > Plugins**. The message never appears in Shipping builds.

---

### ❓ Lighting method is locked on "Off (quality Low)"
**Solution:**
Unreal disables Lumen when Global illumination or Reflections are on Low. Raise both to Medium or above.

---

### ❓ "Lumen (hardware RT)" is not offered
**Solution:**
Enable **Support Hardware Ray Tracing** in Project Settings > Rendering (`r.RayTracing=True`) and use a GPU with ray tracing support. When the GPU supports it but the project does not, the description of **Lighting method** says so in game and the editor Output Log shows a `LogSFUpscaler` warning at startup. The plugin cannot turn it on by itself: the setting is read only once the renderer starts and needs the ray tracing shaders compiled with the project. Characters may look flat or tinted in mirror reflections: Lumen shades them from its surface cache, which has no cards for skeletal meshes.

---

### ❓ Tab or gamepad input stops working after clicking the menu
**Solution:**
A focused button consumes Tab for UI navigation. Untick **Is Focusable** on the menu buttons (the included widgets already do).

---

### ❓ A menu option has no effect (e.g. Lighting method or Lumen)
**Solution:**
Options are applied with `SetByCode` priority, above `DefaultEngine.ini` and device profiles. Only a value typed in the console (or your own code setting the same variable later) can override them: restart the game to clear console values.

---

### ❓ `r.ScreenPercentage` from my project is ignored
**Solution:**
The plugin controls the internal resolution: 100% with the upscaler off, the percentage of the selected mode otherwise. If your game has its own resolution scale option, apply it after `Apply Upscaler Settings`.

---

### ❓ Lighting method shows "Project default"
**Solution:**
Your project does not use Lumen (Project Settings > Rendering > Global Illumination / Reflections). The plugin never forces Lumen on: the row switches between the project's own method and screen space.

---

### ❓ An option is greyed out
**Solution:**
The plugin only offers what the PC can run:
- **NVIDIA DLSS:** needs the DLSS plugin and an NVIDIA GeForce RTX GPU.
- **DLSS Frame Generation:** RTX 40 series or newer; x3 / x4 need an RTX 50 series.
- **Ray Reconstruction:** needs DLSS plus **Support Hardware Ray Tracing** in the project. Its effect shows with Lighting method on Lumen (hardware RT).
- **AMD FSR:** needs the FSR plugin and a game running on **DirectX 12**; works on any modern GPU (FSR 4 on Radeon RX 7000 / 9000, and RX 6000 with AMD plugin 4.1.2 or newer; FSR 3 elsewhere).
- **Hardware ray tracing:** needs a GPU with ray tracing support, DirectX 12 and **Support Hardware Ray Tracing** in Project Settings.

---

### ❓ The GPU hangs (DXGI_ERROR_DEVICE_HUNG) after switching to Hit Lighting reflections
**Solution:**
Changing `r.Lumen.HardwareRayTracing.LightingMode` while a level is running can hang the GPU. Set **Ray Lighting Mode** in the [Configuration Profile](configuration-profile.md) instead: it is applied once at startup, never at runtime.

---

### ❓ Profile options marked (restart) do nothing in PIE
**Solution:**
Startup-only options are applied when the game starts, not in Play In Editor (the editor keeps its own renderer settings). Test them in **Standalone** or a packaged build. Runtime options can be previewed with **Apply Runtime Options Now**.

---

### ❓ The profile is ignored in a packaged build
**Solution:**
The active and default profiles are cooked automatically. Check the log for `LogSFUpscaler: configuration profile ... could not be loaded` and that **Project Settings > Plugins > SF Upscaler Toolkit > Profile** points to an existing asset.
