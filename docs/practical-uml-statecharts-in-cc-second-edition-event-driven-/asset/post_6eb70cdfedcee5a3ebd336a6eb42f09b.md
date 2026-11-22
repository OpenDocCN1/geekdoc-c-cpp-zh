
Listing 9.5 BSP for the DPP application with the "vanilla" kernel on bare metal Cortex-M3 (file <qp>\<qp>\examples\cortex-m3\vanilla\iar\pp-ev-lm3s811\bsp.c)
```c
#include "qp_port.h"
#include "dpp.h"
#include "bsp.h"

(1) #include "hw_ints.h" /* other Luminary Micro driver library include files */
   ...
   /* Local-scope objects -----------------------------------------------*/
   static uint32_t l_delay = 0UL; /* limit for the loop counter in busyDelay() */
   ...
   ...
   ...
(2) void ISR_SysTick(void) {
       QF_tick(); /* process all armed time events */
       /* add any application-specific clock-tick processing, as needed */
   }
   ...
   ...
   void BSP_init(int argc, char *argv[]) {
       (void)argc; /* unused: avoid the compiler warning */
       (void)argv; /* unused: avoid the compiler warning */
       ...
       /* Set the clocking to run at 20MHz from the PLL. */
(3)    SysCtlClockSet((SYSCTL_SYSDIV_10 | SYSCTL_USE_PLL |
                       SYSCTL_OSC_MAIN | SYSCTL_XTAL_6MHZ));
       ...
       /* Enable the peripherals used by the application. */
(4)    SysCtlPeripheralEnable(SYSCTL_PERIPH_GPIOA);
       SysCtlPeripheralEnable(SYSCTL_PERIPH_GPIOC);
       ...
       /* Configure the LED, push button, and UART GPIO pins as required. */
(5)    GPIODirModeSet(GPIO_PORT_BASE, GPIO_PIN_0 | GPIO_PIN_1,
                       GPIO_DIR_MODE_IN);
       GPIODirModeSet(GPIO_PORT_BASE, PUSH_BUTTON, GPIO_DIR_MODE_IN);
       GPIODirModeSet(GPIO_PORT_BASE, USER_LED, GPIO_DIR_MODE_OUT);
       GPIOPinWrite(GPIO_PORT_BASE, USER_LED, 0);
       ...
       /* Initialize the OSRAM OLED display. */
(6)    OSRAMInit();
(7)    OSRAMstringDraw("Dining Philos", 0, 0);
(8)    OSRAMstringDraw("0, 1, 2, 3, 4, 0, 1");
       ...
       /* BSP_displayPhilStat() */
       void BSP_displayPhilStat(uint8_t n, char const *stat) {
           char str[2];
           str[0] = stat[0];
           str[1] = '\0';
           OSRAMstringDraw(str, (3*6+n + 6), 1);
       }
/*********************************************************************
* void BSP_busyDelay(void) {
    uint32_t volatile i = l_delay;
    while (i-- > 0UL) {    /* busy-wait loop */
    }
}
/*********************************************************************
* void QF_onStartup(void) {
    /* Set up and enable the SysTick timer. It will be used as a reference
     * for delay loops in the interrupt handlers. The SysTick timer period
     * will be set up for BSP_TICKS_PER_SEC.
     */
SysTickPeriodSet(SysCtlClockGet() / BSP_TICKS_PER_SEC);
SysTickEnable();
IntPrioritySet(FAULT_SYSTICK, 0xC0);    /* set the priority of SysTick */
SysTickIntEnable();    /* Enable the SysTick interrupts */
QF_INT_UNLOCK(dummy);    /* set the interrupt flag in PRIMASK */
}
/*********************************************************************
* void QF_onCleanup(void) {
*/
void QF_onIdle(void) {    /* entered with interrupts LOCKED, see NOTE001 */
    /* toggle the User LED on and then off, see NOTE002 */
    GPIOPinWrite(GPIO_PORTG_BASE, USER_LED, USER_LED);    /* User LED on */
    GPIOPinWrite(GPIO_PORTG_BASE, USER_LED, 0);    /* User LED off */
}
#ifdef NDEBUG
    /* Put the CPU and peripherals to the low-power mode.
     * you might need to customize the clock management for your application,
     * see the datasheet for your particular Cortex-M3 MCU.
     */
#endif /* NDEBUG */
QF_INT_UNLOCK(dummy);    /* always unlock the interrupts */
}
/*********************************************************************
* void Q_onAssert(char const Q_ROM * const Q_ROM_VAR file, int line) {
    (void)file;    /* avoid compiler warning */
    (void)line;    /* avoid compiler warning */
    QF_INT_LOCK(dummy);    /* make sure that all interrupts are disabled */
    for (;;) {    /* NOTE: replace the loop with reset for the final version */
    }
/* error routine that is called if the Luminary library encounters an error */
void error_(char *pcFilename, unsigned long uline) {
    Q_onAssert(pcFilename, uline);
}
}
```

- (1) The BSP for Cortex-M3 relies on the driver library provided by Luminary Micro with the EV-LM3S811 board.

