# Bewdar Addons

A Fabric client mod for Hypixel SkyBlock on Minecraft 26.3 (Java 25, Mojang mappings).

Open the settings from the mod's menu. Features include the Dungeon Map (dtMap port, map-item info only), a Croesus
chest profit overlay (Dungeons → Croesus), Party Finder stats, the Blaze and Simon Says solvers, Chat Tabs (Skytils
port), Compact Chat (Devonian port), a CPS Display, Splits, Waypoints, Move Gui and Hypixel Status.

**No automation or ESP.** Since 1.7.0 the mod never clicks, aims, moves, runs gameplay commands or opens menus for you,
and never highlights mobs, players or items through walls. Every macro, auto clicker, triggerbot, aimbot, ESP / tracer
and client-side exploit was removed (see CHANGELOG.md).

## CPS Display (Misc)
Shows how many times you clicked in the last second, e.g. `CPS: 10 | 4` (left | right). You can hide right clicks and drag it in Move Gui.

## GUI Scale
Separate GUI scales for the HUD, inventories / chests and other menus, each with its own Custom toggle (off = your
normal Minecraft GUI scale). Decimals work (e.g. 2.5, or type an exact value like 2.37), with optional Smooth text
at in-between scales (decimal scaling ported from Advanced UI Scale, CC0). The hotbar (with hearts, armour, food
and XP), chat and the crosshair can each have their own scale too. While a screen is open, the HUD behind it uses that screen's scale.

## Licences
Parts of the mod are ported from other projects; their licence files are in `src/main/resources/assets/bewdaraddons/`:
Skytils (AGPL-3.0), Devonian (GPL-3.0), dtMap and Odin (BSD-3-Clause), NoammAddons (CC0), Advanced UI Scale (CC0), SkyHanni (LGPL-2.1), Blade Addons and practical-config (CC0). Because the mod includes
AGPL-3.0 code, sharing it means sharing it under AGPL-3.0.

## Building
`./gradlew build` (Java 25). The jar is in `build/libs/`.

## Settings
`/bewdar` opens the settings. Each page lists its sub-categories; click one to see its settings and use "‹ Back"
(or the back arrow) to return. The search field finds any setting directly.

### Hypixel Status (Misc)
Shows the players you add on the main menu, each with their face and whether they're online on Hypixel. It needs
your Hypixel API key (Party Finder page). Players who hide their online status always show OFFLINE. Faces come from
nmsr.nickac.dev.

### Move Gui (Misc)
Drag every HUD you have turned on (Splits, CPS Display, Bobber Timer, Dungeon Map elements) and
scroll over one to resize it. The keys are listed in the corner of the screen; Esc saves. Open it from Misc, from any
HUD's Position button, or with `/bewdar movegui`. Ported from Blade Addons' Modify GUI (practical-config, CC0).

### Splits (Dungeons)
M7 splits HUD ported from True Splits, drawn like Blade Addons (name on the left, "real (tick)" on the right, plus
Boss Entry and Run Time rows). It shows each split's real time and tick time (the time without lag), with real-time PBs saved and a "took" line in chat as each split ends. From Maxor on, a second HUD breaks the boss into
parts, and after the run chat has clickable breakdown summaries. Each split ends on the same chat line as in Blade
Addons. Drag both HUDs in Move Gui; breakdown length and scroll delay are on the Dungeons page. `/bewdar splits` opens it.
`/faketicktime <split> <ticks>` and `/fakerealtime <split> <ms>` set a split's time by hand (0 = Blood Open ...
8 = Dragons); a faked real time can become a PB, as in True Splits.
\n### Fishing Bobber Timer (Misc)
Shows how long your bobber has been out ("Bobber: 12.3s") while you hold a fishing rod. By default the timer starts
when the bobber touches water or lava; turn off **Start on liquid touch** to count from the cast. Drag it in Move Gui. Ported from SkyHanni (LGPL-2.1).
`/bewdar splits all` shows every split row at once instead of only the ones that have started.
