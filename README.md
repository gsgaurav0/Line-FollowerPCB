# Robotics Controller V1

- **Project status:** PCB design and verification in progress
- **Design reference:** Techgeeks BLUEPRINT 01 Robot Controller manual (16-page PDF, as referenced during this project)

## PCB 3D Preview

| Isometric View | Top View |
| :---: | :---: |
| ![ Robotics Controller V1 - Isometric 3D View](1.png) | ![Robotics Controller V1 - Top 3D View](2.png) |

### Component Callouts (`D1` and `C2`)

- **Protection diode (`D1`)** — the large black part visible on the board:
  - **Package:** SMA (`DO-214AC`) surface-mount diode, footprint `Diode_SMD:D_SMA`.
  - **Job:** Reverse-polarity protection. Current flows from the power switch output into its anode (pad 2), and its cathode (pad 1, the band side) feeds the LM7805 input, the 100 µF capacitor, and the motor driver's motor supply pin (`VM`).
  - **Part number:** Not known from the manual. Needs a Schottky diode rated at least 3 A (for example, `SS34` or `SS36`). A 1 A part such as `SS14` or `1N5819` would be too small for the motor current.
- **5 V decoupling capacitor (`C2`)** — the small part marked `0.1uF`:
  - **Package:** 0.1 µF (100 nF) ceramic capacitor in `0603` size, footprint `Capacitor_SMD:C_0603_1608Metric`.
  - **Job:** Sits on the LM7805's 5 V output (one side to `+5V`, the other to `GND`) and keeps the 5 V rail stable.
  - **Suggested part:** 100 nF, `0603`, `X7R` dielectric, rated 16 V or higher.

## 1. Project overview

Robotics Controller V1 is an educational robot-controller PCB based on the hardware architecture discussed from the BLUEPRINT 01 reference. The board is intended to control two DC motors, read up to eight analog sensor channels, accept two push-button inputs, and provide two status LEDs.

This repository/documentation describes the intended design and its verification requirements. It does not certify that the current KiCad design or a manufactured board has passed electrical or physical testing.

## 2. Intended hardware

| Ref | Component | Exact Part / Package & KiCad Footprint | Qty | Intended function |
| :--- | :--- | :--- | :---: | :--- |
| `A1` | Arduino Nano | Arduino Nano v3 (ATmega328P, CH340, USB-C clone as pictured) — `Module:Arduino_Nano` | 1 | Main controller |
| `U2` | TB6612FNG motor-driver module | HW-166 TB6612FNG dual motor-driver module — `BLUEPRINT01:TB6612FNG_Module_HW166_2x8_W15.24mm` | 1 | Dual DC motor control |
| `U1` | LM7805 voltage regulator | LM7805 / L7805CV (`TO-220-3` vertical) — `Package_TO_SOT_THT:TO-220-3_Vertical` | 1 | 5 V linear regulation |
| `D1` | Protection diode | SMA (`DO-214AC`) Schottky diode (≥ 3 A, e.g. `SS34` or `SS36`; P/N unverified in manual) — `Diode_SMD:D_SMA` | 1 | Reverse-polarity protection |
| `C1` | Electrolytic capacitor | `100 µF` radial electrolytic (6.3 mm, 2.5 mm pitch; voltage rating unverified) — `Capacitor_THT:CP_Radial_D6.3mm_P2.50mm` | 1 | Main power decoupling |
| `C2` | 5 V decoupling capacitor | `0.1 µF` (`100 nF`) `0603` ceramic MLCC (suggested `X7R`, ≥ 16 V) — `Capacitor_SMD:C_0603_1608Metric` | 1 | LM7805 5 V output decoupling |
| `SW1` | Power switch (`PWR`) | Right-angle SPDT slide switch (`OS102011MA1QN1` or equivalent, unverified) — `Button_Switch_THT:SW_Slide_SPDT_Angled_CK_OS102011MA1Q` | 1 | Main power control |
| `SW2`, `SW3` | Push buttons (`LB`, `RB`) | `6×6 mm` THT tactile switch — `Button_Switch_THT:SW_PUSH_6mm` | 2 | User inputs (`LB` on `D2`, `RB` on `D10`) |
| `LED1`, `LED2` | Status LEDs | `3 mm` THT LED (red per photo; resistor values unresolved) — `LED_THT:LED_D3.0mm` | 2 | Status indication (`LED1` on `D11`, `LED2` on `D12`) |
| `J2` | Sensor connector (`SENSOR`) | `1×10` `2.54 mm` vertical male pin header — `Connector_PinHeader_2.54mm:PinHeader_1x10_P2.54mm_Vertical` | 1 | Eight analog inputs (`A0`–`A7`), `+5V`, and `GND` |
| `J1` | Battery screw terminal (`BATTERY`) | 2-pos `5.0/5.08 mm` screw terminal (`KF301-2P` style) — `TerminalBlock_Phoenix:TerminalBlock_Phoenix_MKDS-1,5-2-5.08_1x02_P5.08mm_Horizontal` | 1 | Battery input |
| `J3`, `J4` | Motor screw terminals (`MOTOR L`, `MOTOR R`) | 2-pos `5.0/5.08 mm` screw terminal (`KF301-2P` style) — `TerminalBlock_Phoenix:TerminalBlock_Phoenix_MKDS-1,5-2-5.08_1x02_P5.08mm_Horizontal` | 2 | Motor A (`MOTOR L`) and Motor B (`MOTOR R`) outputs |
| — | Arduino Nano socket/header | `2× 1×15` `2.54 mm` female header | 1 set | Removable Nano mounting |
| — | TB6612FNG module socket/header | `2× 1×8` `2.54 mm` female header | 1 set | Removable driver mounting |
| `H1`–`H4` | Mounting holes | `M3` (`Ø3.2 mm`) — `MountingHole:MountingHole_3.2mm_M3` | 4 | Mechanical PCB mounting |

