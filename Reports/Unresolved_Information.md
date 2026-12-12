# BLUEPRINT 01 reconstruction – Unresolved information (Rev P1)

Source used: `Techgeeks Robot Controller PCB Manual.pdf` (BLUEPRINT 01 PCB MANUAL, 16 pages).
No original schematic, netlist, Gerber, BOM or physical board was available. Every item below needs an
original board (continuity test / photos of both sides) or the original design files to close.

Status legend: **CRITICAL** = blocks release; **MAJOR** = affects reliability/fit; **MINOR** = cosmetic or low risk.

| # | Item | What the reference shows | What the reconstruction does | Status |
|---|------|--------------------------|------------------------------|--------|
| 1 | Power path topology | Manual p.5: switch "between the battery terminal and the rest of the circuit"; reverse-voltage protection mentioned, no circuit. PINOUT render shows an SMA-size diode (D1, band toward the top) between battery terminal and LM7805. | PROPOSED: J1+ → SW1 common → SW1 throw A → D1 (series) → VIN_PROT → LM7805 IN, TB6612 VM, C1+. | **CRITICAL** |
| 2 | D1 part number and role | Only the package outline and band are visible. | Generic SMA diode, series, cathode toward LM7805 IN. A 1 A part (e.g. M7/SS14) would be under-rated for 2 × 1.2 A motor current. | **CRITICAL** |
| 3 | Whether motor supply (VM) is before or after D1 | Not documented. | PROPOSED after D1 (so the driver is also reverse-protected). | **CRITICAL** |
| 4 | Arduino Nano supply | Manual: regulator gives "clean 5V … for the Arduino and sensors" (p.5) but no pin is named. | PROPOSED: LM7805 OUT → Nano 5V pin. Nano VIN left unconnected. Alternative: battery → Nano VIN. | **CRITICAL** |
| 5 | LED current-limiting resistors | No resistor footprints visible on the PINOUT render or the bottom-view drawing. | None added (rule: no invented parts). LED driven directly from D11/D12 is limited only by the AVR output driver (~25–30 Ω): expected current well above the 20 mA recommended and likely beyond the 40 mA absolute maximum. | **CRITICAL** (reliability) |
| 6 | LM7805 mounting height | TO-220 3-pad footprint (vertical, tab toward board centre) lies **between the Nano header rows**, i.e. under the socketed Nano. | Reproduced as drawn (TO-220 vertical). A standing TO-220 is ~15–19 mm tall; the space under a socketed Nano is ~8–11 mm, and the manual quotes ~15 mm total assembled height. The original must use a bent-over, cut-tab or other low-profile mounting – unknown. | **MAJOR** |
| 7 | Power switch part and rating | Right-angle slide switch, 3 pins at 2.0 mm + 2 mounting tabs 8.2 mm apart (render), actuator over left edge (photo). | Footprint `SW_Slide_SPDT_Angled_CK_OS102011MA1Q` matches the pad pattern exactly. That C&K part is a 100 mA signal switch; if motor current flows through SW1 (manual wording), it is far beyond its rating. Original part unknown. | **MAJOR** |
| 8 | C1 voltage rating, connection and polarity marking | Silkscreen "100uF", "+" at left; the half-filled circle is filled on the left too (conflicting marking styles). | 100 µF, + = left pad (follows the "+" sign), across VIN_PROT/GND (PROPOSED). Voltage rating unknown – must be ≥ 16 V for 14 V input. | **MAJOR** |
| 9 | C2 (0.1 µF) connection | 0603-size part next to LM7805 pins 2–3, silkscreen "0.1uF". | PROPOSED across LM7805 OUT/GND. Could be on the input. | MINOR |
| 10 | Pads IN+, IN−, OUT+, OUT− under the TB6612 module | Four single pads ~15 × 9 mm apart, labelled IN+/IN−/OUT+/OUT− (pattern of a "Mini-360"-type buck module). | **Not reproduced** – your brief forbids buck converters. Their connections are unknown. Decide whether these alternate pads must be copied. | **MAJOR** (decision) |
| 11 | DIMENSIONS page is another revision | Bottom-view drawing shows a different pad set (e.g. an extra 2-pad pair below C1, a single LED pair). Hole pattern 52 × 42 mm and 60 × 50 mm outline agree with the PINOUT page. | Followed the PINOUT render (newest, matches the photos); outline/holes from both. | MINOR |
| 12 | TB6612 module row spacing and pin order | Render: rows 15.24 mm apart, "PWMA" and "VM" at the same (left) end. Web sources for HW-166 disagree on row spacing. | 2 × 8, 2.54 mm pitch, rows 15.24 mm; HW-166 order PWMA AIN2 AIN1 STBY BIN1 BIN2 PWMB GND / VM VCC GND AO1 AO2 BO2 BO1 GND. Measure the physical module. | **MAJOR** |
| 13 | Motor terminal polarity | Not documented; manual says swapping wires reverses direction. | AO1→J3.1, AO2→J3.2, BO1→J4.1, BO2→J4.2 (PROPOSED). Functionally neutral. | MINOR |
| 14 | Documented 6 V minimum input | LM7805 needs ~2 V headroom; with a diode drop the 5 V rail is unregulated below ~7.5–8 V battery. | Unchanged (no architecture change). Report only. | **MAJOR** (spec conflict) |
| 15 | 14 V maximum input vs TB6612 | TB6612FNG VM recommended ≤ 13.5 V (abs. max 15 V). | Unchanged. Report only. | MINOR |
| 16 | Original copper routing, stackup, copper weight, finish | Not shown (render shows pads/silk only). | New 2-layer 1.6 mm routing with GND pours on both layers – a reconstruction, not a copy. | MAJOR |
| 17 | LED polarity marking and colours | Square pad on the left of each LED; colours red and (cover) blue. | Square pad = cathode (KiCad convention). Verify on a board. | MINOR |
| 18 | Screw-terminal pitch | Measured ≈ 5.0–5.1 mm. | 5.08 mm footprint (KF301 5.0 mm parts fit 5.08 holes). | MINOR |

## Information needed to close the critical items
1. Continuity measurements (or clear photos of both sides of a bare original PCB) for: J1+, SW1 pins, D1 ends, LM7805 pins 1–3, C1, C2, TB6612 VM/VCC, Nano 5V and VIN.
2. Markings on D1, SW1, C1 (voltage) and whether resistors sit anywhere (e.g. under the LEDs or module).
3. How the LM7805 is mounted under the Nano on a real board (side photo).
4. Whether the IN+/IN−/OUT+/OUT− pads must be reproduced.
