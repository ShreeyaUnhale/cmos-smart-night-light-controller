# Final Optimized CMOS Layout

## Overview

The final physical layout of the Smart Home Night Light Controller implements CMOS logic with transmission gates to optimize transistor count, power consumption and layout area.

## Final Physical Layout

![Final Optimized CMOS Layout](final-optimized-layout.jpg)

## Design Specifications

| Parameter | Specification |
|---|---|
| Design tool | Microwind 3.1 |
| Technology | 90 nm CMOS |
| Design methodology | CMOS and transmission gate logic |
| Number of inputs | 5 |
| Number of outputs | 4 |
| Conventional transistor count | 28 |
| Optimized transistor count | 22 |
| PMOS transistors | 10 |
| NMOS transistors | 12 |
| Transistors saved | 6 |
| Transistor count reduction | 21.43% |

## Optimization Techniques

- Transmission gate-based brightness control
- Reuse of intermediate logic signals
- Elimination of redundant transistors
- Compact transistor placement
- Efficient physical interconnections

## Native Microwind Layout

[Download the final optimized MSK file](optimized-22-transistor.MSK)

The native layout file can be opened in Microwind for further inspection, simulation and design rule verification.

## Related Documentation

- [Digital Logic Design](../../design/README.md)
- [Complete Truth Table](../../design/truth-table.md)
- [Transistor-Level Design](../../design/transistor-level-design.md)
- [Previous Layout Iterations](../iterations/)

## Verification Status

The layout screenshot and native MSK file originate from the academic project.

The design specifications are based on the original project report. Fresh independent simulation, transistor extraction and DRC verification remain pending.
