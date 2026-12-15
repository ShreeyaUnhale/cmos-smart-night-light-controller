# CMOS Physical Layout Design

## Overview

The physical layout of the Smart Home Night Light Controller was developed using Microwind 3.1 and 90 nm CMOS technology.

Multiple design iterations were developed to optimize transistor count, layout area and power consumption.

## Design Iterations

| Design | Native Microwind File |
|---|---|
| Design 1 | [design-01.MSK](iterations/design-01.MSK) |
| Design 2 | [design-02.MSK](iterations/design-02.MSK) |
| Design 3 | [design-03.MSK](iterations/design-03.MSK) |
| Design 4 | [design-04.MSK](iterations/design-04.MSK) |
| Optimized Transmission Gate Design | [optimized-22-transistor.MSK](final/optimized-22-transistor.MSK) |

## Layout Optimization Objectives

- Reduce transistor count.
- Minimize physical layout area.
- Reduce power consumption.
- Optimize transistor placement and routing.
- Maintain expected circuit functionality.
- Satisfy CMOS design rules.

## Final Optimized Design

The final design adopts transmission gate logic to reduce the reported transistor count from 28 to 22.

## How to Open the Layout Files

1. Install Microwind 3.1.
2. Download the required MSK file.
3. Launch Microwind.
4. Select File > Open.
5. Open the downloaded MSK file.
6. Select the appropriate 90 nm technology rules.
7. Perform a Design Rule Check (DRC).
8. Run simulation and analyze the output waveforms.

## Verification Status

The native layout files are preserved from the original academic project.

Fresh simulation, transistor extraction and independent DRC verification remain pending.
