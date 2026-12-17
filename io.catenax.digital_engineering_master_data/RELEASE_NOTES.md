# Changelog
All notable changes to this model will be documented in this file.

## [1.1.0] - tbd
### Added
- optional property `geometryRepresentations` in `GeometryDataEntity`: set of references (digital twin ID and submodel semantic ID) to geometry representations of the part, for example a Single Level Scene Node

### Changed
- updated the imported shared model `io.catenax.shared.uuid` from the deprecated version 2.0.0 to 2.1.0
- added missing descriptions (`EngineeringCharacteristic`, `MechanicsDataCharacteristic`, `WeightToleranceTrait`) and missing example values (`homologationApprovalNumber`, `noteProperty`, `thermalExpansionCoefficient`) to meet the MS2 criteria
- renamed the custom unit `perKelvin` to `PerKelvin` to meet the MS2 naming criteria (no change to the payload)
- changed the preferred name of the property `versionNumber` from "VersionNumber" to "Version Number" to meet the MS2 criteria (no change to the payload)

### Removed
n/a

## [1.0.0] - 2025-07-31
### Added
- initial version of model

### Changed
n/a

### Removed
n/a
