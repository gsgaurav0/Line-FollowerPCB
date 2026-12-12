# BLUEPRINT01 Rev P1.4 - Power & Thermal Analysis

All numbers are calculations from datasheet-typical values and the saved PCB geometry. Nothing here is a measurement.

## 1. LM7805 (U1, TO-220, vertical, no heatsink)

Regulator input = battery - D1 forward drop. D1 part number is UNVERIFIED, so two cases are shown: Schottky ($V_F \approx 0.5$ V) and silicon ($V_F \approx 1.0$ V).

$$P = (V_{IN} - 5\,\text{V})\,I_{LOAD} + V_{IN}\,I_Q, \qquad T_J = T_A + P\,\theta_{JA}$$

Assumptions: $I_Q = 5$ mA; $\theta_{JA} = 65$ °C/W (TO-220 free air, no heatsink, e.g. onsemi MC7805 datasheet); the tab is not soldered to a copper area, so PCB copper gives no meaningful heat-spreading; dropout $\approx 2$ V, so the regulator input must be ≥ 7.0 V; $T_{J,max}$ = 125 °C (operating). $T_A$ = 25 °C bench, 40 °C for the pocket under the socketed Nano.

5 V load is NOT VERIFIED. Estimated: Nano ≈ 20–50 mA, TB6612 logic ≤ 2.2 mA, 2 LEDs (unlimited - see LED issue), sensor array (ARC-8 type IR emitters) unknown, plausibly 50–150 mA. Two cases: 100 mA and 200 mA.

### Schottky D1 ($V_F$ = 0.5 V), $I_{LOAD}$ = 200 mA
| Battery V | Reg. input V | P (W) | Tj @25 °C | Tj @40 °C | In regulation |
|---|---|---|---|---|---|
| 6.0 | 5.5 | 0.13 | 33 | 48 | **NO - below 7.0 V** |
| 7.4 | 6.9 | 0.41 | 52 | 67 | **NO - below 7.0 V** |
| 8.4 | 7.9 | 0.62 | 65 | 80 | yes |
| 9.0 | 8.5 | 0.74 | 73 | 88 | yes |
| 11.1 | 10.6 | 1.17 | 101 | 116 | yes |
| 12.0 | 11.5 | 1.36 | 113 | 128 | yes |
| 12.6 | 12.1 | 1.48 | 121 | 136 | yes |
| 14.0 | 13.5 | 1.77 | 140 | 155 | yes |

### Schottky D1 ($V_F$ = 0.5 V), $I_{LOAD}$ = 100 mA
| Battery V | Reg. input V | P (W) | Tj @25 °C | Tj @40 °C | In regulation |
|---|---|---|---|---|---|
| 6.0 | 5.5 | 0.08 | 30 | 45 | **NO - below 7.0 V** |
| 7.4 | 6.9 | 0.22 | 40 | 55 | **NO - below 7.0 V** |
| 8.4 | 7.9 | 0.33 | 46 | 61 | yes |
| 9.0 | 8.5 | 0.39 | 51 | 66 | yes |
| 11.1 | 10.6 | 0.61 | 65 | 80 | yes |
| 12.0 | 11.5 | 0.71 | 71 | 86 | yes |
| 12.6 | 12.1 | 0.77 | 75 | 90 | yes |
| 14.0 | 13.5 | 0.92 | 85 | 100 | yes |

### Silicon D1 ($V_F$ = 1.0 V), $I_{LOAD}$ = 200 mA
| Battery V | Reg. input V | P (W) | Tj @25 °C | Tj @40 °C | In regulation |
|---|---|---|---|---|---|
| 6.0 | 5.0 | 0.03 | 27 | 42 | **NO - below 7.0 V** |
| 7.4 | 6.4 | 0.31 | 45 | 60 | **NO - below 7.0 V** |
| 8.4 | 7.4 | 0.52 | 59 | 74 | yes |
| 9.0 | 8.0 | 0.64 | 67 | 82 | yes |
| 11.1 | 10.1 | 1.07 | 95 | 110 | yes |
| 12.0 | 11.0 | 1.26 | 107 | 122 | yes |
| 12.6 | 11.6 | 1.38 | 115 | 130 | yes |
| 14.0 | 13.0 | 1.67 | 133 | 148 | yes |

### Conclusions
- **6 V input (manual minimum): FAIL.** 6 V − $V_F$ is below the ≈7 V needed; 5 V rail will sag to roughly 3.5–4 V. Nano brown-out / ADC reference errors likely.
- **7.4 V (2S Li-ion nominal): FAIL / marginal** - out of regulation with either diode, worse as the pack discharges.
- **8.4–9 V: PASS** (Tj ≤ 90 °C at 200 mA, 40 °C ambient).
- **11.1–12.6 V (3S): conditional** - at 200 mA Tj reaches 110–136 °C → exceeds 125 °C at 40 °C ambient. OK at ≤ 100 mA (Tj ≈ 80–90 °C).
- **14 V (manual maximum) at 200 mA: FAIL** (Tj 133–155 °C → thermal shutdown). OK only at ≤ ~100 mA (Tj ≈ 96–100 °C at 40 °C).
- The vertical TO-220 sits inside the Nano footprint (DRC `pth_inside_courtyard`), restricting airflow - treat the 40 °C column as realistic.
- Overall: **NOT VERIFIED** until the real 5 V load and the D1 part number are known; a physical temperature check is in the test plan.

