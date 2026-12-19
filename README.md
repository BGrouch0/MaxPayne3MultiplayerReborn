MAX PAYNE 3: MULTIPLAYER REBORN  -  Barnabots edition, version 0.9.2
====================================================================

Offline multiplayer for Max Payne 3 (Steam PC, latest patch). Host a LAN match on your own and the empty slots
fill with bots. Not made or endorsed by Rockstar Games. LAN only: do not take mods online. Nothing is sent to
Rockstar.

IF YOU PAID MONEY FOR THIS MOD, YOU WERE SCAMMED -BGROUCHO




INSTALL
-------
Copy everything in this zip into the game folder (the one with MaxPayne3.exe), for example
  D:\Steam Library\steamapps\common\Max Payne 3\Max Payne 3\
so that you get:
  dinput8.dll                     Ultimate ASI Loader 10.1.3 (loads the plugin; MIT licence, see licenses\)
  plugins\MP3Kex.asi              the plugin
  plugins\MP3KexLogic.dll         its logic library
  plugins\walk\ready\...          walk maps for maps without nav data
  MultiplayerReborn.ini           Multiplayer Reborn's settings
  MPReborn\MPEmulator\MultiplayerReborn_Players.ini   the AI player pool
If you use the standalone Multiplayer Reborn, rename MultiplayerReborn.asi to MultiplayerReborn.asi.off. This
version replaces it, and running both at once is not supported.
Replace your old MultiplayerReborn.ini with this one: it holds only the settings this version reads.
Before the first start, back up  Documents\Rockstar Games\Max Payne 3\Profiles  (the whole folder).

Then go to MULTIPLAYER > LAN and host a match. Bot settings are in the lobby's BOT OPTIONS. The REBORN page has
the Multiplayer Reborn switches: progression, cash, unlock limits, AI players, name tags and rank bar.

IF YOU PAID MONEY FOR THIS MOD, YOU WERE SCAMMED -BGROUCHO




WHAT IS IN IT
-------------
This version merges two mods. Barnabots is the base; Multiplayer Reborn's systems are built on top of it.

