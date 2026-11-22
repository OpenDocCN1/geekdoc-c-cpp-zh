
(16-bit) modes of 16/32-bit timers and for half-width (32-bit) modes of 32/64-bit timers. To handle full-width (64-bit) modes of 32/64-bit timers, use TimerLoadSet64(), TimerMatchSet64() and TimerValueGet64() for full-width (64-bit) modes of 32/64-bit timers.

## 9.2.9.3 The API Functions Used for GPTM Module Interrupt Handling

The following API functions are included in this group:

- 1. TimerIntRegister() and TimerIntUnregister() — Register and unregister the timer interrupt handler.
- 2. TimerIntEnable() and TimerIntDisable() — Enable and disable the timer interrupt source.
- 3. TimerIntStatus() — Get the current timer interrupt status.
- 4. TimerIntClear() — Clear the responded interrupt source.

Because of the similarity, we only discuss the TimerIntRegister() and TimerIntEnable() API functions in this section.

Table 9.11 shows these API functions and their parameters as well as available values for those parameters.

When using these API functions to register the interrupt handler and enable interrupt sources for any timer, the operational sequence should be as follows:

- 1. Use TimerIntRegister() function to register a desired and related interrupt handler for the selected interrupt source.
- 2. Use TimerIntEnable() to enable the selected interrupt source.
- 3. Use TimerIntStatus() to check the current interrupt status if it is required. Usually, this step is optional and not necessary.
- 4. After the interrupt is generated and processed, the TimerIntClear() must be called to clear the processed interrupt to enable this interrupt to be occurred in the future.

The ui32IntFlags parameter used in the TimerIntEnable() and TimerIntClear() API functions has the same definition, which can be ORed of a sequence of macros defined for each different interrupt source used in the timer modules.

## Table 9.11. The GPTM module interrupt handling API functions.

| API Function | Parameter | Description |
| :--- | :--- | :--- |
| void TimerIntRegister( uint32_t ui32Base, void (*pfnHandler)(void) ) | ui32Base is the base address of the timer module. | Register the handler to be called when a timer interrupt occurs. In addition, this function enables the global interrupt in the interrupt controller; specific interrupt sources must be enabled using TimerIntEnable(). It is the interrupt handler's responsibility to clear the interrupt source via TimerIntClear(). |
| void TimerIntEnable( uint32_t ui32Base, uint32_t ui32IntFlags ) | ui32Base is the base address of the timer module. ui32IntFlags is the bit mask of the interrupt sources to be enabled. | Enable the indicated interrupt sources. Only the sources in the ui32IntFlags parameter can be enabled; other sources in the controller are unaffected. Individual interrupt sources and vector addresses can be found in the device data sheet. Example of the following combination: TIMER_TIMA_DMA, TIMER_TIMB_DMA completes. TIMER_TIMA_EVENT, TIMER_TIMB event complete. TIMER_CAPA_EVENT, Capture B event interrupt. TIMER_CAPB_MATCH, Capture B match interrupt. TIMER_TIMA_TIMEOUT, Timer A match interrupt. RTC_RTC_MATCH, RTC interrupt match. TIMER_CAPA_EVENT, Capture A event interrupt. TIMER_CAPA_MATCH, Capture A match interrupt. |
| uint32_t TimerIntStatus( uint32_t ui32Base, bool bMasked ) | ui32Base is the base address of the timer module. bMasked is false if the raw interrupt status is required and true if the masked interrupt status is required. | Return the interrupt status for the timer module. Either the raw interrupt status or the status of interrupts that are allowed to reflect to the processor can be returned. The value returned is the logical OR of values described in TimerIntEnable() is returned. |
| void TimerIntClear( uint32_t ui32Base, uint32_t ui32IntFlags ) | ui32Base is the base address of the timer module. ui32IntFlags is a bit mask of the interrupt sources to be cleared. | The specified timer interrupt sources are cleared, so that they no longer assert. This function must be called in the interrupt handler to keep the interrupt from being triggered again immediately upon exit. The ui32IntFlags parameter has the same definition as the ui32IntFlags parameter to TimerIntEnable(). |

## 9.2.9.4 An Implementation of Using Timer API Functions to Measure PWM Pulses

In this section we try to use some API functions discussed above to measure the width of a PWM pulse. The principle of pulse width measurement is to generate two interrupts for both rising and falling edge capture events. Each event captures a timer value, and the difference between two timer values is the width of the PWM pulse.

