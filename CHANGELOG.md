# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.0] - 03 December 2026
### Changed
- Show House number before Street on UK billing and shipping forms, with more space for the street name.

### Fixed
- Apply the UK address layout when the selected country code is GB.
- Label the remaining street address field “Address line 2 (optional)” and the region field “County” on both forms.

## [1.0.1] - 30 October 2026
### Fixed
- Apply postcode mask only to the postcode field
- Target LokiComponentExtender mixin by component name
- Migrate to new address-specific and country-specific handles

## [1.0.0] - 21 July 2026
- Initial version with postcode validation, mask and labels
