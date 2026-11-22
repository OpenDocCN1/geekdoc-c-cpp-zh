```
TMOD |= T1M1; // Set to mode 2
TH1 = ~(SYSCLK/32UL/BaudRate);
TR1 = 1; // start timer 1
SCON1 |= TI1; // Indicate TX1 ready for UART 1
break;
```

```
case 4:
CKCON |= T4M; // T4M = 1, use SYSCLK for timer 4
SCON1 = 0x50; // SCON1: Mode 1, 8-bit UART, enable receiver
T4CON = TCLK1 + RCLK1; // T4CON: Use T4 for Baud Rate Tx and Rx on UART1
RCAP4 = ~(SYSCLK/32UL/BaudRate); // set Timer reload value for baud rate
T4 = RCAP4; // initialize Timer value
T4CON |= TR4; // TR4: T4 Run
SCON1 |= TI1; // TI1: Set TI1 to send first char of UART1
break;
```

```
}
}
else /* Set up UART 0 */
{
switch (Timer)
{
```

```
//////////////////////////////////////////////////////////////
// Setup RS232 UART0 in the Silicon Labs chip using Timer 1 or Timer 2
// For UART0 to use timer 1, then set it in mode 1, 8-BIT AUTO-RELOAD.
// to generate baud rate. SMOD1 = 0 (divisor 32) and T0M = 1 (use SYSCLK)
// so baud rate formula is
// Baud rate = 22.1184 MHz / (32 * (256 - TH1))
// TH1 = 256 - (22118400/(32 * BR))
// = 256 - (691200/BR)
// For 9600 baud TH1 = 184 = 0xB8
// For 115.2K baud TH1 = 250 = 0xFA
//
// Similarly if using Timer 2
// Serial interrupt is NOT enabled
//////////////////////////////////////////////////////////////
```

```
case 1:
CKCON |= TIM; // TIM = 1, use SYSCLK for timer 1
PCON &= ~SMODO; // SMOD0 = 0, baud rate divide by 2 disabled for UART 0
```