# Changelog

## [Unreleased]
### Changed
- **Hardware**: Replaced the SL7533-3 voltage regulator with the SL75BL33SE in the servo PCB design.
- **Hardware**: Updated the 10uF capacitor footprint from 0805 to 1206 in the mg99x servo PCB design.

## [1.3.0] - 2026-06-30
### Fixed
- **Hardware**: Updated PCB footprint error.
- **Software**: Cleaned up micropython code.

### Others
- **Docs**: Reorganized PCB images, renamed generic board variant, and modernized diagrams.

## [1.2.0] - 2026-06-19
### Added
- **Software**: GUI calibration wizard & step tester.

### Changed
- **Software**: Refactored current sampling to use interrupts for better performance.
- **Software**: Simplified current sampling logic and tuned serial priority.

### Fixed
- **Software**: Fixed slider bindings.

### Others
- **Docs**: Aligned documentation and comments with implementation specifications.

## [1.1.3] - 2026-06-13
### Others
- **Docs**: Added OSHWA certification, contributing guide, and issue templates.

## [1.1.2] - 2026-06-12
### Added
- **Firmware**: Hardware watchdog (IWDG) to improve reliability.

### Fixed
- **Firmware**: Disabled debug UART from ISR context.

## [1.1.1] - 2026-06-11
### Others
- **Docs**: Updated docs.

## [1.1.0] - 2026-06-10
### Changed
- **Hardware**: Updated the PCB for generic motors.

## [1.0.2] - 2026-06-08
### Changed
- **Hardware**: Updated PCB: added ground pours.
- **Hardware**: Cleaned up older PCBs and updated the master PCB.

### Others
- **Docs**: Added licensing details and updated license.

## [1.0.1] - 2026-06-07
### Changed
- **Hardware**: Cleaned up PCB folder and updated PCB.

### Others
- **Docs**: Readme updated.

## [1.0.0] - 2026-06-07
### Added
- **Project**: Initial commit for MicroDrive.
