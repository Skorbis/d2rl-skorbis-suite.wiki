# Skorbis Suite

Four bundles for Diablo II: Resurrected (Reign of the Warlock) on [D2RLoader](https://d2rloader.net). Take them all, or only the ones you like: every bundle works without the others.

![A fight with the suite: Monster HUD, damage numbers, Status HUD, mini views](images/fight.jpg)

| Bundle | What it does | Pages |
|---|---|---|
| **Safeguards** | Keeps your items and plugin settings safe when mods change | [Safeguards](Safeguards) |
| **UI** | Bigger windows, stash search, charm page, tooltips, HUD | [Windows and stash](UI-Windows-and-Stash), [Charm Inventory](UI-Charm-Inventory), [Stats and tooltips](UI-Stats-and-Tooltips), [HUD](UI-HUD) |
| **Merc** | Up to five mercenaries, more gear slots, an Act 4 mercenary | [Mercenaries](Mercenaries) |
| **Ingame Wiki** | A Wiki in the pause menu, made from your own game tables | [Ingame Wiki](Ingame-Wiki) |

> **Early test version - expect bugs.** Each feature was tried in the game, but nobody has played through the whole game with the suite yet.
> **Back up your saves before you install:** always all files of a character together, and the shared stash. They are in `Saved Games\Diablo II Resurrected\mods\<your mod>`.

**Offline play only.** Never take a modded game onto Battle.net.

## You need

- D2R 3.4.95032
- [D2RLoader 1.4.2 or newer](https://d2rloader.net/download.html)
- [D2RMM Custom](https://github.com/yinyin333333/d2rmm/releases/latest) (D2RMM for D2RLoader)

## Install

1. Back up your saves and close the game.
2. Download `Skorbis-Suite-<version>.zip` from the Releases page and unpack it. Do not use "Source code".
3. In D2RMM Custom, open the **Plugins** tab and drag these three folders onto it. Tick all three entries.
   - `d2rl-skorbis-safeguards-bundle`
   - `d2rl-skorbis-ui-bundle`
   - `d2rl-skorbis-merc-bundle`
4. Open the **Mods** tab, drag these four folders onto it and click *Refresh List*.
   - `SkorbisSafeguardsBundle`
   - `SkorbisUIBundle`
   - `SkorbisMercBundle`
   - `SkorbisIngameWiki`
5. Tick the mods and put them in this order, top to bottom:
   1. Skorbis Safeguards Bundle
   2. Skorbis UI Bundle
   3. Skorbis Merc Bundle
   4. Your other mods
   5. Skorbis Ingame Wiki, always last
6. Click *Install Mods* and wait for the green message. Then start the game through D2RLoader.

A bundle is its plugin folder **and** its mod folder, so always install both. The Ingame Wiki has only a mod folder.

## First look in the game

- **Options > Extensions** has the settings of every bundle.
- **Options > Controls > Skorbis** has the hotkeys. Most have no key at first.
- **Esc** has the Wiki button.

## Update

Do the same with the new zip. Each plugin folder replaces its old entry; replace the mod folders too. Your settings come back after the Install as long as the Safeguards Bundle is ticked.

## Remove a bundle

Read [Before you remove a bundle](Before-you-remove-a-bundle) first.

## Not tested yet

- A full playthrough, from a new character to Hell
- Other resolutions than 2560x1440, and other game languages than English
- Playing with a controller
- Large Font Mode: it has known problems, please leave it off
- TCP/IP games
- Classic and Lord of Destruction characters
- The vault with a very full stash (thousands of items)

Something is broken? See [Problems and bug reports](Problems-and-Bug-Reports).
