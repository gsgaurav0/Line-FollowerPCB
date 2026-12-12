# Comparison against the reference PDF (Rev P1)

![Overlay](Placement_comparison_overlay.png)

Magenta circles = reconstruction pad centres drawn on the manual's PINOUT render (page 4, image 2).

| Feature | Reference | Reconstruction | Match |
|---|---|---|---|
| Outline | 60 × 50 mm, rounded corners | 60 × 50 mm, R 3.5 mm (measured from render) | Yes (radius measured, not dimensioned) |
| Mounting holes | 4 × M3, 52 × 42 mm centres | Ø3.2 mm at (4,4) (56,4) (4,46) (56,46) | Yes |
| Arduino Nano | Upper area, USB at right edge | Same; pads within 0.14 mm | Yes |
| Sensor header | Top edge, +5V GND A7…A0 left→right | Same order, labelled | Yes |
| Battery terminal | Left, + top, − bottom | Same | Yes |
| Power switch | Left edge below battery, actuator over the edge | Same | Yes |
| D1 (SMA) | Between battery terminal and LM7805 | Same | Yes (function proposed) |
| LM7805 | TO-220 vertical, between Nano rows, tab toward centre | Same | Yes (height issue noted) |
| 0.1 µF | Beside LM7805 | Same | Yes |
| 100 µF | Left of TB6612, + left | Same | Yes |
| TB6612 module | Centre-bottom, PWMA/VM at left | Same | Yes |
| IN+/IN−/OUT+/OUT− pads | Under TB6612 | **Omitted** (buck footprint, excluded by brief) | **No – pending decision** |
| Motor L / Motor R | Left / right, wire entry outward | Same | Yes |
| LB / RB buttons | Bottom-left / bottom-right corners | Same | Yes |
| LED1 / LED2 | Right of TB6612, stacked | Same | Yes |
| Silkscreen | Functional labels + Techgeeks/TG logos | Functional labels only, no branding; refdes on fab layer | Logos deliberately omitted |
| Copper routing | Not shown | New 2-layer routing + GND pours | Not comparable |
| Decorative dot patterns | Present | Omitted | Cosmetic |

Known differences: missing IN±/OUT± pads, no logos, new routing, assumed stackup, and all PROPOSED nets listed in
`Reports/Unresolved_Information.md`.
