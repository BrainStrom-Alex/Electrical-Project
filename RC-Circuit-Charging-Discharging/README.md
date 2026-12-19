# RC Circuit – Capacitor Charging and Discharging

## 1. Overview

This project demonstrates the **charging and discharging behaviour of a capacitor** in an RC (Resistor-Capacitor) circuit.

The circuit uses a resistor to control the rate at which a capacitor charges and discharges. Push-button switches are used to control the circuit manually.

The project helps understand the relationship between **resistance, capacitance, and time** in an RC circuit.

## 2. Components Required

| Component | Quantity | Value |
|:---|:---:|:---:|
| Resistor (R1, R2) | 2 | 10 kΩ |
| Electrolytic Capacitor (C1, C2) | 2 | 100 µF |
| Push Button Switch | 2 | — |
| Battery | 1 | 9V |
| Breadboard | 1 | — |
| Connecting Wires | As required | — |

## 3. Circuit Diagrams

### 3.1 Capacitor Charging Circuit

The first circuit consists of a **9V battery, a 10 kΩ resistor, a 100 µF capacitor, and a push-button switch**.

When the push button is pressed, the capacitor starts charging through the resistor.

### 3.2 Capacitor Discharging Circuit

The second circuit demonstrates capacitor discharging through a **10 kΩ resistor**.

When the push button is pressed, a previously charged capacitor discharges through the resistor.

## 4. Working Principle

An RC circuit consists of a resistor and a capacitor connected together.

### Charging

- When the switch is pressed, current flows from the battery through the resistor into the capacitor.
- The capacitor voltage gradually increases.
- As the capacitor charges, the charging current decreases.
- Eventually, the capacitor reaches approximately the supply voltage.

### Discharging

- A previously charged capacitor is connected across the resistor through the push button.
- The stored electrical energy is released through the resistor.
- The capacitor voltage gradually decreases towards zero.

## 5. Theoretical Calculation

The time constant of an RC circuit is given by:

**Time Constant:**

\[
\tau = R \times C
\]

**Given:**

- Resistance (R) = 10 kΩ = 10,000 Ω
- Capacitance (C) = 100 µF = 100 × 10⁻⁶ F

**Calculation:**

\[
\tau = 10000 \times 100 \times 10^{-6}
\]

\[
\boxed{\tau = 1 \text{ second}}
\]

Approximately **63.2% of the final voltage** is reached after one time constant during charging.

The capacitor takes approximately five time constants to reach nearly **99.3% of its final voltage**.

\[
t \approx 5\tau = 5 \text{ seconds}
\]

Similarly, during discharging, approximately 99.3% of the initial voltage is lost after five time constants.

## 6. Practical Implementation

The circuit was assembled on a **breadboard** using the components mentioned above.

A 9V battery was used as the power supply, and push-button switches were used to control the charging and discharging processes.

## 7. Learning Outcomes

- Understanding capacitor charging and discharging.
- Understanding the role of resistance in controlling capacitor timing.
- Learning the concept of the RC time constant.
- Understanding the exponential behaviour of capacitor voltage.
- Gaining practical experience with breadboard circuit assembly and measurement.

## 8. Applications

- Timing circuits
- Signal filtering
- Delay circuits
- Pulse shaping
- Electronic switching circuits

---

**Project Category:** Basic Electronics  
**Domain:** Analog Electronics  
**Status:** Completed