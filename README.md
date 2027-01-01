# Semi-Barret

[Player guide in all 14 game languages](docs/languages.md)

The mod changes only two firing properties. The game supplies the rifle name, ammunition, magazine names and interface in the selected language. No custom translation overrides are needed.

## Concept

Make the vanilla Barrett M82 behave as a semi-automatic anti-materiel rifle instead of forcing a slower firing mode.

## Sales Points

- Restores the weapon fantasy implied by a semi-automatic Barrett.
- Changes one vanilla weapon without adding items, recipes, or progression systems.
- Keeps the mod small and easy to reason about.

## Intended Player Experience

The player can fire the Barrett repeatedly at a deliberately capped cadence. The stronger handling is offset by the weapon's existing ammunition cost, recoil, and other vanilla constraints.

## Gameplay / Functional Loop

Acquire the vanilla Barrett M82, select it normally, and fire follow-up shots without a manual-action delay.

## Core Features

- Changes `barret_m82` to semi-automatic fire.
- Applies a 20-step firing interval, the established design target of about 180 RPM at 60 steps per second (`3600 / 20`). Vanilla is `bolt_action` with interval `100` (about 36 RPM).

## Core Invariants

- Only the vanilla Barrett M82's fire mode and cadence are intentionally changed.
- The Barrett remains semi-automatic, not fully automatic.
- The mod does not create a replacement weapon or alter acquisition, ammunition, damage, recoil, or economy.
- The cadence remains intentionally bounded; “as fast as input allows” is not a requirement.

## Balance and Progression

The current design accepts higher ammunition expenditure as a natural cost of faster follow-up shots. About 180 RPM (interval `20`) is the established design target. Changing it is a deliberate Feature Evolution decision, not a compatibility fix.

## Current Implementation Summary

`mod/init.script` calls the weapon setters for `barret_m82`, selecting `semi_automatic` and a rate-of-fire value of `20`. See [docs/implementation.md](docs/implementation.md).

## Known Limitations

- The mod depends on the vanilla `barret_m82` ID and weapon setter semantics.
- No configuration UI is provided.
- Co-op is not tested.

## Compatibility

The published source matches the locally captured Workshop payload byte-for-byte. The target weapon still exists in the current static game data. On game 1.5.2 the maintainer recorded 180 RPM with the mod (one shot every 0.33 seconds) and 36 RPM without it (1.68 seconds); see [docs/compatibility.md](docs/compatibility.md).

## Current Milestone

**Compatibility Restoration** — restore the intended published behavior on the current ZERO Sievert version before redesigning or expanding features.

## Future Direction

- **Compatibility Hardening:** confirm fire-mode, cadence, animation, audio, and save behavior on Windows and reduce collision risk where practical.
- **Feature Evolution:** consider cadence tuning or configuration only after the original behavior is reliable. These are future ideas, not current requirements.

## Steam Workshop

- Workshop ID: `3471741174`
- [Steam Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3471741174)
- [Immutable Workshop snapshot](docs/reference/workshop/2026-10-06/metadata.md)
- [Workshop documentation index](WORKSHOP.md)
