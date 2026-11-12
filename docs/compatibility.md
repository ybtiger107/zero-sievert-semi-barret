# Compatibility Audit

Static audit snapshot: 2026-10-06, re-audited 2026-10-28. No Windows runtime result is claimed.

## Game Baseline

- Latest statically inspected baseline: Game 1.4.6, Mod API 3, Steam build `26249078` (`_game-baseline-2026-10-28/steamapps/appmanifest_1782120.acf`, installed 2026-10-28 01:48 UTC; `data.win` compiled 2026-10-27 16:46 UTC, matching the 2026-10-27 "Improved Enemy AI" update).
- Previous baseline, kept unchanged: build `25269476` (`_game-baseline/`, installed 2026-10-06; `data.win` compiled 2026-09-12). It predates the 2026-10-16 AI rewrite.
- In build `26249078`, `weapon.json` is byte-identical to the previous baseline. Vanilla `barret_m82` is still `bolt_action`, `rate_of_fire` 100, and `reload_type` `magazine`. Mod API 3 still lists `semi_automatic` and documents both setters with unchanged signatures, and adds `WeaponGetFireMode`/`WeaponGetRateOfFire` for runtime checks.
- No NPC, NPC-preset, AI-profile, or roaming data in build `26249078` references `barret_m82`. Whether NPCs can pick up and use a dropped Barrett under the new looting AI is unknown.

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

Steam App 1782120 is installed at build `26535665`. The running game reached the main menu and displayed `1.4.13`. Its bundled Modding Documentation still labels itself Game `1.4.6` / Mod API `3`; the return value of `ModApiGetVersion()` was not sampled. Build `26249078` was compared through the previous audit findings. A direct comparison requires that build's `data.win`, Modding Documentation (including `exposed_values.txt`), and relevant vanilla data files.

- Source inspected and staged at `276dc89`. The deployed Workshop copy's `init.script` matches this source, but its `meta.ini` differs in the raw comparison. The development payload was staged with hashes for all 3 files.
- Windows vanilla data contains `barret_m82` with `bolt_action`, rate of fire `100`, and magazine reload, consistent with the prior audit. The current docs still list both setters and the exposed symbols. No Barrett reference appeared in the inspected NPC, NPC preset, AI profile, or roaming files.
- The generic static checker passed. The game startup used the existing Workshop configuration. Issue [#1](https://github.com/ybtiger107/zero-sievert-semi-barret/issues/1) remains INCONCLUSIVE. An isolated save environment is required for standalone firing, existing and newly obtained Barrett coverage, transitions, and reload.

Readiness: READY FOR RUNTIME TESTING.
