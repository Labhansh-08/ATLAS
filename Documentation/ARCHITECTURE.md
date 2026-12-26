# ATLAS Firmware Architecture

## Status and scope

This document describes the proposed architecture. It is not evidence that
firmware components have been implemented or tested. Specific peripheral
instances, task priorities, sample formats, rates, and buffer sizes remain
design decisions until the requirements and hardware constraints are confirmed.

## Design objectives

- Establish a deterministic sampling cadence independent of software task
  scheduling.
- Move samples with minimal CPU intervention and make buffer ownership explicit.
- Keep acquisition, processing, telemetry, and supervision responsibilities
  modular.
- Detect and report missed deadlines, data loss, and peripheral faults rather
  than silently presenting incomplete data as valid.
- Measure timing and resource use before selecting performance-sensitive
  optimizations such as FMAC.

## Proposed component model

| Component | Responsibility |
| --- | --- |
| Board and clock configuration | Establish system and peripheral clocks, GPIO, and board-specific interfaces. |
| Acquisition control | Configure the timer trigger and ADC sequence; start, stop, and report acquisition state. |
| DMA buffer manager | Define buffer layout, ownership transitions, frame sequence metadata, and overrun detection. |
| Signal processing | Apply selected filters to completed frames and report processing status and timing. |
| System monitor | Track health indicators, deadlines, queue/buffer pressure, and fault state. |
| Telemetry transport | Serialize bounded status/sample messages and transmit them over UART without blocking acquisition. |
| Fault manager | Classify faults, request safe recovery actions, and retain diagnostic context. |
| Host monitor/logger (planned) | Receive telemetry, validate and timestamp records, and save data and run metadata. |

FreeRTOS is planned for concurrent application work. Peripheral initialization
and low-level drivers are expected to use STM32 HAL/CMSIS interfaces, with
hardware-dependent details isolated behind module boundaries.

## Proposed data flow

```text
Timer update/TRGO
       |
       v
ADC conversion(s) --> DMA --> acquisition buffer (half/full or completed block)
                                      |
                             completion notification
                                      v
                         buffer manager / processing task
                           |                    |
                     filtered frame       health metadata
                           \                    /
                            bounded telemetry queue
                                      |
                                 UART driver
                                      |
                            host monitor/logger
```

The timer, rather than a software delay loop, is proposed to establish the
sampling cadence. ADC-to-DMA requests should transfer samples into memory while
the CPU performs other work. Depending on the selected buffer mode, DMA half-
and full-transfer events (or explicit buffer-completion events) signal that a
region is ready for processing.

The buffer manager must prevent the processing task from reading a region while
DMA is writing it. It should track region state and sequence numbers, detect
late consumption or overwritten data, and define how a stopped or faulted
acquisition is drained or discarded. The implementation must use the MCU's
documented DMA/memory-ordering behavior; `volatile` alone is not a synchronization
or ownership mechanism.

Processing should operate on bounded frames. Filter state must persist across
frames where required. If the telemetry consumer cannot keep up, the design
must apply an explicit policy (for example, drop telemetry frames with a
counter, reduce optional reporting, or apply backpressure outside the
acquisition path). It must not block the sampling completion path indefinitely.

## Scheduling and timing model

The timer period determines the nominal sample interval. ADC conversion and DMA
transfer must complete within the available conversion/trigger schedule. The
processing deadline is bounded by the time before its source buffer is reused.
UART transmission and host-side handling are separate throughput constraints.

For a frame containing `N` samples at sample rate `f_s`, the nominal frame
interval is `N / f_s`. This is a planning relationship, not a selected
configuration. The design should derive conversion, processing, and transfer
budgets from the confirmed sample rate, channel sequence, frame size, and
required headroom.

RTOS priorities and interrupt priorities must be designed together. Interrupt
handlers should do only bounded work (record completion/error and notify a
consumer); filtering, formatting, and logging should not run in a high-rate
interrupt. Exact priorities, stack sizes, and task periods are TBD and require
measurement on the target.

## Fault handling and observability

Candidate monitored conditions include ADC/DMA errors, buffer overruns, missed
processing deadlines, telemetry queue saturation, UART errors, and task
health. The fault manager should classify recoverable and fatal conditions,
record a fault code and relevant counters, and transition acquisition to a
defined safe state before attempting recovery. A watchdog should be serviced
only when required system health checks pass; it should not mask a stalled task.
Recovery actions and reset behavior require an agreed fault policy.

## Design decisions still open

- Sampling rate, channel count/sequence, resolution, alignment, and permitted
  analog error.
- Timer and ADC instance/channel selection; trigger routing and conversion
  timing.
- DMA mode, buffer length, memory placement, and frame ownership protocol.
- Fixed-point versus floating-point processing and FMAC eligibility.
- FreeRTOS version, task/interrupt priorities, and synchronization primitives.
- UART baud rate, wire protocol, framing, flow control, and telemetry loss policy.
- Watchdog type, timeout, health criteria, and recovery/reset policy.