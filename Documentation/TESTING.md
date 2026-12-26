# ATLAS Verification and Test Strategy

## Status

No test execution or benchmark result is claimed by this document. Test
procedures, target configurations, and acceptance thresholds must be finalized
as implementation proceeds. Candidate measurable thresholds are listed as
provisional in [REQUIREMENTS.md](REQUIREMENTS.md).

## Test-case IDs and execution statuses

Use the convention `TC-<AREA>-<NNN>` for stable, unique test-case identifiers.
The area segment identifies the primary subsystem; the three-digit number is
unique within that area and is not reused for a different test. Test-case IDs
identify procedures, while requirement IDs identify obligations.

| Test-case ID | Purpose | Requirement trace |
| --- | --- | --- | --- |
| `TC-ACQ-001` | Verify timer-triggered sample timing. | FR-ACQ-001, NFR-TIM-001 |
| `TC-ACQ-002` | Characterize ADC readings against safe known inputs. | FR-ACQ-001 |
| `TC-DMA-001` | Verify sustained DMA sample integrity and error reporting. | FR-ACQ-002, FR-ACQ-004, NFR-DAT-001 |
| `TC-DMA-002` | Exercise buffer ownership and overrun detection. | FR-ACQ-003, FR-ACQ-004 |
| `TC-DSP-001` | Compare moving-average and FIR results against reference vectors. | FR-DSP-001, FR-DSP-002 |
| `TC-DSP-002` | Check FMAC result equivalence and measured benefit, if used. | FR-DSP-003 |
| `TC-RTOS-001` | Measure processing deadline and CPU utilization under concurrent load. | FR-RTOS-001, NFR-LAT-001, NFR-CPU-001 |
| `TC-SYS-001` | Verify fault reporting, watchdog response, and recovery behavior. | FR-SYS-001, FR-SYS-002, NFR-FAULT-001 |
| `TC-SYS-002` | Verify UART framing, host parsing, and telemetry congestion behavior. | FR-TLM-001, FR-TLM-002, FR-HOST-001 |
| `TC-SYS-003` | Verify health counters and long-duration stability. | NFR-ROB-001, NFR-REP-001 |

Record an execution status for every test run using exactly one of these values:

| Status | Meaning |
| --- | --- |
| Not Run | No execution has been performed for this test case and configuration. |
| Passed | The test ran and all defined acceptance criteria were met. |
| Failed | The test ran and one or more defined acceptance criteria were not met. |
| Blocked | The test could not be run or completed because a prerequisite, resource, or safety condition was unavailable; record the reason and unblock condition. |

Keep separate records for distinct configurations and repeat runs. A test
without agreed acceptance criteria may be characterized, but must not be marked
Passed against an unstated criterion.

## Verification principles

- Trace every requirement to one or more tests and retain the result and
  configuration used.
- Separate host-side unit tests, target-level peripheral tests, and integrated
  system tests.
- Measure worst-case behavior under representative concurrent load, not only
  idle or average behavior.
- Record board identity/revision, firmware revision, compiler/HAL/CMSIS/RTOS
  versions, clock/configuration, test input, instrumentation, and measurement
  uncertainty.
- For timing-sensitive tests, define and record the number of repeated runs.
  Retain individual-run results and report minimum, maximum, and appropriate
  distribution statistics (for example, median and relevant percentiles) when
  the sample count supports them. Do not report invented or unmeasured values.
- Use deterministic inputs and independent reference calculations where
  practical. Do not infer data integrity from successful peripheral startup.
- Treat safety limits and electrical checks as prerequisites for target tests.

## Verification matrix

