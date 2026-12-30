# SF Steam Online Sessions - Installation & Setup

Follow these steps to install and configure **SF Steam Online Sessions** in your Unreal Engine project.

---

## 🛍️ Option A: Fab / Unreal Engine Marketplace (Recommended)

1. Acquire the plugin on **Fab** (Epic Games Launcher).
2. Click **Install to Engine** and select your desired Unreal Engine version.
3. Open your Unreal Engine project and navigate to **Edit > Plugins**.
4. Search for **SF Steam Online Sessions** and check **Enabled**.
5. Restart the editor when prompted.

---

## 📁 Option B: Manual Installation (Project Plugins Folder)

If installing from a standalone ZIP or repository build:

1. Create a `Plugins/` folder in your project root directory if it does not exist.
2. Extract the ZIP and copy its `SFSessions` folder into `YourProject/Plugins/`:
   ```
   YourProject/
   └── Plugins/
       └── SFSessions/
           ├── StraightForwardOnlineSessions.uplugin
           ├── Content/
           └── Source/
   ```
3. The ZIP contains source code, so the project must be a **C++ project** (add any C++ class to a Blueprint project to convert it) and Visual Studio must be installed. Regenerate the project files and launch the editor; accept when it asks to build the missing modules.
4. Verify the plugin is enabled in **Edit > Plugins > Multiplayer > SF Steam Online Sessions**.
5. The engine plugins it needs (**Online Subsystem**, **Online Subsystem Utils**, **Online Subsystem Steam** and **Steam Sockets**) are enabled automatically with it.

---

## ⚙️ Project & Engine Configuration

Add this to your project's `Config/DefaultEngine.ini` and restart the editor:

```ini
[/Script/Engine.GameEngine]
!NetDriverDefinitions=ClearArray
+NetDriverDefinitions=(DefName="GameNetDriver",DriverClassName="/Script/SteamSockets.SteamSocketsNetDriver",DriverClassNameFallback="/Script/OnlineSubsystemUtils.IpNetDriver")
+NetDriverDefinitions=(DefName="BeaconNetDriver",DriverClassName="/Script/OnlineSubsystemUtils.IpNetDriver",DriverClassNameFallback="/Script/OnlineSubsystemUtils.IpNetDriver")
+NetDriverDefinitions=(DefName="DemoNetDriver",DriverClassName="/Script/Engine.DemoNetDriver",DriverClassNameFallback="/Script/Engine.DemoNetDriver")

[OnlineSubsystem]
DefaultPlatformService=Steam

[OnlineSubsystemSteam]
bEnabled=true
SteamDevAppId=480
bInitServerOnClient=true

[/Script/SteamSockets.SteamSocketsNetDriver]
NetConnectionClassName="/Script/SteamSockets.SteamSocketsNetConnection"
```

`ClearArray` removes every net driver definition, so the `BeaconNetDriver` and `DemoNetDriver` lines put back Unreal's defaults (beacons and replays). If your project or another plugin defines its own net drivers, add those after it too.

---

## 📦 Build.cs Dependencies (C++ Projects)

If referencing the subsystem from C++, add the module to your project's `YourProject.Build.cs`:

```csharp
PublicDependencyModuleNames.AddRange(new string[] {
    "Core",
    "CoreUObject",
    "Engine",
    "InputCore",
    "StraightForwardOnlineSessions",
    "OnlineSubsystem",
    "OnlineSubsystemSteam",
    "OnlineSubsystemUtils"
});
```

---

## 🚢 Packaging Checklist

> [!NOTE]
> **Platform:** the runtime module is restricted to **Win64** (`PlatformAllowList`), because it links against Steamworks.

1. Add every level (Menu, Lobby, Gameplay) to **Project Settings > Packaging > List of maps to include in a packaged build**, otherwise the level travel fails in packaged builds (the log says `Cannot travel to '...': the level does not exist`).
2. Seamless travel needs no setup: the plugin enables it on the active Game Mode before moving the players to another level.
3. The **Steam client must be running** when the packaged game starts. For development with AppID 480 (Spacewar), place a `steam_appid.txt` containing `480` next to the packaged executable (`Binaries/Win64/`). Replace `480` with your own Steam App ID (ini and txt) for release. Without Steam, the game falls back to LAN sessions.
