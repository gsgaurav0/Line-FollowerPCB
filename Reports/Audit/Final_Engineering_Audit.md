# CircuitCrate Robotics Controller V1 (BLUEPRINT01 reconstruction) - Final Engineering Audit

Revision audited: **P1.4** (saved `KiCad_Project/BLUEPRINT01.kicad_pcb`, `KiCad_Project/BLUEPRINT01.kicad_sch`). Date: 2026-12-12. Tools: KiCad 10.0.8 kicad-cli (ERC, DRC with schematic parity, netlist export) plus independent scripted pad/track analysis of the saved files.

**No design changes were made during this audit.** Physical testing has not been performed; nothing below claims that the assembled board works.

Supporting files (same folder): `Connectivity_Report.md`, `Power_Thermal_Analysis.md`, `Footprint_Mechanical_Verification.md`, `Physical_Testing_Procedure.md`, `ERC_report.rpt/.json`, `DRC_report.rpt/.json`, `BLUEPRINT01_netlist.net`, images `Audit_top_F.Cu.png`, `Audit_bottom_B.Cu.png`, `Audit_3D_top.png`, `Audit_3D_iso.png`, `Audit_3D_bottom.png`.

## Verdict
- **Schematic ↔ PCB wiring: PASS** - 82/82 pins on the correct nets, 28/28 nets complete by tracks alone, 0 shorts, 0 unconnected, 0 floating copper, 0 vias.
- **Not ready for manufacturing / power-up as a finished product** - 4 FAIL items (LED current limiting, SW1 current rating, LM7805 height under the Nano, LM7805 regulation at the documented 6–7.4 V minimum) and several NOT VERIFIED items need decisions or physical data.

| # | Section | Result |
|---|---|---|
| 1 | Overall wiring connectivity | PASS |
| 2 | Battery input | PASS (polarity/wiring); terminal rating NOT VERIFIED |
| 3 | Power switch | Wiring PASS; **rating FAIL**; original contact type NOT VERIFIED |
| 4 | LM7805 | Wiring/pinout PASS; **mechanical FAIL**; **6–7.4 V operation FAIL**; thermal NOT VERIFIED |
| 5 | 5 V rail | PASS (connectivity, width) |
| 6 | GND network | PASS |
| 7 | Motor supply | Wiring PASS; topology PROPOSED / NOT VERIFIED vs original |
| 8 | TB6612FNG | Nets PASS; module pin order/row spacing NOT VERIFIED |
| 9 | Arduino Nano pins | PASS |
| 10 | Buttons | PASS (electrical); switch pairing NOT VERIFIED physically |
| 11 | LEDs | Nets/polarity PASS; **current limiting FAIL** |
| 12 | Sensor inputs | PASS |
| 13 | Footprints | Mostly PASS; see FAIL/NOT VERIFIED rows |
| 14 | Track width / current | PASS for documented 1.2 A/channel; stall current NOT VERIFIED |
| 15 | Thermal | NOT VERIFIED (fails at 14 V / 200 mA by calculation) |
| 16 | ERC | PASS (0 errors, 0 warnings) |
| 17 | DRC | PASS (0 errors); 13 warnings reviewed |
| 18 | Unconnected items | PASS (0) |
| 19 | Short circuits | PASS (0) |
| 20 | Physical testing checklist | Prepared - NOT PERFORMED |
| 21 | Remaining issues | 4 FAIL, 10 NOT VERIFIED - see §21 |

---

## 1. Overall wiring connectivity - PASS
- Netlist (kicad-cli) vs PCB pads: 82 schematic pins checked, **0 net mismatches**; 9 intentional NC pins (Nano D1/TX, D0/RX, RESET x2, D13, 3V3, AREF, VIN; SW1 pin 3) have no PCB net and no copper.
- Track-only continuity (pours ignored): **28/28 multi-pad nets complete**; **0 dangling segments**; **0 contacts with a foreign net**.
- Layers: F.Cu = power (VBAT, VBAT_SW, VIN_PROT, +5V), motor outputs, 8 sensor nets; B.Cu = GND trunk, PWMA/AIN1/AIN2/STBY/BIN1/BIN2/PWMB, LB, RB, LED1, LED2. **0 vias** - every layer change occurs at a through-hole pad, so no missing-via risk exists.
- Earlier defects re-checked: power track near LED1/LED2 continuous and not touching LED pads; LB route SW2.1 → Nano D2 continuous on B.Cu. Details: `Connectivity_Report.md`.

