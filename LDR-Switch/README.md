# LDR-Based Transistor Switch

A breadboard prototype of a light-dependent resistor (LDR) transistor switching circuit powered by a 9V battery.

## Overview

This circuit uses a Light-Dependent Resistor (LDR) as a light-sensing voltage divider to bias one or more bipolar junction transistors (BJTs), allowing ambient light changes to switch an output stage on or off.

> **Note:** Based on the prototype photo, two joined solderless breadboards, a 9V battery snap lead, jumper wires, axial resistors, TO-92 package components, and a tactile push button are present. Exact part numbers and resistor values should be verified against your schematic before finalizing a PCB.

## Bill of Materials (BOM)

| Component | Qty (Observed / Typical) | Notes / Value |
| :--- | :---: | :--- |
| Solderless breadboards | 2 (joined) | Prototyping layout |
| LDR (photoresistor) | 1 | Confirm dark/light resistance range |
| NPN / PNP transistor (TO-92) | 1–2+ | *Unconfirmed from photo* (e.g., BC547, 2N2222 — verify pinout) |
| Current-limiting & bias resistors | Several | *Unconfirmed from photo* (check color bands / multimeter) |
| Tactile push button | 1 | Optional test/trigger/reset path (verify in schematic) |
| 9V battery + clip/leads | 1 | Power source |
| Jumper wires | Assorted | Solid-core / Dupont leads |

## Working Principle

1. **Sensing Stage:** The LDR forms a voltage divider with a fixed resistor across the supply rail. As illumination changes, the LDR's resistance shifts, changing the voltage at the divider node.
2. **Switching Stage:** That node feeds the base (or stage input) of the transistor configuration. Once the threshold is crossed, the transistor transitions between cutoff and saturation (or active switching).
3. **Output / Control:** The collector/emitter (or load) path drives the intended output or downstream stage.

## Breadboard & Wiring Checklist

- [ ] Confirm transistor **E-B-C** pinout from the datasheet (do not assume all TO-92 parts match).
- [ ] Verify power rail polarity (`+9V` and `GND`) before connecting the battery.
- [ ] Add a base resistor (if not already in the divider path) to limit base current.
- [ ] Document the push button's function (manual override, test pulse, or latch reset) in your schematic.
- [ ] Add a flyback diode if switching an inductive load (relay, solenoid, or motor).