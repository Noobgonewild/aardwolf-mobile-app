# Pocketwolf

A standalone Android client for [Aardwolf MUD](https://www.aardwolf.com), with the popular
Mudlet add-ons built in and adapted for a phone screen. No Mudlet or MUSHclient needed: install
the app, log in, play.

**[Download the latest version](https://github.com/Noobgonewild/aardwolf-mobile-app/releases/latest/download/pocketwolf.apk)** · [What's new](https://github.com/Noobgonewild/aardwolf-mobile-app/releases)

<p align="center">
  <img src="screenshots/game.jpg" width="200" alt="Game output" />
  <img src="screenshots/snd.jpg" width="200" alt="Search and Destroy campaign targets above the game" />
  <img src="screenshots/shelf.jpg" width="200" alt="The Shelf, with a card for each add-on window" />
  <img src="screenshots/character.jpg" width="200" alt="Character stats" />
</p>

## Features

- **Everything in the bottom bar**: Game, SnD (quest and campaign targets), Chat, Shelf (add-on windows), Char (stats) and Buttons
- **The Shelf**: area maps, inventory, portals, market listings and more, full screen on your phone
- **HP / MN / MV bars** with level, TNL and current room always visible at the top. With DINV on, tap the HP or mana bar to drink a big heal or big mana
- **Custom buttons** above the command line: run an alias, a plain command or Lua, in the colour you pick, on as many pages as you like
- **Aliases and triggers** you can make right on the phone
- **Notifications** when your next quest is ready or a global quest for your level is announced, even with the screen off while you're connected
- **Built-in help**: short guides to the app and every add-on's commands, with search
- **Mapper and Search & Destroy databases included**, made for new players; import your own from Mudlet or MUSHclient any time
- **29 add-ons** preinstalled, and you can switch off the ones you don't want
- **Updates from inside the app**, for both the app and its add-ons

## Requirements

- Android 8.0 or newer
- An Aardwolf character (or make one at the login screen)

## Install

The app is not on the Play Store, so you install it yourself ("sideloading"). It takes a minute.

1. **Download** [`pocketwolf.apk`](https://github.com/Noobgonewild/aardwolf-mobile-app/releases/latest/download/pocketwolf.apk) on your phone.
2. **Tap `pocketwolf.apk`** to install it. It's usually in your *Download* folder.
3. If Android says the app *isn't allowed to install unknown apps*, tap **Settings**, turn on
   **Allow from this source** for the app you opened the APK from, then go back and tap **Install**.
4. If **Google Play Protect** warns about an unknown app, tap **More details → Install anyway**.
   It can show this for apps that don't come from the Play Store.
5. Open **Pocketwolf** from your app drawer.

### Updating the app

1. Open **⚙ → Updates** and tap **Check for updates**.
2. Tap **Download update**, then **Install update**. Installing disconnects you from the game.
3. The first time, Android may ask you to allow installs from Pocketwolf. Allow it, go back and tap **Install update** again.

If your version is too old to have this, download the new APK and install it over the old one.
Either way, your settings, buttons, aliases and databases are kept. Don't uninstall the old
version first, as that deletes them.

## First run

1. The app connects to `aardmud.org`, port `4000`. You can change this in **⚙ → Connection**.
2. Log in with your character name and password, or create a new character.
3. Type `mcheck` to check for add-on updates.
4. Open **⚙ → Help** to look around. Good add-ons to start with are SearchAndDestroy, mmapper and DINV.

## The Shelf

The Shelf tab has a card for each add-on window. Tap a card to open it; Close, Back or tapping
Shelf again returns to the cards.

| Card | What you can do |
|---|---|
| Atlas | Zoom around area maps and search for rooms |
| Inventory | Browse, tick and move items, with a two-list Transfer view |
| Portal manager | Add and repair portals |
| Bookmarks | Tap a bookmark to go there |
| MarketWatch | See listings and price history, bid and buy out |
| DullTracker | Follow your XP, gold, timers, areas and combat stats |
| Bypass | Pick which areas to bypass |
| Spellup | Set up your spellups |
| AutoTrain | Set up stat training |
| itrain | Plan instinct, mastery and potential training |

Bids and training purchases made in these windows ask you to confirm first.

## Settings and help (⚙)

<p align="center">
  <img src="screenshots/options.jpg" width="200" alt="Settings, with a card for each page" />
  <img src="screenshots/options%20help.jpg" width="200" alt="Help, with guides and add-on commands" />
  <img src="screenshots/edit-button.jpg" width="200" alt="Editing a button" />
</p>

One search box covers settings, guides and commands. In Help, tap a command to put it in the
command line, ready to edit. Nothing is sent until you press **Send**.

| Page | What it does |
|---|---|
| Help | Guides to the app, and every add-on's commands by topic |
| Buttons | Add, edit, colour and reorder the buttons above the command line |
| Aliases | Your own aliases |
| Triggers | Your own triggers |
| Add-ons | Switch add-ons on or off |
| Updates | Update the app and its add-ons |
| Sounds | Add-on sounds, and mute all |
| Display | Text size, how many lines to keep, and keeping the screen awake |
| Notifications | Quest ready and global quest alerts |
| Connection | Server, port and command separator |
| Data | Back up or load your settings, and import your own databases |
| About | App and engine version |

### Moving to a new phone

On the old phone, open **⚙ → Data** and use **Backup** to save a settings file. On the new one,
disconnect from the game and use **Load settings** with that file. The backup has your buttons,
aliases, triggers and settings, but not the game databases or what add-ons saved themselves.

## Using your own databases

The app ships with a mapper (`Aardwolf.db`) and Search & Destroy (`SnDdb.db`) database made for
new players: areas up to level 40, Aylor and the continents are fully mapped, and nearly every
other area keeps just the path to its entrance, so speedwalks and campaign runs still work while
you explore the rest yourself.

Already have a full map from Mudlet or MUSHclient? Bring it over:

1. Close Mudlet or MUSHclient on your PC.
2. Put `Aardwolf.db` or `SnDdb.db` (or a zip of your client folder) on Google Drive, OneDrive or the phone.
3. In the app, open **⚙ → Data** and press **Import**. Opening the file with Pocketwolf from Files,
   Drive or a chat app works too.
4. No cloud drive? The Data page can also receive the files from your PC over Wi-Fi.

The included database is kept, and you can switch back at any time.

## Included add-ons

These are also listed in **⚙ → Help**, with all their commands.

| Add-on | What it does | Help |
|---|---|---|
| **SearchAndDestroy** | Campaign, quest and global quest target tracking and hunting (uses mmapper) | `snd help` |
| **mmapper** | Mapper: rooms, routes, portals, bookmarks and an optional maze solver | `mapper help` |
| **DINV** | Inventory manager: tracks, searches and scores your gear. Needed by several add-ons below | `dinv help` |
| **aard_sounds** | Sounds for the other add-ons; set them in ⚙ → Sounds | `msounds` |
| **Bypass_Mudlet** | Bypasses the areas you pick for each ten-level band | `bypass help` |
| **g_areapicker** | Lists areas suited to your level, with alignment and offset controls | `lvl help` |
| **g_atlas** | Gaardian area maps showing where you are | `atlas help` |
| **g_autotrain** | Stat training by weight or from saved templates | `autotrain help` |
| **g_Brandish** | Manages and brandishes charge-safe staves automatically (uses DINV; off until configured) | `gbr help` |
| **g_channels** | Channel history, on the Chat tab | `gcom help` |
| **g_character** | Your stats and reports, on the Char tab | `gstats help` |
| **g_envenom** | Keeps venom on your weapons and restores your gear safely (uses DINV) | `genv help` |
| **g_group_monitor** | Group invites with Accept and Decline links, and low-health alerts | `gmon help` |
| **g_itrain** | Forecasts instinct gains and plans mastery and potential purchases | `itrain help` |
| **g_jokes** | Shows a joke after each level | `snd joke` |
| **g_keydedup** | Moves duplicate keys to the keyring and destroys extra copies | `kdedup help` |
| **g_rainbow_chat** | Colour gradients on your tells and channel messages | `rainbow help` |
| **g_RemindMe** | Reminders for level, remort, tier, quest points, trivia points, trains, practices and gold | `remindme help` |
| **g_shinykeep** | Picks up shiny items of chosen tiers and keeps them (uses DINV) | `shinykeep help` |
| **g_spellup** | Spellup caster that adapts to your level; pauses Hadar while it's active | `gsp help` |
| **Hadar_Spellup_Caster** | Spellups, auras, visibility and landing helpers | `had help` |
| **m_aarchaeology** | Tracks archaeology collections and bags, with optional market costs | `arch help` |
| **m_dulltracker** | Tracks sessions, timers, XP, gold, areas, levels and combat | `dull help` |
| **m_enchanter** | Enchanting analyser and helper, including guarded batch enchanting (uses DINV) | `eqa help` |
| **m_Loqui practice** | Picks and practises skills by class, priority, exclusions and limits | `lph help` |
| **m_marketwatch** | Watches the market and live auction for items you want | `mwatch help` |
| **m_spamreduce** | Combines kill rewards, combat, equip, shop sales and more into short summary lines | `sreduce help` |
| **mobsearch** | Searches mobs and rooms in the Search & Destroy database | `msearch help` |
| **msleep** | Sleeps just before a tick when vitals are low, then wakes; optional camp, fire and PK-room handling | `ts help` |

Add-on updates come from [Noobgonewild/Mudlet-scripts](https://github.com/Noobgonewild/Mudlet-scripts).
Install them in **⚙ → Updates**, or type `mcheck` in the game (`mcheck help` for more).

## Problems?

- **"App not installed"**: an older build signed differently may be installed. If it still opens and has **⚙ → Data → Backup**, save your settings there first. Then uninstall it, which deletes its data, and install again.
- **"There was a problem parsing the package"**: the APK wasn't fully downloaded. Download it again.
- **No quest or global quest alerts**: check **⚙ → Notifications**, and allow Pocketwolf's notifications in Android's settings. Alerts only work while you're connected to the game.

Bug reports and ideas are welcome in [Issues](https://github.com/Noobgonewild/aardwolf-mobile-app/issues).
