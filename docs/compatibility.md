# Compatibility Audit

Static audit snapshot: 2026-10-06. No Windows runtime result is claimed.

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

- Reconfirm whether about 180 RPM remains the desired balance point.
- Record the tested ZERO Sievert build after Windows validation.
