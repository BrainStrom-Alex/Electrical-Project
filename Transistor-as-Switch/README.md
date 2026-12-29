# NPN Transistor as a Switch

## Overview
This project demonstrates how an NPN transistor (2N2222A) can be used as an electronic switch to control an LED using a push button.

The transistor operates in two states:
- **OFF State (Cut-off):** When the push button is not pressed, no base current flows, and the LED remains OFF.
- **ON State (Saturation):** When the push button is pressed, base current flows through the transistor, allowing collector current to flow and turning the LED ON.

## Components Required

| Component | Quantity |
|---|---:|
| 2N2222A NPN Transistor | 1 |
| 5mm LED | 1 |
| Push Button | 1 |
| 1kΩ Resistor | 1 |
| 330Ω Resistor | 1 |
| Breadboard | 1 |
| Jumper Wires | As required |
| 5V DC Power Supply | 1 |

## Circuit Diagram

![Circuit Diagram](Diagram.webp)

## Breadboard Implementation

![Breadboard Implementation](Circuit%281%29.webp)

## Circuit Connections

1. Connect the emitter of the 2N2222A transistor to GND.
2. Connect the collector to the LED's cathode.
3. Connect the LED's anode to +5V through a 330Ω resistor.
4. Connect one terminal of the push button to +5V.
5. Connect the other terminal of the push button to the transistor's base through a 1kΩ resistor.
6. Ensure that the power supply and circuit share a common ground.

## Working Principle

**1. Push Button Not Pressed (OFF State)**

When the push button is not pressed, the base-emitter junction does not receive forward bias. Therefore, the transistor remains in the cut-off region.

- Base current (IB) ≈ 0
- Collector current (IC) ≈ 0
- LED remains OFF.

**2. Push Button Pressed (ON State)**

When the push button is pressed, a small base current flows through the 1kΩ resistor.

This turns ON the transistor, allowing a larger collector current to flow through the LED and 330Ω resistor.

- Base current (IB) flows.
- Transistor enters saturation.
- Collector current (IC) flows.
- LED turns ON.

## Key Concepts Learned

- NPN transistor operation.
- Transistor as an electronic switch.
- Cut-off and saturation regions.
- Base current and collector current.
- Current limiting using resistors.
- Practical implementation of transistor switching circuits.

## Conclusion

This experiment demonstrates how a small base current can control a larger collector current using an NPN transistor.

It is a fundamental application of transistors in digital electronics and is widely used in switching circuits, control systems, and embedded electronics.