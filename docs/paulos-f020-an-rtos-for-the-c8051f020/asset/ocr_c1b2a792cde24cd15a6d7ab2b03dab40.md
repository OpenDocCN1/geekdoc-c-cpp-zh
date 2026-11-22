```
#ifndef SIMULATOR
  while ((!OSCXCN & 0x80)) ;
#endif
```

Thus the oscillator will be tested only when running on the actual board (without the SIMULATOR definition) and the test will be ignored when running in simulation mode.

# 1.8.2 Watchdog Timer (WDT)

The micro-controller has a programmable Watchdog Timer (WDT) which runs off the system clock. An overflow of the WDT forces the micro-controller into the reset state. Before the WDT overflows, using certain commands as explained in section 1.8.2.2 the application program must restart it so as the WDT starts counting again from zero.

WDT is useful in preventing the system from running out of control, especially in critical applications. If the system experiences a software or hardware malfunction which prevents the software from restarting the WDT, then the WDT will overflow and cause a controller reset. After a reset, the WDT is automatically enabled and starts running at the default maximum time interval which is 524 ms for a 2 MHz system clock or approximately 47ms in the case of a 22.1184 MHz clock.

The WDT consists of a 21-bit timer running from the programmed system clock. A WDT reset is generated when the period between specific writes to its control register exceeds the programmed limit as given in equations (1-1) and (1-2). The WDT may be enabled or disabled by software as explained in section 1.8.2.1 and in section 1.8.2.2. It may also be locked to prevent accidental disabling. Once locked, the WDT cannot be disabled until the next system reset. It may also be permanently disabled. The watchdog features are controlled by programming the Watchdog Timer Control Register (WDTCN), details of which are shown in Figure 1-4, which is taken from (Silicon Labs, 2003, p. 131).

| R/W | R/W | R/W | R/W | R/W | R/W | R/W | R/W | Reset Value |
|---|---|---|---|---|---|---|---|---|
| Bit7 | Bit6 | Bit5 | Bit4 | Bit3 | Bit2 | Bit1 | Bit0 | XXXXXX11 SFR Address: 0xFF |
| Bits7-0: WDT Control Writing 0xA5 both enables and reloads the WDT. Writing 0xDE followed within 4 system clocks by 0xAD disables the WDT. Writing 0xFF locks out the disable feature. Writing Status Bit (when Read) Reading the WDTCN [4] bit indicates the Watchdog Timer Status. 0: WDT is inactive 1: WDT is active | | | | | | | | |
| Bits2-0: Watchdog Timerout Interval Bits The WDTCN [2:0] bits set the Watchdog Timeout Interval. When writing these bits, WDTCN.7 must be set to 0. | | | | | | | | |

Figure 1-4 WDTCN: Watchdog Timer Control register