## 2. Battery input (J1) - PASS / rating NOT VERIFIED
- J1.1 (square pad, "+" silkscreen) = /VBAT → SW1 common; J1.2 = GND. Polarity marking matches the net.
- Footprint MKDS-1,5 5.08 mm, 1.3 mm drill - suitable for KF301-style terminals (verify the 5.0 vs 5.08 mm pitch of the purchased part).
- Track 1.2 mm F.Cu, 16.9 mm, ≈ 7 mΩ.

## 3. Power switch (SW1) - wiring PASS, rating FAIL
- Pin 2 (common) = /VBAT, pin 1 = /VBAT_SW, pin 3 NC → SPST use of an SPDT slide; ON connects VBAT→VBAT_SW. Mounting tabs unconnected.
- **FAIL:** footprint is the C&K OS102011MA1Q, rated **100 mA @ 12 VDC**; all motor current (up to 2.4 A continuous) flows through it. The original board's switch type/rating is unverified. Needs a decision (higher-rated switch of the same position/function) - not changed without approval.

## 4. LM7805 (U1) - pinout PASS, mechanical FAIL, low-voltage FAIL, thermal NOT VERIFIED
- TO-220: pin 1 IN = /VIN_PROT, pin 2 GND, pin 3 OUT = +5V - correct LM7805 pinout. C1 (100 µF) on input, C2 (0.1 µF) on output close to the regulator.
- **Mechanical FAIL:** vertical TO-220 (~18–23 mm) is inside the socketed Nano area (DRC pth_inside_courtyard x3; visible in `Audit_3D_iso.png`) and exceeds the 15 mm assembled height.
- **Regulation FAIL at the documented 6 V minimum (and 7.4 V)**: needs ≈ 7 V at the regulator input plus the D1 drop → battery ≥ 7.5–8 V.
- Thermal: see §15.
- Datasheet input capacitor recommendation (0.33 µF close to the input) is met by C1 only if C1 is low-ESR enough; output 0.1 µF present.

## 5. 5 V rail - PASS
+5V = U1.3 → Nano pin 27 (5V), J2.1 (sensor 5V), U2.10 (VCC), C2. F.Cu 0.5 mm main, 0.4 mm branch to U2 VCC (TB6612 logic ≤ 2.2 mA; 0.4 mm ≈ 1.2 A capacity). Not connected to VIN_PROT/VBAT except through U1.
Note (NOT VERIFIED): USB-powered Nano with SW1 OFF back-feeds +5V into the LM7805 output.

## 6. GND network - PASS
GND = J1.2, U1.2, C1−, C2−, Nano pins 4 & 29, J2.2, U2.8/11/16, LED1/LED2 cathodes, SW2/SW3 pin 2 (14 pads). B.Cu trunk 1.0–1.2 mm, branches 0.5–0.6 mm, plus GND pours on F.Cu and B.Cu. Complete by tracks alone.

## 7. Motor supply - wiring PASS, topology NOT VERIFIED
VBAT → SW1 → D1 (A→K) → /VIN_PROT → U2.9 (VM), U1 input, C1+. Battery, VM and 5 V logic are three separate nets. This topology is a **proposed** implementation of the manual's "reverse-voltage protection"; the original schematic is not available.

## 8. TB6612FNG (U2) - nets PASS, module pinout NOT VERIFIED
PWMA(1)=D3, AIN2(2)=D4, AIN1(3)=D5, STBY(4)=D6, BIN1(5)=D7, BIN2(6)=D8, PWMB(7)=D9, GND(8,11,16), VM(9)=VIN_PROT, VCC(10)=+5V, AO1(12)→J3.1, AO2(13)→J3.2, BO2(14)→J4.2, BO1(15)→J4.1. No required power/control connection missing.
NOT VERIFIED: HW-166 pin order and 15.24 mm row spacing on the purchased module; motor-terminal polarity convention (AO1 on J3.1) is proposed. Supply arrangement suits the module (VM 4.5–13.5 V recommended; VCC 2.7–5.5 V).

