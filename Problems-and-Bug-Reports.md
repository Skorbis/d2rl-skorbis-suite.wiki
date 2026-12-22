# Problems and bug reports

## Quick answers

| Problem | What to do |
|---|---|
| A feature is missing in the game | Install the plugin folder **and** the mod folder, tick both, *Install Mods* |
| An orange `*` in Options > Extensions | A part of the data mod is off: tick it in D2RMM and install again |
| All settings are gone after an Install | Tick the Safeguards Bundle. Without it every plugin starts with its defaults |
| No tab "Extensions" in the options | It comes with the Safeguards Bundle |
| The Ingame Wiki does not show a mod's items | Put the Ingame Wiki last in the list and install again |
| "BadInventory" when a character loads | The Charm Inventory was made smaller with charms in it: choose the bigger size again. Nothing is lost |
| "bad hireables" when a character loads | The Merc Bundle is missing: install it again, or use the Safeguards Bundle |
| Text is cut off or too big | Switch Large Font Mode off |
| Two page grids or searches in the stash | Another stash plugin does the same: keep only one |

## Messages that are harmless

- A red line with `0x1F8771` in the log, when a line with `accepted` follows.
- "An assertion was caught and ignored ... `Name of toggled panel is not a child of SettingsPanel`".

## Report a bug

Open an issue on the **Issues** tab with:

- what you did, what happened, and what you expected. A screenshot helps.
- the versions of the Skorbis Suite, D2RLoader and D2R, and your other mods and plugins.
- the logs of that game, copied **before** you start the game again:
  - `d2rloader.log` in the game folder's `d2rloader\logs`
  - the bundle's own log in `mods\<your mod>\d2rloader\logs`
- for a crash: the newest file in the game folder's `d2rloader\crashes`.

> The logs contain folder names of your PC, and these can have your Windows user name in them. Look through them before you post.

## You lost an item or a mercenary?

1. Stop playing that character.
2. Copy all its files and the shared stash to a safe place.
3. Look into the [vault](Safeguards#the-vault).
4. Then open an issue. Do not post your saves unless you are asked.
