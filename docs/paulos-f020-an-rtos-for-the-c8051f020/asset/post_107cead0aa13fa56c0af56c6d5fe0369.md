
```c
unsigned int i;             // delay counter
OSCXCN = 0x67;              // start external oscillator with
                            // 22.1184MHz crystal
for (i=0; i < 256; i++) ;   // wait for oscillator to start
#ifndef SIMULATOR
    while ((OSCXCN & 0x80) ); // Wait for crystal osc. to settle
#endif
    OSCICN = 0x88;          // not required during simulation
                            // select external oscillator as SYSCLK
                            // source and enable missing clock
                            // detector
}
// DISABLE_Watchdog
// Disables the watchdog timer
void DISABLE_Watchdog (void)
{
    EA = 0;
    WDTCN = 0xDE;
    WDTCN = 0xAD;
    EA = 1;
}
// PORT_Init
// Configure the Crossbar and GPIO ports
void PORT_Init (void)
{
    XBR0     = 0x04;        // Enable UART 0
    XBR1     = 0x00;
    XBR2     = 0x40;        // Enable crossbar and weak pull-ups
    PMDOUT   = 0x01;        // enable TX0 as a push-pull output
    P1MDOUT |= 0x40;        // enable P1.6 (LED) as push-pull output
}
/******************************************************************/
/* Task 0 'Blink'
*******************************************************************/
void BlinkTask (void)
{
    OS_PERIODIC_A(0,500);   /* Repeat every 500 ms */
    while(1)
{
        LED = !LED;
        OS_WAIT();
    }
}
/******************************************************************/
/* Task 1 'clock'
*******************************************************************/
void clock (void)
{
    OS_PERIODIC_A(0,1,0);    /* Repeat every 1 second */
    while (1)                {   /* clock is an endless loop   */
        if (ctime.sec == 60) {  /* calculate the second   */
            ctime.sec = 0;
            if (ctime.min == 60) { /* calculate the minute */
                ctime.min = 0;
                if (ctime.hour == 24) { /* calculate the hour */
                    ctime.hour = 0;
                }
            }
        }
    }
    printf ("Clock Time: %02bu:%02bu:%02bu\r",
            ctime.hour, ctime.min, ctime.sec); /* display time */
    OS_WAITP();           /* wait for 1 second */
}
//////////////////////////////////////////////////
// MAIN Routine
//////////////////////////////////////////////////
void main (void) {
    DISABLE_Watchdog ();
    SYSCLK_Init ();
    SetUpUART (0, 115200, 1); /* Set up UART 0, at 115200 baud using Timer 1 */
    PORT_Init ();
    OS_INIT_RTOS();           /* initialise RTOS, variables and stack */
    OS_CREATE_TASK(0,BlinkTask);   /* CREATE task   */
    OS_CREATE_TASK(1,clock);
    OS_RTOS_GO(0);            /* Start multitasking, no priorities */
    while (1) {
        #ifndef SIMULATOR
        OS_CPU_IDLE ();       /* Go to idle mode if doing nothing, to conserve energy */
        #else
        #endif
    }
}
```

The LED blinking is handled by Task 0 or the ‘BlinkTask’ routine. Note that any task has to be written as an endless routine. In this case, the task is declared as a periodic task with the OS_PERIODIC_A() command which is outside the endless loop and is thus executed only once at the beginning. In the ‘while(1)’ endless loop the LED is simply toggled on/off and then the task placed in the waiting queue waiting for the periodic interval to pass by issuing the OS_WAITP() RTOS command.

The second task is the ‘clock’ task which also runs periodically every one second. The endless loop handles the updating of the seconds, minutes and hours and sends the ‘Clock Time.’ string via UART0. The actual UART0 setup is not listed here but can be found in appendix B.2 UART0 and UART1.

The ‘main’ routine disables the watchdog timer, initialises the system clock, the UART0 and the RTOS. It then creates the task and then starts the multi-tasking by starting the RTOS. The main program then simply loops in the idle state.

## 3 Master – Slave RTOS

### 3.1 Multi-controller RTOSs

A number of micro-controllers can be networked together, each of them running its own RTOS but at the same time they would all be synchronised together. One controller would be acting as the master and all the others would be the slaves. The transmit pin from the master would be connected to all the receive pins of the slaves, while the transmit pins from the slaves would be connected to the master receive pin (normally via a diode). The drawing shown in Figure 3-2 represents the case where we have two slaves connected to the master. The number of slaves can be increased as required.