## 9. Arduino Nano pins - PASS
| Nano | Pad | Net | | Nano | Pad | Net |
|---|---|---|---|---|---|---|
| D2 | 5 | /LB | | A0 | 19 | /SENS_A0 (SENSOR1) |
| D3 | 6 | /PWMA | | A1 | 20 | /SENS_A1 |
| D4 | 7 | /AIN2 | | A2 | 21 | /SENS_A2 |
| D5 | 8 | /AIN1 | | A3 | 22 | /SENS_A3 |
| D6 | 9 | /STBY | | A4 | 23 | /SENS_A4 |
| D7 | 10 | /BIN1 | | A5 | 24 | /SENS_A5 |
| D8 | 11 | /BIN2 | | A6 | 25 | /SENS_A6 |
| D9 | 12 | /PWMB | | A7 | 26 | /SENS_A7 (SENSOR8) |
| D10 | 13 | /RB | | 5V | 27 | +5V |
| D11 | 14 | /LED1 | | GND | 4, 29 | GND |
| D12 | 15 | /LED2 | | D0/RX, D1/TX, D13, 3V3, AREF, VIN, RESET x2 | 2, 1, 16, 17, 18, 30, 3, 28 | NC (intentional) |

Footprint: 2x15, 2.54 mm pitch, 15.24 mm rows, 1.0 mm drill - standard Nano V3. All 30 F.SilkS labels checked against pad numbers - PASS. Nano VIN is NC, so the Nano is powered only from the 7805 via its 5V pin (as in the proposed topology).

## 10. Buttons - PASS (electrical)
SW2 (LB): pad pair 1 = /LB → D2, pad pair 2 = GND. SW3 (RB): pad pair 1 = /RB → D10, pad pair 2 = GND. With INPUT_PULLUP: released = HIGH, pressed = LOW. No connection to +5V or other nets. Routes continuous (B.Cu). Switch internal pairing per KiCad library - confirm on the purchased switch (Test 2).

## 11. LEDs - nets/polarity PASS, current limiting FAIL
LED1: anode (pad 2) ← D11, cathode (square pad 1) → GND. LED2: anode ← D12, cathode → GND. Routes continuous, no foreign copper at LED pads.
**FAIL:** no series resistor. A Nano pin driving a red LED directly can source roughly 40–80 mA (limited only by the ATmega328P driver), above the 40 mA absolute maximum. The original board may use resistors not visible in the manual or LEDs with built-in resistors - unverified. Fix (needs approval, would add 2 resistors): 330 Ω–1 kΩ in series with each LED.

## 12. Sensor inputs - PASS
J2: 1 +5V, 2 GND, 3 A7, 4 A6, 5 A5, 6 A4, 7 A3, 8 A2, 9 A1, 10 A0 (manual silkscreen order). All eight routed on F.Cu 0.3 mm, continuous, no shorts, no connection to VM/VBAT. Physical ARC-8 cable orientation NOT VERIFIED.

## 13. Footprints - see `Footprint_Mechanical_Verification.md`
PASS: Nano, LM7805 pinout, terminals, sensor header, tact switches, LEDs, C1, C2, D1 (footprint), M3 holes (52 x 42 mm), outline 60 x 50 mm, edge clearances (min pad 1.59 mm, min track 0.60 mm, rule 0.5 mm).
FAIL: LM7805 vertical height/position under the Nano.
NOT VERIFIED: HW-166 module footprint, SW1 original part, purchased terminal pitch, Nano-end/H2 and J1/H1 screw-head clearances (marginal).

## 14. Track width and current capacity - PASS (documented current), stall NOT VERIFIED
IPC-2221 external, 1 oz: 0.8 mm motor tracks ≈ 2.0 A @ ΔT 10 °C (≥ 1.2 A); 1.2 mm VBAT/VIN_PROT ≈ 2.7 A @ 10 °C / 3.7 A @ 20 °C (≥ 2.4 A both channels). Worst net resistance: MOTA_2 ≈ 24 mΩ (29 mV at 1.2 A). No vias. N20 stall current unknown → **motor-current capacity UNVERIFIED**. Component ratings: SW1 FAIL, D1 NOT VERIFIED, U2 VM header pin marginal at peak.

