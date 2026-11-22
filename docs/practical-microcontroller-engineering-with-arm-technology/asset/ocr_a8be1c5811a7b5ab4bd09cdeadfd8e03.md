# 7.5.4.1 Voltage Reference and Resolutions

In the TM4C123GH6PM MCU system, the ADC uses internal signals Voltage Reference Positive (VREFP) and Voltage Reference Negative (VREFN) as references to produce a conversion value from the selected analog input. The VREFP is connected to the analog power supply VDDA, and VREFN is connected to the analog ground GNDA.

The range of the ADC conversion value is from 0x000 to 0xFFF. When working in single-ended-input mode, the 0x000 value corresponds to the voltage level on VREFN; the 0xFFF value corresponds to the voltage level on VREFP. This configuration results in a resolution that can be calculated using the following equation:

ADC Conversion Resolution = (VREFP-VREFN)/4096

While the analog input pads can handle voltages beyond this range, the analog input voltages must remain 0–VDDA for the single-ended-input mode, and –VDDA ~ VDDA for the differential-input mode.

# 7.5.4.2 Differential Input Mode

Besides the traditional single-ended input mode, the ADC module supports the differential-input mode for two analog input channels. To enable the ADC to work in the differential-input mode, software must set the Dn bit in the ADCSSCTLn register in a step's configuration nibble.

When a sequence step is configured for differential sampling, the input pair to sample must be configured in the ADCSSMUXn register. Differential pair 0 samples analog input channels 0 and 1; differential pair 1 samples analog input channels 2 and 3; and so on. Table 7.17 lists the relationship between each of the differential input pairs and related input channels. The ADC does not support other differential pairings such as analog input 0 with analog input 3.

The voltage sampled in differential mode is the difference between the odd and even channels since they are paired:

+   - Input Positive Voltage: VIN+ = VIN,EVEN (even channel)
+   - Input Negative Voltage: VIN- = VIN,ODD (odd channel)

The input differential voltage is then defined as VIND = VIN+ - VIN-; therefore:

+   - If VIND = 0, then the conversion result equals 0x800
+   - If VIND > 0, then the conversion result is greater than 0x800 (range is 0x800~0xFFF)
+   - If VIND < 0, then the conversion result is less than 0x800 (range is 0x000~0x800)

Table 7.17. Differential input pair channels.

| Differential Input Pair | Analog Input Channels |
|---|---|
| 0 | 0 and 1 |
| 1 | 2 and 3 |
| 2 | 4 and 5 |
| 3 | 6 and 7 |
| 4 | 8 and 9 |
| 5 | 10 and 11 |