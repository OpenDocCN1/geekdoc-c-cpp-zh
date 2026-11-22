The maximum possible differential input swing, or the maximum differential range, is from –VREFD to +VREFD, so the maximum peak-to-peak input differential signal is [+VREFD – (–VREFD)] = 2 * VREFD = 2 * (VREFP – VREFN).

Because the maximum peak-to-peak differential input voltage is 2 * (VREFP – VREFN), the ADC resolution under the differential-input mode is

ADC Conversion Resolution = (2*(VREFP – VREFN))/4096

When using a differential-input mode, the following conditions are important:

+   1. The Input Common Mode Voltage: VINCM = (VIN+ + VIN-)/2.
+   2. The Reference Positive Voltage: VREFP.
+   3. The Reference Negative Voltage: VREFN.
+   4. The Reference Differential Voltage: VREFD = VREFP – VREFN.
+   5. The Reference Common Mode Voltage: VREFCM = (VREFP + VREFN)/2.

The following conditions can provide the optimal results in differential mode:

+   1. Both VIN_EVEN and VIN_ODD must be in the range of (VREFP to VREFN) for a valid conversion result.
+   2. The maximum possible differential input swing, or the maximum differential range, is: –VREFD to +VREFD, so the maximum peak-to-peak input differential signal is +VREFD – (–VREFD) = 2*VREFD = 2*(VREFP – VREFN)
+   3. In order to take advantage of the maximum possible differential input swing, VINCM should be very close to VREFCM.

If VINCM is not equal to VREFCM, the differential input signals may clip at either maximum or minimum voltage since the single-ended input can never be larger than VREFP or smaller than VREFN, and it is impossible to achieve full swing. Thus any difference in common mode between the input voltage and the reference voltage limits the differential dynamic range of the ADC.

# 7.5.4.3 Internal Temperature Sensor

There is an internal temperature sensor is provided with the ADC modules. The temperature sensor provides two primary functions: (1) It notifies the system that internal temperature is too high or too low for reliable operation of the ADC, and (2) it provides temperature measurements for calibration of the Hibernate module RTC trim value.

The temperature sensor does not have any separate enable control, because it also contains the band-gap reference and must always be enabled. The reference is also supplied to other analog modules, not just the ADC. In addition, the temperature sensor has a second power-down input in the 3.3V domain which provides control by the Hibernator module.

The internal temperature sensor converts a temperature measurement into a voltage. This voltage value, VTSENS, is given by the following equation (where TEMP is the temperature in °C):

VTSENS = 2.7 – ((TEMP + 55)/75)