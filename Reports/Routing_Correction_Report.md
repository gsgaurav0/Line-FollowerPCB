# Power-routing correction report – Rev P1.2

## Cause of the "cut" power track
The GND return (battery − J1.2 → C1− → TB6612 GND pins → LED cathodes / buttons) has to cross the LB button
signal, which runs on B.Cu from Nano D2 to the left button. In Rev P1.1 the router made the **GND trunk** do the
crossing: B.Cu to C1, a 1.2 mm F.Cu diagonal, two vias at (121.75, 136.5)/(122.75, 137.5), then B.Cu again.
Around the LEDs the RB signal (B.Cu) fenced in both LED cathodes, so their GND branch was put on F.Cu.
Viewed one layer at a time, GND therefore looked cut. +5V (1 via) and MOTA_2 (2 vias) also hopped layers.

## Fix (routing only; parts, placement and schematic unchanged)
* GND: one continuous B.Cu network, **no vias** – 1.2 mm trunk J1.2 → C1.2 → U2.11 → U2.16 → U2.8, and
  0.6 mm branches to LED1/LED2 cathodes, SW2/SW3, Nano GND (A1.4, A1.29), J2 GND and LM7805 GND.
  The only F.Cu GND copper is the 2.7 mm stub from the top-side SMD capacitor C2 to the LM7805 GND pin (a through-hole pad).
* VIN_PROT C1+ → TB6612 VM: re-laid as one straight 45° F.Cu run, 1.2 mm, entering the VM pin from above.
* MOTA_1 and MOTA_2: two parallel 0.8 mm F.Cu lanes under the driver row, no vias.
* +5V: F.Cu only, 0.5 mm, no vias.
* LB: crosses the GND trunk once, with one via at (114.5, 131.0) (low-current signal, 0.3 mm).
* RB: B.Cu only, now routed around the right of the LEDs; no track passes between the LED pads.
* C1 pad 2 and C2 pads: solid pour connection (fixes KiCad "starved thermal").
* Unchanged: sensor tracks, all control-signal tracks, VBAT, VBAT_SW, MOTB_1, MOTB_2, VIN_PROT D1 → U1/C1 section.

## Power nets after the fix (tracks only, copper pours ignored)
| Net | Layer | Vias | Width | Missing |
|---|---|---|---|---|
| VBAT, VBAT_SW | F.Cu | 0 | 1.2 mm | 0 |
| VIN_PROT | F.Cu | 0 | 1.2 mm | 0 |
| +5V | F.Cu | 0 | 0.5 mm | 0 |
| GND | B.Cu (+ C2 pad stub) | 0 | 1.2 mm trunk / 0.5–0.6 mm branches | 0 |
| MOTA_1, MOTA_2, MOTB_1, MOTB_2 | F.Cu | 0 | 0.8 mm | 0 |

Path checks: J1.2 → C1.2, U2.8, U2.11, U2.16 (1.2 mm narrowest), → LED1.1, LED2.1, SW2.2, SW3.2, U1.2, C2.2, A1.4, A1.29, J2.2 –
all connected, 0 vias. D1.1 → U1.1 / C1.1 / U2.9 connected (1.2 mm). U1.3 → C2.1 / A1.27 / J2.1 / U2.10 connected (0.5 mm).

## Board totals
Vias: 1 (LB). Track length F.Cu 302 mm / B.Cu 286 mm.

## KiCad DRC (zones filled) – Reports/DRC_report.rpt
0 errors · 0 unconnected items · warnings unchanged from earlier revisions (7 courtyard overlap + 3 PTH-in-courtyard from the
original stacked placement under the Nano, 2 silkscreen overlap, 1 silk-to-edge).
The power-path topology itself (switch/diode/VM) is still unverified against an original board – see Unresolved_Information.md.
