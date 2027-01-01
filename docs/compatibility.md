# Compatibility Audit

Static audit snapshot: 2026-10-06, re-audited 2026-10-28. No Windows runtime result is claimed.

## Game Baseline

- Latest statically inspected baseline: Game 1.4.6, Mod API 3, Steam build `26249078` (`_game-baseline-2026-10-28/steamapps/appmanifest_1782120.acf`, installed 2026-10-28 01:48 UTC; `data.win` compiled 2026-10-27 16:46 UTC, matching the 2026-10-27 "Improved Enemy AI" update).
- Previous baseline, kept unchanged: build `25269476` (`_game-baseline/`, installed 2026-10-06; `data.win` compiled 2026-09-12). It predates the 2026-10-16 AI rewrite.
- In build `26249078`, `weapon.json` is byte-identical to the previous baseline. Vanilla `barret_m82` is still `bolt_action`, `rate_of_fire` 100, and `reload_type` `magazine`. Mod API 3 still lists `semi_automatic` and documents both setters with unchanged signatures, and adds `WeaponGetFireMode`/`WeaponGetRateOfFire` for runtime checks.
- No NPC, NPC-preset, AI-profile, or roaming data in build `26249078` references `barret_m82`. Whether NPCs can pick up and use a dropped Barrett under the new looting AI is unknown.

## Version 1.1.0 (2027-01-01)

Checked by a simulated run against the Mod API 5 documentation: default, each choice, saves with and without a choice, and another mod changing the same rate before or after. The maintainer then checked the bench, the menu and the rates in game 1.5.2. A recording shows one shot every 0.50, 0.34, 0.26 and 0.20 seconds at 120, 180, 240 and 300 RPM. Co-op is not tested.

The findings below are about v1.0.1.

## Verified Compatible (Static)

- Repository `mod/` matches the captured installed Workshop payload.
- `barret_m82` is present in the current vanilla game data.
- The mod has no custom IDs, save data, event hooks, sprites, or cross-mod dependencies.

## Verified Incompatible

None established by available static evidence.

## Suspicious / Needs Investigation

- Setter semantics and the effective cadence of value `20` may have changed since publication.
- Load order determines the result when another mod changes `barret_m82`.

## Windows Runtime Test Required

- Mod discovery and clean load on the current Windows build.
- Semi-automatic input behavior, effective RPM, animation, sound, recoil, and ammunition consumption.
- New and existing saves, with the mod enabled and then disabled.
- Load-order tests with other weapon-stat mods.

## Cross-Mod Compatibility Risks

Direct mutation of a shared vanilla weapon is the sole collision surface. No runtime coordination exists.

## Content / Update Debt

- Record the tested ZERO Sievert build after Windows validation.

## 2026-10-28 Audit Findings

| ID | Severity | Location | Finding | Status |
| --- | --- | --- | --- | --- |
| SB-1 | P3 | `README.md` | The README presented cadence as open to change after testing, which conflicted with the established 180 RPM target. | Fixed (documentation) |
| SB-2 | P3 | official docs | The `WeaponSetFireMode` example has a typo (`WeaponSetFiringMode`); the mod uses the documented name. | Documented |
| SB-3 | P2 | `mod/init.script` | The setters are applied once at mod load. Their effect on already-owned Barrett instances in existing saves, and on the current build, is unverified. | Open: issue #1 |

`mod/` remains byte-identical to the Workshop payload. It is ready for Windows runtime testing on build `26249078` (issue #1). No release is needed unless that test fails.

## 2026-11-12 Windows validation

Build `26535665` ran on Windows. The runtime probe returned game `1.4.13` and Mod API `3`. Bundled docs still label themselves Game 1.4.6 / Mod API 3. Build 26249078 was compared through the prior audit findings; its binaries and reference data were unavailable.

- The exact `46199a8` payload passed standalone startup, fresh slot 2 Hub entry, save, and reload. An independent runtime probe read the Barrett registry as `semi_automatic` with interval `20` in slots 2 and 3. Slot 3 loaded with an existing equipped Barrett. Shot behavior, new acquisition, reload/ammo and raid transitions remain pending under issue #1.
- The vanilla definition still uses `bolt_action`, rate of fire `100`, and magazine reload. The generic static checker passed.

Readiness: READY FOR RUNTIME TESTING.
