The 9th bit can be set to '1' or '0' by programming bit TB8 in register SCON0. Moreover, another bit in SCON0, called SM20, when set enables multiprocessor communications in modes 2 or 3. The slave boards would normally be programmed in mode 3 with UART0 interrupt enabled. When SM20 is set to '1', the receiver interrupt flag RI0 will only be set if the received 9th bit was a '1'. This particular behaviour is what makes this mode ideal for multiprocessor communications and in particular in our case for synchronising the RTOSs. Usually a 9th bit of 1 indicates an address byte and a 0 would indicate a data byte. The network protocol is best explained in the following points:

+   - The master and the slaves would all be programmed in mode 3 at the same baud rate.
+   - All the slaves would initially be set up so as to have their SM20 set to 1 so as to be in the so-called address listening mode and with their serial UART0 interrupt enabled. With this set up, all the slaves would have their RI0 set (meaning a serial interrupt request) only if and when they receive a character with the 9th bit set to 1.
+   - The master UART0 SM20 bit would be cleared to 0 and it would not be running under serial interrupt.
+   - Each slave would have a different address, stored in some variable.
+   - The master directs the activities of the slaves and therefore initiates the transmission.
+   - The master would set its 9th bit to 1 and starts the networking protocol by sending an address, normally of the first slave in the loop.

![](bbox=[0.31, 0.53, 0.73, 0.82])