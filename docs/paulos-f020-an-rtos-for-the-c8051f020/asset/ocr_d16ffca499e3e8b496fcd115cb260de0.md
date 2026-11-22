In order to give it preferential treatment, this task is allocated a task number of 0 and the priority sorting is enabled in the OS_RTOS_GO(1) command as shown in the partial listing shown in Figure 1-8. Thus if there are other tasks ready to execute, Task 0 would be selected instead of the normal first in-first out selection if no priority sorting was implemented.

```
void main (void) {
    DISABLE_Watchdog();
    SYSCLK_Init();
    SetUpUART(0); 115200, 1); /* Set up UART 0, at 115200 baud using Timer 1 */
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

# Figure 1-8 Part of the main program showing priority allocation for the watchdog feeder task

In the example above, if the periodicity of Task 0 is set to be greater than 47.4ms, then the WDT would overflow and cause a system reset, since WDT would not be restarted in time to count from zero before overflowing.

# 1.8.3 Crossbar Decoder (XBR0, XBR1 and XBR2)

The user controls which digital functions are assigned to any IC pins' which can then be accessed by the user. This flexibility is limited only by the number of pins available on the IC. The Port pins on Port 1 can be used as Analogue Inputs to ADC1. The Priority Crossbar Decoder, or “Crossbar”, allocates and assigns Port pins on Port 0 through Port 3 to the digital peripherals (UARTs, SMBus, PCA, Timers, etc.) on the device using a priority order. The Port pins are allocated in order starting with P0.0 and continue through P3.7 if necessary. The (Silicon Labs, 2003b) manual is used as a reference for this section and all the figures and tables from section 1.8.3 to section 1.8.7 are taken from it. The digital peripherals shown in Figure 1-9 are assigned Port pins in a priority order which is listed in Table 1-4, with UART0 having the highest priority and CNVSTR having the lowest priority.