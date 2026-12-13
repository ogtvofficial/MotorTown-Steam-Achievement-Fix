# 🚂 MotorTown Steam Achievement Fix

This mod tracks your live in-game progress via UE4SS and automatically syncs your stats and Steam achievements in the background right after you close the game.

# ⚠️ **DO NOT USE IF YOU DON'T HAVE PROBLEMS WITH ACHIEVEMENT SYNCING**



## ✨ FEATURES

-  **Automatic Background Sync:** Runs silently while you play and sends all progress to Steam as soon as Motor Town closes.
-  **Pre-Existing Progress Recovery:** Opening the Character screen automatically detects your existing character counters (Deliveries, Towing, Rescue, Garbage, Ghost Hunt, Formula SCM laps, Dragstrip, Owned Vehicles, Strange Thing, etc.) and syncs them if Steam is behind.
-  **Live Odometer Tracking:** Tracks your highest vehicle odometer (km) for the 100 km / 1,000 km / 10,000 km achievements.
-  **Language-Independent:** Works regardless of your game language setting.
-  **Safe & Non-Destructive:** Never lowers Steam stats (only updates upward) and uses the game's own official `steam_api64.dll`.
-  **Zero External Runtimes Needed:** Automatically compiles on first launch using Windows built-in `.NET Framework 4.0 x64`.

---

## 📋 REQUIREMENTS

-  **Download UE4SS v4.0.0** (standard release) *(skip if installed before)*: [`UE4SS_v4.0.0.zip`](https://github.com/UE4SS-RE/RE-UE4SS/releases)  
  *Installed in:* `MotorTown\Binaries\Win64\`
-  Steam client running in the background.

---

## ⚙️ INSTALLATION

1. Download and extract `SteamAchievementFix.zip` from GitHub.
2. Copy the `SteamAchievementFix` folder into:
   ```
   Motor Town\MotorTown\Binaries\Win64\ue4ss\Mods\
3. Make sure the folder structure looks like this:
 ```
   ue4ss\Mods\SteamAchievementFix\enabled.txt
   ue4ss\Mods\SteamAchievementFix\launch_watch.vbs
   ue4ss\Mods\SteamAchievementFix\SyncSteam.bat
   ue4ss\Mods\SteamAchievementFix\SteamBridge.cs
   ue4ss\Mods\SteamAchievementFix\Scripts\main.lua
 ```

🕹️ HOW TO USE
1. Launch Motor Town through Steam as usual.
2. (Recommended once) Open your Character menu / counters screen in-game so the mod can read any older character progress that was never sent to Steam.
3. Play normally — live actions (cargo, garbage, towing, rescues, etc.) and your vehicle odometer are queued automatically.
4. Exit the game when you're done. Within a few seconds after Motor Town closes, your Steam stats and unlocked achievements will update automatically.

🧰 Optional Manual Sync
- If you want to trigger a sync manually while the game is closed, double-click SyncSteam.bat inside the mod folder.
- You can check sync_history.log inside the mod folder to see what was synced (it only creates after syncing once).

📌 NOTES
- Steam stats only update after closing the game so the Steam bridge does not conflict with the running game session.
- Does not modify save files (.sav / .world).
