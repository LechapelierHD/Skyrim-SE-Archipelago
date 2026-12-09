# Skyrim Special Edition - Archipelago Randomizer

<img src="archipelago-skyrim-icon.png" alt="Skyrim Archipelago logo" width="160">

![Version](https://img.shields.io/badge/version-0.1.0-blue?style=flat-square)
![Archipelago](https://img.shields.io/badge/Archipelago-0.6.7%2B-green?style=flat-square)
![Status](https://img.shields.io/badge/status-experimental-orange?style=flat-square)

This project contains the **APWorld**, the **mod** and the **launcher** that bring **Skyrim Special Edition** into the [Archipelago](https://archipelago.gg) multiworld randomizer.

> **Experimental version.** Keep a separate save for your Archipelago games.

> The launcher is available in French and English: use the **Langue / Language** button in the sidebar. The mod's own in-game messages are currently in French only. Button names below are given in French, with a translation.

---

## 📋 Requirements

* **Skyrim Special Edition** on Steam (tested with version `1.7.104`), with the Dawnguard, Hearthfire and Dragonborn add-ons.
* **Mod Organizer 2**.
* **SKSE64** (`2.3.1`), **PapyrusUtil** and **Address Library for SKSE Plugins**, matching your game version.
* **.NET 10 Desktop Runtime** for the launcher.
* **Archipelago** `0.6.7` or later, only to **generate or host** a game. You do not need it to join one.

---

## 🚀 Installation

### 1. Install the mod
1. Close Skyrim and Mod Organizer.
2. Open `Skyrim.AP.Launcher.exe`.
3. Go to **État de la configuration** (Setup status) and click **Installer le mod dans Mod Organizer** (Install the mod into Mod Organizer).

The launcher copies the mod, enables it in the selected profile, turns on Papyrus logging and reports missing requirements (it does not install them).

### 2. Install the APWorld (to generate or host)
In **État de la configuration** (Setup status), click **Installer l'apworld** (Install the apworld).

---

## 🎮 How to play

1. Create your `.yaml` in the launcher with **Créer mon YAML** (Create my YAML) and send it to the host. To host, use **Héberger un multimonde** (Host a multiworld): it generates the game from the players' YAML files.
2. In the launcher, open **Rejoindre un multimonde** (Join a multiworld) and fill in:
   * **Server address:** `archipelago.gg:[port]` (or `localhost:38281` for a local server)
   * **Player name (slot):** the name set in your YAML
   * **Password:** leave empty if there is none
3. Click **Se connecter** (Connect) and **keep the launcher open** for the whole session.
4. Start the game with **SKSE from Mod Organizer**: pick `SKSE` in the list at the top right, then click **Run**. The launcher does not start the game itself.

---

## ⚙️ What is randomized

### Locations (checks)
About 750 with the default options:
* discovered locations;
* completed quests;
* learned words of power;
* skill books obtained;
* Standing Stones activated.

### Received items
* **Travel passes:** Whiterun is open from the start. Checks from other regions (including Solstheim) are held until you receive their pass.
* **Dragon Soul Fragments**, required for the end of the main quest in the generation logic.
* **Fillers:** gold, lockpicks, healing potions, grand soul gems, dragon souls and perk points.

### In-game markers
* A golden arrow above nearby locations, books and stones.
* The **Checks Archipelago** quest marks the 5 closest undiscovered locations on the map and compass.

### YAML options

| Option | Effect | Default |
|---|---|---|
| `fragments_required` | Fragments needed (1 to 30) | `15` |
| `quest_checks` | Quests give checks | on |
| `skill_book_checks` | Skill books give checks | on |
| `shout_checks` | Words of power give checks | on |
| `civil_war` | `legion` or `stormcloaks` | `legion` |
| `dawnguard` | `dawnguard` or `vampires` | `dawnguard` |
| `dark_brotherhood` | `join` or `destroy` | `join` |
| `kill_paarthurnax` | Includes the check for killing Paarthurnax | off |

---

## ⚠️ Known limitations

* Prerequisites between quests and locations are not modelled.
* Quests and words of power have no in-game marker.
* Map markers, the launcher connection with the real game, and skill book and stone checks still need in-game testing.

---

## 🛠️ Building from source

From the project folder:

**APWorld**
```powershell
python -I archipelago\apworld\build.py
```

**Mod**
```powershell
python -I archipelago\mod\generer.py
```
Then build the `SkyrimArchipelago` project with `skyrim-modding-tools-mcp` (`buildProject`). Compiling the scripts requires the PapyrusUtil sources in `Data\Source\Scripts`.

**Launcher** (after the mod, since it bundles the mod files)
```powershell
dotnet build -c Release archipelago\launcher
```

---

## 🐛 Reporting a bug

In the launcher, open **Signaler un bug** (Report a bug): it creates a zip with your description and the logs. Nothing is sent automatically. Add your `.yaml` file and the game seed before sending it to the developer.

---

## 🙏 Credits

* Built on [Archipelago](https://github.com/ArchipelagoMW/Archipelago).
* Uses [SKSE64](https://skse.silverlock.org), PapyrusUtil and Address Library.
* Unofficial project, not affiliated with Bethesda.
