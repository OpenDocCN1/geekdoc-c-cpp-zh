```
```c
TIO = 0;
return (SBUF0 = c);
}
```
```

```
```c
/******************************************************************/
```
```

```
```c
/* set up Timer 0 mode 3, GATE = C/T = 0 */
/* splitting it into two timers, Timer00 and Timer000 */
/* Assuming 22.1184 MHz clock */

/* 156.25 microsecond overflow for TF0 (normal Timer 00) */
/* 78.125 microsecond overflow for TF1 (extra Timer 000) */
void Setup_Timer0_M3 (void)
{
CKCON &= ~T0M; // set T0M = 0, thus using SYSCLK/12
TMOD &= 0xF0; // clear Timer 0 control bits only
TMOD |= 0x03; // mode 3 (two split timers), GATE = C/T = 0
TLO = 112; // 256 - 144 = 112 ==> 78.125us for normal Timer 00
TH0 = 40; // 256 - 216 = 40 ==> 117.1875us for extra Timer 000
TR0 = 1; // Timer 00 ON
TR1 = 1; // Timer 000 ON
ET0 = 1; // Enable TF0 interrupt, from Timer 00 overflows
ET1 = 1; // Enable TF1 interrupt, from Timer 000 overflows
}
```
```

```
```c
/******************************************************************/
```
```

```
```c
/* Set up timer 1 in mode 2, 8-bit, auto re-load, GATE = C/T = 0 */
/* for 115200 baud rate generator */
/* Assuming 22.1184 MHz clock */

/* Since Timer 0 is in mode 3, then Timer 1 will be switched on and off
   by setting it to mode 2 (on) or mode 3 (off) in the application program */

/* Setup also the UART0 */

void Setup_Timer1_M3_and_UART0 (void)
{
CKCON &= ~T1M; // set T1M = 0, thus using SYSCLK/12
TMOD &= 0x0F; // clear timer 1 control bits only (momentarily set T1 to mode 0)
```
```