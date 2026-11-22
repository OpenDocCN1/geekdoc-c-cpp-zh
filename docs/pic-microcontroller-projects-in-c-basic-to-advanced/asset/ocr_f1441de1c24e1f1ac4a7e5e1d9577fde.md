```
```c
if((INTCON.TMR0IF == 1))
{
    // Increment Overflow count
    INTCON.TMR0IF = 0;    // Clear Timer0 interrupt flag
}
if(PIR1.TMR1IF == 1)
{
    // Reload timer register
    TMR1H = 0x0B;
    TMR1L = 0x0DC;
    Cnt++;
    PIR1.TMR1IF = 0;    // Clear Timer1 interrupt flag
}
```
```

```
```c
void main()
{
    unsigned char Txt[11];
    unsigned long Elapsed;
    unsigned char b_Byte, H_Byte;

    ANSELA = 0;    // Configure PORTA as digital
    ANSELB = 0;
    TRISA.RA4 = 1;    // RA4 is input
    Lcd_Init();    // Initialize LCD
    Lcd_Cmd(_LCD_CURSOR_OFF);    // Disable cursor

// Configure TIMER0 for 16-bit mode, no prescaler, clock provided by external
// signal into pin TOCKI. Timer is not started here
//
    TOCON = 0x28;    // TIMER0 16-bit,no prescaler,TOCKI clk

// Configure Timer1 for 250 ms Overflow. Timer1 is not started here
//
    T1CON = 0x36;

    PIE1 = 0x01;    // Enable TIMER1 interrupts
    PIR1.TMR1IF = 0;    // Clear TIMER1 interrupt flag
    INTCON = 0xE0;    // Enable TIMER0 and TIMER1 interrupts
```
```

```
```c
for(;;)
{    // Wait for interrupts
    TMR0H = 0;    // Clear Timer0 registers
    TMR0L = 0;
    TMR1H = 0x0B;    // Load Timer1 registers
    TMR1L = 0x0DC;
    //
    Overflow = 0;    // Clear Overflow count
    Cnt = 0;
//
}
```
```