> **Component restriction:** The reconstruction is intended to retain this component architecture. Do not add, remove, or substitute components without an explicit design review and approval.

## 3. Intended board specifications

| Parameter | Reference / project target |
| :--- | :--- |
| Board outline | 60 mm × 50 mm |
| Copper layers | 2 |
| Mounting holes | 4 × M3 |
| Reference mounting-hole spacing | Approximately 52 mm × 42 mm; verify against the original drawing |
| Main controller | Arduino Nano |
| Motor driver | TB6612FNG |
| Regulator | LM7805 |
| Documented input range | 6 V–14 V; verify against the exact circuit and components |
| Sensor channels | 8 analog inputs |
| Motor channels | 2 |

These are project/reference targets, not evidence that the current PCB meets them. Confirm all mechanical dimensions and electrical ratings against the actual modules, datasheets, and source design before fabrication.

## 4. Arduino Nano pin assignment

The following mapping is the intended assignment for this project.

| Nano pin | Signal | Function |
| :--- | :--- | :--- |
| `D2` | `LB` | Left push button |
| `D3` | `PWMA` | Motor A PWM |
| `D4` | `AIN2` | Motor A direction input |
| `D5` | `AIN1` | Motor A direction input |
| `D6` | `STDBY` | Motor-driver standby control |
| `D7` | `BIN1` | Motor B direction input |
| `D8` | `BIN2` | Motor B direction input |
| `D9` | `PWMB` | Motor B PWM |
| `D10` | `RB` | Right push button |
| `D11` | `LED1` | Status LED 1 |
| `D12` | `LED2` | Status LED 2 |
| `A0` | `SENSOR1` | Analog sensor input 1 |
| `A1` | `SENSOR2` | Analog sensor input 2 |
| `A2` | `SENSOR3` | Analog sensor input 3 |
| `A3` | `SENSOR4` | Analog sensor input 4 |
| `A4` | `SENSOR5` | Analog sensor input 5 |
| `A5` | `SENSOR6` | Analog sensor input 6 |
| `A6` | `SENSOR7` | Analog sensor input 7 |
| `A7` | `SENSOR8` | Analog sensor input 8 |

The classic Arduino Nano's `A6` and `A7` pins are analog-only. Confirm the exact Nano variant and its header pinout before finalizing footprints and silkscreen.

Other Nano pins (`D0/RX`, `D1/TX`, `D13`, `VIN`, `5V`, `3V3`, `RESET` and `GND`) should be identified correctly on the PCB if labels are being added. Do not infer physical pad order from a text list; use the exact module pinout and footprint.

## 5. Functional architecture

### Controller
The Arduino Nano is intended to read the two buttons and eight analog sensor channels, drive the two status LEDs, and generate the motor-driver control signals.

### Motor driver
The TB6612FNG module is intended to control two independent DC motors. Verify the exact module pinout, logic supply (`VCC`), motor supply (`VM`), ground, standby input, and motor-output terminal mapping against the module actually being used.

### Power
The reference architecture includes a battery input, main switch, LM7805 regulator, and a power-decoupling electrolytic capacitor. Verify the complete schematic power path, regulator pinout, capacitor value and rating, grounding, and all power-net destinations. Do not assume undocumented connections.

### Sensor interface
The sensor connector is intended to expose `5 V`, `GND`, and analog channels `A0`–`A7`. Verify the connector's physical pin order and silkscreen against the schematic before connecting a sensor array.

## 6. Design and verification rules

- Keep the original component architecture and intended Nano pin mapping.
- Do not treat a visually touching pair of tracks as proof of electrical connectivity.
- Check the schematic, PCB netlist, pad nets, vias, copper zones, and unconnected items.
- Route motor and battery-current paths using widths and copper capacity calculated for the real load.
- Keep unrelated power nets separate.
- Confirm LED polarity and the actual current-limiting arrangement.
- Confirm button wiring and the intended `INPUT_PULLUP` behavior.
- Confirm every footprint against the actual physical component or manufacturer's drawing.
- Do not mark a test as passed without evidence.

## 7. Known items requiring verification

The following items are not established by the information currently documented here. Resolve them before manufacturing:

