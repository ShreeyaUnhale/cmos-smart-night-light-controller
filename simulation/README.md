# CMOS Simulation and Functional Verification

## Overview

The Smart Home Night Light Controller was simulated using Microwind to study the behavior of the CMOS circuit under different digital input conditions.

## Simulation Signals

| Signal | Description |
|---|---|
| M | Motion detection |
| L | Ambient darkness |
| T | Nighttime condition |
| O | Manual override |
| D | Dim mode selection |
| ON | Lighting enable |
| BRIGHT | Full brightness selection |
| DIM | Reduced brightness selection |
| OFF | Lighting disable |

## Expected Functional Behavior

- Automatic lighting is enabled when T, M and L are simultaneously HIGH.
- Manual override enables lighting independently of the automatic lighting condition.
- BRIGHT is selected when ON = 1 and D = 0.
- DIM is selected when ON = 1 and D = 1.
- OFF is the logical complement of ON.
- BRIGHT and DIM are mutually exclusive under steady-state conditions.

## Functional Verification Reference

The expected output combinations are documented in the [complete truth table](../design/truth-table.md).

## Verification Status

Original academic simulation completed. Fresh independent simulation and exhaustive waveform verification remain pending.
