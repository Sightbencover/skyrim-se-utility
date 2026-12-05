<div align="center">
<h1>Skyrim SE Utility</h1>
<p><strong>Skyrim Special Edition save cleaner & mod profile manager, handled offline</strong></p>
<p>Inspect every save, strip orphaned scripts and keep each character's mod list honest.</p>

<a href="https://sightbencover.github.io/skyrim-se-utility/#download"><img src="https://img.shields.io/badge/GET%20THE%20BUILD-WINDOWS%2010%2F11-1a8cff?style=flat-square&amp;labelColor=4d5158" alt="Get the build"></a>
<a href="https://sightbencover.github.io/skyrim-se-utility/"><img src="https://img.shields.io/badge/LANDING-PAGE-1a8cff?style=flat-square&amp;labelColor=4d5158" alt="Landing page"></a>
<img src="https://img.shields.io/badge/VERSION-1.0.0-2f6fed?style=flat-square&amp;labelColor=4d5158" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/LICENSE-MIT-31a24c?style=flat-square&amp;labelColor=4d5158" alt="MIT license">
</div>

<div align="center">
<a href="https://sightbencover.github.io/skyrim-se-utility/"><img src="assets/hero.svg" alt="Skyrim SE Utility preview banner" width="920"></a>
</div>

## What it avoids

Utilities around games tend to grow services, launchers and login walls. This one keeps a single executable panel and documents exactly what it touches.

- **Readable state.** Every toggle shows its current value without a second window.
- **Local profiles.** Nothing to register, verify or pay for.
- **Local data.** Entries never leave the machine.

## Overview

Skyrim SE Utility is built around one job: **Skyrim Special Edition save cleaner & mod profile manager**. It is a small Windows utility for offline and single-player use, with local files, no telemetry and no background service. The interface stays compact, the settings are readable, and every feature below exists so you can spend less time tuning and more time playing.

## What ships in the box

| Feature | What it does |
|---|---|
| **Save inspection report** | Each save opens as a record sheet that lists play time, location, active quests and the mods its script data still points to. |
| **Orphaned script detection** | The checker compares script references inside the save against your current load order and names every entry whose parent plugin is gone. |
| **Save backups** | Before any cleanup runs, the tool writes a dated copy of the save so the original file can be restored without touching the rest of your playthrough. |
| **Mod profiles** | Profiles group plugins, INI values and load order into named sets, so a mage character and a stealth character never argue over the same list. |
| **INI editor** | Skyrim.ini and SkyrimPrefs.ini settings are edited as labelled fields, and the tool shows which profile a changed value belongs to. |
| **Load order validation** | Load order validation stays inside the same panel and applies to the current offline profile. The value is saved locally, so the next session opens with the same setup and no extra steps. Values stay on the same screen. |

## Order of operations

1. **Inspect the save.** Open a save from the list and read its record sheet before changing anything, because the report shows which mods the file still expects.
2. **Clean orphaned scripts.** Review the flagged script references, keep the ones you recognise and remove only the entries whose parent plugins are truly absent.
3. **Save the profile.** Store the cleaned state as a named profile, then validate its load order so the next launch starts from a known arrangement.

The panel does not need to stay open: values are stored as you set them and reloaded the next time.

## Where to get it

The release lives at [https://sightbencover.github.io/skyrim-se-utility/](https://sightbencover.github.io/skyrim-se-utility/). Download, unzip, run. The same page is refreshed when 1.0.0 moves on.

Give it admin rights the first time if the chosen folder is protected, then run it normally.

## Requirements

| Item | Detail |
|---|---|
| OS | Windows 10 or 11, 64-bit |
| Game | Skyrim Special Edition installed locally |
| Save folder | Read and write access required |
| Runtime | No external services used |

## Boundaries

- The cleaner never edits a save until a dated backup copy has been written beside it.
- Fair use means fixing your own saves on your own copy of Skyrim Special Edition.
- Removing a script reference cannot restore quests that were already broken before the cleanup.
- Load order validation reports conflicts but leaves the final decision about each plugin to you.
- Keep the game and its mods legally obtained, because no tool replaces owning the content you run.

Single-player and offline only, and that is not a limitation of the build so much as the point of it. Server modes are simply not addressed.

## Questions we expected

<details>
<summary>Which Skyrim SE version does this work with?</summary>

The panel is not wired into the Skyrim SE binaries, so it keeps working across patches. If an update renames quests, items or menus, your old rows stay readable and you simply retype the labels that changed — nothing breaks on its own.
</details>
<details>
<summary>Will Skyrim SE online protection notice Skyrim SE Utility?</summary>

Only offline play is the idea here. The tool never reads game memory, injects into the process or edits Skyrim SE files; it writes plain data inside its own folder. Systems like BattlEye, EasyAntiCheat or Vanguard see nothing unusual, and on a single-player machine none of them even runs against it.
</details>
<details>
<summary>Where are my entries and backups stored?</summary>

Everything lives in a data folder next to Skyrim SE Utility itself, written the moment you type a value. Copy that folder before moving PCs, and after a game update the same files reopen exactly where you left them, with the older entries kept for comparison.
</details>
<details>
<summary>Can I export the lists or move them to another PC?</summary>

Yes. The saved rows are plain files in the app folder, and the export view writes them out as a readable text list. Move the folder or the export to the new machine, start the panel there, and it picks the data up from the first launch.
</details>

## Ownership note

Independent work, no sponsorship, no endorsement. Trademarks mentioned belong to whoever owns them. Use it in the modes the game permits and keep a copy of your settings.

<sub>Skyrim SE Utility 1.0.0, 2026, MIT</sub>
