# Changelog

All notable changes to this model will be documented in this file.

## [2.0.0] 2026-12-16

### Added

- added `digitalTwinType` (`DigitalTwinTypeEnumeration`) and `information` (`InformationTrait`) for reuse across Industry Core digital twin event models

### Changed

- upgraded SAMM meta-model to 2.2.0 and shared references to `io.catenax.shared.uuid:2.2.0` (version-agnostic RFC 9562 `UuidUrnTrait` on `globalAssetId`) and `io.catenax.shared.business_partner_number:4.0.0` (uppercase-only `BpnlCharacteristic`)

### Removed

- removed `businessPartner` (previously described only as child-item supplier, which did not fit parent-item customer semantics in `SingleLevelUsage*`; BOM and Usage models now define role-specific `businessPartner` properties directly using `io.catenax.shared.business_partner_number:4.0.0`)

## [1.0.0] 26.03

### Added

- initial version of this model

### Changed

n/a

### Removed

n/a
