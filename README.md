# MaxPayne3MultiplayerReborn
Offline multiplayer for Max Payne 3 (PC/Steam): play the game's own LAN modes against AI players with careers, factions, loadouts, looting and local progression.

# Max Payne 3: Multiplayer Reborn

Play Max Payne 3's multiplayer offline, in **LAN mode only**. Host a match in the game's own LAN mode and the mod fills it with AI players who fight, level up and earn cash like real players. Your rank, unlocks and cash are saved in the mod's own files. Your Rockstar profile and single-player saves are never touched.

> \*\*Status:\*\* in development. Features marked \*(experimental)\* are new and not yet fully tested.

\---

## Features

**Game modes** (picked in the game's own lobby)

* **Deathmatch**: every player for themselves.
* **Team Deathmatch**: your gang against a rival gang.
* **Last Stand** *(experimental)*: choose **Gang Wars** in the lobby. Each player has one life, and the gang with nobody left loses.

**AI players**

* Named AI players, each with a saved level, stats, weapons and cash.
* Personalities that change how they fight: Balanced, Aggressive, Defensive, Marksman, Mobile and Lone Wolf.
* They use cover, shootdodge, roll, vault, throw grenades, flank, take painkillers and loot bodies.
* Each wears its own faction outfit *(experimental)*.

**Your progression**

* Ranks 1–50, XP, grinds and weapon levels, based on the game's own unlock data.
* Cash: earn it from kills, looting and matches, then buy what you've unlocked.
* Loadouts, attachments, bursts and your character's look, all set in the Reborn menu.

**In a match**

* Loot bodies for cash, ammo, painkillers, adrenaline or grenades.
* Bursts work against AI players.
* Vendettas, a death screen that shows your killer, XP pop-ups and a kill feed.
* Live scores next to the match timer, and name tags over players.
* Minimap: an enemy shows while your side can see it or while it's firing.

\---

## Requirements

* **Max Payne 3** (Steam, PC), updated to the latest version
* **ScriptHook for Max Payne 3** (`ScriptHook.dll`)
* An **ASI loader** (for example `dinput8.dll` from Ultimate ASI Loader)

\---

## Installation

1. **Back up your profile (recommended).** Copy `Documents\\Rockstar Games\\Max Payne 3\\Profiles` somewhere safe.
2. **Install ScriptHook and an ASI loader** in your game folder, if you don't have them already. The game folder is usually `Steam\\steamapps\\common\\Max Payne 3\\Max Payne 3`, the folder with `MaxPayne3.exe`.
3. **Copy the mod files** into the same folder:

   * `MultiplayerReborn.asi`
   * `MultiplayerReborn.ini`
4. **Add the map data.** Unzip `MapData.zip` into the `MPReborn` folder inside the game folder, so the files end up in `MPReborn\\MapData\\`. If `MPReborn` doesn't exist, create it.
5. **Start the game** and go to **Multiplayer**.

The finished game folder should look like this:

```
Max Payne 3\\
├─ MaxPayne3.exe
├─ ScriptHook.dll
├─ dinput8.dll              (ASI loader)
├─ MultiplayerReborn.asi
├─ MultiplayerReborn.ini
└─ MPReborn\\
   └─ MapData\\              (from MapData.zip)
```

\---

## How to play

1. Go to **Multiplayer**, then **LAN**, and host a match on your own. (Playlist and Private Match are hidden while the mod is installed.)
2. In the lobby, choose a mode (**Deathmatch**, **Team Deathmatch**, or **Gang Wars** for Last Stand) and a map.
3. Start the match. The AI players join when the match timer starts.
4. Press **F7** at any time to open the Reborn menu.

If another human player joins, the AI players are removed.

\---

## Controls

|Key|What it does|
|-|-|
|**F7**|Open the Reborn menu (loadouts, character, career, weapons, bursts, grinds, stats, AI players)|
|**F10**|Start or stop the AI players; after a match, start a rematch|
|**E** (hold)|Loot a body. In Last Stand, once you're out: watch the next teammate|
|**V**|Declare a vendetta on the player who keeps killing you (on the death screen)|
|**Tab**|Show the scoreboard|

In the Reborn menu: **Up/Down** or **W/S** move, **Left/Right**, **A/D** or **Q/E** switch tabs, **Enter** selects, **Esc** or **Backspace** goes back.

All keys can be changed in `MultiplayerReborn.ini`.

\---

## Settings

Everything is in `MultiplayerReborn.ini`, and each option is explained in the file. Every feature can be turned off there, for example:

* `\[LastStand] Mode=0`: Gang Wars plays as a normal team match instead of Last Stand
* `\[Bots] Outfits=0`: bots don't get their own outfits
* `\[Bots] Looting=0`: bots don't loot bodies
* `\[Looting] Prompt=0`: use a simple "HOLD TO LOOT" prompt instead of the game's ring icon
* `\[Minimap] BotBlips=1`: always show AI players on the minimap

\---

## Uninstall

Delete these from the game folder:

* `MultiplayerReborn.asi`
* `MultiplayerReborn.ini`
* `MultiplayerReborn.log`
* `MultiplayerReborn\_Progress.ini` and `MultiplayerReborn\_Players.ini`, if present (your progress and the AI players' list)
* The `MPReborn` folder (map data, AI careers, your character)

Nothing else in the game is changed.

\---

## Good to know

* **LAN only, enforced.** The mod hides the Playlist, Private Match and Last Played entries in the multiplayer menu. If a non-LAN session is entered anyway, the mod switches itself off for that session and undoes every change it makes to the game. It never runs in online matches.
* **No online tampering.** The mod doesn't bypass Steam DRM or Rockstar sign-in, and it doesn't touch your online profile.
* **Your progress is separate.** Ranks, unlocks and cash earned with the mod are kept in the mod's own files.
* **AI players are not real network players.** The game's own scoreboard and online stats don't count them; the mod keeps its own scores.
* **Version history** is in `CHANGELOG.md`.

\---

## Credits

* ScriptHook and the Max Payne 3 native SDK by alloc8or
* Max Payne 3 by Rockstar Games. This is a fan-made mod, not affiliated with Rockstar Games.

