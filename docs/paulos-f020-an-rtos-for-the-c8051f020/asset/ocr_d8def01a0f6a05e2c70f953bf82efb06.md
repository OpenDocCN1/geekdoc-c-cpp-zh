```
// Setup RS232 UART1 in the Silicon Labs chip using Timer 1 or Timer 4
// For UART0 to use timer 1, set it in mode 1, 8-BIT AUTO-RELOAD.
// to generate baud rate. SMOD1 = 0 (divisor 32) and TOM = 1 (use SYSCLK)
// so baud rate formula is
// Baud rate = 22.1184 MHz / (32 * (256 - TH1))
// TH1 = 256 - [(22118400/(32 * BR)]
// = 256 - (691200/BR)
// For 9600 baud TH0 = 184 = 0xB8
// For 115.2K baud TH0 = 250 = 0xFA
//
// Similarly for Timer 4
// Serial interrupt is NOT enabled
```

```
case 1:
    CKCON |= TIM;      // TIM = 1, use SYSCLK for timer 1
    PCON &= ~SMOD1;    // SMOD1 = 0, baud rate divide by 2 disabled for UART 1
    SCON1 = 0x50;      // 8-bit UART variable baud rate, mode 1, REN1 enabled
    TMOD &= 0x0F;      // Clear Timer 1 control bits
```

SIMPLY CLEVER

![](bbox=[0.11, 0.55, 0.93, 0.8])

# We will turn your CV into an opportunity of a lifetime

Do you like cars? Would you like to be a part of a successful brand? We will appreciate and reward both your enthusiasm and talent. Send us your CV. You will be surprised where it can take you.

Send us your CV on www.employerforlife.com

Click on the ad to read more