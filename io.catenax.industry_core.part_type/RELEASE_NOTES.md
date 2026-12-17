# Changelog

All notable changes to this model will be documented in this file.

## [2.1.0] 2026-12-17

### Added

- new aspect model `RegulatoryInformation` with safe use instructions, REACH information (`io.catenax.shared.industry_core.regulatory_information:1.0.0`) and SCIP information

### Changed

- PartType: replaced `io.catenax.shared.industry_core.part_classification:1.0.0` by its successor `io.catenax.shared.industry_core.asset_classification:1.0.0`; the payload key `partClassification` is renamed to `classification`
- PartType: updated `io.catenax.shared.business_partner_number` to 3.0.0
- PartType: renamed the model elements `PartSitesInformationAsPlannedCharacteristic` and `PartSitesInformationAsPlannedEntity` (no payload change)
- PartType: improved descriptions of `partTypeInformation` and `siteId`

### Removed

n/a

## [2.0.0] 26.09

- semanticId has been changed from `io.catenax.part_type_information` to `io.catenax.industry_core.part_type`

### Changed

- introduced `io.catenax.shared.industry_core.common:1.0.0` and `io.catenax.shared.industry_core.part_classification:1.0.0` as shared models
- renamed `catenaXId` to `globalAssetId`
- renamed `catenaXsiteId` to `siteId`
- renamed `classificationID` to `classificationId`

## [1.0.0] 2024-02-12

- Initial version of the aspect model PartTypeInformation (formerly PartAsPlanned)
