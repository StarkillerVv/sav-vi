# sav-vi

GTA VI save editor for Xbox and PC port saves

## What it is

sav-vi is a single-file, fully offline, in-browser editor for the Xbox-family GTA VI save format used by the PC ports. There is nothing to install and nothing is uploaded anywhere. Open `index.html` locally, or use the GitHub Pages site for this repository, and load a save set folder to begin.

All parsing, editing, and re-encoding happens in your browser on your own machine.

## Experimental

EXPERIMENTAL: edited saves verify against every check inside the files, but whether the game accepts an edited save is untested on hardware.

Always keep the original backup. The editor downloads a backup before every edited export, so you can restore the untouched save set if needed. Do not overwrite your only copy.

## Features

- Profile settings editing
- SARC story save decoding with economy editing and stat mirrors
- Inventory editing and Add Item
- Vehicles editing
- Stats browser
- Compare and merge
- Presets
- Integrity center
- Save vault
- 15 languages: Arabic, German, English, Spanish, French, Italian, Japanese, Korean, Dutch, Polish, Portuguese, Russian, Turkish, Ukrainian, Chinese. English is the default; Arabic renders right-to-left.
- Works on PC and mobile browsers

## Format summary

Saves are held in ASAV containers. Inside, profile and settings data use the JSAV v3 structure, and story saves use the SARC container. Integrity is protected by Jenkins checksums (the Jenkins one-at-a-time family used by the format), which the editor recomputes on export so edited files remain internally consistent.

See [FORMAT.md](FORMAT.md) for the full format map, including container layouts, field definitions, and checksum details.

## Credits

Format facts and derivations are credited to:

- NotHGM/save-garage and jazzbuzz/astraxo-gta6-save-editor (GPL-3.0). Facts are cited; this editor is a clean-room implementation and no code was copied from those projects.
- CoreyLyu76/gta6-save-editor, for the economy model.

## Key source note

The SARC key values originate from alfizari/GTA-6-Save-decrypt (no licence) and are NOT reproduced in this repository's text.

The editor verifies any user-supplied key file against the published SHA-256 fingerprint `b988fa760a79070220eefecbf274a5fc549f49d4d983a1d54cb6ac878ec09ebb`. Supply your own key file in the editor; it is checked against that fingerprint before use and is never uploaded.

## Files

- `index.html` - the complete editor, a single self-contained file
- `FORMAT.md` - the full save format documentation
- `README.md` - this file
