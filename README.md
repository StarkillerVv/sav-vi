# sav-vi

GTA VI save editor for Xbox and PC port saves.

Open it: [starkillervv.github.io/sav-vi](https://starkillervv.github.io/sav-vi/)

## What it is

sav-vi is a single-file, fully offline, in-browser editor for the Xbox-family GTA VI save format used by the PC ports. There is nothing to install and nothing is uploaded anywhere. Open `index.html` locally, or use the GitHub Pages site, and load a save set folder to begin.

All parsing, editing, and re-encoding happens in your browser on your own machine. It works on PC and on a phone.

## Experimental

EXPERIMENTAL: edited saves verify against every check inside the files, but whether the game accepts an edited save is untested on hardware.

Always keep the original backup. The editor downloads a backup before every edited export, so you can restore the untouched save set if needed. Do not overwrite your only copy.

## Features

- Profile settings, with dictionary names where a name is already proven
- SARC story save decoding, economy editing, and stat mirrors
- Vehicle mods have their own Mods tab. Paint, wheels and parts are taken out of Inventory. The card title is the slot. A probable badge means the part name was built from the researched slot pattern for that car. The option hash stays unnamed when the table has no name for that color or part.
- Add Item: search the full dictionary, including items the character does not own yet. A proven slot is caution. A borrowed slot is experimental and exports only in Expert Mode
- Weapons dictionary, filtered from the same item list
- Garage cards, Change car, and a search box on a loaded garage
- Hash interpreter on Summary. Type a name or a `0x` hash, then copy it. Items and vehicles are listed before settings
- Item, weapon, and vehicle dictionaries can be browsed before a save is loaded. Adding still needs a save
- Stats browser
- Compare and merge
- Presets
- Integrity center
- Save vault
- Expert Mode can export game-breaking edits after a warning. The untouched backup still downloads first
- 15 languages: Arabic, German, English, Spanish, French, Italian, Japanese, Korean, Dutch, Polish, Portuguese, Russian, Turkish, Ukrainian, Chinese. English is the default. Arabic renders right to left
- Phone layout: one swipeable tab row, collapsed load instructions, and larger tap targets

## Format summary

Saves are held in ASAV containers. Inside, profile and settings data use the JSAV v3 structure, and story saves use the SARC container. Integrity is protected by Jenkins checksums (the Jenkins one-at-a-time family used by the format), which the editor recomputes on export so edited files remain internally consistent.

See [FORMAT.md](FORMAT.md) for the full format map, including container layouts, field definitions, and checksum details.

## Credits

Format facts and derivations are credited to:

- [NotHGM/save-garage](https://github.com/NotHGM/save-garage) and [jazzbuzz/astraxo-gta6-save-editor](https://github.com/jazzbuzz/astraxo-gta6-save-editor) (GPL-3.0). Facts are cited. This editor is a clean-room implementation and no code was copied from those projects.
- CoreyLyu76/gta6-save-editor, for the economy model.

## Key source note

The SARC key values originate from alfizari/GTA-6-Save-decrypt (no licence) and are NOT reproduced in this repository's text.

The editor verifies any user-supplied key file against the published SHA-256 fingerprint `b988fa760a79070220eefecbf274a5fc549f49d4d983a1d54cb6ac878ec09ebb`. Supply your own key file in the editor. It is checked against that fingerprint before use and is never uploaded.

## Files

- `index.html` — the complete editor, a single self-contained file
- `FORMAT.md` — the full save format documentation
- `README.md` — this file
