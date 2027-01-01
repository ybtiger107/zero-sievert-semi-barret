# Semi-Barret

[Player guide in all 14 game languages](docs/languages.md)

The mod changes only two firing properties. The game supplies the rifle name, ammunition, magazine names and interface in the selected language. The fire rate bench has its own text in the same 14 languages.

## Concept

Make the vanilla Barrett M82 behave as a semi-automatic anti-materiel rifle instead of forcing a slower firing mode.

## Sales Points

- Restores the weapon fantasy implied by a semi-automatic Barrett.
- Changes one vanilla weapon without adding items, recipes, or progression systems.
- Lets the player pick the fire rate that suits them.
- Keeps the mod small and easy to reason about.

## Intended Player Experience

The player can fire the Barrett repeatedly at a deliberately capped cadence. The stronger handling is offset by the weapon's existing ammunition cost, recoil, and other vanilla constraints.

## Gameplay / Functional Loop

Acquire the vanilla Barrett M82, select it normally, and fire follow-up shots without a manual-action delay.

## Core Features

- Changes `barret_m82` to semi-automatic fire.
- Applies a 20-step firing interval, the established design target of about 180 RPM at 60 steps per second (`3600 / 20`). Vanilla is `bolt_action` with interval `100` (about 36 RPM).
- A bench in the shooting range offers 120, 180 (default), 240 and 300 RPM with the [F] prompt. The choice is saved per save and applies at once. Needs Mod API 5 (game 1.5).

## Core Invariants

- Only the vanilla Barrett M82's fire mode and cadence are intentionally changed.
- The Barrett remains semi-automatic, not fully automatic.
- The mod does not create a replacement weapon or alter acquisition, ammunition, damage, recoil, or economy.
- The cadence remains intentionally bounded; “as fast as input allows” is not a requirement.
- 180 RPM stays the default. Without a choice the mod behaves like v1.0.1, also next to other mods.
- The choice touches the fire rate of `barret_m82` only: no keys, dialogue, NPCs, items, weapon events or player events.

## Balance and Progression

The current design accepts higher ammunition expenditure as a natural cost of faster follow-up shots. About 180 RPM (interval `20`) is the established design target. Changing it is a deliberate Feature Evolution decision, not a compatibility fix. The other rates are the player's own choice; 300 RPM is the upper bound.

## Current Implementation Summary

`mod/init.script` calls the weapon setters for `barret_m82`, selecting `semi_automatic` and a rate-of-fire value of `20`. `mod/scripts/fire_rate.script` adds the bench and the choice. See [docs/implementation.md](docs/implementation.md).

## Known Limitations

- The mod depends on the vanilla `barret_m82` ID and weapon setter semantics.
- Co-op is not tested.

## Compatibility

The published source matches the locally captured Workshop payload byte-for-byte. The target weapon still exists in the current static game data. On game 1.5.2 the maintainer recorded 180 RPM with the mod (one shot every 0.33 seconds) and 36 RPM without it (1.68 seconds); see [docs/compatibility.md](docs/compatibility.md).

## Current Milestone

**Compatibility Restoration** — restore the intended published behavior on the current ZERO Sievert version before redesigning or expanding features.

## Future Direction

- **Compatibility Hardening:** confirm fire-mode, cadence, animation, audio, and save behavior on Windows and reduce collision risk where practical.
- **Feature Evolution:** the fire rate choice is implemented for v1.1.0. Nothing else is planned.

## Steam Workshop

- Workshop ID: `3471741174`
- [Steam Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3471741174)
- [Immutable Workshop snapshot](docs/reference/workshop/2026-10-06/metadata.md)
- [Workshop documentation index](WORKSHOP.md)
