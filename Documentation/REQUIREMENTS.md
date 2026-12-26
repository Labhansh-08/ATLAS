# ATLAS Requirements

## Status and conventions

The requirements below define the intended system; they are not evidence of
implementation or verification. “Planned” means the requirement is a target for
future work. A requirement is not complete until its verification evidence is
recorded. Values labelled **provisional** are candidate acceptance targets and
must be confirmed against the application, analog front-end, and measured
hardware capability.

## Functional requirements

| ID | Requirement | Status | Verification method |
| --- | --- | --- | --- |
| FR-ACQ-001 | The firmware shall acquire configured analog input channel(s) using an ADC sequence initiated by a hardware timer trigger. | Planned | Inspect configuration; compare measured sampling intervals with the reference. |
| FR-ACQ-002 | The firmware shall transfer ADC results to memory using DMA without requiring a CPU copy for each individual conversion. | Planned | Inspect transfer path; verify memory contents and CPU-side behavior under sustained acquisition. |
| FR-ACQ-003 | The acquisition module shall expose bounded completed data blocks and distinguish each block from the region currently owned by DMA. | Planned | Review ownership transitions and exercise both completion boundaries under load. |
| FR-ACQ-004 | The firmware shall count and report ADC/DMA errors, buffer overruns, and detected acquisition discontinuities. | Planned | Inject or simulate supported faults; confirm counters and status reporting. |
| FR-DSP-001 | The processing module shall support a moving-average filter with a documented window length and state behavior across block boundaries. | Planned | Compare output against a reference implementation using deterministic input vectors. |
| FR-DSP-002 | The processing module shall support a configurable FIR filter with documented coefficients, numeric format, and overflow behavior. | Planned | Compare output and error bounds against an independent reference for test vectors. |
| FR-DSP-003 | The design shall use the STM32 FMAC only where target measurements and numeric-equivalence checks show it is appropriate. | Planned | Compare accelerated and software results; record latency and resource use. |
| FR-RTOS-001 | Time-sensitive acquisition completion handling shall notify processing without performing unbounded filtering, formatting, or logging in an interrupt context. | Planned | Code review and timing instrumentation under concurrent load. |
| FR-TLM-001 | The firmware shall transmit framed UART telemetry containing sufficient metadata to identify sample blocks and report health or fault status. | Planned | Protocol tests, parser tests, and capture of transmitted data. |
| FR-TLM-002 | Telemetry congestion shall not silently corrupt acquisition data or indefinitely block acquisition processing; any intentionally discarded telemetry shall be counted and reported. | Planned | Saturate the telemetry consumer and verify acquisition progress and loss counters. |
| FR-SYS-001 | The firmware shall monitor defined health conditions and service the watchdog only when those conditions indicate progress. | Planned | Stall selected tasks or inject health failures; verify watchdog response. |
| FR-SYS-002 | For each supported recoverable fault, the firmware shall perform a documented transition to a safe state and record the fault and recovery outcome. | Planned | Fault-injection tests and inspection of diagnostic records. |
| FR-HOST-001 | The planned host tool shall validate incoming telemetry, display selected status, and log records with run metadata. | Planned | Host parser tests, malformed-input tests, and end-to-end capture. |

## Non-functional requirements and provisional targets

These targets are candidates for measurable acceptance criteria, not established
performance claims. Confirm or replace them before a release baseline is set.

| ID | Requirement / candidate target | Status | Verification method |
| --- | --- | --- | --- |
| NFR-TIM-001 | **Provisional:** measured timer-triggered sample frequency shall differ from the configured nominal rate by no more than 0.1% over a stable 10-minute observation, using a calibrated reference and accounting for reference uncertainty. | Proposed; confirm | Measure trigger/output timing with a calibrated frequency counter or oscilloscope; report setup and uncertainty. |
| NFR-DAT-001 | **Provisional:** no unexplained missing, duplicated, or reordered samples shall occur during a one-hour acquisition at each declared operating configuration. | Proposed; confirm | Use a deterministic input or sample sequence marker where practical; reconcile sequence/counters and captured data. |
| NFR-LAT-001 | **Provisional:** processing shall complete each block within 80% of the time before DMA reuses that block. | Proposed; confirm | Measure worst-case block processing time under representative concurrent load and compare with measured buffer reuse interval. |
| NFR-CPU-001 | **Provisional:** sustained CPU utilization shall remain at or below 70% during the declared continuous acquisition and processing workload. | Proposed; confirm | Instrument idle time or use an agreed profiler method; report workload and observation duration. |
| NFR-FAULT-001 | **Provisional:** a watchdog-detected non-progressing task shall cause reset or recovery within 2 seconds, with a defined safe output state where the hardware permits. | Proposed; confirm | Stall/inhibit a monitored task and measure response; inspect retained diagnostics and restart behavior. |
| NFR-ROB-001 | The system shall expose counters or status for acquisition errors, buffer overruns, processing deadline misses, and telemetry losses. | Planned | Verify each counter through targeted fault/load tests and telemetry inspection. |
| NFR-MNT-001 | Peripheral and application responsibilities shall be separated into modules with documented interfaces and configuration assumptions. | Planned | Architecture and code review. |
| NFR-REP-001 | Each performance result shall include firmware revision, toolchain/configuration, board identity, test setup, operating conditions, and measurement method. | Planned | Review test record completeness. |

## Requirement lifecycle

The initial status of all requirements is planned/proposed. As implementation
progresses, maintain a trace from each requirement to its design element, test
case, result, and any open issue. Do not mark a requirement verified solely
because a build succeeds or a peripheral initializes.