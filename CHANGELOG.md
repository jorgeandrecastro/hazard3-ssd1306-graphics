# Changelog

All notable changes to `hazard3-ssd1306-graphics` are documented here.

## [0.3.0] - 2026

### Changed
- Added support for Hazard3 async on RISC-V and Embassy on ARM/Cortex-M.
- Made `riscv` the default backend and added the `arm` backend for Embassy.
- Updated the SSD1306 driver dependency to `hazard3-ssd1306` 0.8.
- Removed misleading presentation that the crate was specific to Hazard3 or
  a Raspberry Pi Pico board.

### Fixed
- Added optional backend dependencies for `hazard3-time`,
  `hazard3-time-driver`, `hazard3-sync`, `embassy-time`, and `embassy-sync`.
- Added compile-time rejection of mixed RISC-V and ARM backend features.
- Added a compile-time check requiring a selected time backend.

## [0.2.5]
- Published maintenance fixes for the graphics crate.

## [0.2.0]
- Split the crate into modules and updated the SSD1306 driver dependency.

## [0.1.0]
- Initial release with line, circle, filled circle, triangle, filled triangle,
  ellipse, and quadratic Bézier primitives.
