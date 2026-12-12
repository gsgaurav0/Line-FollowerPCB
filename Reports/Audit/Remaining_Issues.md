# BLUEPRINT01 Rev P1.4 - Remaining Issues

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
