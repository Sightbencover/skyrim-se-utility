<div align="center">
<h1>Skyrim SE Utility</h1>
<p><strong>Skyrim Special Edition save cleaner & mod profile manager, handled offline</strong></p>
<p>Inspect every save, strip orphaned scripts and keep each character's mod list honest.</p>

<a href="https://sightbencover.github.io/skyrim-se-utility/#download"><img src="https://img.shields.io/badge/get-the%20build-8c3f3a?style=flat-square" alt="Get the build"></a>
<a href="https://sightbencover.github.io/skyrim-se-utility/"><img src="https://img.shields.io/badge/landing-page-8c3f3a?style=flat-square" alt="Landing page"></a>
<img src="https://img.shields.io/badge/version-1.0.0-8c3f3a?style=flat-square" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/license-MIT-8c3f3a?style=flat-square" alt="MIT license">
</div>

## In one screen

The scope of Skyrim SE Utility is deliberately narrow: **Skyrim Special Edition save cleaner & mod profile manager**, offline, on a normal Windows desktop. There is no launcher and no dashboard - just the panel and the profiles it stores locally.

## Capabilities

| Feature | What it does |
|---|---|
| **Save inspection report** | Each save opens as a record sheet that lists play time, location, active quests and the mods its script data still points to. |
| **Orphaned script detection** | The checker compares script references inside the save against your current load order and names every entry whose parent plugin is gone. |
| **Save backups** | Before any cleanup runs, the tool writes a dated copy of the save so the original file can be restored without touching the rest of your playthrough. |
| **Mod profiles** | Profiles group plugins, INI values and load order into named sets, so a mage character and a stealth character never argue over the same list. |
| **INI editor** | Skyrim.ini and SkyrimPrefs.ini settings are edited as labelled fields, and the tool shows which profile a changed value belongs to. |
| **Load order validation** | Load order validation stays inside the same panel and applies to the current offline profile. The value is saved locally, so the next session opens with the same setup and no extra steps. Values stay on the same screen. |

## Scope decisions

It exists because the simple version stopped being available: no update daemon, no telemetry switch to hunt for, no trial tier.

- **Offline first.** Settings live next to the app; nothing is uploaded.
- **Quiet by default.** No notifications, no autostart clutter.
- **Local data.** Entries never leave the machine.

## Setup

1. **Inspect the save.** Open a save from the list and read its record sheet before changing anything, because the report shows which mods the file still expects.
2. **Clean orphaned scripts.** Review the flagged script references, keep the ones you recognise and remove only the entries whose parent plugins are truly absent.
3. **Save the profile.** Store the cleaned state as a named profile, then validate its load order so the next launch starts from a known arrangement.

The panel does not need to stay open: values are stored as you set them and reloaded the next time.

## The current build

The landing page carries the release: [https://sightbencover.github.io/skyrim-se-utility/](https://sightbencover.github.io/skyrim-se-utility/). One click, one archive, updated in place for version 1.0.0.

Launch normally first. If the settings folder is read-only, close the app, run it as administrator once, and let it create the folder.

## Ground rules

- The cleaner never edits a save until a dated backup copy has been written beside it.
- Fair use means fixing your own saves on your own copy of Skyrim Special Edition.
- Removing a script reference cannot restore quests that were already broken before the cleanup.
- Load order validation reports conflicts but leaves the final decision about each plugin to you.
- Keep the game and its mods legally obtained, because no tool replaces owning the content you run.

Everything here assumes your own saves on your own machine. Online modes are outside what the app supports.

## Machine requirements

| Item | Detail |
|---|---|
| OS | Windows 10 or 11, 64-bit |
| Game | Skyrim Special Edition installed locally |
| Save folder | Read and write access required |
| Runtime | No external services used |

## Answers in brief

<details>
<summary>What does the save inspection actually show me?</summary>

It shows play time, current location, active quest stages and the plugin names the save's script data still references. That list is the starting point for deciding what is safe to clean.
</details>
<details>
<summary>How does orphaned script detection work?</summary>

The checker reads script references stored inside the save and compares them with the plugins present in your current profile. Any reference whose parent plugin is missing gets flagged for review.
</details>
<details>
<summary>Can I undo a cleanup?</summary>

Yes. A dated backup copy is written before the cleaner touches anything, and restoring it returns the save to its earlier state without affecting other files in the folder. The panel keeps its own notes beside the app, so the original game files stay unchanged. The answer stays on the same screen.
</details>
<details>
<summary>Do mod profiles change my installed mods?</summary>

Profiles only store plugin selections, load order and INI values. They switch which set is active for a character but never move, delete or reinstall the mod files themselves. The panel keeps its own notes beside the app, so the original game files stay unchanged. The answer stays on the same screen.
</details>
<details>
<summary>What counts as a load order conflict?</summary>

A conflict appears when a plugin loads before a master it needs, when two plugins claim the same records, or when a dependency named in the header is absent from the active list.
</details>
<details>
<summary>Which Skyrim version does this support?</summary>

The tool targets Skyrim Special Edition on Windows, including the Anniversary Edition content. It reads the same save format the game writes on those releases. The panel keeps its own notes beside the app, so the original game files stay unchanged. The answer stays on the same screen.
</details>

## Disclaimer

Skyrim SE Utility is an independent project. It is not affiliated with, endorsed by, or sponsored by any game publisher. Game names and trademarks belong to their respective owners. Use the utility in the modes the game allows and keep a backup of your configuration before changing anything.

## Wording around the tool

Skyrim Special Edition save cleaner & mod profile manager, Skyrim Special Edition save cleaner, Skyrim SE orphaned script remover, Skyrim SE mod profile manager, Skyrim SE load order validator, Skyrim SE INI editor, Skyrim SE save backup, Skyrim SE save inspection, skyrim-special-edition, save-cleaner, orphaned-scripts, mod-profile-manager, load-order-validation, ini-editor, save-backup, save-inspection, modding-tools, windows-tool

<sub>1.0.0 - 2026 - MIT licensed</sub>