From Barnabots (Max Payne 3 KEX 1.2.0 by SirBarnaby, GPL-3.0):
  - The bots: they join the game's own LAN lobby as players and play the game's own modes.
  - How they play: aiming, cover, movement, Shootdodge and rolls, grenades, teamwork, vendettas, bounties, taunts
    and lobby chat.
  - Navigation, the walk maps (plugins\walk\ready) and spawning.
  - The match flow: lobby, match start, match end and the step back to the lobby.
  - The lobby's BOT OPTIONS menu, the kill feed, the scoreboard rows and the minimap blips for bots.
  - The way Bursts are played through the game itself (from Barnabots' 2.0 branch).
  - The way your rank, cash and loadouts are shown in the game's own menus.

From Multiplayer Reborn (by Barry Grouch, BGrouch0):
  - Progression: your rank and XP on the game's own XP bar, with XP for kills, headshots, assists, Bursts and
    match placing.
  - The cash economy: the mod's own cash, used in the game's loadout screen. Purchases are kept for good.
  - The AI player network (BotNetwork): named AI players from MultiplayerReborn_Players.ini. Each has its own
    career, with rank, XP, cash, kills and weapon levels.
  - Grinds: the game's own grinds screen counts and completes LAN play. Modes open through the game's own
    training grinds.
  - Weapon XP, weapon levels, and attachment and dual-wield unlocks at the game's own weapon levels.
  - Rank limits on weapons, items and Bursts, at the game's own ranks.
  - Adrenaline for fighting bots, for you and the bots, at half its gain.
  - The tracking HUD: name tags (teammates within 60 m, opponents within 30 m, only when you can see them) and
    a rank bar with your cash.
  - The team-kill fix: damage from teammates is given back in team modes.
  - The MPReborn profile: a separate multiplayer profile that starts new. Your Rockstar profile is not used.
  - LAN only in the multiplayer menu (the online entries are hidden).
  - MultiplayerReborn.ini and the AI player pool.

Added in the merge:
  - The PLAYER CARD shows your MPReborn profile: rank, XP bar, kills, deaths, matches and weapons.
  - Lobby rotation: bots come and go between matches, at most 4 in 20 s, and a seat stays empty for 3 s.
  - The loading screen's PLAYERS tab lists the bots of the match.
  - A 20 s countdown after a match, then back to the lobby.
  - Melee, looting and looted-cash grinds. Looted cash goes to your cash.
  - Your Bouncing Betty goes off when a bot comes near it.


IF YOU PAID MONEY FOR THIS MOD, YOU WERE SCAMMED -BGROUCHO




SETTINGS (MultiplayerReborn.ini)
--------------------------------
[Progression]    progression on/off, rank limits, rank bar, XP values, headshot bones, Burst XP, grind rewards
[Economy]        cash on/off, match placing cash, grind reward cash
[KillEffects]    the "+XP" pop-up and kill XP
[TeamDeathmatch] assist XP and the assist damage threshold
[Adrenaline]     adrenaline for kills and hits
[Network]        AI players from the pool (off = Barnabots' own bots)
[Bots]           the AI players' own cash
[Hud]            name tags
[Profile]        the MPReborn profile on/off
Each setting is explained in the file.

IF YOU PAID MONEY FOR THIS MOD, YOU WERE SCAMMED -BGROUCHO

THE MPREBORN PROFILE
--------------------
The mod keeps its own multiplayer profile in MPReborn\Profile\<id>\. It starts new, like a new player: rank 1,
no cash, no purchases, the preset loadouts and every grind at 0.
  - At the game's start, your own Rockstar multiplayer files (MP3_STATS, MP3_LOADOUT, MP3_PLAYERCUSTOM,
    cloudsavedata.dat, 50115E4F.dat) are copied to Documents\Rockstar Games\Max Payne 3\KEX backups\MPReborn -
    your own profile\, and the MPReborn copies take their place. When the game closes, your files go back.
    After a crash, this happens at the next start.
  - Single-player files (MP3_PROGRESSION, MP3_PROG_BACKUP) are never copied or changed.
  - To start over: close the game, then delete MPReborn\Profile or MPReborn\MPEmulator\
    MultiplayerReborn_Progress.ini. The old profile is kept in KEX backups.
  - To turn it off: set ModProfile=0 under [Profile] in MultiplayerReborn.ini.
Your progress is kept in MPReborn\MPEmulator\MultiplayerReborn_Progress.ini. The AI players' careers are kept in
MPReborn\MPEmulator\BotNetwork.ini. The mod makes both files.

IF YOU PAID MONEY FOR THIS MOD, YOU WERE SCAMMED -BGROUCHO




WHAT WORKS AND WHAT DOESN'T
---------------------------
Seen working in play:
  - Bots in LAN matches: Deathmatch and its variants, Team Deathmatch, Gang Wars, Dead Men Walking.
  - Your rank and XP on the game's XP bar; the PLAYER CARD shows your MPReborn profile.
  - Cash in the game's loadout screen, with purchases kept for good.
  - AI players with their own careers, shown on the scoreboard.
  - Headshot and assist XP with the game's XP pop-up.
  - The game's grinds screen counts LAN play (kills, headshots, melee, weapons, streaks, assists, wins, Bursts,
    looting).
  - Grinds complete when their goal is reached.
  - Modes open through the training grinds.
  - Rank limits on unlocks.
  - Weapon levels: weapons level up, and attachments unlock and can be equipped.
  - Lobby rotation.
  - Adrenaline for you and the bots.
  - Bots' Bursts, shown on the death screen when a bot kills you with one.
  - The post-match countdown and the return to the lobby.
  - Name tags and the rank bar.
  - The scoreboard.
  - LAN only in the multiplayer menu.
  - Bouncing Betty against bots.
  - Team kills: a single hit from a teammate is given back.
Known problems:
  - The game sometimes crashes when it goes back to the lobby after a match.
  - Team kills still happen when a teammate keeps shooting or kills in one blow.
  - Flexible Killer does not complete: it moves up once per match instead of counting kills with each preset.
  - The bots in the loading screen's PLAYERS tab show for a second and then disappear.
  - Weapon XP does not always show in the game's menus.
  - A loading screen can now and then show a white box instead of the map picture.
  - Bodies are cleared during a match as in the game.
Not in this version:
  - Clicking a bot's name in the pre-match lobby to see its stats.
  - Buying Burst level upgrades.
  - The death-screen bullet sprites.
  - Mode objective and item grinds.


IF YOU PAID MONEY FOR THIS MOD, YOU WERE SCAMMED -BGROUCHO


IF SOMETHING GOES WRONG
-----------------------
The plugin writes plugins\MP3Kex.log, and keeps the one before as MP3Kex.prev.log. After a crash, copy
MP3Kex.prev.log somewhere before you start the game again.

To remove the mod: close the game, then delete plugins\MP3Kex.asi and plugins\MP3KexLogic.dll. Your own
multiplayer files are back by then, because they go back when the game closes. After a crash, copy them back from
KEX backups\MPReborn - your own profile\ first.




LICENCE AND SOURCE
------------------
GPL-3.0 (LICENSE.txt), the same as Barnabots. The full source of this version is in source\: a zip of the source
tree, plus SOURCE_COMMIT.txt with its commit. Barnabots' own README is source\README-Barnabots.md.
NOTICE.txt says who made what.

IF YOU PAID MONEY FOR THIS MOD, YOU WERE SCAMMED -BGROUCHO

