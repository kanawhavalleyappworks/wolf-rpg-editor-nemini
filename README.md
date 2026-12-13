# WOLF RPG Editor skill (Nemini port)

This folder is a Nemini-native port of the original Codex skill, tuned for Rein + Artemis workflows (manual editor tinkering, offline references, small helper scripts).

## About This Project

I love indie games, indie creators, and building useful tools for niche spaces. My work as a developer is fueled by a deep appreciation for tabletop RPGs, Japanese niche media, and everything from *Cave Story* to *Baldur's Gate 3*.

While I’m currently building both a CRPG and a JRPG in Godot, niche engines are just infinitely more fun. I put this Codex skill together using Codex to bridge the gap for developers who want to build games in **WOLF RPG Editor** without having to wade through the specific minutiae of Japanese RPG engines.

If you're into niche game dev and retro toolchains, I hope this makes your creation process smoother and more accessible!

## Overview

A portable skill for creating, inspecting, editing, and debugging WOLF RPG Editor / Woditor games. It combines original task-oriented instructions, offline references, version-scoped identifier tables, and two dependency-free Python helpers.

## Install and use (Nemini)

This is a Nemini skill folder. To use it, keep the folder at:

- `/skills/wolf-rpg-editor/`

Start with [SKILL.md](SKILL.md). It routes tasks to focused references.

### Run the offline lookup helper

```text
python "/skills/wolf-rpg-editor/scripts/lookup.py" "save load"
python "/skills/wolf-rpg-editor/scripts/lookup.py" "Sys143"
python "/skills/wolf-rpg-editor/scripts/lookup.py" "Change Items"
```

(Queries containing spaces must be quoted.)

### Run the read-only project inventory

```text
python "/skills/wolf-rpg-editor/scripts/project_inventory.py" scan "<project>" --hash
```

Save the output outside the project folder if you want a before/after manifest.

## Included

- Project preservation, native text exchange, map/common-event design, variables, databases, assets, debugging, and export workflows.
- Operational guidance across the principal event-command families and advanced behavior pitfalls.
- A 3.691 native-text profile tested with actual editor export/import/readback.
- Searchable system labels, common-event interfaces, and database schema labels from a version-scoped sample.
- A source list with authors/credits and a 77-response official-manual research catalogue, including unavailable/wrapper status.
- Read-only project inventory and change comparison.

Python helpers require Python 3.10+ and no installed packages.

Nemini note: Rein cannot click around inside WOLF RPG Editor directly. The workflow here is: Rein reads/exported text/code + references, and then gives Artemis exact, minimal UI steps to perform inside the editor (manual tinkering), plus verification checks.

No network, account, API key, or MCP server is required by this skill. Engine-backed work needs a compatible local editor/runtime.

## Validation and limits

See [VALIDATION.md](VALIDATION.md). The package was relocated and read offline, its helper behavior checked against fixtures, and its native text route tested with WOLF 3.691 on a disposable installation copy. Gameplay, GUI interactions, save compatibility, and Pro-only operations were not tested.

This is a substantial authoring reference, not a complete implementation of every WOLF feature or a binary file serializer. Version-scoped sample IDs must be checked against each actual game. It does not include engine executables, DLLs, game media, full sample-game exports, downloaded manuals, or raw website snapshots.

## Sources and credits

The canonical [sources and credits](references/sources.md) identify the four requested documentation sites, original authors, English translation contributors, and local verification material. The [research catalogue](references/source-catalog.md) lists inspected/fetched official URLs; its [JSON companion](references/source-catalog.json) records retrieval times and source hashes. Downloaded pages were research inputs, and are not included as a copied manual.

WOLF RPG Editor is created by SmokingWOLF / SilverSecond. English translation credit: translation by Yumu, edited by Anya and Lolo. Sample-data translation by Yumu. This project is an independent Codex skill and is not an official WOLF distribution.
