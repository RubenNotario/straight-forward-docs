# SF Steam Online Sessions - C++ & Blueprint API
 
All multiplayer functionality is exposed via `USFOSMultiplayerSessionsSubsystem` (accessible automatically in Blueprints and C++ as a **GameInstance Subsystem**).

![SF Steam Online Sessions - Blueprint Nodes Overview](../.gitbook/assets/sf-steam-sessions-blueprint-nodes.png)

> [!TIP]
> **Interactive Graph in Sample Project:**  
> The complete, high-resolution Blueprint node graph shown above is arranged and ready to explore in the **Level Blueprint** of the **`HowToUse`** sample level (`/StraightForwardOnlineSessions/Levels/HowToUse`). You can open it in the editor to inspect all pins, connections, and copy-paste nodes directly into your own Blueprints.

---

## 📦 Data Asset: `USFSteamSessionDataAsset`

A primary data asset to centralize and configure multiplayer project settings, lobby maps, gameplay levels, and predefined game modes.

| Property | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| **`ProjectID`** | `FString` | `"StraightForwardMultiplayerV1"` | Unique identifier to isolate matchmaking between different projects. |
| **`LobbyLevel`** | `TSoftObjectPtr<UWorld>` | `None` | Soft object pointer to the gathering/lobby level where sessions are created. |
| **`GameplayLevels`** | `TArray<FSFGameplayLevelEntry>` | `Empty` | List of selectable gameplay levels (with display names, thumbnails, descriptions). |
| **`GameModes`** | `TArray<FSFGameModeEntry>` | `Empty` | List of predefined game modes (e.g. `"Free For All"`, `"Co-Op"`). |
| **`ExtraCustomData`** | `TMap<FString, FString>` | `Empty` | Default key-value pairs advertised to Steam. |

### Data Asset Helper Functions (BlueprintPure)
- **`GetLobbyLevelPath()`**: Returns package path of the lobby level.
- **`GetGameplayLevelPath(Index)`**: Returns package path of the gameplay level at specified index.
- **`GetGameplayLevelNames()`**: Returns array of names for all gameplay levels (for ComboBoxes).
- **`GetGameModeNames()`**: Returns array of names for all configured game modes (for ComboBoxes).
- **`GetGameplayLevelEntry(Index, OutEntry)`** *(bool)*: Returns the level entry struct.
- **`GetGameplayLevelsCount()`** *(int32)*: Number of gameplay levels.
- **`GetGameModeEntry(Index, OutEntry)`** *(bool)*: Returns the game mode entry struct.

### Entry Structs
| Struct | Fields |
| :--- | :--- |
| `FSFGameplayLevelEntry` | `DisplayName` (`"Level 1"`), `LevelAsset` (soft `UWorld`), `Thumbnail` (`UTexture2D`), `Description` |
| `FSFGameModeEntry` | `ModeName` (`"Standard"`), `Description` |

---

## 🧱 Structs & Configuration
 
### `FSFSteamSessionSettings`
Clean configuration struct for creating sessions.
 
| Property | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| **`MaxPlayers`** | `int32` | `4` | Maximum number of allowed players in the session. |
| **`MapPath`** | `FString` | `""` | Optional level path (e.g. `/Game/Maps/LobbyMap`) opened as a listen server when the session is created. If empty, the player stays in the current level. |
| **`ProjectID`** | `FString` | `"StraightForwardMultiplayerV1"` | Unique identifier to isolate matchmaking between different projects. |
| **`CustomData`** | `TMap<FString, FString>` | `Empty` | Key-value pairs advertised to Steam (e.g. `"ServerName"`, `"GameMode"`). |

---

### `FSFSteamSearchSettings`
Configuration struct for querying Steam sessions.
 
| Property | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| **`MaxSearchResults`** | `int32` | `20` | Maximum number of search results to return. |
| **`ProjectID`** | `FString` | `"StraightForwardMultiplayerV1"` | Matches only sessions created with this Project ID. |
| **`SearchFilters`** | `TMap<FString, FString>` | `Empty` | Key-value filters to match against published session `CustomData`. |

---

## 🛠️ Main Subsystem Functions

> [!NOTE]
> **Requests in progress:** only one create or join runs at a time; a second one is ignored (with a warning in the log) until the first finishes. Searches are queued: a new search waits for the running one, and if several public searches are waiting only the last one runs. Each finished request fires its event once.

