With this information, we can therefore write our routine to enable the watchdog timer, which is listed in Figure 1-6. Assuming that we are using a 22.1184MHz oscillator, then this initialisation routine would set the watchdog timer to overflow and thus causing a micro-controller reset every 47.4ms unless the watchdog timer itself is reset by ‘feeding’ the watchdog before overflowing.

```
// Enables the watchdog timer
//
void ENABLE_Watchdog (void)
{
	EA = 0;
	// set bit 7 to 0 in order to write count and
	// set WDTCN[2:0] to 11b giving a WDT timeout interval = (4(3+7) x Tsysclock
	// This would give the maximum timeout interval.
	// At 22.1184 MHz, this would be equal to 47.4 ms
	WDTCN = 0x07;// set the timeout interval bits
	WDTCN = 0xA5;// enable WDT
	EA = 1;
}
```

Figure 1-6 Routine to Enable the watchdog timer, with a 47.4ms interval

The watchdog timer would have to be reset to start counting up again from 0, before giving it a chance to overflow. This is done by means of the ‘FeedWDT’ task shown in Figure 1-7running under the PaulOS RTOS, which is a periodic function, executing every 40ms (which is less than the 47.4ms WDT interval). The PaulOS RTOS would be fully explained in chapter 2, but the commands and functions are the same as in the earlier book (Debono, 2013a).