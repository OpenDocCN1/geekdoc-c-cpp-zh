```
// Add-on for ticks arriving via UART0 from Master
#elif (TICK_TIMER == 999)    /* If Serial Receiver Interrupt is used for the scheduler */

void RTOS_Timer_Int (void) interrupt 4 using 1
{
    uchar data k;
    uchar data *data q;
    bit   data On_Q;

    if ( (RI0 == 1)  || (RB80 == 1))    // react to reception of an address
    {
        RI0 = 0;                        // reset the receiver interrupt flag
        RxAddress = SBUF0;              // read received address
        if (RxAddress == MyAddress)     // If Master is polling this slave
        {
            SM20 = ES0 = 0;             // disable serial interrupt and set SM20 to 0
            // so that although RI0 would still be set when data from Master is received
            // no interrupt will be generated in any other slave
            TI0 = 0;                    // Set transmitter busy
            SBUF0 = MyAck;              // send acknowledge to Master, Value declared in user program
            while(!TI0);                // wait for transmission to finish
        }
    }

    // now receive incoming data from Master
    while(!RI0){                        // wait for incoming data from Master
        RI0 = 1;                        // means received character in SBUF0
        RI0 = TIO = 0;                  // Clear all serial interrupts flags
        MyData = SBUF0;                 // Read Data, used in application program
        SM20 = ES0 = 1;
    }                                   // Prepare for next address tick, enabling serial interrupts once again
}
#endif
```

Figure 3-6 Part of the RTOS_Timer_Int routine for the Slaves, running under Serial Interrupt. This code could hang up if no data is received.

A timeout check can be added if required to eliminate this hang-up possibility, as adopted in the Master source code and shown in Figure 3-7 Part listing of the RTOS_Timer_Int slave routine showing the timeout modification during data reception Figure 3-7.

```
// now receive incoming data from Master
// If no data is received within timeout period, then mark it with an ~ as 'data not valid'
    t = 1000U;
    while((!RI0) && (t != 0)){t--;}    // wait a while for data arrival within
                                       // timeout period
    if(RI0 == 1)
    {
        RI0 = TIO = 0;                 // clear RI0
        MyData = SBUF0;                // Read Data, used in application program
        SM20 = ES0 = 1;                // Prepare for next address tick, enabling serial interrupts once again
    }
    else if(t==0)                      // nothing received within timeout period
        MyData = '~';                  // hence mark it as invalid data
```

Figure 3-7 Part listing of the RTOS_Timer_Int slave routine showing the timeout modification during data reception

A value of MyData equal to '~' would then be recognised by some other task to mean that the data received is invalid and can be acted upon accordingly.