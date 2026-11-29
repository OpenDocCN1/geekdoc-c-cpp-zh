```
LED_Off(0u);                                       (13)

while (DEF_ON) {                                   (14)
    for (i = 7u; i <= 12u; i++) {
        LED_On(i);
        OSTimeDlyHMSM(0u, 0u, 0u, 100u,
                     OS_OPT_TIME_HMSM_STRICT,
                     &err);
        LED_Off(i);
    }

    for (i = 11u; i >= 7u; i--) {
        LED_On(i);
        OSTimeDlyHMSM(0u, 0u, 0u, 100u,
                     OS_OPT_TIME_HMSM_STRICT,
                     &err);
        LED_Off(i);
    }
}

Listing 8-1 AppTaskStart()
```

18-1(1) AppTaskStart() starts by calling BSP_Init() (see BSP-C) to initialize peripherals used on the YRDKRX62N. BSP stands for “Board Support Package” and, it is a collection of functions that are provided to interface to common peripherals such as LEDs, ADCs, DACs, UARTs and more. In other words, BSP functions make it easy to use these peripherals.

BSP_Init() then calls LED_Init() which initializes the I/O ports that are driving the LEDs on the evaluation board. Once the I/Os are initialized, LED_Init() turns off all the LEDs.

18-1(2) CPU_Init() is called to initialize the CPU services provided by the µC/CPU module.

18-1(3) OS_CPU_TickInit() which is found in BSP_TICK_C.c is called to setup the µC/OS-III tick interrupt. The tick interrupt uses CMT0.

18-1(4) OSStatTaskCPUUsageInit() is called to determine the “capacity” of the CPU. µC/OS-III runs “only” its internal tasks for 1/10 of a second and determines the maximum amount of time the idle task loops. The number