```
ANSELB = 0;
ANSELC = 0;
TRISA = 1;
TRISB = 0;
// Configure PORTB as digital
// Configure PORTC as digital
// Configure RA0 as input
// Configure RB0 as input
LCD_Init();
// Initialize LCD
// Configure the PWM module
//
// Set Timer 2 ON and prescaler to 4
T2CON = 0x05;
// Load Timer 2 PR2 register with 49
PR2 = 0x31;
// Motor Off to start with
CCPR1L = 0;
// Configure CCP1 (RC2) as output
TRISC = 0;
// Enable PWM module
CCP1CON = 0x0C;
// Use Timer 2 for the PWM module (CCP1)
CCPTMRS0 = 0;
// Configure TMR0 in 8 bit mode to generate interrupts every 10ms
//
// 8-bit mode, prescaler = 128
TOCON = 0xC6;
TMROL = 100;
// Timer value for 10ms timer overflow
INTCON = 0xA0;
// Enable TMR0 interrupts

DesiredRPM = 2000;
DeadBand = 100;
// Desired RPM
// Deadband range

while(1)
{
    while(ENCODER == 0);
    Cnt++;
    while(ENCODER == 1);
}
```

# Figure 7.184 cont'd

Function SetSpeed loads the CCPR1L and CCP1ICON register of the PWM module accordingly. The LCD displays the actual motor speed every second.