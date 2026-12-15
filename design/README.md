# Digital Logic Design

## 1. Design Objective

Design a CMOS-based Smart Home Night Light Controller that automatically controls hallway lighting based on motion detection, ambient light, time of day, manual override and dim mode.

## 2. Input Signals

| Input | Description | Logic 1 Condition |
|---|---|---|
| M | Motion Sensor | Motion detected |
| L | Light Sensor | Ambient light is low |
| T | Time of Day | Nighttime (8 PM to 6 AM) |
| O | Manual Override | Manual switch ON |
| D | Dim Mode | Dim mode enabled |

## 3. Output Signals

| Output | Description |
|---|---|
| ON | Light enabled |
| BRIGHT | Full brightness selected |
| DIM | Reduced brightness selected |
| OFF | Light disabled |

## 4. Boolean Expression Derivation

### Automatic Lighting Condition

    AUTO = T · M · L

Automatic lighting is enabled only when nighttime, motion detection and low ambient light conditions are simultaneously satisfied.

### Light ON Condition

    ON = O + T · M · L

The light is enabled when manual override is active or all automatic lighting conditions are satisfied.

### Brightness Control

    BRIGHT = D' · (O + T · M · L)

Full brightness is selected when the light is enabled and dim mode is disabled.

### Dim Mode Control

    DIM = D · (O + T · M · L)

Reduced brightness is selected when the light is enabled and dim mode is active.

### OFF Condition

    OFF = (O + T · M · L)'

The OFF output is the complement of the ON output.

## 5. Expression Minimization

The common ON expression is reused to simplify the remaining output logic.

    AUTO   = T · M · L
    ON     = O + AUTO
    BRIGHT = ON · D'
    DIM    = ON · D
    OFF    = ON'

Reusing intermediate signals reduces redundant logic implementation.

## 6. Gate-Level Requirements

| Logic Gate | Function | Output |
|---|---|---|
| 3-input AND | T · M · L | AUTO |
| 2-input OR | O + AUTO | ON |
| NOT | D' | Complement of D |
| 2-input AND | ON · D' | BRIGHT |
| 2-input AND | ON · D | DIM |
| NOT | ON' | OFF |

These gates represent the functional logic. The optimized transistor-level implementation uses transmission gates for brightness selection.

### Gate-Level Logic Diagram

![Gate-Level Logic Diagram](gate-level-logic.jpg)

The original gate-level schematic illustrates the automatic lighting condition, manual override, brightness selection and complementary OFF output.

The ON signal is reused across multiple output logic paths to avoid redundant logic implementation.

## 7. Operating Conditions

| Operating Condition | ON | BRIGHT | DIM | OFF |
|---|---|---|---|---|
| Manual override OFF, AUTO = 0 | 0 | 0 | 0 | 1 |
| Manual override OFF, AUTO = 1, D = 0 | 1 | 1 | 0 | 0 |
| Manual override OFF, AUTO = 1, D = 1 | 1 | 0 | 1 | 0 |
| Manual override ON, D = 0 | 1 | 1 | 0 | 0 |
| Manual override ON, D = 1 | 1 | 0 | 1 | 0 |

## 8. Design Properties

- Manual override has the highest priority.
- BRIGHT and DIM are mutually exclusive under steady-state Boolean operation.
- OFF is the complement of ON.
- BRIGHT OR DIM is logically equivalent to ON.
- Five binary inputs produce 32 possible input combinations.

## 9. Complete Truth Table

[View the 32-combination truth table](truth-table.md)

## 10. Design Approach

The circuit is developed using CMOS transistor-level logic, followed by physical layout implementation and simulation in Microwind.

Transmission gate logic is adopted in the optimized design to reduce transistor count and improve layout efficiency.