As we discussed in the previous sections, the resolution and the range of the PWM width are determined by the frequency of the clock source and the length of the counter used. For example, when a 24-bit timer with a 16 MHz clock source, the resolution is 62.5 ns and the range is about 1 second.

As we know, for the rising-edge detection, the input signal must be High for at least two system clock periods following the rising edge. Similarly, for the falling edge detection, the input signal must be Low for at least two system clock periods following the falling edge. Therefore, the maximum input frequency for edge detection is 1/4 of the system frequency. For a 16 MHz clock source, the maximized input frequency should be 4 MHz.

If we need to consider the time period spent for interrupt handler to record the current timer count for either the rising or the falling edge, the maximized input frequency should be further lower than 4 MHz. Give some reservations, the maximized input frequency should be about 2~3 MHz.

In this project, we use a 24-bit timer, Timer3A with T3CCP0 (PE2) pin to get the input PWM signal and to detect both rising and falling edges for this signal to get the pulse width. The clock source we used is 16 MHz.

Two files are included in this project, the header file, SDWPMPulse.h, and the main program file, SDWPMPulse.c.

The codes for the header file are shown in Figure 9.18.

Some project-used macros and variables are declared in this header file. All of these macros can be found from the related system header files. To save compiling time and space, we moved those macros into this header file. The interrupt handler, TIMER3A_Handler(), is declared in line 18; three global unsigned integer variables, period, edgeCount, and count, as well as one global Boolean variable intFlag, are also declared in this file.

The complete C source codes for this project are shown in Figure 9.19.

All of these codes are straightforward and easy to be understood. Some important coding lines are emphasized here:

- • Because we want to use a 16 MHz clock source as our timer input clock, we must clearly indicate this with the codes and macros shown in lines 8 and 9.

```
 // SDWPMPulse.h - Header File for PWM Pulse Measurement (Timer3A - T3CCP0)
 //-----------------------------------------------------------------------------

 #include <stdint.h>
 #include <stdbool.h>
 #include "inc/hw_memmap.h"
 #include "inc/hw_ints.h"
 #include "inc/hw_timer.h"
 #include "driverlib/sysctl.h"
 #include "driverlib/interrupt.h"
 #include "driverlib/timer.h"

 #define SYSCTL_RCC_XTAL_16MHZ 0x00000540 // 16 MHz
 #define SYSCTL_RCC_PWRDN 0x00002000 // PLL Power Down
 #define SYSCTL_RCC_BYPASS 0x00000800 // PLL Bypass
 #define SYSCTL_SYSDIV_1 0x07800000 // Processor clock is oscpll /1
 #define GPIO_PE2_T3CCP0 0x00010007 // PE2 pin for T3CCP0 pin
 #define TIMERA 51 // Timer 3A

 void TIMER3A_Handler(void);

 uint32_t period, edgeCount, count = 0;
 bool intFlag = true;
```

Figure 9.18. The codes for the header file SDWPMPulse.h.

- * We did not clearly disable the Timer3A before we configure it since all timers are disabled after a system reset. Thus we did not include that step in this program.
- * The API function TimerIntRegister() is a very important function and step to set up and connect the Timer3A interrupt sources with its interrupt handler TIMER3A_Handler(). This function should be called before the TimerIntEnable() and TimerEnable() functions to make it effect. The third argument of the TimerIntRegister(), which is the name of the interrupt handler, must be identical to the handler used in this program. Also, this handler must be declared first in the header file or at the beginning of this file before it can be used.
- * Inside this interrupt handler, the API function TimerIntClear() must be called first to clear the current responded interrupt to enable this interrupt source to be generated in the future.
- * An infinite while() loop is necessary to enable us to check the measured pulse from the variable Period[] via the Call Stack + Locals window. A break point should be set on this line 26 to enable us to do this checking.

An oscilloscope with a standard 1-kHz-5-V square waveform output signal is used for this project and the measured pulse result is Period[0] = 0x001F43, which is 0.500 ms.

## 9.3 WATCHDOG TIMERS

Like a general timer module, the core of the watchdog timer module is a 32-bit count-down counter. The purpose of using the watchdog timer is to prevent the processor from hanging by generating some kind of interrupts or reset functions to warn and restart the MCU to resume its operation from some possible errors caused by software or external peripheral mis-operations.
