```
// Tmr interrupt service routine. Program jumps here at every 10 ms
//
void interrupt (void)
{
    unsigned int DAC_Value;

    TMR0L = 28;        // Reload timer register
    INTCON.TMR0IF = 0; // Clear timer interrupt flag

    //
    // Generate the Sawtooth waveform
    //
    DAC_Value = Sample * 4095;
    DAC(DAC_Value);    // Send to DAC converter
    Sample = Sample + 0.1; // Next sample
    if(Sample > 1.0)Sample = 0.0;
}

void main()
{
    ANSELC = 0;        // Configure PORTC as digital
    Chip_select = 1;   // Disable DAC
    Chip_Select_Direction = 0; // Set CS as output
    SPI1_Init();       // Initializes SPI module

    //
    // Configure TIMER0 interrupts
    //
    T0CON = 0xC2;      // TIMER0 in 8-bit mode
    TMR0L = 28;        // Load Timer register
    INTCON = 0xA0;     // Enable global and Timer0 interrupts
    for(;)
    {
    }
}
```

# Figure 6.30 cont'd

Time = (4 × clock period) × Prescaler × (256 – TMR0L)

Where Prescaler is the selected prescaler value, and TMR0L is the value loaded into timer register TMR0L to generate timer interrupts for every Time period. In our application, the clock frequency is 8 MHz, that is, clock period = 0.125 µs and Time = 909 µs. Selecting a prescaler value of 8, the number to be loaded into TMR0L can be calculated as follows:

TMR0L = 256 – Time / (4 * clockperiod * prescaler)