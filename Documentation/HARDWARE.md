# Hardware Platform and Assumptions

## Target hardware

| Item | Target / status |
| --- | --- |
| Development board | STM32 NUCLEO-G474RE |
| MCU | STM32G474RET6 |
| Analog input source and conditioning | Not yet specified |
| Power source and supply configuration | Not yet specified |
| Board revision and installed jumpers | Must be recorded during bring-up |

This document records the intended platform and constraints to verify. It does
not claim that the board has been powered, configured, or measured.

## Assumptions requiring confirmation

- The exact NUCLEO-G474RE board revision, schematic, solder-bridge state, and
  jumper configuration will be checked against the board in use.
- The external analog source will be conditioned to remain within the MCU ADC
  input limits and will have suitable source impedance, bandwidth, and
  anti-alias filtering for the selected sampling plan.
- The analog reference and ground arrangement will be defined and measured;
  ADC readings depend on reference quality as well as converter behavior.
- Sample rate, channel count, input range, signal bandwidth, resolution, and
  allowable amplitude/frequency error are not yet selected.
- The development host has compatible STM32CubeIDE 2.3.0 and STM32CubeMX
  installations; compiler, HAL/CMSIS package, firmware package, and FreeRTOS
  versions remain to be pinned.
- Any required UART connection and voltage levels will be checked against the
  board's ST-LINK virtual COM port or selected external adapter.

## Peripheral and signal planning

The STM32G474 family provides ADC, timer, DMA, UART, and FMAC resources relevant
to the proposed design. Actual peripheral instances, trigger routes, pin
multiplexing, DMA request mapping, and available channels must be selected from
the STM32G474RET6 datasheet/reference manual and the NUCLEO-G474RE schematic.
No pin assignment or resource allocation is asserted here.

The intended acquisition path is a timer event routed to an ADC trigger, with
ADC conversion results transferred to memory by DMA. Configuration must account
for conversion time, ADC sampling time, channel sequencing, timer clock source,
prescalers, and any interactions among shared ADC resources. Verify actual
trigger timing and conversion behavior on the target rather than relying only
on nominal clock calculations.

## Safety and handling

- Check the board and MCU datasheet absolute maximum ratings and recommended
  operating conditions before wiring external signals. Never assume that an
  analog-capable pin tolerates 5 V.
- Keep every analog input within the applicable ADC pin and supply limits,
  including during startup, shutdown, disconnection, and fault conditions.
- Use suitable attenuation, buffering, current limiting, and protection where
  required by the source. These measures must not compromise bandwidth or
  measurement accuracy.
- Connect grounds deliberately and avoid ground loops or unsafe connections
  between separately powered equipment. Use isolation where the system-level
  risk assessment requires it.
- Power down before changing jumpers or wiring. Inspect for shorts and confirm
  supply polarity and voltage before energizing the board.
- Do not connect the target to hazardous voltages or mains-referenced signals
  as part of ordinary bench testing. Use appropriately rated isolated
  instrumentation and qualified procedures when higher-energy systems are in
  scope.
- Follow ESD precautions and use current-limited bench supplies during initial
  bring-up.

## Bring-up checklist (planned)

1. Record board revision, MCU marking, jumper/solder-bridge settings, and
   external wiring.
2. Confirm supply source, voltage, current limit, and ground arrangement.
3. Check the selected pin mapping against the board schematic and MCU data.
4. Verify analog-source range and reference assumptions before connecting the
   source.
5. Verify timer trigger, ADC conversion, DMA routing, and UART operation with
   non-hazardous, current-limited test equipment.
6. Record tool versions, configuration revisions, and measurement setup for
   repeatability.