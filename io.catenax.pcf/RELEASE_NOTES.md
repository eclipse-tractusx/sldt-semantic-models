# Changelog

All notable changes to this model will be documented in this file.

## [10.0.1] - Unreleased

### Changed

- Corrected spelling, copy-paste, encoding, and URL errors in preferred names and descriptions
- Aligned descriptive texts with the existing model: DQI range 1 to 5, five retrospective/prospective PCF types, allocation options matching the enumeration, and packaging GWP including/excluding biogenic uptake labels
- Added the missing description of `AllocationRecycledCarbonCharacteristic`
- Added enumeration value `cut-off plus` for `allocationRecycledCarbon`; existing 10.0.0 payloads remain valid
- Allowed negative values for `packagingPcfIncludingBiogenicUptake` by using `PositiveOrNegativeEmission`, matching production and distribution including-uptake; existing 10.0.0 payloads remain valid

## [10.0.0] - 26.09

### Changed

- `precedingPfIds` has been changed from an array of objects to an array of strings (compliant with PACT)
- `freeAttributionInMassBalancing` was declared as an enum between `true`, `false` and `not applicable`, this has been changed to ´Boolean`
- `DeclaredUnitOfMeasurementCharacteristic` had seperate values ("megabit" "second"), this has been corrected to ("megabit second")
- `crossSectoralStandards` has been changed from an open list to a closed list with clearly defined values
- `freeAttributionInMassBalancing` and `massBalancingCertificateScheme` have been changed from mandatory to optional with a clearly defined rule, when they are mandatory
- Arrays of objects must no longer be empty (minItems: 1)

## [9.0.0] - 25.09

### Changed

Hierarchy of the data structure has been deepened and given more meaning by adding nodes (otherwise no change in content):

- scopeOfPcfForm
  - companyAndProductInformation
    - companyInformation
    - productInformation
  - pcfAssessmentAndMethodology
    - pcfAssessmentInformation
      - idAndVersion
      - boundarySpecifications
      - technology
      - geography
      - time
    - pcfMethodology
      - standards
      - gwpCharacterizationFactorDetails
      - allocationInForegroundOwnProcesses
      - massBalancingInformation
    - dataSourcesAndQuality
    - verificationAndCeritificationShares
  - general
  - productLifeCycleStagesAndEmissions
    - productionStage
    - packaging
    - distributionStage
  - carbonContent
  - attestationOfConformance

## [8.0.0] - 2025-07-18

### Added

- PCF Verification & Certification v2 sections for verification shares and documentation of attestations
- Prospective PCF
- Mass balancing
- New attributes added (where the Catena-X Rulebook v4 applies) Compliance requirements added
- Emission categories for land management

### Changed

- Improved attribute descriptions (based on user feedback)
- Technical field names and value lists aligned with PACT and TFS where applicable
- CCS, CCU, Land Management excluded (not in Rulebook v4)

## [7.0.0] - 2024-05-27

### Changed

- adapted as aligned with and specified by the Catena-X use case team
- extended enumeration list of property "crossSectoralStandard" for compliance with the TfS (Together for Sustainability) standard
- updated descriptions and examples for compliance with the PCF Rulebook v3 standard

## [6.0.0] - 2024-02-26

### Changed

- adapted as aligned with and specified by the Catena-X use case team
- updated descriptions and references in order to express semantic compatibilities with Catena-X Industry Core where applicable
- updated reference to shared uuid from version 1.0.0 to 2.0.0
- updated from SAMM 2.0.0 to SAMM 2.1.0
- updated dates and organizations in header 

## [5.0.0] - 2023-12-11

### Changed

- adapted as aligned with and specified by the Catena-X use case team
- changed descriptions (added comment for optional/ mandatory declarations)
- changed some properties from optional to mandatory in order to comply with PCF Rulebook
- added property "distributionStageAircraftGhgEmissions" 

## [4.0.1] - 2023-07-03

### Changed

- changed data type of property "version" from "positiveInteger" to "nonNegativeInteger"

## [4.0.0] - 2023-05-31

### Changed

- updated for compatibility with specification WBCSD v2 and PCF Rulebook v2

## [3.0.0] - 2023-04-24

### Changed

- new BAMM 2.0.0 version

## [2.0.0] - 2022-08-24

### Added

- revised version of pcf model
- alignment with WBCSD (world business council for sustainable development)

### Changed

n/a

### Removed

## [1.0.0]

### Added

- initial version of pcf (product carbon footprint) model

### Changed

n/a

### Removed