| Test case(s) | Area | Method | Evidence and acceptance |
| --- | --- | --- |
| `TC-ACQ-001` | Sampling accuracy | Measure timer-triggered sample cadence with a calibrated frequency counter or oscilloscope over short and long intervals. Compare against the configured nominal rate and report clock/reference uncertainty. | Recorded measurements meet the confirmed NFR-TIM-001 threshold; document drift and test conditions. |
| `TC-ACQ-002` | ADC behavior | Apply a safe, known DC level and, where suitable, a calibrated waveform spanning the intended input range/bandwidth. Compare readings with the expected values, accounting for reference, source, and instrument uncertainty. | Document offset, gain, noise, linearity or other agreed metrics against the confirmed analog accuracy budget. |
| `TC-DMA-001` | DMA integrity | Acquire known deterministic sequences or use block/sample counters and reconcile total samples, order, and error/overrun counters. Run across buffer boundaries and at maximum declared load. | No unexplained loss, duplication, reordering, or overwrite; declared duration and configuration satisfy NFR-DAT-001 once confirmed. |
| `TC-DMA-002` | Buffer ownership | Exercise half/full or completed-buffer transitions while delaying the consumer deliberately. Verify that DMA-owned memory is not consumed as completed data and that overrun is detected. | State transitions are correct; stale/overwritten regions are detected and reported. |
| `TC-DSP-001` | Filter correctness | Compare moving-average and FIR output against an independent software reference using impulse, step, constant, boundary, and representative signal vectors. Include frame-boundary state and numeric-limit cases. | Error, saturation/overflow, and state behavior meet documented filter-specific tolerances. |
| `TC-DSP-002` | FMAC equivalence and benefit | If FMAC is selected, compare its outputs with the reference/software implementation and measure processing time and CPU impact for the same workload. | Numeric behavior is within an agreed tolerance and measured benefit justifies the added configuration/complexity. |
| `TC-RTOS-001` | Processing latency and CPU utilization | Instrument block-ready and processing-complete timestamps or cycle counts under acquisition, RTOS, and telemetry load. Measure CPU utilization over a declared sustained workload using an agreed method. | Meets confirmed NFR-LAT-001 and NFR-CPU-001 with the required safety margin; report workload and observation conditions. |
| `TC-SYS-002` | UART and host telemetry | Validate framing, sequence metadata, error handling, and parser behavior. Test malformed/truncated data and host backpressure or disconnection. | Valid records decode correctly; malformed data is rejected/reported; telemetry loss follows the documented policy without blocking acquisition. |
| `TC-SYS-001` | Fault recovery and watchdog | Induce supported faults (e.g., delayed consumer, stalled monitored task, ADC/DMA/UART error where safely injectable). Observe fault reporting, safe-state transition, reset/recovery, and return to operation. | Each supported fault has a repeatable, documented outcome and meets the confirmed recovery-time and safe-state requirements. |
| `TC-SYS-003` | Long-duration stability | Run the declared continuous configuration for the agreed endurance interval while capturing counters, resets, and output integrity. | No unexplained reset or data-integrity violation; thresholds and test duration are agreed and recorded. |

## Test stages

1. **Static and host checks:** review configuration and module boundaries; run
   applicable host-side unit tests for protocol parsing, filter references,
   and data handling.
2. **Peripheral characterization:** verify clocks, timer trigger, ADC input
   behavior, DMA requests, and UART independently with safe test signals.
3. **Acquisition integration:** verify buffer boundaries, ownership, sequence
   accounting, and overrun reporting.
4. **Processing integration:** verify filter outputs and worst-case processing
   budget with acquisition active.
5. **System integration:** add RTOS scheduling, telemetry, monitoring, and
   watchdog/fault behavior; repeat timing and integrity tests under load.
6. **Release qualification:** execute the agreed requirement matrix and
   endurance tests; preserve test configuration and results with the firmware
   revision.

## Test record

For each executed test, record at minimum: test/requirement ID, date, board and
revision, firmware commit or revision, tool/package versions, clock and
peripheral configuration, input signal and source, instruments and calibration
status, procedure, measured data, uncertainty, pass/fail decision, deviations,
and defect references. For timing-sensitive runs, also record the repeated-run
count, each run's result, and applicable minimum, maximum, and distribution
statistics. A test case with no execution record is Not Run; record Blocked,
Failed, or Passed for each applicable execution.