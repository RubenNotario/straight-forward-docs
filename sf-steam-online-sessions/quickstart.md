# SF Steam Online Sessions - Quickstart Guide

This guide demonstrates the **Data Asset & Full Lobby Flow** (Recommended), the **1-Click Friends Workflow**, and the **Custom Server Browser Workflow**.

---

## 📦 Workflow 1: Data Asset & Full Lobby Flow (Recommended)

The most organized and extensible workflow for production games with multiple maps, game modes, and pre-match lobbies.

### 1. Create your Data Asset
1. In Content Browser: **Right Click** ➔ **Miscellaneous** ➔ **Data Asset** ➔ select **`SFSteamSessionDataAsset`**.
2. Name it `DA_SteamSessionConfig`.
3. In its Details panel, configure:
   - **Project ID**: Your game's unique ID (e.g. `"MyGameV1"`).
   - **Lobby Level**: Drag-and-drop your pre-game gathering map (e.g. `Lobby`).
   - **Gameplay Levels**: Add your playable maps with display names and thumbnails.
   - **Game Modes**: Add mode names (e.g. `"Cooperative"`, `"Deathmatch"`).

### 2. Host the Session (Main Menu)
1. In your Main Menu widget, call `Get SFOSMultiplayerSessionsSubsystem` ➔ `CreateSessionFromDataAsset`.
2. Connect your `DA_SteamSessionConfig`, `MaxPlayers` (from UI), `SelectedGameMode` (from ComboBox), and `SelectedGameplayLevelIndex` (from ComboBox).
3. The subsystem registers the metadata and opens your `LobbyLevel` as a listen server. You do not need to open the level yourself.

### 3. Display Info & Start Game (Lobby)
1. **Show Match Info (Host & Clients):**
   - Call `GetCurrentSessionCustomData("SelectedLevelName")` to display the chosen map name.
   - Call `GetCurrentSessionCustomData("GameMode")` to display the selected game mode.
2. **Start Match (Host Only):**
   - On the Host's "Start Game" button, call `Get SFOSMultiplayerSessionsSubsystem` ➔ `StartMatchFromCurrentSession(DA_SteamSessionConfig)`.
   - All players in the lobby will seamlessly travel together to the gameplay map.

### 4. Leaving the Match & Clean Teardown
1. On the **Main Menu** button of your pause menu (or "Exit Session" in the Lobby), call `Get SFOSMultiplayerSessionsSubsystem` ➔ `DestroySession`.
2. Bind to `OnDestroySessionCompleteEvent` and call `Open Level` to return the player to your main menu map (`Menu` in the demo). Open the level whatever `bWasSuccessful` says: when there is no session (e.g. a map opened directly in PIE) the event fires with `false`, and the player should still go back.

> [!TIP]
> **Travel indicator:** server travel takes a few seconds. The demo tells every player before calling `ChangeSessionLevel` / `StartMatchFromCurrentSession`; see the pattern in [ChangeSessionLevel](api.md#changesessionlevel).

---

## ⚡ Workflow 2: Frictionless Friends Lobby (1-Click)

For casual/co-op games where players only want to host and invite Steam friends:

### 1. Hosting & Inviting Friends
1. In your Main Menu UI Blueprint, get the subsystem:
   - `Get Game Instance` ➔ `Get SFOSMultiplayerSessionsSubsystem`.
2. Call `CreateSession(MaxPlayers = 4, MapPath = "/Game/Maps/LobbyMap")`.
3. The plugin opens `LobbyMap` as soon as the session is created. In that level (its `BeginPlay`, or an "Invite" button) call `ShowFriendInviteUI()` to open the native Steam Overlay invite dialog.
4. A friend who accepts the invite joins automatically: the plugin leaves any session they were in and travels to the host.

> [!NOTE]
> Do not call `ShowFriendInviteUI` directly from `OnCreateSessionCompleteEvent`: at that moment the host is still loading the lobby, and a friend who accepts at once could not connect yet.

### 2. Joining Friends
1. Call `FindFriendSessions()`.
2. Bind to `OnFindFriendSessionsCompleteEvent`.
3. Display the friend lobbies in a list. When the player clicks one, call `JoinGameSession(SelectedResult)`.

---

## 🚀 Workflow 3: Custom Metadata & Server Browser

For games requiring custom search filters and arbitrary metadata:

### 1. Hosting with Custom Data
1. In Blueprint, drag out `CreateSessionWithSettings` from `SFOSMultiplayerSessionsSubsystem`.
2. Right-click the `Settings` pin and choose **Split Struct Pin**.
3. In the `CustomData` map pin, add your custom parameters:
   - `"ServerName"` ➔ `"My Arena"`
   - `"Difficulty"` ➔ `"Hardcore"`

### 2. Searching & Filtering
1. Call `FindSessionsWithSettings` using `FSFSteamSearchSettings`.
2. Add filters to `SearchFilters` (e.g. `"Difficulty"` ➔ `"Hardcore"`).
3. On `OnFindSessionsCompleteEvent`, populate your server browser using helper nodes:
   - `GetSessionHostName(Result)` ➔ Display host name.
   - `GetSessionPing(Result)` ➔ Display latency.
   - `GetSessionPlayerCount(Result)` ➔ Display player count (`"3/4"`).
   - `GetSessionCustomData(Result, "ServerName")` ➔ Display server name.
4. Call `JoinGameSession(Result)` when the player clicks **Join**.


---

🤖 Working with an AI agent? See [Use the Plugins with Your AI Agent](../ai-agents.md).
