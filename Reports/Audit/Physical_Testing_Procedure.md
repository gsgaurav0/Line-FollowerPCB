# BLUEPRINT01 Rev P1.4 - Physical Testing Procedure

Nothing in this document has been performed. ERC/DRC passing does not prove the assembled board works.

Equipment: DMM with continuity beeper, current-limited bench supply (0–15 V, 0–3 A), thermometer or IR thermometer, USB cable, test sketch, two small DC motors (or 10–22 Ω / 5 W resistors as dummy loads).

## TEST 1 - Visual inspection (bare board, then assembled)
1. Bare PCB: check for etch defects, mask slivers and copper between pads, especially the 0.3 mm B.Cu control fan between the Nano and TB6612 rows and the /MOTA_2 track along the bottom edge (0.6 mm from edge).
2. After soldering: inspect every joint under magnification for bridges (Nano / TB6612 header rows, SW1 2 mm pitch pins), cold joints, and lifted pads.
3. Orientation: C1 (+ to square pad, stripe to GND side), LED flats / short leg to the square pad (cathode), D1 band toward VIN_PROT (C1 / U1 side), LM7805 pin 1 (IN) on the square pad, tab orientation as silkscreened, Nano pin-1 (D1/TX) and USB toward the "USB" silkscreen, TB6612 module PWMA pin on the square pad.
4. Confirm the LM7805 does not touch the Nano underside when the Nano is inserted (known mechanical issue).

## TEST 2 - Continuity (unpowered, Nano and TB6612 module removed)
| Check | From → To | Expected |
|---|---|---|
| Battery + | J1.1 → SW1 common | < 1 Ω |
| Switch | SW1 out → D1 anode, switch ON / OFF | < 1 Ω / open |
| Diode | D1 (diode mode) A→K | 0.2–0.7 V |
| VIN_PROT | D1 K → U1.1, C1 +, U2 socket pin 9 (VM) | < 1 Ω |
| GND | J1.2 → U1.2, C1 −, C2, J2.2, U2 socket 8/11/16, Nano GND pins 4 & 29, LED cathodes, SW2/SW3 pin 2 | < 1 Ω |
| +5V | U1.3 → Nano pin 27 (5V), J2.1, U2 socket pin 10 (VCC), C2 | < 1 Ω |
| Motor A | U2 socket 12 → J3.1, 13 → J3.2 | < 1 Ω |
| Motor B | U2 socket 15 → J4.1, 14 → J4.2 | < 1 Ω |
| Control | Nano D3→U2.1, D4→U2.2, D5→U2.3, D6→U2.4, D7→U2.5, D8→U2.6, D9→U2.7 | < 1 Ω each |
| Buttons | Nano D2 → SW2 pin 1; D10 → SW3 pin 1; pressed: pin 1 ↔ GND | open / < 1 Ω when pressed |
| LEDs | Nano D11 → LED1 anode, D12 → LED2 anode | < 1 Ω |
| Sensors | J2.3…J2.10 → Nano A7…A0 | < 1 Ω each |

## TEST 3 - Short-circuit check (unpowered, modules removed)
- VBAT, VBAT_SW, VIN_PROT, +5V each to GND: > 10 kΩ (C1 will show a charging ramp - wait for it to settle).
- VIN_PROT to +5V: > 10 kΩ (only the regulator path).
- Adjacent Nano socket pins pairwise and adjacent TB6612 socket pins pairwise: open.
- Each J2 signal pin to its neighbours: open.
- Repeat VIN_PROT/+5V to GND with the modules inserted (expect lower but non-zero readings).

## TEST 4 - Power-on (modules removed first)
1. Bench supply **9.0 V, current limit 100 mA**, connect to J1 observing polarity. Switch SW1 OFF: current ≈ 0. ON: idle current ≈ 5–10 mA (7805 quiescent).
2. Measure U1 input (VIN_PROT ≈ 9 V − V_F) and U1 output 4.8–5.2 V.
3. Reverse polarity test (only if the user approves): with 100 mA limit, reverse the leads briefly - D1 should block (≈ 0 mA). Restore polarity.
4. Insert the Nano (no USB). Raise limit to 200 mA. Confirm Nano power LED, 5V pin 4.8–5.2 V. Record current.
5. Insert the TB6612 module. Confirm VCC = 5 V, VM = VIN_PROT. Current should rise by < 5 mA.
6. Run for 10 min; check LM7805 temperature (< 60 °C expected at 9 V / < 100 mA).
7. Repeat steps 2/6 at the intended battery voltage (e.g. 7.4 V, 11.1 V) and record whether 5 V stays in regulation - required because 6–7.4 V is below the LM7805 dropout.
8. Do NOT connect USB while battery power is on until the back-feed behaviour has been checked (USB 5 V back-drives the LM7805 output when SW1 is OFF).

## TEST 5 - Motor driver
1. Dummy loads (10–22 Ω) on J3 and J4 first, current limit 1 A.
2. STBY (D6) LOW: outputs off regardless of inputs. STBY HIGH: proceed.
3. Motor A: AIN1=H, AIN2=L → J3.1 positive; swap → reversed; both H → brake (both low); both L → coast (Hi-Z).
4. Motor B: same with BIN1/BIN2 on J4.
5. PWM: analogWrite(PWMA/PWMB, 64/128/255) → average output voltage scales.
6. Replace loads with the N20 motors; measure running and stall current (briefly, ≤ 1 s) - this provides the missing stall-current data. Stall above 1.2 A continuous / 3.2 A peak exceeds TB6612 limits.
7. Check SW1, D1, J1 and tracks for heating with both motors running - **expected to fail on SW1 if it is the 100 mA OS102011 part.**

## TEST 6 - Inputs and indicators
1. Buttons: sketch with pinMode(LB/RB, INPUT_PULLUP); idle reads HIGH, pressed reads LOW.
2. LEDs: **do not drive LED1/LED2 HIGH continuously until the LED current issue is resolved** (no series resistor; ATmega328P pin limit 40 mA abs. max). If tested, measure current with a DMM in series and use brief pulses.
3. Sensors: apply 0 V / 2.5 V / 5 V to each J2 signal pin through 1 kΩ; analogRead A0…A7 ≈ 0 / 512 / 1023. Then connect the sensor array and confirm 5 V and current draw.

Record all results; any FAIL stops further testing until resolved.
