# Skyrim Special Edition - Archipelago Randomizer

Ce dépôt contient l'**APWorld**, le **mod** et le **launcher** permettant d'intégrer **Skyrim Special Edition** au système de randomizer multiworld [Archipelago](https://archipelago.gg).

> **Version expérimentale.** Conservez une sauvegarde distincte pour vos parties Archipelago.

> Le launcher est disponible en français et en anglais via le bouton **Langue / Language** dans la barre latérale. Les messages en jeu du mod sont actuellement uniquement en français.

---

## 📋 Prérequis

Avant de commencer, assurez-vous de disposer des éléments suivants :
* **Skyrim Special Edition** sur Steam (testé avec la version `1.7.104`), incluant les extensions Dawnguard, Hearthfire et Dragonborn.
* **Mod Organizer 2** installé et fonctionnel.
* **SKSE64** (`2.3.1`), **PapyrusUtil** et **Address Library for SKSE Plugins**, correspondant à la version de votre jeu.
* **.NET 10 Desktop Runtime** pour faire fonctionner le launcher.
* **Archipelago** (version `0.6.7` ou supérieure), uniquement nécessaire pour **générer ou héberger** une partie (inutile pour en rejoindre une).

---

## 🚀 Installation

L'installation se fait via le launcher fourni, qui gère à la fois le mod dans Mod Organizer et l'ajout du monde dans Archipelago.

### 1. Installer le Mod (Dans le jeu)
1. Fermez Skyrim et Mod Organizer 2.
2. Lancez `Skyrim.AP.Launcher.exe`.
3. Rendez-vous dans l'onglet **État de la configuration** et cliquez sur **Installer le mod dans Mod Organizer**.

*Note : Le launcher copie le mod, l'active dans le profil sélectionné, active les logs Papyrus et signale les prérequis manquants (sans les installer automatiquement).*

### 2. Installer l'APWorld (Pour générer ou héberger)
1. Dans l'onglet **État de la configuration** du launcher, cliquez sur **Installer l'apworld**.

---

## 🎮 Comment jouer (Connexion au Multiworld)

1. Créez votre fichier `.yaml` dans le launcher via **Créer mon YAML** et envoyez-le à l'hôte. Pour héberger, utilisez **Héberger un multimonde** afin de générer la partie à partir des fichiers YAML des joueurs.
2. Dans le launcher, ouvrez **Rejoindre un multimonde** et renseignez :
   * **Adresse du serveur :** `archipelago.gg:[port]` (ou `localhost:38281` pour un serveur local)
   * **Nom du joueur (slot) :** le nom défini dans votre YAML
   * **Mot de passe :** *(laisser vide s'il n'y en a pas)*
3. Cliquez sur **Se connecter** et **gardez le launcher ouvert** pendant toute la session.
4. Lancez le jeu via **SKSE depuis Mod Organizer** : sélectionnez `SKSE` dans la liste en haut à droite, puis cliquez sur **Run** *(le launcher ne démarre pas le jeu lui-même)*.

---

## ⚙️ Ce qui est randomisé

* **Emplacements (Checks) :** Environ 750 avec les options par défaut, répartis entre :
  * Les lieux découverts ;
  * Les quêtes terminées ;
  * Les mots de puissance appris ;
  * Les livres de compétence obtenus ;
  * Les Pierres dressées activées.
* **Objets reçus :**
  * **Laissez-passer (Travel passes) :** Blancherive est ouverte dès le départ. Les checks des autres régions (y compris Solstheim) sont retenus jusqu'à l'obtention de leur laissez-passer.
  * **Fragments d'âme de dragon :** requis dans la logique de génération pour terminer la quête principale.
  * **Objets de remplissage (Fillers) :** or, crochets, potions de soin, gemmes spirituelles magistrales, âmes de dragon et points de compétence (perks).
* **Indicateurs en jeu :**
  * Une flèche dorée apparaît au-dessus des lieux, livres et pierres à proximité.
  * La quête **Checks Archipelago** marque les 5 lieux non découverts les plus proches sur la carte et la boussole.
* **Options YAML notables :**

| Option | Effet | Défaut |
|---|---|---|
| `fragments_required` | Nombre de fragments requis (1 à 30) | `15` |
| `quest_checks` | Les quêtes donnent des checks | activé |
| `skill_book_checks` | Les livres de compétence donnent des checks | activé |
| `shout_checks` | Les mots de puissance donnent des checks | activé |
| `civil_war` | Camp de la guerre civile (`legion` ou `stormcloaks`) | `legion` |
| `dawnguard` | Camp de Dawnguard (`dawnguard` ou `vampires`) | `dawnguard` |
| `dark_brotherhood` | Confrérie noire (`join` ou `destroy`) | `join` |
| `kill_paarthurnax` | Inclut le check pour tuer Paarthurnax | désactivé |

---

## ⚠️ Limitations connues

* Les prérequis entre les quêtes et les lieux ne sont pas modélisés.
* Les quêtes et les mots de puissance n'ont pas de marqueur en jeu.
* Les marqueurs sur la carte, la connexion du launcher avec le jeu réel ainsi que les checks des livres de compétence et des pierres dressées nécessitent encore des tests en jeu.

---

## 🛠️ Compiler depuis les sources (Développeurs)

Depuis le dossier racine du projet :

### APWorld (Python)
```powershell
python -I archipelago\apworld\build.py
```

### Mod
```powershell
python -I archipelago\mod\generer.py
```
Compilez ensuite le projet `SkyrimArchipelago` avec `skyrim-modding-tools-mcp` (`buildProject`). La compilation des scripts nécessite les sources de PapyrusUtil dans `Data\Source\Scripts`.

### Launcher (.NET)
*(À compiler après le mod, car il embarque les fichiers de ce dernier)*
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
