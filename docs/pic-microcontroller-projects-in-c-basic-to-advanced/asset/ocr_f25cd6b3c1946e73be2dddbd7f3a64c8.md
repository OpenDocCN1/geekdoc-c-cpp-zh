Substituting the values into the equation, and assuming a prescaler of 4, an oscillator frequency of 8 MHz (Tosc = 0.125 µs), the PWM period of 50 µs, and duty cycle (ON time) of 25 µs, we get

PR2 = \frac{50 \times 10^{-6}}{4 \times 4 \times 0.125 \times 10^{-6}} - 1

Which gives PR2 = 24.

The 10-bit value to be loaded into PWM registers is given by (Chapter 2):

CCPR1L : CCP1CON(5 : 4) = \frac{\text{PWM duty cycle}}{\text{TMR2PS} * T_{osc}}

Where the upper 8 bits will be loaded into register CCPR1L, and the two LSB bits will be loaded into bits 4 and 5 of CCP1CON.

or

CCPR1L : CCP1CON(5 : 4) = \frac{25 \times 10^{-6}}{4 \times 0.125 \times 10^{-6}} = 50

This number in 12-bit binary is "00001100 10". Therefore, the value to be loaded into bits 4 and 5 of CCP1CON are the two LSB bits, that is, "10". Bits 2 and 3 of CCP1CON must be set to HIGH for PWM operation, and bits 6 and 7 are not used. Therefore, CCP1CON must be set to ("X" is do not care):

XX101100 i.e. hexadecimal 0x2C

The number to be loaded into CCPR1L is the upper 8 bits, that is, "00001100", that is, hexadecimal 0x0C.

![](bbox=[0.2, 0.68, 0.8, 0.88])

Figure 6.44: Generated Waveform.