![](bbox=[0.19, 0.1, 0.9, 0.35])

# Analog Comparator Reference Voltage Control Register (ACREFCTL)

Figure 10.65. The structure of the internal reference and ACREFCTL register.

For both High and Low ranges, the internal reference V<sub>IREF</sub> provides 16 preprogrammed thresholds or step values. These 16 threshold or step values can be selected using the VREF bit field in the ACREFCTL register, as shown in Figure 10.65.

When working in the High-range mode, the V<sub>IREF</sub> threshold voltages start at the ideal high-starting voltage of VDDA / 4. 2 and increase in ideal constant voltage steps of VDDA / 29. 4. In the Low-range mode, the V<sub>IREF</sub> threshold voltages start at 0 V and increase in ideal constant voltage steps of VDDA / 22. 12.

The following equations provide the relationships between each step reference and bit values in the ACREFCTL register.

# For the High range mode:

Ideal V<sub>IREF</sub> threshold values : V<sub>IREF</sub>(VREF) = VDDA(4.2 + VREF'(VDDA/29.4)) when VREF = 0x0, 0x1, 0x2, 0x3, ... 0xF, EN = 1, RNG = 0

# For the Low range mode:

Ideal V<sub>IREF</sub> threshold values : V<sub>IREF</sub>(VREF) = 0 + VREF'(VDDA/22.12) when VREF = 0x0, 0x1, 0x2, 0x3, ... 0xF, EN = 1, RNG = 1

Based on the equations above, the maximum reference voltage is 3 . 3/4 . 2 + 15 x 3 . 3/29 . 4 = 2 . 469 V and the minimum reference voltage is 3 . 3/ 4 . 2 = 0 . 785 V for the High-range mode if the VDDA is 3.3 V. The maximum reference voltage is 15 x 3 . 3/ 22 . 12 = 2 . 238 V and the minimum reference voltage is 0 V for the Low-range mode if the VDDA is 3.3 V. The conclusion is that the range of the reference voltage for the High-range mode is 0 . 785-2 . 469 V, and the range of the reference voltage for the Low-range mode is 0-2 . 238 V.

A point to be noted is that the range values shown above are the ideal reference values of the V<sub>IREF</sub> step or threshold voltages. These values actually vary between the minimum