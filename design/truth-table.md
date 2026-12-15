# Complete Truth Table

## Smart Home Night Light Controller

Number of inputs = 5

Number of possible input combinations = 2^5 = 32

## Signal Definitions

- D: Dim mode
- L: Ambient darkness
- M: Motion detection
- O: Manual override
- T: Nighttime
- AUTO: Automatic lighting condition

## Boolean Expressions

    AUTO   = T · M · L
    ON     = O + AUTO
    BRIGHT = ON · D'
    DIM    = ON · D
    OFF    = ON'

## Truth Table

| D | L | M | O | T | AUTO | BRIGHT | DIM | OFF | ON |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 |
| 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 1 |
| 0 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 1 |
| 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 0 |
| 0 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 1 |
| 0 | 0 | 1 | 1 | 1 | 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 | 1 | 1 | 0 | 0 | 1 |
| 0 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 |
| 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 1 |
| 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 1 | 0 | 0 | 0 | 1 | 0 | 1 |
| 1 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 1 |
| 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 0 | 1 |

## Truth Table Analysis

| Output | Logic 1 Combinations | Logic 0 Combinations |
|---|---|---|
| AUTO | 4 | 28 |
| ON | 18 | 14 |
| BRIGHT | 9 | 23 |
| DIM | 9 | 23 |
| OFF | 14 | 18 |

## Observations

- The light remains OFF for 14 input combinations.
- The light remains ON for 18 input combinations.
- Nine combinations activate BRIGHT mode.
- Nine combinations activate DIM mode.
- Manual override activates the light independently of sensor conditions.
- BRIGHT and DIM are never simultaneously active in the steady-state truth table.

## Verification Criteria

    ON AND OFF = 0
    ON OR OFF = 1
    BRIGHT AND DIM = 0
    BRIGHT OR DIM = ON

These Boolean relationships define the expected functional behavior of the circuit and provide a reference for simulation waveform analysis.

This truth table represents expected logical outputs, not independently measured simulation results.
