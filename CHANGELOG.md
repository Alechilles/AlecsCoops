# Changelog

## 1.1.0 - Update 8 Support - 2026-12-08

Supports Hytale 0.7 and Hytale 0.8 (Update 8). Requires Alec's Tamework `>=4.0.0 <7.0.0`: Tamework 5.x on Hytale 0.7, Tamework 6.x on Hytale 0.8. Hytale 0.5 and 0.6 are no longer supported.

## 1.0.8 - Hytale 0.7 Compatibility Hotfix - 2026-10-13

### Changed

- Expanded declared Hytale server compatibility to `>=0.5.0 <0.8.0`, allowing stable Hytale 0.7 while retaining the existing minimum version.
- Widened the required Alec's Tamework dependency to `>=4.0.0 <6.0.0`, so Coops can load with Tamework 5.

## 1.0.7 - Tamework 4 Compatibility - 2026-09-14

### Changed
- Updated the required Alec's Tamework dependency to `>=4.0.0 <5.0.0`. Install Tamework 4.0.0 or newer in the 4.x line before updating Coops.

## 1.0.6 - Beacon telemetry descriptor migration - 2026-09-01

### Changed

- Moved the passive telemetry descriptor to Beacon's `Server/Beacon/project.json` contract.

## 1.0.5 - Stable 0.6 Compatibility Hotfix - 2026-08-27

### Changed
- Expanded declared Hytale Server compatibility to `>=0.5.0 <0.7.0`.
- Moved the telemetry descriptor to `Server/Telemetry/project.json`, updated it to the current stats descriptor schema, and removed dev endpoint overrides so Alec's Telemetry uses its default hosted endpoint.
- Documented the Tamework-authoritative managed-coop boundary, legacy-resident reconcile flow, and the intentional parity/differences between vanilla and managed chicken-coop assets.
- Updated the required Alec's Tamework dependency to `2.16.x` for durable managed-coop lifecycle and import integrity.

## 1.0.4 - Telemetry Stats and Release Metadata - 2026-06-18

### Added
- Added a telemetry consent icon and stats descriptor so Alec's Coops can opt into hosted usage summaries through the shared telemetry consent flow.

### Changed
- Updated release metadata for Hytale `0.5.x`, Modtale `0.5.3`, Alec's Tamework `2.15.x`, and manifest version `1.0.4`.

### Fixed
- Updated hosted telemetry stats routing to the current Alec telemetry ingest endpoint used by the shared rollout.

## 1.0.3 - Asset Pack Icon - 2026-06-07

### Added
- Added a 256x256 in-game icon for the Coops asset pack.

## 1.0.2 - Update 5 Compatibility + Publishing Metadata - 2026-05-26

- Updated release metadata for Hytale server `0.5.0`, Alec's Tamework `2.11.x`, and manifest version `1.0.2`.
- Updated CurseForge publishing to upload changelogs as HTML.
- Updated Modtale release metadata to target Hytale `0.5.0`.

## 1.0.1 - Animal Husbandry Fallback Override Priority - 2026-04-03

- Increased `Server/Tamework/Items/Coops/ACCoopChicken.json` priority so Alec's Coops reliably overrides Animal Husbandry's temporary fallback coop config when both mods are enabled.
- Updated `manifest.json` version to `1.0.1`.

## 1.0.0

- Initial release.
- Added standalone coop override asset: `Server/Farming/Coops/Coop_Chicken.json`.
- Added managed coop config override asset: `Server/Tamework/Items/Coops/ACCoopChicken.json`.
- Added required dependency on `Alec's Tamework!`.
- Added optional dependency on `Alec's Nametags!`.
