

#ifndef SIMULATOR
  while ((!OSCXCN & 0x80)) ;
#endif

Thus the oscillator will be tested only when running on the actual board (without the SIMULATOR definition) and the test will be ignored when running in simulation mode.

## 1.8.2 Watchdog Timer (WDT)

The micro-controller has a programmable Watchdog Timer (WDT) which runs off the system clock. An overflow of the WDT forces the micro-controller into the reset state. Before the WDT overflows, using certain commands as explained in section 1.8.2.2 the application program must restart it so as the WDT starts counting again from zero.

WDT is useful in preventing the system from running out of control, especially in critical applications. If the system experiences a software or hardware malfunction which prevents the software from restarting the WDT, then the WDT will overflow and cause a controller reset. After a reset, the WDT is automatically enabled and starts running at the default maximum time interval which is 524 ms for a 2 MHz system clock or approximately 47ms in the case of a 22.1184 MHz clock.

The WDT consists of a 21-bit timer running from the programmed system clock. A WDT reset is generated when the period between specific writes to its control register exceeds the programmed limit as given in equations (1-1) and (1-2). The WDT may be enabled or disabled by software as explained in section 1.8.2.1 and in section 1.8.2.2. It may also be locked to prevent accidental disabling. Once locked, the WDT cannot be disabled until the next system reset. It may also be permanently disabled. The watchdog features are controlled by programming the Watchdog Timer Control Register (WDTCN), details of which are shown in Figure 1-4, which is taken from (Silicon Labs, 2003, p. 131).

| R/W | R/W | R/W | R/W | R/W | R/W | R/W | R/W | Reset Value |
|---|---|---|---|---|---|---|---|---|
| Bit7 | Bit6 | Bit5 | Bit4 | Bit3 | Bit2 | Bit1 | Bit0 | XXXXXX11 SFR Address: 0xFF |
| Bits7-0: WDT Control Writing 0xA5 both enables and reloads the WDT. Writing 0xDE followed within 4 system clocks by 0xAD disables the WDT. Writing 0xFF locks out the disable feature. Writing Status Bit (when Read) Reading the WDTCN [4] bit indicates the Watchdog Timer Status. 0: WDT is inactive 1: WDT is active | | | | | | | | |
| Bits2-0: Watchdog Timeout Interval Bits The WDTCN [2:0] bits set the Watchdog Timeout Interval. When writing these bits, WDTCN.7 must be set to 0. | | | | | | | | |

Figure 1-4 WDTCN: Watchdog Timer Control register

### 1.8.2.1 Disabling the WDT

This is usually disabled at the very beginning of the main program so as not to give time for the watchdog timer to overflow and reset the micro-controller. In certain cases, if there are a lot of initialisations being done in the Startup.a51 code (which is actually executed even before the main( ) function in the application program), the 'disable_watchdog' code would even need to be written directly in the Startup.a51 so as to be executed right at the beginning, immediately after a reset or switch-on. As seen in Figure 1-5 the interrupts are disabled immediately in the 'disable_watchdog' code so that nothing interferes with this process. The two write instructions to the WDTCN register should be made within 4 clock cycles of each other as suggested in (Silicon Labs, 2003, p. 130) and the interrupts are enabled before exiting the routine.

```
void DISABLE_Watchdog (void)
{
    EA = 0;
    WDTCN = 0xDE;
    WDTCN = 0xAD;
    EA = 1;
}
```

Figure 1-5 Routine used to disable the watchdog timer

### 1.8.2.2 Enabling and Setting WDT Interval

Bits 2-0 of WDTCN, treated as a 3-bit binary number, control the watchdog timeout interval (WDTI). The time interval is given by the following equation:

WDTI = 4^(3+WDTCN[2-0]) x T_SYSCLK (1-1)

where T_SYSCLK is the system clock period or the reciprocal of the system clock frequency SYSCLK. Hence we may also write the time interval equation as:

WDTI = (4^(3+WDTCN[2-0])) / SYSCLK (1-2)

For a 22.1184 MHz system clock, the interval range that can be programmed up to a maximum of 47.4 ms, with the lower three bits WDTCN[2-0] set to 111 binary (equivalent to 7 decimal) as shown in equation (1-3). When the watchdog timeout interval bits are written to the WDTCN register, the WDTCN.7 bit must be held at logic 0. The programmed interval may be read back by reading the WDTCN register. After a reset, WDTCN[2-0] reads 111b.

