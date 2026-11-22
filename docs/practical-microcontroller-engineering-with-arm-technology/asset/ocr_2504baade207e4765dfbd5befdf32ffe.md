+   2. A user-defined function `Delay()` is declared here, and it is used to delay some period of time during the project runs.

+   3. Three local variables, `psensor`, `pmeter`, and `pTemp`, are declared in the beginning of the `main()` program. These variables are used to receive and hold the ADC conversion results for three peripherals, potentiometer, photosensor, and temperature sensor, in line 10.

+   4. In line 12, four GPIO Ports, Ports B, C, E and F, are enabled with the individual clocks. Ports B, C, and F are used to drive related output devices to display the conversion results. Port B drives four LEDs, PB3~PB0, on the EduBASE Trainer, and Port C to drives a speaker, and Port F drives a three-color LED via PF3~PF1. Port E is used to interface to the ADC0 module to provide input paths or channels for ADCO.

+   5. The clock is enabled to drive the ADC module 0 (ADCO) via RCGCADC register in line 14. Recall in Section 7.5.3.3.1, that the bit-0 (R0) in this register is used to control the ADCO. A 1 in this bit enables the ADCO.

+   6. The codes in lines 15~17 are used to configure the GPIO Port E and related pins to work as an alternate function, the ADC function. These configurations include enabling PEs~PE4 to work as analog input pins and disabling the analog isolation circuit for these pins.

+   7. The codes in lines 18~23 are used to configure three GPIO Ports, B, C, and F, to enable them to work as output ports and pins to drive related LEDs and a speaker installed in the EduBASE Trainer and the TM4C123GXL EVB, respectively.

+   8. In line 25, the default trigger source, processor, is selected for the ADCO module. Recall in Section 7.5.3.3.2 that the nibble EM1 (bits 7~4) in the GPIOADCTL register is used to select the trigger source for the sample sequencer 1 (SS1). The default value is 0x0 and the related trigger source is the processor.

+   9. The codes in lines 27~31 are used to configure the ADCO sample sequencer 1 (SS1). First the SS1 is disabled by reseting ASEN1 bit in the ADCACTSS register. Recall in Section 7.5.3.2.3 that the bit ASEN1 (bit 1) in this register is used to enable (set) or disable (clear) the sample sequencer 1. The macro ADC_ACTSS_ASEN1 is defined as 0x2 in the system header file `tm4c123gh6pm.h`. An inverse operator ~ is used to invert this value to 0x0.

+   10. Then the macro ADC_EMUX_EM1_PROCESSOR (0x0) is assigned to the ADCEMUX register to select the default trigger source (processor) for the SS1 in line 28. Recall in Section 7.5.3.3.1 that the nibble EM1 (bits 7~4) in this register is used to select the trigger event for the sample sequencer 1 (SS1).

+   11. In line 29, the ADCSSMUX1 register is configured to enable the SS1 to collect the first sample from AIN1 (PE2), the second sample from AIN2 (PE1), and the third sample from AIN8 (PE5) channels (pins) by assigning three nibbles 0x0821 to this register. Recall in Section 7.5.3.2.1, three nibbles MUX2 ~ MUX0 are used to determine the input sources for three related samples. For each sample, we have 0001 (1) -> AIN1, 0010 (2) -> AIN2, 1000 (8) -> AIN8. Therefore 0x0821 represents four nibbles with values 0000, 1000, 0010, and 0001. These nibbles are mapped to select none for the 4th sample (0000), AIN8 for the 3rd sample (1000), AIN2 for the 2nd sample (0010), and AIN1 for the 1st sample (0001).

+   12. The ADCSSCTL1 register is configured to enable SS1 to stop at the 3rd sample with a raw interrupt generated in line 30. Recall in Section 7.5.3.2.2 that the lower 16-bit on this register is divided into four nibbles, and each nibble defined the control functions for each sample since only four samples can be collected by the SS1. Each nibble has four bits, TSn, IEn, ENDn, and Dn, and each bit can be used to control one function for the related sample. When the third nibble TS3-IE3-END3-D3 equals 0110 (6), which means that the 3rd