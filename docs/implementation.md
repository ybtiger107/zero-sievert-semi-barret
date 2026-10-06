# Current Implementation

This describes the currently published Workshop payload, which matches `mod/` in this repository.

## Important Source Files

- `mod/meta.ini`: name, version `v1.0.1`, author, tags, and Workshop ID.
- `mod/init.script`: the entire runtime change.

## Flow and Hooks

There are no event hooks or custom state. At mod initialization:

1. `WeaponSetFireMode("barret_m82", "semi_automatic")` changes the vanilla weapon's firing mode.
2. `WeaponSetRateOfFire("barret_m82", 20)` sets its firing interval/cadence.

## Intent / Invariant Mapping

| Intent or invariant | Implementation mechanism |
| --- | --- |
| Barrett is semi-automatic | `WeaponSetFireMode` on `barret_m82` |
| Cadence is bounded | `WeaponSetRateOfFire(..., 20)` |
| No replacement content | Mutates the vanilla weapon; creates no custom item |

## State and Persistence

None. The change is applied from the initialization script each time the mod loads.

## Vanilla Dependencies

- Weapon ID: `barret_m82`
- Fire-mode token: `semi_automatic`
- APIs: `WeaponSetFireMode`, `WeaponSetRateOfFire`

## Custom IDs

None.

## Cross-Mod Collision Surfaces

Any mod that changes the same Barrett fire mode or rate of fire can overwrite or be overwritten by this mod depending on load order.

## Legacy / Workaround Mechanisms

None identified.

## Known Implementation Debt

- The numeric rate value is unexplained in source; its historical interpretation is preserved only in the pinned Steam discussion.
- There is no compatibility guard if the vanilla weapon ID or setter behavior changes.
