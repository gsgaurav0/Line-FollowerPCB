# BLUEPRINT01 Rev P1.4 - Footprint & Mechanical Verification

Values in the "PCB" columns are read from the saved `.kicad_pcb`. "Component" values are typical datasheet / module dimensions; the actual purchased parts have NOT been measured.

| Ref | Footprint | Pitch (PCB) | Pad / drill (PCB) | Component lead (typical) | Orientation / polarity | Status |
|---|---|---|---|---|---|---|
| A1 Nano | Module:Arduino_Nano, 2x15 | 2.54 mm, rows 15.24 mm (0.6") | 1.6 mm pad / 1.0 mm drill | 2.54 mm male pins (0.64 mm sq.) into female header (0.64 sq. → needs ≥ 0.9 mm hole) | pin 1 (D1/TX) square pad; USB end toward right edge per reference photo | PASS (standard Nano V3 geometry). Clone with USB-C as pictured: same pin grid - verify sample |
| U2 TB6612 module | custom TB6612FNG_Module_HW166_2x8_W15.24mm | 2.54 mm, rows 15.24 mm | 1.7 / 1.0 mm | 2.54 mm header pins | pin 1 = PWMA (square), pin 9 = VM | **NOT VERIFIED** - HW-166 row spacing and pin order taken from common HW-166 listings (0.6" rows, PWMA…GND / VM…GND); must be checked on the physical module before ordering |
| U1 LM7805 | TO-220-3_Vertical | 2.54 mm | 1.905x2.0 / 1.1 mm | TO-220 leads 0.7–0.9 x 0.5 mm → 1.1 mm hole OK | 1 IN, 2 GND, 3 OUT (matches LM7805 TO-220 pinout) | Electrical PASS. **Mechanical FAIL**: vertical TO-220 (~20 mm tall incl. leads) stands inside the socketed Nano footprint (DRC pth_inside_courtyard x3) - collides with the Nano, which sits ≈ 9–11 mm above the PCB on female headers |
| J1, J3, J4 | Phoenix MKDS-1,5-2-5.08 | 5.08 mm | 2.6 / 1.3 mm | KF301 / MKDS leads ≈ 1.0 mm → 1.3 mm OK | J1: pin1 + (square) / pin2 −; wire entry toward board edge | PASS (5.08 mm pitch); 5.0 mm-pitch KF301 variants fit with lead flex - verify purchased part |
| J2 Sensor | PinHeader_1x10_P2.54mm_Vertical | 2.54 mm | 1.7 / 1.0 mm | 0.64 mm sq. | pin1 = +5V (square), 2 GND, 3 A7 … 10 A0 (matches manual silkscreen order) | PASS (order per reference silkscreen; physical ARC-8 cable orientation NOT VERIFIED) |
| SW1 Power | SW_Slide_SPDT_Angled_CK_OS102011MA1Q | 2.0 mm | 1.5x2.5 / 0.9 mm, tabs 2.2x3.5 / 1.5 mm | OS102011: 2.0 mm pitch, mounting tabs | common (pin 2) = VBAT, pin 1 = VBAT_SW, pin 3 NC | Footprint PASS for OS102011; **component rating FAIL (100 mA)**; original switch type UNVERIFIED |
| SW2, SW3 | SW_PUSH_6mm | 6.5 x 4.5 mm | 2.0 / 1.1 mm | 6x6 mm tact, leads ≈ 0.7 mm | pads "1" pair = signal, "2" pair = GND (KiCad: equal numbers are internally common) | PASS per library; contact pairing NOT VERIFIED on purchased switch (continuity test) |
| LED1, LED2 | LED_D3.0mm | 2.54 mm | 1.8 / 0.9 mm | 3 mm LED leads 0.45–0.5 mm sq. | pad 1 (square) = cathode → GND, pad 2 = anode ← D11/D12 | Footprint PASS. Current limiting **FAIL** (no resistor) |
| C1 | CP_Radial_D6.3mm_P2.50mm | 2.5 mm | 1.6 / 0.8 mm | 6.3 mm can, 0.5 mm leads, height ≈ 11 mm (7–11 mm) | pad 1 (+) = VIN_PROT, pad 2 (−) = GND | Footprint PASS; voltage rating NOT VERIFIED; height ≤ 15 mm envelope OK |
| C2 | C_0603_1608Metric | - | 0.9x0.95 SMD | 0603 | non-polar | PASS |
| D1 | D_SMA | 4.0 mm pad centres | 2.5x1.8 SMD | SMA (DO-214AC) | pad 1 = K → VIN_PROT, pad 2 = A ← VBAT_SW | PASS footprint; part number NOT VERIFIED |
| H1–H4 | MountingHole_3.2mm_M3 | 52.0 x 42.0 mm centres | 3.2 mm NPTH | M3 screw | at (4,4),(56,4),(4,46),(56,46) mm board-relative | PASS (matches manual 52 x 42 mm) |

## Board-edge and hole clearances (measured from saved PCB)
- Board outline: 60.0 x 50.0 mm, rounded corners - PASS.
- Closest pad copper to board edge: SW2/SW3 pad 2 at **1.59 mm** - PASS (rule 0.5 mm).
- Closest track copper to board edge: /MOTA_2 0.8 mm track at y = 149.0 mm → **0.60 mm** to the bottom edge - PASS against the 0.5 mm rule but marginal; acceptable for standard 0.3 mm fab edge rules.
- GND pours pulled back 0.5 mm from the edge - PASS.
- Closest pad to an M3 hole wall: SW3/SW2 pad 2 ≈ 2.8 mm; J1 pad 1 ≈ 3.6 mm - PASS for M3 screw heads (Ø5.5 mm → 2.75 mm radius) only with nylon/insulating washers recommended on H3/H4 near the button GND pads (same net - no short risk, GND only).
- Nano (43.2 x 18 mm module) end vs H2: computed module outline ends ≈ 0.2 mm from a Ø5.5 mm screw head - **NOT VERIFIED / marginal** (DRC courtyards_overlap H2/A1).
- J1 body vs H1 screw head ≈ 1 mm clearance - marginal (DRC courtyards_overlap J1/H1).

## Height envelope (manual: ≈ 15 mm assembled)
- Nano on 8.5 mm female headers: ≈ 1.6 + 8.5 + 1.6 + 2–4 (USB/parts) ≈ 14–16 mm - PASS.
- Screw terminals ≈ 10 mm, C1 ≈ 11 mm, LEDs ≈ 5 mm, tact ≈ 5–7 mm - PASS.
- **LM7805 vertical TO-220 ≈ 18–23 mm and under the Nano - FAIL.** On the original board the regulator is probably laid flat or under-height; this needs confirmation from the physical board (decision required, see Remaining Issues).

## Silkscreen
- All 30 Nano pads labelled on F.SilkS and checked against pad number/net - PASS.
- DRC: 2 silk_overlap (J1 outline vs A1 outline) + 1 silk_edge_clearance (J1 outline vs edge) - library-outline overlaps only, no text over pads - cosmetic.