## 2. Track current capacity (IPC-2221, external layer, 1 oz / 35 µm)

$$I = 0.048\,\Delta T^{0.44}\,A^{0.725}\quad (A \text{ in mil}^2)$$

| Width (mm) | I @ ΔT=10 °C | I @ ΔT=20 °C | I @ ΔT=30 °C | Used for |
|---|---|---|---|---|
| 0.3 | 1.0 A | 1.36 A | 1.62 A | signals, sensors |
| 0.4 | 1.23 A | 1.67 A | 2.0 A | +5V branch to U2 VCC |
| 0.5 | 1.45 A | 1.96 A | 2.35 A | +5V main, GND branches |
| 0.8 | 2.03 A | 2.76 A | 3.3 A | motor outputs |
| 1.0 | 2.39 A | 3.24 A | 3.88 A | GND trunk |
| 1.2 | 2.73 A | 3.7 A | 4.43 A | VBAT, VBAT_SW, VIN_PROT, GND trunk |

### Track resistance and drop (25 °C, all segments of the net summed - worst-case upper bound)
$$R = \frac{\rho L}{w t}, \quad \rho_{Cu} = 1.72\times10^{-8}\,\Omega\text{m},\ t = 35\,\mu\text{m}$$

| Net | Width | Total length | R | Drop at 1.2 A | Drop at 2.4 A |
|---|---|---|---|---|---|
| /VBAT | 1.2 mm | 16.9 mm | 7.1 mΩ | 9 mV | 17 mV |
| /VBAT_SW | 1.2 mm | 9.7 mm | 4.1 mΩ | 5 mV | 10 mV |
| /VIN_PROT | 1.2 mm | 44.3 mm | 18.5 mΩ | 22 mV | 44 mV |
| /MOTA_1 | 0.8 mm | 36.1 mm | 22.7 mΩ | 27 mV | 54 mV |
| /MOTA_2 | 0.8 mm | 38.3 mm | 24.0 mΩ | 29 mV | 58 mV |
| /MOTB_1 | 0.8 mm | 21.5 mm | 13.5 mΩ | 16 mV | 32 mV |
| /MOTB_2 | 0.8 mm | 26.0 mm | 16.3 mΩ | 20 mV | 39 mV |

### Current assessment
- TB6612FNG: 1.2 A continuous / 3.2 A peak per channel (manual + Toshiba datasheet). VM path (VBAT → SW1 → D1 → VIN_PROT → U2.9) carries **both** channels: up to 2.4 A continuous, 6.4 A peak.
- Motor-output tracks 0.8 mm: 2.0 A at ΔT 10 °C ≥ 1.2 A continuous → **PASS for the documented 1.2 A**.
- VBAT / VBAT_SW / VIN_PROT 1.2 mm: 2.7 A at ΔT 10 °C, 3.7 A at ΔT 20 °C ≥ 2.4 A → **PASS (continuous)**. Short peaks of 6.4 A are thermally brief but not verified.
- GND return: motor current returns through U2.8/11/16 into the 1.0–1.2 mm B.Cu trunk plus the F/B GND pours → PASS (continuous).
- **N20 motor stall current: UNVERIFIED.** Typical N20 6–12 V motors stall at 0.3–1.6 A depending on winding; if stall exceeds 1.2 A the TB6612 (not the PCB) is the limiting element. Motor-current capacity remains **NOT VERIFIED** until the motor spec or a measured stall current is supplied.
- Vias: none on the board → via current capacity N/A.

## 3. Component current ratings in the power path
| Item | Rating | Required | Status |
|---|---|---|---|
| SW1 C&K OS102011MA1Q (footprint basis) | **100 mA @ 12 VDC** (C&K datasheet) | up to 2.4 A continuous (all motor + logic current passes through SW1) | **FAIL** - switch under-rated; real part on original board UNVERIFIED |
| D1 SMA diode (P/N unknown) | SMA parts are typically 1–3 A (e.g. SS14 = 1 A, SS34 = 3 A) | ≥ 2.4 A continuous, 6.4 A peak | **NOT VERIFIED** - a 1 A part would FAIL; ≥ 3 A Schottky needed |
| J1/J3/J4 screw terminal, 5.08 mm (KF301 / MKDS-1,5 style) | typically 10–16 A | ≤ 2.4 A | PASS (assumed rating, verify purchased part) |
| U2 VM header pin (single 2.54 mm pin) | 2.54 mm female header contacts typically ~3 A | ≤ 2.4 A continuous, 6.4 A peak | **NOT VERIFIED** - marginal at peak |
| C1 100 µF electrolytic | voltage rating UNVERIFIED | must be ≥ 16 V (25 V preferred) for a 14 V input | **NOT VERIFIED** |
| TB6612FNG VM | 15 V abs. max, 4.5–13.5 V recommended | manual allows 14 V − $V_F$ ≈ 13–13.5 V | PASS only with D1 drop; no margin |