# BLUEPRINT01 Rev P1.4 - Connectivity Report

Generated 2026-12-12 from the saved files `KiCad_Project/BLUEPRINT01.kicad_pcb` and the KiCad-exported netlist `Reports/Audit/BLUEPRINT01_netlist.net` (kicad-cli 10.0.8).

## Method
1. Every schematic pin in the exported netlist was compared with the net assigned to the matching PCB pad (reference + pad number).
2. Track-only continuity: all 199 track segments were joined with a union-find on shared end-points / T-junctions on the same layer and on pad contact (THT pads on both layers, SMD pads on their own layer). GND copper pours were **ignored** so that each net must be complete by tracks alone.
3. Every segment end touching copper of a different net was recorded as a short candidate.
4. KiCad DRC (with `--schematic-parity`, refill zones) supplied the authoritative clearance / short / unconnected results.

## Summary
- Schematic pins checked: **82** - net mismatches: **0** -> PASS
- Intentionally unconnected pins (no PCB net, verified empty): A1.17, A1.18, A1.2, A1.1, A1.16, A1.30, A1.3, A1.28, SW1.3 -> PASS
- Multi-pad nets: **28** - nets not complete by tracks alone: **0** -> PASS
- Floating / dangling track segments: **0** -> PASS
- Segment contacts with a foreign net: **0** -> PASS
- Vias: **0** (no layer transitions needed; every layer change happens at a THT pad) -> N/A
- KiCad DRC: 0 errors, 0 shorts, 0 clearance violations, **0 unconnected items**.
- GND pours: F.Cu and B.Cu zones, both net GND, filled.

## Net-by-net table

| Net | Pads (ref.pin) | Layer(s) | Track width(s) mm | Segments | Complete by tracks |
|---|---|---|---|---|---|
| +5V | A1.27, C2.1, J2.1, U1.3, U2.10 | F.Cu | 0.4, 0.5 | 21 | YES |
| /AIN1 | A1.8, U2.3 | B.Cu | 0.3 | 4 | YES |
| /AIN2 | A1.7, U2.2 | B.Cu | 0.3 | 4 | YES |
| /BIN1 | A1.10, U2.5 | B.Cu | 0.3 | 4 | YES |
| /BIN2 | A1.11, U2.6 | B.Cu | 0.3 | 4 | YES |
| /LB | A1.5, SW2.1 | B.Cu | 0.3 | 4 | YES |
| /LED1 | A1.14, LED1.2 | B.Cu | 0.3 | 3 | YES |
| /LED2 | A1.15, LED2.2 | B.Cu | 0.3 | 4 | YES |
| /MOTA_1 | J3.1, U2.12 | F.Cu | 0.8 | 6 | YES |
| /MOTA_2 | J3.2, U2.13 | F.Cu | 0.8 | 5 | YES |
| /MOTB_1 | J4.1, U2.15 | F.Cu | 0.8 | 5 | YES |
| /MOTB_2 | J4.2, U2.14 | F.Cu | 0.8 | 5 | YES |
| /PWMA | A1.6, U2.1 | B.Cu | 0.3 | 4 | YES |
| /PWMB | A1.12, U2.7 | B.Cu | 0.3 | 4 | YES |
| /RB | A1.13, SW3.1 | B.Cu | 0.3 | 10 | YES |
| /SENS_A0 | A1.19, J2.10 | F.Cu | 0.3 | 4 | YES |
| /SENS_A1 | A1.20, J2.9 | F.Cu | 0.3 | 4 | YES |
| /SENS_A2 | A1.21, J2.8 | F.Cu | 0.3 | 3 | YES |
| /SENS_A3 | A1.22, J2.7 | F.Cu | 0.3 | 4 | YES |
| /SENS_A4 | A1.23, J2.6 | F.Cu | 0.3 | 4 | YES |
| /SENS_A5 | A1.24, J2.5 | F.Cu | 0.3 | 4 | YES |
| /SENS_A6 | A1.25, J2.4 | F.Cu | 0.3 | 3 | YES |
| /SENS_A7 | A1.26, J2.3 | F.Cu | 0.3 | 4 | YES |
| /STBY | A1.9, U2.4 | B.Cu | 0.3 | 4 | YES |
| /VBAT | J1.1, SW1.2 | F.Cu | 1.2 | 5 | YES |
| /VBAT_SW | D1.2, SW1.1 | F.Cu | 1.2 | 4 | YES |
| /VIN_PROT | C1.1, D1.1, U1.1, U2.9 | F.Cu | 1.2 | 12 | YES |
| GND | A1.29, A1.4, C1.2, C2.2, J1.2, J2.2, LED1.1, LED2.1, SW2.2, SW3.2, U1.2, U2.11, U2.16, U2.8 | B.Cu, F.Cu | 0.5, 0.6, 1.0, 1.2 | 57 | YES |

## Previously reported defects re-checked
- **Power track near LED1/LED2** (earlier correction): +5V / VIN_PROT do not touch any LED pad; LED pads carry only /LED1, /LED2 and GND. Continuous - PASS.
- **LB button** (earlier correction): /LB = SW2.1 (x2 pads, internally common) -> A1.5 (D2), single continuous B.Cu route, 0 vias - PASS.