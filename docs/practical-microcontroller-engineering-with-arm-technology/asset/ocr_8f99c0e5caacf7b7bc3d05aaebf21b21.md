One very important point is that each GPIO module performs its works based on an independent clock source, which is a timing base to make each GPIO works properly. In order to make GPIO to work, the related registers in the GPIO module must be initialized or programmed. The prerequisite for programming any GPIO module is that each GPIO module clock must be enabled before the registers can be programmed. There must be a delay of three system clocks after the GPIO module clock is enabled before any GPIO registers are accessed.

Before we can continue to discuss the GPIO programming process, let's first take a look at the system clock and GPIO module clock.

# 2.6.3.1 The System Clock

As we know, the clock is a timing base and it provides an operational timing standard or criterion to enable computers to perform their jobs step by step based on each clock cycle. Similarly, in order to enable microcontrollers to execute their instructions in a definite sequence, a clock source is definitely needed. Without a clock source, no any microcontroller or computer can run their instructions properly.

In TM4C123GH6PM MCU, four different clock sources are provided (Figure 2.16):

+   * Precision Internal Oscillator (PIOSC): 16MHz.
+   * Main Oscillator (MOSC): It can use an external clock source or an external crystal.
+   * Low-Frequency Internal Oscillator (LF IOSC): An on-chip internal 30-kHz Oscillator used for Deep-Sleep power-saving modes.
+   * Hibernate RTC Oscillator (RTCOSC) Clock Source: It can be configured to be the 32.768-kHz external oscillator source from the Hibernation (HIB) module or the HIB Low-Frequency clock source (HIB LF IOSC), which is intended to provide the system with a real-time clock source.

The ARM® Cortex®-M4 Core or processor can be driven by:

+   1. Any clock source shown above. The CPU can also use a 4-MHz clock that is the internal 16-MHz oscillator divided-by-4 (Figure 2.16).
+   2. Phase-Locked Loop (PLL) clock generator.

![](bbox=[0.1, 0.63, 0.85, 0.92])

Figure 2.16. Four clock sources and system clock.