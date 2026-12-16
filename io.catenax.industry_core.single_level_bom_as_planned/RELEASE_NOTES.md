# Changelog

All notable changes to this model will be documented in this file.

## [5.0.0] 2026-12-16

### Changed

- Upgraded to SAMM 2.2.0 and `io.catenax.shared.industry_core.common:2.0.0` (version-agnostic RFC 9562 `globalAssetId`).
- Defined local `businessPartner` property using `io.catenax.shared.business_partner_number:4.0.0` (uppercase-only `BpnlCharacteristic`) explicitly describing the supplier providing the child part.

## [4.0.0] 26.09

- semanticId has been changed from `io.catenax.single_level_bom_as_planned` to `io.catenax.industry_core.single_level_bom_as_planned`

### Changed

- introduced `io.catenax.shared.industry_core.common:1.0.0` and `io.catenax.shared.quantity:3.0.0` as a shared model
- renamed `catenaXId` to `globalAssetId`
- moved the aspect to from io.catenax.single_level_bom_as_planned/4.0.0

## [3.0.0] 2024-02-26

### Changed

- replaced the `quantityNumber` and `measurementUnit` properties with the `itemUnit` and `quantityValue` properties of the shared quantity 2.0.0 aspect model
- replaced the whole `CatenaXIdTraitCharacteristic` and its childs with the `UuidV4Trait` of the shared uuid 2.0.0 aspect model
- replaced the whole `BpnTrait` and its childs with the `BpnlTrait` of the shared business_partner_number 2.0.0 aspect model
- replaced the existing `Timestamp` characteristics of `validFrom` and `validTo` with a new `DateTimeTrait`, to permit date information excluding time
- description of some objects were adjusted

## [2.0.0] 2023-09-01

### Added

- mandatory `businessPartner` to each child item

### Changed

- changed `childCatenaXId` to `catenaXId`
- changed `childParts` to `childItems`
- changed several descriptions to use `item` instead of `part` where applicable
- updated reference for SAMM Unit Catalog to a more readable one

### Removed

n/a

## [1.1.0]

### Added

- optional validity period for child-parent relation

### Changed

- descriptions to more explicitly describe handling of versions of child parts
- updated reference for SAMM Unit Catalog to a more stable one
- all characteristics, entities, and constraints now have proper names, preferred names and descriptions
- fixed some typos in preferred names and descriptions

### Removed

## [1.0.1] 2022-08-11

### Added

- initial version of model
- small bugfix

### Changed

n/a

### Removed
