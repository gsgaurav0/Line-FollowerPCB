# Component and footprint verification (Rev P1)

Pad positions were measured from the manual's PINOUT render (top view, 17.0 px/mm) and compared with the
placed footprints: **median offset 0.045 mm, maximum 0.14 mm over 88 through-hole pads**
(see `Documentation/Placement_comparison_overlay.png`). Library footprints are KiCad 10 stock unless noted.
Datasheets were **not** opened as PDFs in this session; pinouts marked "standard" are the KiCad library's
and widely published values, still to be checked against the actual part's datasheet.

| Ref | Part | Footprint | Geometry check | Pin/pad mapping | Open points |
|-----|------|-----------|----------------|-----------------|-------------|
| A1 | Arduino Nano (socketed, 2× 1×15 female) | Module:Arduino_Nano | 2 × 15, 2.54 mm, rows 15.24 mm – matches render; pin 1 (D1/TX, square) bottom-left, USB toward right edge as on PCB marking/photo | Pin 1 D1 … pin 15 D12 (bottom row), pin 16 D13 … pin 30 VIN (top row); Nano silkscreen in photo confirms D2…D12 bottom, VIN/GND/RST/5V/A7…A0 top | Symbol copy with 5V pin typed power_in (`Symbols/BLUEPRINT01.kicad_sym`) |
| U2 | TB6612FNG module HW-166 (2× 1×8 female) | BLUEPRINT01:TB6612FNG_Module_HW166_2x8_W15.24mm (custom) | 2 × 8, 2.54 mm, rows 15.24 mm – matches render | Pads 1–8: PWMA AIN2 AIN1 STBY BIN1 BIN2 PWMB GND; 9–16: VM VCC GND AO1 AO2 BO2 BO1 GND; "PWMA"/"VM" ends match original silk | Row spacing & order to be measured on the module |
| U1 | LM7805, TO-220 | Package_TO_SOT_THT:TO-220-3_Vertical | 3 pads 2.54 mm, vertical, tab toward board centre – matches render | 1 IN, 2 GND, 3 OUT (standard 78xx TO-220) | Height under Nano (see unresolved #6) |
| D1 | SMA diode | Diode_SMD:D_SMA | Body/pad span ≈ 3 × 6.9 mm on render, band at top | Pad 1 = cathode (top, toward LM7805 IN) | Part number, role |
| C1 | 100 µF electrolytic, D6.3 mm | Capacitor_THT:CP_Radial_D6.3mm_P2.50mm | Ø ≈ 6.3 mm circle, 2.5 mm pitch – matches | Pad 1 (+) left, per "+" silk | Voltage, marking conflict |
| C2 | 0.1 µF | Capacitor_SMD:C_0603_1608Metric | ≈ 0603 size, vertical | Pad 1 +5V (bottom), pad 2 GND (top) | Connection proposed |
| SW1 | Right-angle SPDT slide switch | Button_Switch_THT:SW_Slide_SPDT_Angled_CK_OS102011MA1Q | 3 pins 2.0 mm + tabs 8.2 mm apart – exact match; actuator overhangs left edge as in photo | Pin 2 = common (middle); pin 1 (top) used; pin 3 unused | Current rating |
| SW2, SW3 | 6 × 6 mm tactile | Button_Switch_THT:SW_PUSH_6mm | 6.5 × 4.5 mm pad grid – matches | Pads 1 (top pair) to D2/D10, pads 2 (bottom pair) to GND | – |
| LED1, LED2 | 3 mm THT LED | LED_THT:LED_D3.0mm | 2.54 mm pitch – matches | Pad 1 (square) cathode → GND, pad 2 anode → D11/D12 | Resistors, polarity |
| J1, J3, J4 | 2-pos screw terminal | TerminalBlock_Phoenix:…MKDS-1,5-2-5.08… | 5.08 mm pitch (render ≈ 5.0–5.1); wire entry faces the board edge | J1.1 = + (top), J3/J4 per motor table | Pitch 5.0 vs 5.08 |
| J2 | 1 × 10 male header | Connector_PinHeader_2.54mm:PinHeader_1x10_P2.54mm_Vertical | Matches | 1 +5V (square), 2 GND, 3 A7 … 10 A0 | – |
| H1–H4 | M3 | MountingHole:MountingHole_3.2mm_M3 | (4,4) (56,4) (4,46) (56,46) mm → 52 × 42 mm centres; render measured 51.8 × 41.9 | – | – |

## Checks performed
* ERC (KiCad 10): 0 errors, 0 warnings – `Reports/ERC_report.rpt`.
* Netlist compared pin-by-pin with the manual's pin map: all 19 Arduino assignments match (`Reports/BLUEPRINT01_netlist.net`).
* DRC (KiCad 10, zones filled): 0 errors, 0 unconnected; 13 warnings – 10 courtyard overlaps that reproduce the original's stacked placement (LM7805, D1, C2 under the Nano; terminal/switch/hole proximity), 3 library-silkscreen overlaps/edge. Courtyard rules were set to *warning* for this reason – `Reports/DRC_report.rpt`.
* Current: VBAT/VIN 1.0 mm (IPC-2221 estimate needs ≈1.1 mm for 2.6 A at 10 °C rise on 35 µm → ≈12 °C rise), motor 0.8 mm (needs 0.39 mm for 1.2 A), +5V 0.5 mm. Worst VIN drop D1→VM ≈ 53 mV at 2.4 A.
* LM7805 dissipation \(P = (V_{in} - 0.5\,\text{V} - 5\,\text{V}) \cdot I\), assumed 200 mA load, \(\theta_{JA} = 50\,°\text{C/W}\) (free air, no heatsink): 7.4 V → 0.38 W but **out of regulation** (1.9 V headroom); 8.4 V → 0.58 W, Tj ≈ 54 °C; 12 V → 1.3 W, Tj ≈ 90 °C; 14 V → 1.7 W, Tj ≈ 110 °C (at 25 °C ambient, worse under the Nano).
