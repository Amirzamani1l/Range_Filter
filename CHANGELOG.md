# Changelog

All notable changes to Range Filter [DW] are documented here. This is an
educational charting tool; nothing here is financial advice or a claim
about trading results.

## [Unreleased]

### Fixed
- Type 2 filter no longer divides by a zero or unavailable (`na`) range
  size — which can occur on the first bars or on a flat market with some
  range scales. It now holds the previous filter value until a positive
  range is available.

### Added
- Issue templates.

### Notes
- The script remains Pine Script v4. A behavior-preserving migration to a
  newer Pine version is welcome (see CONTRIBUTING) but should be tested in
  the TradingView Pine Editor before merging.

## [0.1.0] - unreleased

Initial version: range filter line with Type 1 (trailing) and Type 2
(stepped) modes, eight range scales, optional EMA smoothing of the range,
optional averaging of filter changes, high/low bands, trend/bar coloring,
and a hidden trend output for other scripts.
