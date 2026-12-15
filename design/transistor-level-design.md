# CMOS Transistor-Level Design

## 1. Design Overview

The Smart Home Night Light Controller is implemented using CMOS logic and transmission gates to reduce transistor count and improve layout efficiency.

## 2. Transistor-Level Schematic

![CMOS Transistor-Level Schematic](transistor-level-schematic.jpg)

## 3. Transistor Count Calculation

| Circuit Block | PMOS | NMOS | Total |
|---|---:|---:|---:|
| 3-input AND (AUTO) | 4 | 4 | 8 |
| 2-input OR (ON) | 3 | 3 | 6 |
| BRIGHT control | 1 | 2 | 3 |
| DIM control | 1 | 2 | 3 |
| Inverter (D') | 1 | 1 | 2 |
| **Total** | **10** | **12** | **22** |

The OFF output is obtained from the internal NOR node of the ON logic block, avoiding the need for an additional inverter.

## 4. Transmission Gate Implementation

A CMOS transmission gate consists of an NMOS and a PMOS transistor connected in parallel and controlled by complementary signals.

In the optimized design, transmission gates are used in the BRIGHT and DIM control circuits, along with pull-down transistors.

### Advantages

- Reduced transistor count
- Efficient signal transmission
- Full-swing signal capability
- Reduced circuit complexity
- Potential reduction in layout area and power consumption

## 5. Transistor Count Optimization

| Parameter | Conventional Design | Optimized Design |
|---|---:|---:|
| Transistor count | 28 | 22 |
| Transistors saved | - | 6 |
| Percentage reduction | - | 21.43% |

### Percentage Reduction

    Reduction = ((28 - 22) / 28) × 100

    Reduction = 21.43%

## 6. Design Methodology

1. Define input and output requirements.
2. Derive Boolean expressions.
3. Develop the gate-level schematic.
4. Implement CMOS transistor-level logic.
5. Identify redundant circuit elements.
6. Introduce transmission gate logic.
7. Optimize transistor count.
8. Implement the physical layout in Microwind.
9. Analyze simulation waveforms and design rule compliance.

## 7. Related Documentation

- [Digital Logic Design](README.md)
- [Complete Truth Table](truth-table.md)
- [Gate-Level Schematic](gate-level-logic.jpg)

## 8. Verification Status

The transistor count is documented according to the original academic design report. Independent layout extraction and fresh simulation verification remain pending.
