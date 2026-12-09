# The Last Thread

2D side-scrolling Metroidvania by Parallel Dream Studio. PC (Windows + Linux), controller-first, keyboard fully supported.
Stage: pre-production / concept. The design source of truth is the GDD:

- `docs/gdd/GDD_v0.2.pdf` (original, with figures)
- `docs/gdd/GDD_v0.2.txt` (plain-text extract: read this one, search it with Grep)

When the GDD and this file disagree, the GDD wins. Section numbers below (§) refer to the GDD.

## Tech

- Engine: **Godot 4.7.2**, GDScript only (no C#), 2D only.
  - Editor: `C:\Program Files (x86)\Godot\Versions\v4.7.2\Godot_v4.7.2-stable_win64.exe`
  - Console/headless: `C:\Program Files (x86)\Godot\Versions\v4.7.2\Godot_v4.7.2-stable_win64_console.exe`
- Code editor: VS Code + `godot-tools` extension (LSP on port 6005 while the Godot editor is open).
- Levels: **LDtk**, one world, one LDtk level per room (§11, §14). Imported with the `ldtk-importer` addon in `addons/`.
- Art: Aseprite (pixel-art direction) or a painting tool (hand-drawn direction). Direction is not decided yet: don't assume one.
- Base resolution 1920×1080, stretch mode `canvas_items` (open question §E-12).

Useful commands (PowerShell):

```powershell
# Re-import / check the project parses, no window
& "C:\Program Files (x86)\Godot\Versions\v4.7.2\Godot_v4.7.2-stable_win64_console.exe" --headless --path . --editor --quit
# Run the game for N frames headless and see script errors
& "C:\Program Files (x86)\Godot\Versions\v4.7.2\Godot_v4.7.2-stable_win64_console.exe" --headless --path . --quit-after 120
```

## Layout

```
addons/            Godot plugins (LDtk importer, test framework...)
assets/art/        characters, enemies, environments, ui, vfx (.aseprite/.png/.kra under LFS)
assets/audio/      music, sfx, ambience
levels/ldtk/       the .ldtk world file and its tilesets
scenes/            main, player, enemies, rooms, ui (.tscn)
scripts/           autoload, player, combat, world, ui (.gd)
resources/weapons/ weapon data resources (.tres)
tests/             automated tests
docs/              GDD, tooling notes, setup prompt
builds/            export output (ignored by git)
```

## Architecture (GDD §14.3, target)

Autoloads / systems: `GameState` (flags, abilities, weapons, quests), `SaveManager` (versioned slots + migrations),
`WorldManager` (current room, adjacent preload, transitions), `AudioManager` (music layers, ambience, region states),
`UIManager`, `EventBus` (signals for loose coupling). Player = `CharacterBody2D` + movement state machine.
`WeaponController`, `CombatResolver` (damage, Tension, deflect windows, Fray Marks, hit-stop), `AbilityController`.

## Non-negotiable rules from the GDD

- **Stable string IDs** for every persistent thing (collectible, gate, boss, event, NPC move). Never use node paths as IDs (§14.4).
- Rooms read world state on entry; they don't own progression. World transformations are state groups
  (`MG_growth_stage`, `RO_infection_stage`), not piles of booleans.
- Saves carry a version number and an explicit migration path.
- **Weapons are data**: one `Resource` per weapon (timings, damage, Tension damage, Thread cost, hitboxes, animation names,
  VFX/SFX IDs). Bespoke code only for genuinely unique mechanics.
- Main-path gates use universal traversal abilities, never a weapon (§6.3).
- Room naming: `<REGION>_<NN>_<Name>[_<Variant>]`, e.g. `MG_03_Ribshaft_A`, `HL_01_WestGate` (§14.2).
  Region prefixes: FV Frayed Verge, HL Hollow Loom, MG Mossgrave, GW Glasswater, BW Bellows, HG Hanging Gardens,
  AC Ash Cathedral, RO Red Orchard, PO Pale Expanse, HW Heart of the Weaver, NW Nursery.
  (Some of these are not fixed in the GDD yet; confirm with the user before you rely on one.)
- LDtk grid: 32 px. Room sizes: 40×24, 80×24, 40×48, 80–120×48 cells (§11.1). LDtk layers and entity fields follow §14.1–14.2.
- Platform-specific code (save paths, input devices, window modes) stays behind one thin abstraction.
- Accessibility hooks from §13.2 (remapping, reduced shake/flash, assist deflect window) are planned from the start, not bolted on.

## Input map

Defined in `project.godot` per §7.2: `move_left/right`, `look_up/down`, `jump`, `attack`, `heavy`, `deflect`, `dash`,
`thread_technique`, `thread_tool`, `mend`, `swap_weapon`, `map_pin`, `peek_*`, `map`, `pause`. Use these action names;
don't hard-code keys.

## Code style

- GDScript 2.0 with static types (`var speed: float = 200.0`, typed function signatures). Tabs for indentation.
- `snake_case` files and functions, `PascalCase` classes and nodes, `class_name` only where the class is reused.
- Signals over direct node lookups across systems; no `get_node("../../..")` chains.
- Keep scenes small and composable; one script per scene root unless there's a reason.

## Working with the user

- The user is building the vertical slice first (§15.2): Frayed Verge + part of Hollow Loom + a Mossgrave route, ~15 rooms.
- Ask before deciding anything listed in GDD Appendix E (open questions).
- Don't commit or push unless asked.
- Tooling (skills, MCP servers) is tracked in `docs/claude-tooling.md`. The install prompt is in `docs/claude-setup-prompt.md`.
