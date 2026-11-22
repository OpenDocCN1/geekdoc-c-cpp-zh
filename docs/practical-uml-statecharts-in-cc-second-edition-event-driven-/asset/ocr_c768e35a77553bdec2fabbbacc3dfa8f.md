```
Listing 9.5 BSP for the DPP application with the "vanilla" kernel on bare metal Cortex-M3 (file <qp>\<qp>\examples\cortex-m3\vanilla\iar \pp-ev-lm3s811\bsp.c)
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
```