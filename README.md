# APLocalSkin

APLocalSkin is a standalone third-party plugin for Cabbird that restores Kibo's local appearance features: the player wardrobe, character skins, Kibo skins, and dorm appearances.

All changes are applied only on the local client. They do not change account ownership, purchases, or server-side data.

## Features

- **Player Wardrobe** - records locally selected outfits and restores the original wardrobe data when disabled or cleared.
- **Character Skins** - applies selected character skins locally and reapplies them after formation refreshes.
- **Kibo Skins** - expands the locally available Kibo skin set and records the selected skin.
- **Dorm Appearances** - records local dorm background and outfit selections and lets you switch each available option.
- **Record Management** - saves records automatically, exports and imports Kibo-compatible `kibo.skins.cfg` JSON records, refreshes characters, restores the player wardrobe, and clears all local appearance records.

## Installation

### Requirements

- Windows x64
- A compatible Cabbird installation with third-party plugin support

### Option 1: Install from the plugin source

1. Open Cabbird and go to the plugin manager.
2. Open the third-party plugin sources page and add this URL:

```text
https://github.com/Chloristendika/APLocalSkin-Plugin/releases/latest/download/pluginmaster.json
```

3. Refresh the plugin list.
4. Select **APLocalSkin** and install it.
5. Enable **APLocalSkin** in the installed plugins list.

### Option 2: Install manually

1. Download the latest `aplocalskin.appearance-<version>.zip` from [Releases](https://github.com/Chloristendika/APLocalSkin-Plugin/releases/latest).
2. Extract the ZIP contents into the following directory inside your Cabbird installation:

```text
Cabbird/plugins/APLocalSkin/
```

3. Make sure `plugin.dll`, `manifest.json`, `locales/`, and `profile/` are directly inside `Cabbird/plugins/APLocalSkin/`, not inside an extra nested folder.
4. Open Cabbird, load **APLocalSkin** from the plugin manager, and enable it.
5. If an older test build was installed under `Cabbird/plugins/LocalAppearance/` or `Cabbird/plugins/LocalSkin/`, remove that old folder first.

## Usage

Open the **APLocalSkin** window from the plugin manager and enable the appearance categories you want to use:

| Control | Action |
| --- | --- |
| Player Wardrobe | Enables local player wardrobe selection and recording |
| Character Skins | Enables local character skin selection and recording |
| Kibo Skins | Enables local Kibo skin selection and recording |
| Dorm Appearances | Enables local dorm appearance selection and recording |
| Restore Wardrobe | Clears the recorded player outfit and restores the game wardrobe data |
| Refresh Characters | Reapplies locally selected character skins to formation models |
| Clear Local Records | Clears all local wardrobe, character skin, Kibo skin, and dorm appearance records |
| Record File | Name of the file used for export and import; defaults to `skins.cfg` |
| Export Records | Writes the current appearance records in Kibo-compatible JSON format |
| Import Records | Validates and restores appearance choices and switches from an exported record file |

## Disclaimer

> [!WARNING]
> APLocalSkin is a third-party plugin intended for research, diagnostics, and local appearance testing. It is not an officially supported game product. Use it at your own risk, and comply with the laws and regulations of your region and the game's user agreement.
>
> Logs, crash dumps, profile data, and diagnostic packages may contain sensitive information. Review and redact them before sharing.