### `CreateSessionFromDataAsset`
Creates a Steam multiplayer session using the provided Data Asset configuration and travels to `LobbyLevel`.
- **`SessionConfig`** *(USFSteamSessionDataAsset\*)*: The Data Asset containing map and mode definitions.
- **`MaxPlayers`** *(int32)*: Player limit.
- **`SelectedGameMode`** *(FString)*: Selected game mode name (automatically saved to `CustomData["GameMode"]`).
- **`SelectedGameplayLevelIndex`** *(int32)*: Selected map index from Data Asset (automatically saved to `CustomData["SelectedLevelIndex"]` and `CustomData["SelectedLevelName"]`).
- **`AdditionalCustomData`** *(TMap<FString, FString>, advanced)*: Optional runtime key-value pairs (e.g. Server Name).

### `StartMatchFromCurrentSession`
Called by the Host in the Lobby. Retrieves the map selected at session creation and moves all players to it with seamless travel.
- **`SessionConfig`** *(USFSteamSessionDataAsset\*)*

### `StartMatchFromDataAsset`
Allows the Host to dynamically switch and travel to any specific map index from the Data Asset.
- **`SessionConfig`** *(USFSteamSessionDataAsset\*)*
- **`GameplayLevelIndex`** *(int32, default=0)*

### `CreateSession`
Standard function to host a session directly without Data Assets. If the player is still in another session, it leaves that one first (this also applies to the other create functions).
- **`MaxPlayers`** *(int32, default=4)*
- **`MapPath`** *(FString, default="")*
- **`ProjectID`** *(FString, default="StraightForwardMultiplayerV1")*

### `CreateSessionWithSettings`
Creates a Steam multiplayer session using the `FSFSteamSessionSettings` struct.
- **`Settings`** *(FSFSteamSessionSettings)*: Session configuration. In Blueprints, can be split using **Split Struct Pin**.

### `FindSessions`
Standard search for available public online sessions matching the `ProjectID`.
- **`MaxSearchResults`** *(int32, default=20)*
- **`ProjectID`** *(FString, default="StraightForwardMultiplayerV1")*

### `FindSessionsWithSettings`
Searches for available public online sessions matching specific search settings and custom key-value filters.
- **`SearchSettings`** *(FSFSteamSearchSettings)*

### `FindFriendSessions`
Searches exclusively for the sessions that the local player's online Steam friends are in. Needs Steam: on LAN the event fires with `false`.

### `JoinGameSession`
Joins a session from the search results and travels to its host. If the player is still in another session, leaves it first. Accepted Steam invites use this function automatically.
- **`SessionResult`** *(FBlueprintSessionResult)*: The target session result.

### `ShowFriendInviteUI`
Opens the native Steam Overlay friend invitation dialog. Call it after creating or joining a session; without one it does nothing and logs a warning.

### `DestroySession`
Leaves the active session (or closes it, on the host) and fires `OnDestroySessionCompleteEvent`. It does not change level: open your menu from that event. A client that loses the connection to its host leaves the session automatically, without firing the event.

### `ChangeSessionLevel`
Moves the host and all connected clients to another level with seamless travel. It only acts on the host; calls on a client are ignored. If the level does not exist (or was not packaged) it logs an error and nobody travels.
- **`MapPath`** *(FString)*: Path to the target level.

**Travel indicator pattern (demo):** nothing is shown while the map loads, so the sample tells every player first:
1. On the server, call `BeginTravelFeedback` on the Game Mode (`GM_Gameplay` / `GM_Lobby`). It sets a `bTravelInProgress` flag, so two players stepping on a trigger at once only notify once.
2. `BeginTravelFeedback` sets the replicated `bTravelling` variable (RepNotify) on every Player Controller. `OnRep_bTravelling` runs on each client and on the host and calls `ShowTravelling` on its widget: amber spinner + "Changing level...", pause menu closed.
3. `Delay` ~0.3 s, so the value replicates and the spinner is drawn.
4. Call `ChangeSessionLevel` (or `StartMatchFromCurrentSession` from the lobby).

---

## 🎨 Helper Functions (BlueprintPure)

### Active Local Session Helpers
- **`GetCurrentSessionCustomData(Key)`**: Retrieves a metadata value (`"SelectedLevelName"`, `"GameMode"`, etc.) from the active session. Works for both Host and connected Clients in the Lobby.
- **`GetAllCurrentSessionCustomData()`**: Returns all metadata key-value pairs of the active session.

### Search Result Helpers (for Server Browsers)
- **`GetSessionHostName(FBlueprintSessionResult)`**: Returns the host player's Steam username.
- **`GetSessionPing(FBlueprintSessionResult)`**: Returns connection ping in ms.
- **`GetSessionPlayerCount(FBlueprintSessionResult, OutCurrent, OutMax)`**: Returns the current and maximum number of players. On Steam it reads the current members of the lobby.
- **`GetSessionCustomData(FBlueprintSessionResult, Key)`**: Retrieves a specific custom string published by the host in `CustomData`.
- **`GetAllSessionCustomData(FBlueprintSessionResult)`**: Returns the entire `TMap<FString, FString>` of custom metadata for the session.

