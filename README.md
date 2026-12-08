# UnoCoop v2.0 — Native Online Co-op Mod for UNO (2–4 Players, All 10 DLCs)

Play **UNO (PC / Unity 2020.3.32f1 IL2CPP x64)** online with **2 to 4 friends** directly from UNO's **own native in-game menus** (`Play -> Create Lobby`, `Join Online`, `MultiplayerLobby`, `Invite`, `2v2 Co-op`, all 10 DLCs, and all House Rules) with **zero Ubisoft Connect / Uplay server connection**.

---

## Features
- **100% Native In-Game UI:** Use UNO's own `Create Lobby`, `Join Online`, `Invite`, `Leave Lobby`, and `2v2` menus.
- **All 10 DLCs Supported:** Classic, Winter, UNO Flip!, Just Dance, Rabbids, Rayman, 50th Anniversary, Far Cry 6, Valhalla, and Gods & Monsters.
- **All House Rules & Score Limits:** Stacking, 7-0, Jump-In, Force Play, Draw-to-Match, Free Wild +4, 2v2 Co-op, and 200/500 Score Limits.
- **2, 3, or 4 Players:** Automatically backfills empty seats with AI when 2 or 3 humans play.
- **Dual Transport:**
  - **Steam Spacewar (`AppID 480`)** with `AllowP2PPacketRelay(true)` for high-latency / CGNAT connections.
  - **Direct Reliable UDP (`Port 43876`)** for LAN / Radmin VPN (press `F8` to toggle).

---

## Requirements
- UNO PC (`v2023.01.12`, Unity `2020.3.32f1` IL2CPP x64)
- [BepInEx 6 (Unity IL2CPP x64)](https://builds.bepinex.dev/projects/bepinex_be)
- Steam running (for Steam invites/lobbies) OR Radmin VPN / LAN (for Direct UDP mode)

---

## Installation
1. Install **BepInEx 6 (Unity IL2CPP x64)** into your UNO game root folder (next to `UNO.exe`).
2. Extract **`UnoCoop_Release.zip`** into your UNO game root folder so you have:
   - `UNO.exe`
   - `steam_api64.dll`
   - `steam_appid.txt` (`480`)
   - `BepInEx/plugins/UnoCoop.dll`
3. Start **Steam** and launch **`UNO.exe`**.

---

## How to Play
- **Host:** Click `Play -> Create Lobby` in-game, pick any DLC/House Rules/2v2, then click **`Invite`** inside the lobby (or press **`F8`** to copy your Lobby ID).
- **Friends (1–3 Guests):** Accept the Steam invite directly, OR click **`Join Online`** in-game (auto-discovers your friend's lobby), OR press **`F8`**, paste the Lobby ID, and click **`Join Lobby ID`**.
- **LAN / Radmin VPN (No Steam):** Press **`F8`**, enable `Use Direct UDP / LAN / Radmin instead of Steam`, Host clicks `Create Lobby`, and Friends enter the Host's IPv4 in `F8` and click `Join UDP Now`.

---

## الشرح بالعربي
1. ثبّت **BepInEx 6 (IL2CPP x64)** داخل مجلد اللعبة بجانب `UNO.exe`.
2. فك ضغط **`UnoCoop_Release.zip`** داخل مجلد اللعبة الرئيسي.
3. افتح **Steam** وشغّل **`UNO.exe`**.
4. المضيف يضغط من داخل اللعبة **`Play -> Create Lobby`** ثم **`Invite`** (أو ينسخ رقم اللوبي من **`F8`**)، والأصدقاء يقبلون الدعوة أو يضغطون **`Join Online`** (أو يلصقون رقم اللوبي في **`F8`**).

---

## Building from Source
1. Copy your game's `BepInEx/interop/*.dll` and `BepInEx/core/*.dll` references (see `src/UnoCoop.csproj`).
2. Run `dotnet build src/UnoCoop.csproj -c Release`.

## License
MIT License — see [LICENSE](LICENSE).
