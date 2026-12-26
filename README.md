# ATLAS

## STM32 Embedded Systems & Real-Time Acquisition Platform

ATLAS is a planned modular firmware platform for deterministic analog data
acquisition, DMA-based buffering, real-time digital signal processing, system
monitoring, fault handling, and host-side telemetry.

> **Project status:** Documentation foundation and implementation plan. Firmware
> features, hardware behavior, tests, and performance results are not yet
> claimed as implemented or verified.

## Target platform

| Area | Target |
| --- | --- |
| Development board | STM32 NUCLEO-G474RE |
| Microcontroller | STM32G474RET6 |
| Development environment | STM32CubeIDE 2.3.0 and STM32CubeMX |
| Firmware language and libraries | C, STM32 HAL, and CMSIS |
| Host tooling (planned) | Python for monitoring and data logging |
| Version control | Git and GitHub |

The exact board revision, toolchain versions, clock configuration, analog
front-end, and target operating limits must be recorded and confirmed before
they are treated as design inputs.

## Planned capabilities

- Timer-triggered ADC sampling and DMA-based acquisition.
- Circular and/or double-buffered data transfer.
- FIR and moving-average digital filters, with STM32 FMAC acceleration where
  appropriate.
- FreeRTOS-based task scheduling and UART telemetry.
- Watchdog supervision, fault reporting, and recovery.
- Python-based host monitoring and data logging.
- Quantitative evaluation of timing, data integrity, processing cost, and
  recovery behavior.

These are planned capabilities, not statements of completed implementation.

## Documentation

- [Architecture](Documentation/ARCHITECTURE.md) — proposed firmware components,
  data flow, and design decisions.
- [Requirements](Documentation/REQUIREMENTS.md) — uniquely identified
  functional and provisional non-functional requirements.
- [Hardware](Documentation/HARDWARE.md) — platform assumptions, interfaces,
  and safety considerations.
- [Testing](Documentation/TESTING.md) — verification strategy and evidence to
  collect.
- [Changelog](Documentation/CHANGELOG.md) — project change history.

## Development roadmap

1. Confirm the target board revision, system constraints, analog signal
   interface, sampling requirements, and development-tool versions.
2. Define clocking, acquisition timing, buffer ownership, and fault policy;
   configure the MCU in STM32CubeMX.
3. Implement and verify a minimal timer-triggered ADC/DMA acquisition path.
4. Add buffering, data-integrity checks, and baseline timing measurements.
5. Add filtering and assess whether FMAC acceleration is beneficial.
6. Integrate FreeRTOS scheduling, telemetry, and watchdog/fault recovery.
7. Develop the Python host monitor/logger and perform system-level
   characterization against the requirements.

No firmware generation or STM32CubeIDE configuration is included in this
documentation work.

## Getting started

There is not yet an implemented firmware build or a verified setup procedure.
Once the first implementation milestone is complete, this section should give
the exact toolchain setup, build, flash, and test steps.