### Steam Profile Helpers
- **`GetSteamAvatar(APlayerState* PlayerState)`**: Returns a `UTexture2D*` containing the player's Steam profile picture, cached and protected against Garbage Collection. Returns `null` when the active Online Subsystem is not Steam (e.g. LAN fallback) and while Steam is still downloading the picture: call it again a moment later (the demo refreshes its player list every second).

---

## 📢 Assignable Delegates (Async Event Callbacks)

Subscribe to these event dispatchers in your Blueprints (using **Assign** or **Bind Event to...**) to respond to asynchronous Steam networking operations:

| Delegate / Event | Parameters | When it Fires & Recommended Usage |
| :--- | :--- | :--- |
| **`OnCreateSessionCompleteEvent`** | `bool bWasSuccessful` | Fires after `CreateSession` or `CreateSessionFromDataAsset` completes. If true, the session is active and listening; if false, handle the error (e.g. notify player). |
| **`OnFindSessionsCompleteEvent`** | `bool bWasSuccessful`, `TArray<FBlueprintSessionResult> Results` | Fires after a public session search finishes. Pass `Results` to populate your Server Browser list widget. |
| **`OnFindFriendSessionsCompleteEvent`** | `bool bWasSuccessful`, `TArray<FBlueprintSessionResult> Results` | Fires after querying active lobbies hosted by Steam Friends. |
| **`OnJoinSessionCompleteEvent`** | `bool bWasSuccessful` | Fires after attempting to connect via `JoinGameSession`. On success, the client automatically executes ClientTravel to the host. |
| **`OnDestroySessionCompleteEvent`** | `bool bWasSuccessful` | Fires after `DestroySession` completes. Ideal place to call `Open Level` to return the player cleanly to the Main Menu. |

---

## 🧑‍💻 C++ Example

Add `StraightForwardOnlineSessions`, `OnlineSubsystem` and `OnlineSubsystemUtils` to the project's `Build.cs`. The class that searches declares its handler as a `UFUNCTION`:

```cpp
// MyMenuWidget.h
#include "SFOSMultiplayerSessionsSubsystem.h"

UFUNCTION()
void HandleSessionsFound(bool bWasSuccessful, const TArray<FBlueprintSessionResult>& Results);

// MyMenuWidget.cpp
USFOSMultiplayerSessionsSubsystem* Sessions = GetGameInstance()->GetSubsystem<USFOSMultiplayerSessionsSubsystem>();

// Host: creates the session and opens the level
Sessions->CreateSession(4, TEXT("/Game/Maps/Lobby"), TEXT("MyGameV1"));

// Client: search, then join one of the results
Sessions->OnFindSessionsCompleteEvent.AddUniqueDynamic(this, &UMyMenuWidget::HandleSessionsFound);
Sessions->FindSessions(20, TEXT("MyGameV1"));

void UMyMenuWidget::HandleSessionsFound(bool bWasSuccessful, const TArray<FBlueprintSessionResult>& Results)
{
	if (bWasSuccessful && Results.Num() > 0)
	{
		GetGameInstance()->GetSubsystem<USFOSMultiplayerSessionsSubsystem>()->JoinGameSession(Results[0]);
	}
}
```

---

## 💡 Testing & PIE Guidelines

> [!IMPORTANT]
> **Steam Testing Requirement:**  
> Steam Online Subsystem features (Steam Overlay, Friend Invites, Avatars, and Matchmaking) require:
> 1. The official desktop **Steam Client** must be running and logged in on your machine.
> 2. You must test via **Play > Standalone Game** (or in packaged builds). Standard PIE (Selected Viewport) runs in a non-Steam emulation environment.
> 3. If testing multiplayer across 2 PCs using default `AppID 480` (Spacewar), both Steam accounts must be set to the **same Download Region** in Steam Settings (`Settings > Downloads > Download Region`).

> [!NOTE]
> **LAN Fallback:**
> When Steam is not running, the engine falls back to the `NULL` Online Subsystem. The plugin detects it and creates / searches **LAN** sessions automatically, so two instances on the same network, or on the same PC, can still host and join (Steam-only features such as invites and avatars are unavailable).
>
> **Two players in the editor:** in the Play menu set **Number of Players** to `2` and **Net Mode** to **Play Standalone**, then host in one window and join from the other. Do not use *Play As Listen Server* or *Play As Client*: they connect the players before your menu creates the session.


