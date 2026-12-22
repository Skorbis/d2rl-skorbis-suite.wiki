# Safeguards Bundle

Keeps your items and your plugin settings safe, and puts the settings of every plugin into the game. It works alone and with any other D2RLoader plugins.

- [The vault](#the-vault)
- [Your settings survive an Install](#your-settings-survive-an-install)
- [Options > Extensions](#options--extensions)

## The vault

The game deletes an item when its place or type is gone: a bigger stash, an extra gear slot, a mod's own weapon. The vault catches those items, so you can remove another Skorbis bundle and keep playing with your saves.

![The window Safeguarded Items](images/vault.jpg)

- **It works by itself.** When you leave a game, a copy of all your items is kept beside your save. When you come back, the copy is compared with what the game loaded. What the game deleted goes into the vault, and a chat line tells you.
- **It covers** worn gear, inventory, belt, cube, stash, shared stash, Charm Inventory, your first mercenary's gear and your gold.
- **The window "Safeguarded Items"** has four tabs: Stash, Character, Mercenary and Other. The items lie in their old places, and the tooltip shows the real stats and where each one was. The search box also looks through the stats.
- **Click an item** to take it into your inventory. It is exactly the item you had. No room? Then it stays in the vault.
- **Click the gold** to take as much as you can carry.

**Open it** with a hotkey: Options > Controls > Skorbis (no key at first). Or type `skvault open` in the D2RLoader console.

Before you remove something, read [Before you remove a bundle](Before-you-remove-a-bundle). It also says what the vault does not cover.

## Your settings survive an Install

Every *Install Mods* in D2RMM wipes the settings of **all** plugins. The Plugin Settings Guard keeps a copy of them and puts back what is missing at the next game start. This works for every plugin, not only for Skorbis' own.

- The copies are in `Saved Games\Diablo II Resurrected\mods\<your mod>\Skorbis\config-copies`.
- A settings file that is still there is never overwritten.
- **To reset one plugin,** delete its file in `d2rloader\config` **and** its copy in `config-copies`.

## Options > Extensions

A new tab in the game's options.

![The overview in Options > Extensions](images/extensions-overview.jpg)

- Every Skorbis bundle has its own group, with an on/off box for the bundle and one for each feature.
- **Settings** opens the page of a feature. The search box finds features and settings.
- A red `*` means: this change needs a game restart. Everything else works at once.
- An orange `*` means: a part of the data mod is missing. Tick it in D2RMM and install again.

![The settings of one feature](images/extensions-settings.jpg)

- **Profiles:** save your settings under a name, load them again, or share them through the clipboard.
- **Other plugins:** every other loaded plugin gets a page too, made from its own settings file. Those changes work after a game restart.
