## Simulation Waveforms

### Layout Version 1

![Version 1 Simulation](waveform-version-01.jpg)

### Layout Version 2

![Version 2 Simulation](waveform-version-02.jpg)

### Layout Version 3

![Version 3 Simulation](waveform-version-03.jpg)

### Final Optimized Design

![Final Output Waveform](final-output-waveform.jpg)

## Waveform Analysis

The simulation waveforms illustrate the response of the controller outputs to changing digital input conditions.

The expected output relationships are:

    ON     = O + T · M · L
    BRIGHT = ON · D'
    DIM    = ON · D
    OFF    = ON'

## Timing Considerations

The original project report discusses differences in signal arrival times due to propagation delays through the logic gates and inverter.

These differences can introduce transient switching glitches when multiple inputs change simultaneously.

## Simulation Limitations

- The waveforms represent the original academic simulation conditions.
- The circuit has not been independently re-simulated.
- Exhaustive verification of all 32 input combinations remains pending.
- Transient glitches require further timing analysis.
- Results represent simulation rather than fabricated silicon measurements.

## Related Files

- [Complete Truth Table](../design/truth-table.md)
- [Transistor-Level Design](../design/transistor-level-design.md)
- [Layout Iterations](../layout/iterations/)
- [Final Optimized Layout](../layout/final/)
