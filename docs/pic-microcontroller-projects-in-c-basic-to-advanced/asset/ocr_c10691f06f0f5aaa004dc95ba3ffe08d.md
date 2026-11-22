```
// Start TIMER0. It will increment each time an external pulse is detected.
// TIMER0 increments on the rising edge of the external clock
//
T0CON.TMR0ON = 1;
//
// Start Timer1 to count 4 x 250 ms = 1 s
//
T1CON.TMR1ON = 1;
while(Cnt != 4);        // Wait until 1 s has elapsed
//
// 1 s has elapsed. Stop both timers
//
T0CON.TMR0ON = 0;       // Stop TIMER0
T1CON.TMR1ON = 0;       // Stop Timer1
// Get Timer0 count
L_Byte = TMR0L;
H_Byte = TMR0H;
//
// Store TIMER0 count is variable Elapsed
//
Elapsed = (unsigned long)256 * H_Byte + L_Byte;
Elapsed = 65536 * Overflow + Elapsed;
//
// Convert into string and display
//
LongWordToStr(Elapsed, Txt);    // Long to string conversion
Lcd_Cmd(_LCD_CLEAR);            // Clear LCD
Lcd_Out(1,1, Frequency ("HZ")); // Display heading
Lcd_Out(2,1,txt);               // Display measured frequency
Delay_ms(1000);                 // Wait 1 s and repeat
}
```

# Figure 5.61 cont'd

The program then configures Timer0 as a counter. Timer0 control register T0CON is loaded as follows:

| Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Value | 0 | 0 | 1 | 0 | 1 | X | X | X |
| Description | Disable TMR0 | 16-bit mode | External clock | Low-high transition | No prescaler | | | |

Thus, the T0CON register should be loaded with hexadecimal 0x28.