# SF Steam Online Sessions - Troubleshooting

Common issues and solutions when working with Unreal Engine Online Subsystem & Steam.

---

### ❓ Steam Overlay is not appearing in Play in Editor (PIE)
**Solution:**
- Steam Overlay requires a standalone build or launching via **Play > Standalone Game**.
- Ensure the official desktop Steam client is running on your machine before launching the project.

---

### ❓ `CreateSession` or `JoinGameSession` fails or does nothing
**Solution:**
- Filter the Output Log by **`LogSFSteamSessions`**: the plugin writes there why a request failed or was ignored.
- When you press Play, the log says `Steam setup found in DefaultEngine.ini`, or warns about each part of the [configuration](installation-setup.md#project-and-engine-configuration) that is missing. `Online subsystem: NULL` means LAN sessions; it is normal in Play In Editor.
- `the local player has no online id`: Steam is not running, or the user is not logged in.
- `another create or join is still running`: a previous request has not finished. Disable the button until its event fires.
- `Cannot travel to '...': the level does not exist`: check the level path and, in packaged builds, the list of maps to include.
- You do not need to call `DestroySession` before creating or joining: the plugin leaves the previous session first.

---

### ❓ Sessions cannot be found between two different PCs
**Solution:**
1. If using default `SteamDevAppId=480` (Spacewar), both players **must be in the same download region** in Steam Settings (`Settings > Downloads > Download Region`).
2. Verify both builds share the exact same `ProjectID` parameter in `FSFSteamSessionSettings` and `FSFSteamSearchSettings`.
3. Check Windows Firewall to ensure UDP port 27015 / P2P traffic is not blocked.

---

### ❓ The session is created or found, but nobody can connect
**Solution:**
- Look for `failed to Listen` or `Error creating network driver` in the log. The `NetDriverDefinitions` line of `DefaultEngine.ini` is missing or wrong: copy it again from [Installation & Setup](installation-setup.md#project-and-engine-configuration).
- The fallback key is `DriverClassNameFallback`. If it is misspelled, the game cannot use LAN when Steam is not running.

---

### ❓ `GetSteamAvatar` returns null
**Solution:**
- Ensure the target `PlayerState` has connected via Steam (has a valid `UniqueNetId`).
- Steam downloads avatars asynchronously. The first call for a player who is not your friend can return `null`: call it again a moment later. Once loaded, the texture is cached and protected against Garbage Collection.

---

### ❓ `GetSteamAvatar` always returns null in local tests
**Solution:**
If the Steam client is not running, the project falls back to the `NULL` (LAN) Online Subsystem and avatars are not available. Start Steam before launching **Standalone Game**.

---

### ❓ Travel to the gameplay map fails only in packaged builds
**Solution:**
Add all session maps to **Project Settings > Packaging > List of maps to include in a packaged build**. The plugin logs an error with the path of the missing level.
