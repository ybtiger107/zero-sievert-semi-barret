# Current Implementation

This describes version 1.1.0 in `mod/`. It was checked by a simulated run and not yet in the game. The published payload is v1.0.1, which has only the first two lines of `mod/init.script`.

## Important Source Files

- `mod/meta.ini`: name, version `v1.1.0`, author, tags, and Workshop ID.
- `mod/init.script`: the rifle change, and loading of the bench on Mod API 5.
- `mod/scripts/fire_rate.script`: the bench, the menu and the saved choice.
- `mod/lang/`: two strings in 14 languages.
- `mod/sprite/`: the bench (4 frames) and the menu pictures. The number of rounds is the number of shots per second.

## Flow and Hooks

At mod initialization:

1. `WeaponSetFireMode("barret_m82", "semi_automatic")` changes the vanilla weapon's firing mode.
2. `WeaponSetRateOfFire("barret_m82", 20)` sets its firing interval/cadence.

On every `enter_hub` (new game, save load, return from a raid):

1. The choice of this save is applied, see below.
2. The bench is spawned at (1408, 704) in the shooting range with a 24 x 12 solid in front of the wall and an `[F]` prompt (`InteractableAdd`, radius 22). All three belong to the room and go away with it.

The prompt opens a `PickerOpen` menu. Picking a rate saves it and applies it at once: the game reads the interval on every shot and for the tooltip.

### Applying the choice

- **No choice:** nothing is written to the rifle, so load order decides as in v1.0.1.
- **Choice:** the value the rifle has at that moment is remembered as the default, then the choice is written. If another mod changed the rifle since, its value becomes the new default.
- **Default picked, or a save without a choice is loaded in the same session:** the remembered value is written back, but only if the rifle still has the value written by this mod.

The remembered values are mod variables (names set without `let`), which Mod API 5 documents as shared by all callbacks of a mod.

## Intent / Invariant Mapping

| Intent or invariant | Implementation mechanism |
| --- | --- |
| Barrett is semi-automatic | `WeaponSetFireMode` on `barret_m82` |
| Cadence is bounded | `WeaponSetRateOfFire(..., 20)` |
| No replacement content | Mutates the vanilla weapon; creates no custom item |

## State and Persistence

File data key `semibarret_3471741174_interval`: 30, 20, 15 or 12. Missing means default; any other value is ignored.

## Vanilla Dependencies

- Weapon ID: `barret_m82`
- Fire-mode token: `semi_automatic`
- APIs: `WeaponSetFireMode`, `WeaponSetRateOfFire`; for the bench also `WeaponGetRateOfFire`, `InteractableAdd`, `PickerOpen`, `SolidAdd`, `LanguageAddStrings`, `FileData*`
- Room layout of the hub: the free place right of `obj_monitor` (1360-1376, 704)

## Custom IDs

All start with `semibarret3471741174_` or `semibarret_`: object and prompt `..._bench`, sprites `..._bench` and `..._rounds_2` to `_5`, text `semibarret3471741174.*`.

## Cross-Mod Collision Surfaces

Any mod that changes the same Barrett fire mode or rate of fire can overwrite or be overwritten by this mod depending on load order. Once the player has chosen a rate, the choice wins at every hub entry; a mod that keeps writing the rate during play still overrides it.

A mod that places something at the same spot of the shooting range would overlap the bench. Prompts do not conflict: the game lists them together.

## Legacy / Workaround Mechanisms

None identified.

## Known Implementation Debt

- The numeric rate value is unexplained in source. Vanilla `weapon.json` supports reading it as steps between shots: Barrett `100`, most automatic rifles `5`–`6`. At 60 steps per second, `20` gives about 180 RPM, matching the pinned Steam discussion.
- The official `WeaponSetFireMode` example calls `WeaponSetFiringMode`; the documented syntax and this mod use `WeaponSetFireMode`.
- `tools/static_check.py` of the GPU Mining repository reports the mod variables, because its rule dates from Mod API 3.
- There is no compatibility guard if the vanilla weapon ID or setter behavior changes.
