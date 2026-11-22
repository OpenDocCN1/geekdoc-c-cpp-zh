therefore a longer measured period, you can initialize the Timer2A TAPR register by assigning 0xFF to that register just under the loading the start value to the Timer2A TAILR register.

This implementation includes the following components and methods:

+   * The hardware connection is to connect PB0 to a function generator via J10 connector in the EduBASE Trainer since the T2CCP0 pin (for Timer2A CCP) uses PB0 pin as the input for the edge signal to be detected.
+   * Use Timer2A to capture rising edges for a periodic input signal coming from a function generator or an oscilloscope since most modern oscilloscopes have a standard built-in testing signal. Usually this testing signal is a 1 kHz (1-ms period) square waveform.
+   * The Timer2A works in the 16-bit capture mode and generates a captured rising edge interrupt when a rising edge is detected.
+   * When a rising edge is detected, a Timer2A edge-capture interrupt is generated. Inside the interrupt handler, the period can be calculated by two different count values: One is the current count value and the other is the previous count value stored in a user-defined variable. Also, the PF2 pin connected to the blue LED is toggled to indicate that an edge has been detected.
+   * When the period is obtained, a global Boolean flag can be reset to false to release the infinite while( ) loop in the main program to enable user to check the period measurement result.

In order to use exactly 16 MHz system clock, we used a header file DRAPeriodInt.h to define some system clock definition parameters, which is shown in Figure 9.13. These parameters are ORed together to make sure that the system clock used for all Timers is 16 MHz.

Figure 9.14 shows the detailed codes for this project named DRAPeriodInt. One point to be noted is that the codes in lines 14 and 29 are reserved. The code in line 14 can be used to replace the code in line 13 to make the line shorter, and the code in line 29 is used to configure the Timer2A to work as a 24-bit counter in the future.

As the project timer runs, a function generator or an oscilloscope can be connected to the T2CCP0 (PB0) pin as the input for the edge signal to be detected. As soon as the green LED is on, 32 periods have been detected and collected in the user-defined variable Period[]. To check this value, a break point can be set in line 38 by the Call Stack + Locals window.

For this example, we used an oscilloscope that outputs a standard 1 kHz square waveform as the input signal and connect to PB0. The measured result stored in the Period[] is 0x3E7F, which is equivalent to a decimal value of 15999 (15999 x 62.5 ns) = 0.999 ms ≈ 1 ms.

```
1 /////////////////////////////////////////////////////////////////
2 // DRAPeriodInt.h - Header File for DRAPeriodInt.c.
3 /////////////////////////////////////////////////////////////////
4
5 #define SYSCTL_RCC_XTAL_16MHZ 0x00000540 // 16 MHz
6 #define SYSCTL_RCC_PWRDN 0x00002000 // PLL Power Down
7 #define SYSCTL_RCC_BYPASS 0x00000800 // PLL Bypass
8 #define SYSCTL_SYSDIV_1 0x07800000 // Processor clock is osc/pll/1
```

Figure 9.13. The header file for the project DRAPeriodInt.