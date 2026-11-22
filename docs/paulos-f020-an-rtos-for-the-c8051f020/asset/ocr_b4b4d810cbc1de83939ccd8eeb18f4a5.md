# 3.2 Master

The UART0 initialisation routine for the Master board is listed in Figure 3-3

```
/***********************************************************************/
/* Initialise the F020 8051 UART for multi-processor comms operations */
/* For the MASTER, it will not run under interrupt control */
/* void mpUART0_Master_Init (unsigned long baudrate) */
/* */
/* ES0 = 0; // Disable Serial Interrupt */
/* */
/* For baud rates 1200 to 460800 use Timer 1 as the baud rate generator */
/* We use the 22.1184 MHz Crystal */
/* */
/* Setup serial port control register SCON0 = 0xDA, not under interrupt control */
/* Mode 3: 9-bit UART, using timer 1 */
/* SM0=1, SM1=0, SM2=0, REN = 1, TB8 = 1, RB8 = 0, TI0 = 1, RI0 = 0 */
/* 1 1 0 1 1 0 1 0 = DA hex */
/* */
/* A very fast baud rate might create problems when receiving data from the slaves, */
/* if we are using the diodes at the TXD pins of the slaves. */
/* Depends on diode quality. Length of cable also becomes critical. */
/* */
/* For the MASTER program, TB80 will be set to 1 when sending an address, */
/* and set to 0 when sending data. */
/* */
/* SCON0 = 0xDA; // SCON0: mode 1, 9-bit UART, see above */
/* TMOD &= 0x0F; // TMOD: timer 1, mode 2, 8-bit reload */
/* TMOD |= 0x20; // set Timer1 reload value for baud rate */
/* TH1 = -(SYSTEMCLK/baudrate/16UL); // start Timer1 */
/* TL1 = TH1; */
/* TR1 = 1; // Timer1 uses SYSCLK as time base */
/* TCON |= 0x10; // SMOD0 = 1 */
/* PCON |= 0x80; */
/* #message "Using Timer 1 for F020 UART0 baud rate generator as the RTOS slave tick" */
/* #message "UART0 running in 9-bit multi-processor comms mode." */
/* #message "Baud parameter in PaulOS_F020_Master_Parameters.h" */
/* */
/***********************************************************************/
```

Figure 3-3 Listing of the UART0 9-bit mode initialisation routine for the Master

The baud rate for the multi-processor communication serial port is usually set at a high baud rate so as not to waste much time in the transmission or reception of the address and data bytes. The Master UART0 would not be running under serial interrupt control and transmission is immediately started whenever an address or data is loaded into SBUF0.