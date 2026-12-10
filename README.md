# Skyrim Special Edition - Archipelago Coming soon mod

This repository contains the **APWorld**, the **mod** and the **launcher** that bring **Skyrim Special Edition** into the [Archipelago](https://archipelago.gg) multiworld randomizer.

> **Experimental version.** Keep a separate save for your Archipelago games.

> The launcher is available in French and English through the **Langue / Language** button in the sidebar. The mod's in-game messages follow the game's language (French or English, based on `sLanguage` in `Skyrim.ini`); other languages are shown in English.

---

## 📋 Requirements

Before you start, make sure you have the following:
* **Skyrim Special Edition** on Steam (tested with version `1.7.104`), including the Dawnguard, Hearthfire and Dragonborn add-ons.
* **Mod Organizer 2**, installed and working.
* **SKSE64** (`2.3.1`), **PapyrusUtil** and **Address Library for SKSE Plugins**, matching your game version.
* **.NET 10 Desktop Runtime** to run the launcher.
* **Archipelago** (version `0.6.7` or later), only needed to **generate or host** a game (not needed to join one).

---

## 🚀 Installation

Installation is done through the provided launcher, which handles both the mod in Mod Organizer and adding the world to Archipelago.

### 1. Install the mod (in the game)
1. Close Skyrim and Mod Organizer 2.
2. Run `Skyrim.AP.Launcher.exe`.
3. Go to the **État de la configuration** (Setup status) tab and click **Installer le mod dans Mod Organizer** (Install the mod into Mod Organizer).

*Note: the launcher copies the mod, enables it in the selected profile, turns on Papyrus logging and reports missing requirements (it does not install them automatically).*

### 2. Install the APWorld (to generate or host)
1. In the launcher's **État de la configuration** (Setup status) tab, click **Installer l'apworld** (Install the apworld).

---

## 🎮 How to play (connecting to the multiworld)

1. Create your `.yaml` file in the launcher with **Créer mon YAML** (Create my YAML) and send it to the host. To host, use **Héberger un multimonde** (Host a multiworld) to generate the game from the players' YAML files.
2. In the launcher, open **Rejoindre un multimonde** (Join a multiworld) and fill in:
   * **Server address:** `archipelago.gg:[port]` (or `localhost:38281` for a local server)
   * **Player name (slot):** the name set in your YAML
   * **Password:** *(leave empty if there is none)*
3. Click **Se connecter** (Connect) and **keep the launcher open** for the whole session.
4. Start the game through **SKSE from Mod Organizer**: pick `SKSE` in the list at the top right, then click **Run** *(the launcher does not start the game itself)*.

---

## 🧰 The launcher in detail

| Tab / button | What it does |
|---|---|
| **Accueil** (Home) | Reminds you how to start the game with SKSE from Mod Organizer 2. |
| **Rejoindre un multimonde** (Join a multiworld) | Connects directly to the Archipelago server, without the Archipelago client. It sends the checks made in game and delivers the items you receive. |
| **Créer mon YAML** (Create my YAML) | Creates your YAML file with a live preview, saves it in "Mes YAML" (My YAMLs) or copies it to the desktop. |
| **Marqueurs** (Markers) | In-game marker settings: on/off, top-right banner, range, text size, detail level, hide blocked checks. Changes apply in game within a few seconds, without restarting. |
| **Héberger un multimonde** (Host a multiworld) | Generates the game from the players' YAML files and starts a local server (Archipelago required). |
| **État de la configuration** (Setup status) | Installs the apworld and the mod into Mod Organizer 2, enables the Papyrus log and reports missing requirements. |
| **Mises à jour** (Updates) | Manually installs a patch (zip) dropped in the "Patchs" folder. |
| **Signaler un bug** (Report a bug) | Creates a zip with your description, the logs and an **automatic diagnosis** (`00-PROBLEMES.txt`) that checks the connection, the mod installation, SKSE, the Papyrus log and crashes, with a fix for each problem. The history lets you show the zip, copy it to the desktop or delete it. |
| **Langue / Language** | Switches the launcher between French and English. |
| **Support** | Opens the Discord server to ask for help. |

---

## ⚙️ What is randomized Under evaluation and testing.

* **Locations (checks):** about 890 with the default options, split between:
  * Discovered locations;
  * Completed quests (main, guild, Daedric, side and miscellaneous; not repeatable ones);
  * Learned words of power;
  * Skill books obtained;
  * Standing Stones activated.
  * Daedric artifacts and unique items obtained;
  * Dragon claws obtained;
  * Levels reached (up to a chosen level);
  * Perks taken (up to a chosen number).
* **Received items:**
  * **Travel passes:** Whiterun is open from the start. Checks from other regions (including Solstheim) are held until you receive their pass.
  * **Dragon Soul Fragments:** required in the generation logic to finish the main quest.
  * **Shouts:** each of the 27 shouts is locked until you receive it (`shout_lock` option). Learning a word of power still gives its check. Dragonrend and Unrelenting Force are always required for the end of the game, because the main quest needs them.
  * **Fillers:** gold, lockpicks, healing potions, grand soul gems, dragon souls and perk points.
  * **Dragon claws:** with `dragon_claw_lock`, a claw found in the world is taken away until you receive it from the multiworld (the check is still sent).
  * **Level Up:** gives you one level's worth of experience.
* **DeathLink (optional):** when a player with `death_link` enabled dies, the other players who enabled it die too.
* **In-game markers:**
  * A golden arrow appears above nearby locations, books and stones.
  * The **Checks Archipelago** quest marks the 5 closest undiscovered locations on the map and compass.
  * Text labels like the RE Village mod: `[AP] Lockpicks (10) (for you)  35m  +2m`, showing the item hidden in the check, who it is for, the distance and the height difference.
  * Labels also mark artifacts, unique items, dragon claws and books lying in a chest, a barrel or on an NPC.
  * Colours: red for a trap, gold for a progression item, blue for a useful item, white for the rest, grey for a check held by a missing travel pass.
  * The text size follows the screen resolution (ultrawide included); **numpad +** and **numpad -** make it bigger or smaller in game (50 % to 250 %).
  * A banner at the top right shows your slot, your location and how many checks are nearby.
* **Notable YAML options:**

| Option | Effect | Default |
|---|---|---|
| `fragments_required` | Number of fragments required (1 to 30) | `15` |
| `quest_checks` | Quests give checks | on |
| `skill_book_checks` | Skill books give checks | on |
| `shout_checks` | Words of power give checks | on |
| `unique_item_checks` | Daedric artifacts and unique items give checks | on |
| `dragon_claw_checks` | Dragon claws give checks | on |
| `dragon_claw_lock` | Dragon claws are locked until received as items | on |
| `level_checks` | Each level from 2 up to this level gives a check (1 = none, max 81) | `30` |
| `perk_checks` | Number of perks that give a check (0 = none, max 100) | `25` |
| `death_link` | A player's death kills the other players who enabled it (DeathLink) | off |
| `shout_lock` | Each shout is locked until received as an item (words still give checks) | on |

---

## ⚠️ Known limitations

* Prerequisites between quests and locations are not modelled. A quest that excludes another can stay impossible in a given game.
* Repeatable quests (bounties, radiant tasks, Creation Club quests) give no check.
* Shout locking, DeathLink and the extra quest checks have only been tested against a simulated game, not in Skyrim itself.
* Quests and words of power have no in-game marker.
* Map markers, the launcher's connection with the real game, and the skill book and Standing Stone checks still need in-game testing.
* Labels showing the item inside a check need the launcher: the Archipelago Python client does not send that information to the game.
* Dragon claw locking is handled by the launcher only.
* Artifact, dragon claw, level and perk checks and the Level Up item still need in-game testing.

---

## 🛠️ Building from source (developers)

From the project's root folder:

### APWorld (Python)
```powershell
python -I archipelago\apworld\build.py
```

### Mod
```powershell
python -I archipelago\mod\generer.py
```
Then build the `SkyrimArchipelago` project with `skyrim-modding-tools-mcp` (`buildProject`). Compiling the scripts requires the PapyrusUtil sources and the SKSE sources (`Utility.psc`) in `Data\Source\Scripts`.

### Marker plugin (SKSE, C++)
Build `SKAP_Etiquettes.dll` from `archipelago\mod\etiquettes` with CMake (Visual Studio 2022 Build Tools, vcpkg, CommonLibSSE-NG) in `Release`, then copy it into `archipelago\mod\assets\SKSE\Plugins` before running `generer.py`.

### Launcher (.NET)
*(Build it after the mod, since it bundles the mod's files)*
```powershell
dotnet build -c Release archipelago\launcher
```

---
## 🐛 Bugs, Issues & Support
Since this mod is in active development, you may encounter softlocks, crashes, or minor bugs.
* **Need help or found a bug?** Join our **[Discord Server](https://discord.gg/sTwHsm8y7U)** and **open a support ticket** to send us your bug report so our team can investigate and fix the issue.
* **When submitting your bug report in a ticket**, please include:
  * Your **Archipelago seed**
  * Your **YAML configuration file**
  * Any **error logs** generated by the launcher (`Skyrim.AP.Launcher`)

---

## ⚠️ Disclaimer & Acknowledgments
* **Disclaimer:** This is an **unofficial, community-made mod** built for compatibility with Archipelago. It is **not officially affiliated with, endorsed, or supported by the Archipelago team**. Please do not ask for support regarding this mod in the official Archipelago Discord.
* Built using the open-source [Archipelago](https://archipelago.gg) multiworld framework.
* Thanks to everyone helping with testing, reverse engineering, and logic verification!