1. **Complete original schematic/netlist:** The reference material discussed so far does not establish every trace-level connection or component value.
2. **Power-path implementation:** Verify battery, switch, regulator, motor-supply, logic-supply, and ground connections from an authoritative schematic.
3. **Reverse-polarity protection:** The reference has been described as mentioning protection, but its exact circuit implementation must be confirmed. Do not invent it.
4. **LM7805 thermal performance:** Calculate dissipation using the actual input voltage and measured/estimated 5 V load; verify package and thermal conditions.
5. **Motor stall current:** The N20 motor stall current is currently unknown. Obtain the motor's datasheet value or a suitable measurement before approving motor traces, connectors, and driver loading.
6. **Capacitor specification:** Confirm capacitance, voltage rating, polarity, and footprint.
7. **Module footprints:** Confirm the exact Arduino Nano and TB6612FNG module variants, header spacing, pin order, and orientation.
8. **Mechanical dimensions:** Verify board outline, mounting-hole coordinates, connector clearances, and component heights against the original drawing and physical parts.
9. **Previously observed routing issues:** Recheck the power track near the LED area and the `LB` button signal route to Nano `D2`. Confirm continuity in the actual KiCad netlist.
10. **Manufacturing constraints:** Confirm copper thickness, minimum track/space, via dimensions, drill sizes, and board-house capabilities.

## 8. KiCad validation checklist

Before releasing manufacturing files, complete and archive the following:

- [ ] Schematic reviewed against authoritative source information.
- [ ] All component symbols and footprints checked.
- [ ] Schematic-to-PCB consistency checked.
- [ ] ERC run; all relevant errors resolved or documented.
- [ ] DRC run; all relevant errors resolved or documented.
- [ ] Unconnected items reviewed; no unintended unconnected nets remain.
- [ ] No unintended shorts between different nets.
- [ ] Battery polarity and power-switch path verified.
- [ ] LM7805 pinout, load, dissipation, and temperature reviewed.
- [ ] TB6612FNG `VCC`, `VM`, `GND`, `STDBY`, control, and output pins verified.
- [ ] Nano pin mapping checked pad-by-pad.
- [ ] `LB`-to-`D2` and `RB`-to-`D10` connections verified.
- [ ] `LED1`-to-`D11` and `LED2`-to-`D12` circuits verified.
- [ ] Sensor connector pin order verified.
- [ ] Motor and battery trace widths checked against actual current requirements.
- [ ] Copper zones and vias checked for correct net connectivity.
- [ ] Board outline and M3 mounting holes checked.
- [ ] Silkscreen labels checked for accuracy and readability.
- [ ] Gerber and drill outputs generated and independently reviewed.

## 9. Physical bring-up and test plan

Software checks do not prove that a manufactured board works. Perform physical tests on the assembled board:

1. Inspect the board for solder bridges, wrong component orientation, damaged pads, and assembly defects.
2. With power disconnected, use a multimeter to check for unintended shorts between battery positive and GND, 5 V and GND, and motor supply and GND.
3. Check continuity of the intended power, ground, button, LED, sensor, and motor nets.
4. Initially power the board from a current-limited bench supply at a verified safe input voltage.
5. Monitor input current and regulator temperature. Measure the regulator input and 5 V output.
6. Confirm the Nano starts and can be programmed.
7. Test buttons, LEDs, and each sensor input.
8. Test motor-driver standby, direction, and PWM operation with an appropriate controlled load.
9. Increase load only after supply behavior and component temperatures are acceptable.

> Do not connect motors or external sensors until the relevant supply rails and connector pinouts have been verified.

## 10. Suggested project file structure

```text
CircuitCrate-Robotics-Controller-V1/
├── README.md
├── KiCad_Project/
│   ├── project.kicad_pro
│   ├── project.kicad_sch
│   └── project.kicad_pcb
├── Footprints/
├── Symbols/
├── BOM/
├── Gerbers/
├── Drill/
├── Assembly/
├── Documentation/
└── Reports/
    ├── ERC/
    ├── DRC/
    ├── Connectivity/
    └── Power-and-Thermal/
```

Use the actual KiCad filenames in place of the example names above.

## 11. Release criteria

The PCB is not manufacturing-ready until critical power and signal connectivity is verified, footprints and mechanical dimensions are confirmed, current and thermal requirements are evaluated, and ERC/DRC results have been reviewed.

A clean 3D render or a DRC pass alone is not sufficient evidence of electrical safety or physical functionality.

Record each check as:
- **PASS** — verified with evidence.
- **FAIL** — an issue was found.
- **NOT VERIFIED** — source information, calculation, or physical testing is still required.

## 12. Revision history

| Revision | Status | Notes |
| :--- | :--- | :--- |
| V1 | In progress | Reconstruction and routing verification based on the BLUEPRINT 01 reference |

---

- **Project:**  Robotics Controller V1
- **Purpose:** Educational two-motor robot controller
- **EDA:** KiCad
- **Document status:** Working project README — update verification results as tests are completed.
