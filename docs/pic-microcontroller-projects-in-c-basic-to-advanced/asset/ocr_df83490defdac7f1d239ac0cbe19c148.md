```
ANSELB = 0;
ANSELC = 0;
TRISB = 0;
TRISC = 0;
SHT11_SCK_Direction = 0;    // SCL is output

LCD_Init();                 // Initialize LCD
Lcd_Cmd(_LCD_CURSOR_OFF);   // Disable cursor
SHT11_Startup_Delay();      // SHT11 startup delay

for(;;) {                   // DO FOREVER
{
    SHT11_SCK_Direction = 0;   // Define SC1 as output
    TValue = Measure(0x03);    // Measure temperature
    RHvalue = Measure(0x05);   // Measure relative humidity
    SHT11_SCK_Direction = 1;   // Define SCK as input
    FloatToStr(Tvalue, T+3);   // Convert temperature to string
    FloatToStr(RHvalue, H+3);  // Convert rel humidity to string

    Lcd_Cmd(_LCD_CLEAR);       // Clear display
    T[9] = 178;                // Insert Degree sign
    T[10] = 0;
    T[10] = 0x00;              // Terminate with NULL
    H[8] = '%';                // Insert %
    H[9]=0x00;                 // Terminate with NULL
    Lcd_Out(1,1,T);            // Display temperature
    Lcd_Out(2,1,H);            // Display humidity
    Delay_ms(1000);            // Delay 1 s
}
}
```

# Figure 6.72 cont'd

defined. The temperature and relative humidity correction coefficients are then given as floating point numbers.

The main program then configures PORTB, PORTC, and PORTD as digital outputs, initializes the LCD, and clears the display. The program then enters an endless loop formed with a _for_ statement. Inside this loop, the temperature is measured and corrected by calling function Measure with argument 3, and stored in a floating point variable T_true. Then, the relative humidity is read, corrected, and stored in floating point variable RH_true. The measured values are converted into strings by using built-in function FloatToStr. Finally, the degree symbol and letter “C” are appended to the temperature reading. Similarly, symbol “%” is appended to the relative humidity reading before it is displayed.

Function Measure is the most complicated function in the program. This function implements the measurement steps described earlier in the project. Argument _command_ specifies the type of measurement required: 3 for temperature measurement and 5 for relative humidity measurement. After calling to functions Reset_Sequence and Transmission_Start_Sequence, the address and command are sent to the SHT11 device.