- (2) As described in Section 8.2.3 in Chapter 8, ISRs in Cortex-M3 are just regular C functions. The system clock tick is implemented with the Cortex-M3 SysTick interrupt, specifically designed for that purpose. Note that the Cortex-M3 enters ISRs with interrupts unlocked, so there is no need to unlock interrupts before calling QF services, such as QF_tick().

- (3-5) The board initialization includes enabling all peripherals used in the DPP application.

- (6-8) The graphic OLED display driver is initialized and the screen is prepared for the DPP application.

- (9) The output of the philosopher status is implemented as drawing a single letter on the screen (see Figure 9.6). Note that the output occurs only from the context of the Table active object.

- (10) Upon startup, the hardware system clock tick rate is set.

- (11) The system clock tick hardware is enabled.

- (12) The Cortex-M3 performs prioritization of all interrupts in hardware, and it is highly recommended to explicitly set the priority of every interrupt used by the application. The Cortex-M3 represents an ISR priority in the three most significant bits of a byte, whereas 0xE0 is the lowest and 0x00 is the highest hardware priority. Priority 0xC0 corresponds to the second-lowest priority in the system.

- (13) The system clock tick interrupt is enabled in hardware.

- (14) The interrupts are enabled.

- (15) The DPP application running on the EV-LM3S811 board operates on “bare metal” and has no operating system to return to. The cleanup callback is not used in this case.

- (16-18) In Section 8.2.4, I have already discussed idle processing for the “vanilla” kernel running on Cortex-M3.

- (19) The assertion handler enters a forever loop in the DPP application. You need to replace this loop with the fail-safe shutdown, followed perhaps by a reset in the production version of your application.

- (20) The function __error__() is used inside the Luminary Micro driver library. This function has the same purpose and signature as Q_onAssert().

## 9.3.3 µC/OS-II

The code for the DPP port to 80x86 with the µC/OS-II RTOS is located in the directory <cpp>\qpc\examples\80x86\ucos2\tcpp101\l\dpp\. The directory contains the make.bat batch file to build the application. You can execute the DPP application by double-clicking the executables in the dbg\, rel\, or spy\ subdirectories. Figure 9.7 shows the output generated by the DPP executable.

![](img/7492738fd56bd2632c3f3134e0cf0873_502_0.png)

Figure 9.7: DPP test application running in a DOS console on top of µC/OS-II v2.86.

As shown in Listing 9.6, in case of µC/OS-II, you need to modify the main.c source file to supply the private stacks for the active object tasks. This is one of the big-ticket items in terms of RAM usage required by a traditional preemptive kernel. You also need to create a dedicated µC/OS-II task to start the interrupts, as described in the Micro-C/OS-II book [Labrosse 02]. Listing 9.7 shows the customization of the µC/OS-II hooks (callbacks) to call the QF clock tick processing.

Listing 9.6 main() function for the DPP application with the µC/OS-II RTOS on DOS (file \qp\qp\examples\80x86\ucos2\tcpp101\l\dpp\main.c)
```c
#include "qp_port.h"
#include "dpp.h"
#include "bsp.h"
/* --------------------------------------------------------------- */
/* Local-scope objects ------------------------------------------- */
(1) static OS_STK i_philoStk[N_PHILO] [256]; /* stacks for the Philosophers */
(2) static OS_STK i_tableStk[256]; /* stack for the Table */
(3) static OS_STK i_ucosTaskStk[256]; /* stack for the ucosTask */
/* --------------------------------------------------------------- */
int main(int argc, char *argv[]) {
    ...
    for (n = 0; n < N_PHILO; ++n) {
(4)     QActive_start(AO_Philo[n],
        i_philoQueueSto[n], Q_DIM(i_philoQueueSto[n]),
        i_philoStk[n], sizeof(i_philoStk[n]), QEvent *)0);
    }
(5)     QActive_start(AO_Table, (uint8_t) (N_PHILO + 1),
        i_tableQueueSto, Q_DIM(i_tableQueueSto),
        i_tableStk, sizeof(i_tableStk), QEvent *)0);
    /* create a uC/OS-II task to start interrupts and poll the keyboard */
(6)     OSTaskCreate(ucosTask,
        (void *)0,
        &i_ucosTaskStk[Q_DIM(i_ucosTaskStk) - 1], /* pdata */
        0); /* the highest uC/OS-II priority */
    QF_run(); /* run the QF application */
    return 0;
}
```

- (1-3) You need to statically allocate the private stacks for all µC/OS-II tasks that you use in the application. Here, I have oversized all stacks to 256 of 16-bit stack entries (see definition of OS_STK in the µC/OS-II port file os_cpu.h). However, µC/OS-II allows each stack to have a different size.

- (4-5) The stack storage is passed to the active objects through the stkSto and stkSize parameters of the QActive_start() function.

- (6) I also create additional "raw" µC/OS-II task ucosTask() that starts all interrupts and polls the keyboard to find out when to terminate the application. The body of the ucosTask() function is shown in Listing 9.7.
