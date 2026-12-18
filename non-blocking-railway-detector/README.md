# Non-Blocking Railway Obstacle Detector

Rewrite of my Task 01 obstacle detector so nothing in loop() blocks.

## What changed and why
| Before (Task 01) | After (Task 02) |
|---|---|
| pulseIn() froze the CPU for up to 30 ms per read | Echo timed by a pin-change interrupt |
| Timing relied on millis() alone | Timer1 interrupt gives a 1 ms tick |
| Sensor and buzzer logic could stall each other | Independent tasks on a schedule |

## Two things at different rates
- Sensor measurement: every 100 ms
- Buzzer beep + serial status: every 500 ms

## How it works
(paste the diagram from Step 3)

## Wiring
![Wiring diagram](docs/wiring-diagram.png)
Same pins as Task 01 (HC-SR04 TRIG D9 / ECHO D10, buzzer D8, green LED D6, red LED D7).

## How to run
Open <Wokwi link>, press Play, move the distance slider, watch the Serial Monitor.

## Decisions
- Timer1 for the tick: Timer0 is used by millis(), Timer2 by tone().
- Pin-change interrupt on D10 instead of pulseIn(): the CPU is never stuck waiting.
- `lastX += period` keeps the schedule drift-free.
- volatile + noInterrupts() when sharing 4-byte values with ISRs.
- delayMicroseconds(10) for the trigger pulse: 10 µs, too short to matter.
- No echo within 100 ms is treated as "clear" (999 cm).