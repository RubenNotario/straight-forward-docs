# SF Upscaler Toolkit - Installation & Setup

Follow these steps to install **SFUpscaler** in your Unreal Engine project.

---

## 🛍️ Option A: Fab (Recommended)

1. Acquire the plugin on **Fab** (Epic Games Launcher).
2. Click **Install to Engine** and select your desired Unreal Engine version.
3. Open your project and navigate to **Edit > Plugins**.
4. Search for **SF Upscaler Toolkit** and check **Enabled**.
5. Restart the editor when prompted.

---

## 📁 Option B: Manual Installation (Project Plugins Folder)

1. Create a `Plugins/` folder in your project root directory if it does not exist.
2. Copy the `SFUpscaler` folder into `YourProject/Plugins/`:
   ```
   YourProject/
   └── Plugins/
       └── SFUpscaler/
   ```
3. Launch Unreal Engine and verify the plugin is active under **Edit > Plugins > Rendering > SF Upscaler Toolkit**.

---

## 🧑‍💻 C++ Projects (Optional)

Add the module to your `YourProject.Build.cs`:
```csharp
PublicDependencyModuleNames.Add("SFUpscaler");
```

---

## ⚙️ No Ini Setup Needed

The plugin works as soon as it is enabled: the quality levels use the engine's own Game User Settings, and the upscaler choices are saved by `USFUpscalerUserSettings` in the same `GameUserSettings.ini`. Nothing to add to `DefaultEngine.ini`.

**Optional:** to also get the upscaler getters on the Game User Settings object and have the standard **Apply Settings** / **Save Settings** / **Set To Defaults** nodes include the upscaler, set the Game User Settings class in `Config/DefaultEngine.ini`:
```ini
[/Script/Engine.Engine]
GameUserSettingsClassName=/Script/SFUpscaler.SFUpscalerSettings
```
Skip it if your project already uses its own Game User Settings class: everything keeps working.

---

## 🔌 Optional: NVIDIA DLSS and AMD FSR

Epic TSR and the whole settings menu work out of the box. DLSS and FSR need their vendors' own **free plugins**, which are **not included**:

- **NVIDIA DLSS** (and its Streamline plugins for Frame Generation and Reflex): on **Fab** or from [NVIDIA Developer](https://developer.nvidia.com/rtx/dlss).
- **AMD FSR Upscaling** 4.x (plus **Radeon Anti-Lag 2** for FSR Frame Generation): from [AMD GPUOpen](https://gpuopen.com/learn/ue-fsr/). The FSR 3 plugin listed on Fab is an older version for earlier engines and does not work here.

> ⚠️ **Unreal Engine 5.9:** in December 2026 NVIDIA only offers a beta DLSS plugin for a 5.9 preview, not meant for shipping games, and AMD's FSR plugin supports up to 5.8. Until they release their 5.9 versions, the menu offers Epic TSR there; DLSS and FSR appear once their plugins are installed.

Pick the download that matches your engine version, install them, enable them in **Edit > Plugins** and restart the editor. If a plugin is missing, its upscaler simply does not appear in the menu: nothing breaks.

> 💡 The AMD FSR plugin starts switched on. This plugin turns it off at startup in Standalone and packaged games; to also start with it off in Play In Editor, add this to `Config/DefaultEngine.ini`:
> ```ini
> [SystemSettings]
> r.FidelityFX.FSR.Enabled=0
> r.FidelityFX.FI.Enabled=0
> ```

**Ray tracing options** (*Lumen (hardware RT)* and *Ray Reconstruction*) need **Support Hardware Ray Tracing** in Project Settings > Rendering.

---

## 🧩 Optional: Configuration Profile

To change first-launch defaults, renderer tuning or the menu layout, pick a profile in **Project Settings > Plugins > SF Upscaler Toolkit > Profile** (empty = `DA_SFUpscaler_Default`). See [Configuration Profile](configuration-profile.md).

---

**Platform:** Windows (Win64), Unreal Engine 5.8 and 5.9.