WDTI = (4^(3+7)) / SYSCLK = (4^10) / (22.1184 x 10^6) = 47.4 ms (1-3)

With this information, we can therefore write our routine to enable the watchdog timer, which is listed in Figure 1-6. Assuming that we are using a 22.1184MHz oscillator, then this initialisation routine would set the watchdog timer to overflow and thus causing a micro-controller reset every 47.4ms unless the watchdog timer itself is reset by ‘feeding’ the watchdog before overflowing.

```
// Enables the watchdog timer
//
void ENABLE_Watchdog (void)
{
	EA = 0;
	// set bit 7 to 0 in order to write count and
	// set WDTCN[2:0] to 11b giving a WDT timeout interval = (4^(3+7) x Tsysclock
	// This would give the maximum timeout interval.
	// At 22.1184 MHz, this would be equal to 47.4 ms
	WDTCN = 0x07; // set the timeout interval bits
	WDTCN = 0xA5; // enable WDT
	EA = 1;
}
```

Figure 1-6 Routine to Enable the watchdog timer, with a 47.4ms interval

The watchdog timer would have to be reset to start counting up again from 0, before giving it a chance to overflow. This is done by means of the ‘FeedWDT’ task shown in Figure 1-7 running under the PaulOS RTOS, which is a periodic function, executing every 40ms (which is less than the 47.4ms WDT interval). The PaulOS RTOS would be fully explained in chapter 2, but the commands and functions are the same as in the earlier book (Debono, 2013a).

```
/*
Task 'FeedWDT'
- created as Task 0 to give it highest priority when RTOS sorts the 'ready' tasks
- as explained in section 2.3.3
- Periodicity must be less than 47.4 ms as calculated above in the
- ENABLE_Watchdog function to avoid WDT reset
*/
void FeedWDT_Task(void)
{
    OS_PERIODIC_A(0,0,40);    /* Execute every 40 ms */
    while(1)                  // endless loop
    {
        WDTCN = 0xA5;         // reloads WDT
        OS_WAITP();           // wait for the periodic interval
    }
}
```

Figure 1-7 RTOS task used to 'feed' the watchdog every 40ms

![](img/916e12cdc2251a7cd262f5f07fa7bd16_31_0.png)

Click on the ad to read more

In order to give it preferential treatment, this task is allocated a task number of 0 and the priority sorting is enabled in the OS_RTOS_GO(1) command as shown in the partial listing shown in Figure 1-8. Thus if there are other tasks ready to execute, Task 0 would be selected instead of the normal first in-first out selection if no priority sorting was implemented.

```
void main (void) {
    DISABLE_Watchdog();
    SYSCLK_Init();
    SetUpUART(0, 115200, 1); /* Set up UART 0, at 115200 baud using Timer 1 */
    PORT_Init();

    OS_INIT_RTOS(0); /* initialise RTOS, variables and stack */
    OS_CREATE_TASK(0, FeedWDT_Task); /* CREATE task0, 0 being the highest priority */
    OS_CREATE_TASK(1, Blink_Task);
    OS_CREATE_TASK(2, Clock_Task);

    ENABLE_Watchdog();
    OS_RTOS_GO(1); /* Start multitasking, with priority sorting */
    while (1)
    {
    ...
    ...
    ... }
}
```

Figure 1-8 Part of the main program showing priority allocation for the watchdog feeder task

In the example above, if the periodicity of Task 0 is set to be greater than 47.4ms, then the WDT would overflow and cause a system reset, since WDT would not be restarted in time to count from zero before overflowing.

## 1.8.3 Crossbar Decoder (XBR0, XBR1 and XBR2)

The user controls which digital functions are assigned to any IC pins which can then be accessed by the user. This flexibility is limited only by the number of pins available on the IC. The Port pins on Port 1 can be used as Analogue Inputs to ADC1. The Priority Crossbar Decoder, or “Crossbar”, allocates and assigns Port pins on Port 0 through Port 3 to the digital peripherals (UARTs, SMBus, PCA, Timers, etc.) on the device using a priority order. The Port pins are allocated in order starting with P0.0 and continue through P3.7 if necessary. The (Silicon Labs, 2003b) manual is used as a reference for this section and all the figures and tables from section 1.8.3 to section 1.8.7 are taken from it. The digital peripherals shown in Figure 1-9 are assigned Port pins in a priority order which is listed in Table 1-4, with UART0 having the highest priority and CNVSTR having the lowest priority.