![](img/916e12cdc2251a7cd262f5f07fa7bd16_66_0.png)

Figure 3-1 Networked micro-controllers using the UARTs to synchronise their RTOSs

Serial transmission between the master and the slave micro-controllers is used to synchronise the separate RTOSs running on the slaves with the RTOS running on a master board. The UART has a special mode dedicated for such board networking. Modes 2 (the baud rate is determined by the oscillator frequency) and 3 (the baud rate is determined by the timer overflows) of the UART provide asynchronous, full-duplex multiprocessor communications using 11 bits which are made up of 1 start bit, 8 data bits, 1 programmable additional 9th bit and a stop bit. Mode 3 is used more frequently since the baud rate can be easily programmed to one of the standard baud rates by loading the timer with the correct register reload value. For this explanation we shall use UART0 (UART1 does not support mode 2).

The 9th bit can be set to '1' or '0' by programming bit TB8 in register SCON0. Moreover, another bit in SCON0, called SM20, when set enables multiprocessor communications in modes 2 or 3. The slave boards would normally be programmed in mode 3 with UART0 interrupt enabled. When SM20 is set to '1', the receiver interrupt flag RI0 will only be set if the received 9th bit was a '1'. This particular behaviour is what makes this mode ideal for multiprocessor communications and in particular in our case for synchronising the RTOSs. Usually a 9th bit of 1 indicates an address byte and a 0 would indicate a data byte. The network protocol is best explained in the following points:

- The master and the slaves would all be programmed in mode 3 at the same baud rate.
- All the slaves would initially be set up so as to have their SM20 set to 1 so as to be in the so-called address listening mode and with their serial UART0 interrupt enabled. With this set up, all the slaves would have their RI0 set (meaning a serial interrupt request) only if and when they receive a character with the 9th bit set to 1.
- The master UART0 SM20 bit would be cleared to 0 and it would not be running under serial interrupt.
- Each slave would have a different address, stored in some variable.
- The master directs the activities of the slaves and therefore initiates the transmission.
- The master would set its 9th bit to 1 and starts the networking protocol by sending an address, normally of the first slave in the loop.

![](img/916e12cdc2251a7cd262f5f07fa7bd16_67_0.png)

- All the slaves would receive this address and all would be requesting a serial interrupt. Their own serial ISR would then check and compare the received address byte with their own stored address.
- Only the slave whose address agrees with the received address would then clear its own SM20 bit to 0. From now on, its RI0 would still be set even if the received 9th bit is 0. If the serial interrupt is still left enabled, then only this particular slave would be 'serially interrupted' with any received bytes from now on, even though the received 9th bit of the data bytes would be 0. The other slaves would still be expecting an address with a 9th bit set to 1.
- In most protocols, the addressed slave would normally then send an acknowledgement byte to the master as an 11-bit character with a 9th bit set to 0.
- The master can then send any required data bytes to this slave, always with the 9th bit cleared (=0) so that the other non-addressed slaves would not be getting any serial interrupt requests.
- A special pre-arranged end-of-message character, such as a 'S' or 'E' would be sent by the master at the end of the data transmissions, or else a previously agreed number of data bytes would be sent.
- Once the addressed slave receives the end-of-message character or the agreed number of data bytes, it would then set its SM20 back to 1 ready for the next address byte sent by the master.
- The master can then restart the sequence by sending the next slave address (again with the 9th bit set to 1).

For our particular case of RTOS synchronisation, some slight modification of the above protocol is made. The master RTOS would be running under its own timer generated ticks. Its own RTOS timer interrupt routine would have some additional code so as to send and receive bytes (or messages) to/from the slaves over a serial link. The slaves on the other hand would have their tick interrupt routine tied to the serial interrupt. As shown in the messaging sequence in Figure 3-2, this is a slightly different adaptation of the method described by (Pont, 2002, chapter 27) in the excellent book on time-triggered applications. At every master tick, the master would send an address of a slave (the slave address number changing at every tick). All the slaves would receive this address and their own UART setup would generate an interrupt which would be used as their RTOS tick generator routine. Hence all the slaves would have their own RTOSs synchronised with each other but they would be running one byte late relative to the master since the serial interrupt occurs after a byte is received, whereas the master's tick is generated before it transmits the address.
