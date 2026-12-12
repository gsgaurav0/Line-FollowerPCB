# LB repair and Arduino Nano pin labels – Rev P1.3

## 1. LB button (SW2) – cause and repair
* Before: Nano D2 → F.Cu track → via at (114.5, 131.0) beside C1 → B.Cu → right pin-1 pad; the left pin-1 pad joined by a separate
  F.Cu link. Electrically connected, but split over two layers and visibly "ending" at the via next to C1.
* The split existed because the GND return (battery − → C1 → TB6612 GND) ran diagonally across the B.Cu path LB needs.
* Repair (routing only): the GND return now runs battery − → down the left side → LB button GND pads → under the TB6612 row → U2.11
  (B.Cu, 1.0 mm / 1.2 mm, no vias). LB is now one continuous B.Cu track, 0.3 mm, **no via**: D2 (A1.5) → SW2 pin-1 (115.76, 142.91) →
  SW2 pin-1 (109.26, 142.91). Button footprint, position and orientation unchanged; switch pin 2 still to GND (INPUT_PULLUP logic unchanged).
* LB net pads: A1.5 (D2), SW2.1, SW2.1 only — no other net touches it (KiCad DRC: 0 shorts / clearance errors).

## 2. Other routing touched (same layers, no vias)
* GND: diagonal C1− → U2.11 segment and old SW2 GND branch removed; new left-side/bottom return added (B.Cu).
* +5V (F.Cu): two short segments shifted so no Nano label sits on copper; the U1 → TB6612 VCC branch is 0.4 mm (logic current only).
* Whole board now has **0 vias**.

## 3. Connectivity verification (copper pours ignored – tracks only)
* All 28 nets: 0 missing connections. KiCad DRC (zones filled): 0 errors, 0 unconnected items.
* D2 → SW2 pin-1 (right): 22.9 mm, D2 → SW2 pin-1 (left): 29.4 mm; narrowest 0.3 mm; 0 vias; B.Cu only.
* GND battery − → U2.11 51.5 mm (narrowest 1.0 mm), → U2.8 77.2 mm, → LED1 cathode 82.6 mm; 0 vias.

## 4. Arduino Nano pin labels (F.Silkscreen, 0.8 mm text) – verified against pad numbers and nets
| Nano pad | Label | Net on pad | Match |
|---|---|---|---|
| A1.1 | D1 TX | (no connection) | ✔ |
| A1.2 | D0 RX | (no connection) | ✔ |
| A1.3 | RST | (no connection) | ✔ |
| A1.4 | GND | GND | ✔ |
| A1.5 | D2 LB | /LB | ✔ |
| A1.6 | D3 PWMA | /PWMA | ✔ |
| A1.7 | D4 AIN2 | /AIN2 | ✔ |
| A1.8 | D5 AIN1 | /AIN1 | ✔ |
| A1.9 | D6 STDBY | /STBY | ✔ |
| A1.10 | D7 BIN1 | /BIN1 | ✔ |
| A1.11 | D8 BIN2 | /BIN2 | ✔ |
| A1.12 | D9 PWMB | /PWMB | ✔ |
| A1.13 | D10 RB | /RB | ✔ |
| A1.14 | D11 LED1 | /LED1 | ✔ |
| A1.15 | D12 LED2 | /LED2 | ✔ |
| A1.16 | D13 | (no connection) | ✔ |
| A1.17 | 3V3 | (no connection) | ✔ |
| A1.18 | AREF | (no connection) | ✔ |
| A1.19 | A0 SEN1 | /SENS_A0 | ✔ |
| A1.20 | A1 SEN2 | /SENS_A1 | ✔ |
| A1.21 | A2 SEN3 | /SENS_A2 | ✔ |
| A1.22 | A3 SEN4 | /SENS_A3 | ✔ |
| A1.23 | A4 SEN5 | /SENS_A4 | ✔ |
| A1.24 | A5 SEN6 | /SENS_A5 | ✔ |
| A1.25 | A6 SEN7 | /SENS_A6 | ✔ |
| A1.26 | A7 SEN8 | /SENS_A7 | ✔ |
| A1.27 | 5V | +5V | ✔ |
| A1.28 | RST | (no connection) | ✔ |
| A1.29 | GND | GND | ✔ |
| A1.30 | VIN | (no connection) | ✔ |

Placement: labels sit inside the socket outline next to their pads; where the regulator outline or USB outline leaves no room,
the label is directly outside the header (TX, RX, RST, GND of the D-row below; 3V3 and D13 above; D11/D12 below right).
KiCad DRC silkscreen check: no label overlaps a pad, another label or footprint silkscreen; no label overlaps copper (own geometric check).
Compact names: SENx = sensor channel x (A0 = SEN1 … A7 = SEN8), RST = RESET, AREF shown for completeness.

## 5. Final DRC – Reports/DRC_report.rpt
0 errors · 0 unconnected · 13 warnings, all pre-existing: 7 courtyard overlap + 3 PTH-in-courtyard (parts under the socketed Nano,
as on the original), 2 silk overlap + 1 silk-to-edge (library outlines of J1/A1).