## 15. Thermal analysis - NOT VERIFIED
$P = (V_{IN} - 5)\,I_{LOAD}$, TO-220 no heatsink $\theta_{JA} \approx 65$ °C/W, Schottky D1 assumed:
- 9 V battery, 200 mA: $P \approx 0.74$ W, $T_J \approx 88$ °C at 40 °C ambient - OK.
- 12 V, 200 mA: $P \approx 1.36$ W, $T_J \approx 128$ °C - exceeds 125 °C.
- 14 V, 200 mA: $P \approx 1.77$ W, $T_J \approx 155$ °C - **thermal shutdown**; OK only at ≤ ~100 mA ($T_J \approx 100$ °C).
Real 5 V load (sensor array) and D1 type are needed. Full tables: `Power_Thermal_Analysis.md`.

## 16. ERC - PASS
kicad-cli sch erc: **0 errors, 0 warnings** (`ERC_report.rpt`).

## 17. DRC - PASS (0 errors), 13 warnings reviewed
kicad-cli pcb drc --schematic-parity --refill-zones: 0 errors, 0 unconnected (`DRC_report.rpt`). Warnings:
- 7 courtyards_overlap (H2/A1, U1/A1, C2/A1, D1/A1, SW1/J1, J1/H1, J1/A1) and 3 pth_inside_courtyard (U1 pads in A1) - parts placed under the socketed Nano (intentional for SMD/low parts; **U1 is the real problem**, see §4).
- 2 silk_overlap + 1 silk_edge_clearance - J1/A1 library outlines; cosmetic.
Schematic parity (32 entries, no wrong-net conflicts): 9 "net_conflict" = intentional NC pads lacking KiCad's `unconnected-(…)` pseudo-net names; 19 field mismatches (MPN/Socket fields not copied to footprints); 4 H1–H4 "exclude from BOM" attribute differences. Fix (cosmetic, needs approval): Tools → Update PCB from Schematic.

## 18. Unconnected items - PASS
KiCad: 0. Independent track-only check: 0 incomplete nets.

## 19. Short circuits - PASS
KiCad DRC: 0 shorts / 0 clearance errors. Independent check: 0 track contacts with foreign-net copper. Decorative back-side dots and logo are unconnected copper/silk; DRC clean. Physical shorts still require Test 3.

## 20. Physical testing checklist - prepared, NOT PERFORMED
`Physical_Testing_Procedure.md`: visual → continuity → unpowered shorts → current-limited power-on at 9 V (modules removed first) → motor driver with dummy loads → buttons/LEDs/sensors.

## 21. Remaining issues
**FAIL (decision/approval required before manufacture):**
1. LED1/LED2 have no current-limiting resistor (D11/D12 overload risk).
2. SW1 (OS102011, 100 mA) carries full motor current.
3. LM7805 vertical TO-220 under the socketed Nano - height/collision (and exceeds 15 mm envelope).
4. Documented 6 V (and 7.4 V) minimum input is below LM7805 dropout + D1 drop.

**NOT VERIFIED (data or physical check needed):**
5. Original power topology (switch → D1 → VM / 7805) - proposed, original schematic unavailable.
6. D1 part number / current rating (≥ 3 A Schottky required).
7. C1 voltage rating (≥ 16 V, 25 V preferred).
8. HW-166 module pin order and row spacing.
9. N20 motor stall current → motor-path capacity.
10. LM7805 thermal margin above ≈ 11 V with > 100 mA load.
11. 14 V input leaves no margin below TB6612 VM 13.5 V recommended / 15 V abs. max.
12. Motor terminal polarity convention, sensor cable orientation, LED colour.
13. USB back-feed into LM7805 output when battery switch is OFF.
14. Original board's IN± / OUT± auxiliary pads not reproduced (no electrical data).
15. Cosmetic: schematic-parity field/NC-name mismatches (Update PCB from Schematic).
16. Marginal mechanical clearances: Nano end vs H2 screw head, J1 vs H1; /MOTA_2 track 0.6 mm from bottom edge.
