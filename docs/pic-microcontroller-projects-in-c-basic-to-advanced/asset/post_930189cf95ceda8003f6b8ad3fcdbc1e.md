
## Reaction Timer

This project is a reaction timer. Basically an LED is connected to RC0, a push-button switch is connected to RC7 and an LCD is connected to PORTB.

The LED turns ON after a random delay (between 1 and 10 s) and the user is expected to press the button as soon as he/she sees the LED. The elapsed time between the LED turning ON and the button being pressed is displayed in milliseconds on the LCD.

The project can measure reaction times from 1 ms to just over 8.3 s (In practice it is not possible for any person to react in more than a few seconds). A message is sent to the LCD if the maximum reaction time is exceeded.

Programmer: Dogan Ibrahim  
Date: September 2013  
File: XC8-REACT.C

```c
#include <xc.h>
#include <plib/xlcd.h>
#include <stdlib.h>
#include <stdio.h>
#include <stdint.h>

#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 8000000

#define LED PORTBbits.RB0
#define SWITCH PORTCbits.RC7

//
// This function creates seconds delay. The argument specifies the delay time in seconds.
//
void Delay_Seconds(unsigned char s)
{
    unsigned char i,j;
    for(i = 0; i < s; i++)
    {
        for(j = 0; j < 100; j++) __delay_ms(10);
    }
}

//
// This function creates 18 cycles delay for the xlcd library
//
void DelayFor18TCY( void )
{
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop();
    return;
}

//
// This function creates 15 ms delay for the xlcd library
//
void DelayPORXLCD( void )
{
    __delay_ms(15);
    return;
}

//
// This function creates 5 ms delay for the xlcd library
//
void DelayXLCD( void )
{
    __delay_ms(5);
    return;
}

//
// This function clears the screen
//
void LCD_Clear()
{
    while(BusyXLCD());
    WriteCmdXLCD(0x01);
}

//
// This function moves the cursor to position row, column
//
void LCD_Move(unsigned char row, unsigned char column)
{
    char ddaddr = 40*(row - 1) + column;
    while( BusyXLCD() );
    SetDDRamAddr( ddaddr );
}

void main()
{
    unsigned char T_Low, T_High, Txt[11];
    unsigned int No;
    unsigned long Cnt;

    ANSELB = 0; // Configure PORTB as digital
    ANSELC = 0; // Configure PORTC as digital
    TRISCbits.TRISC0 = 0; // Configure RC0 as output
    TRISCbits.TRISC7 = 1; // Configure RC7 as input

    OpenXLCD(FOUR_BIT & LINES_5X7); // Initialize LCD

    while(BusyXLCD()); // Wait if the LCD is busy
    WriteCmdXLCD(DON); // Turn Display On
    while(BusyXLCD()); // Wait if the LCD is busy
    WriteCmdXLCD(0x06); // Move cursor right
    LCD_Clear(); // Clear display

    TOCON = 0x07; // Timer0 for 16-bit, prescaler = 256
    LED = 0; // Turn OFF LED to start with
    srand(10); // Initialize random number seed
    INTCONbits.TMR0IF = 0; // Clear timer overflow flag

    for(;;)
    {
    //
    // Generate a random number between 1 and 32767 and change it to be between 1 and 10
    //
    No = rand(); // Random number between 1 and 32767
    No = No % 10 + 1; // Make the number between 1 and 10
    Delay_Seconds(No); // Delay No seconds
    TMR0H = 0; // Clear Timer0 H register
    TMR0L = 0; // Clear Timer0 L register
    LED = 1; // Turn ON LED

    //
    // Turn ON Timer0 (counts in multiples of 128 microseconds)
    //
    TOCONbits.TMR0ON = 1; // Turn On Timer0
    while(SWITCH == 1); // Wait until the switch is pressed

    //
    // Switch is pressed. Stop timer and get the count
    //
    TOCONbits.TMR0ON = 0; // Stop Timer0
    T_Low = TMR0L; // Read timer low byte
    T_High = TMR0H; // Read timer high byte
    Cnt = (unsigned long)256 * T_High + T_Low; // Get timer count
    Cnt = 128 * Cnt/1000; // Convert to milliseconds

    if(INTCONbits.TMR0IF == 1)
    { // If timer overflow detected
    LCD_Move(1,1);
    putrsXLCD("Too long..."); // Display message
    LCD_Move(2,1);
    putrsXLCD("Try again..."); // Display message
    INTCONbits.TMR0IF = 0; // Clear timer overflow flag
    }
    else
    {
    //
    // Convert count to string and display on LCD
    //
    utoa(Txt, Cnt, 10);        // Convert to string
    LCD_Move(1,1);
    putsXLCD("Reaction (ms)");    // Display heading
    LCD_Move(2,1);
    putsXLCD(Txt);    // Display reaction time in ms
    }
    LED = 0;    // Turn OFF LED
    Delay_Seconds(2);    // Wait 2 s and repeat
    LCD_Clear();    // Clear LCD
    }
}
```

Figure 6.66: MPLAB XC8 Program Listing.

respectively. Then, PORTB and PORTC are configured as digital; RC7 is configured as an input pin. The LCD is initialized, Timer0 is configured to operate in the 16-bit mode with a prescaler of 256, and the count is disabled at this point. The timer overflow flag (TMR0IF) is cleared, the LED is turned OFF, and the random number seed rand is loaded with an integer number. The remainder of the program is executed inside an endless loop.

Inside the endless loop, the LED is turned ON and Timer0 is turned ON to start counting the reaction time. When the SWITCH is pressed, the timer is stopped, and the count is read and converted into milliseconds. If the timer has overflowed (TMR0IF is set), then the measurement is ignored since it is not correct anymore and message “Too long...Try again...” is sent to the LCD. Otherwise, the count is converted into a string and displayed on the LCD. The program repeats after a 2 s delay.

If, for example, the reaction time is 2568 ms, then it will be displayed as follows:

| Reaction (ms) |
|---|
| 2568 |

The program can be modified if desired to measure the reaction time to sound. This will require the replacement of the LED with a buzzer and the generation of an audible sound with the required frequency.

## MPLAB XC8

The MPLAB XC8 version of the program is shown in Figure 6.66 (XC8-REACT.C). The program operates as in the mikroC Pro for PIC version.

## Project 6.9—Temperature and Relative Humidity Measurement

### Project Description

This project demonstrates how the ambient temperature and relative humidity can be measured and then displayed on an LCD.

In this project, the SHT11 relative humidity and temperature sensor chip is used. This is a tiny eight-pin chip with dimensions 4.93 × 7.47 mm and thickness 2.6 mm, manufactured by Sensirion (http://www.sensirion.com). A capacitive sensor element is used to measure the relative humidity, while the temperature is measured by a band-gap sensor. A calibrated digital output is given for ease of connection to a microcontroller. The relative humidity is measured with an accuracy of ±4.5%RH, and the temperature accuracy is ±0.5 °C.

Because the sensor is very small, it is available as mounted on a small printed circuit board for ease of handling. Figure 6.67 shows a picture of the SHT11 sensor.

The sensor is operated with four pins. Pin 1 and pin 4 are the supply voltage and ground pins. Pin 2 and pin 3 are the data and clock pins, respectively. The clock pin synchronizes all the activities of the chip. It is recommended by the manufacturers that the data pin should be pulled high through a 10 K resistor, and a 100 nF decoupling capacitor should be connected between the power lines.

The SHT11 is based on serial communication where data are clocked in and out, in synchronization with the SCK clock. The communication between the SHT11 and a microcontroller consists of the following protocols (see the SHT11 data sheet for more detailed information).

### RESET

At the beginning of data transmission, it is recommended to send a RESET to the SHT11 just in case the communication with the device is lost. This signal consists of sending nine or more SCK signals while the DATA line is HIGH. Configuring the port pin as an input will force the pin to logic HIGH. A Transmission Start Sequence must follow the RESET.

![](img/1211a917271e756b4192a7e17be95088_278_0.png)

Figure 6.67: The SHT11 Temperature and Relative Humidity Sensor.

The C code to implement the RESET sequence as a function is given below (SDA and SCK are the DATA and SCK lines, respectively). Note that the manufacturer's data sheet specifies that after SCK changes state it must remain in its new state for a minimum of 100 ns. Here, a delay of 1 µs is introduced between each SCK state change:

```c
void Reset_Sequence()
{
    SCK = 0;                        // SCK low
    SDA_Direction = 1;              // Define SDA as input so that the SDA line
                                    // becomes HIGH
    for (j = 0; j < 10; j++)        // Repeat 10 times
    {
        SCK = 1;                    // send 10 clocks on SCK line with 1 us delay
        Delay_us(1);                // 1 us delay
        SCK = 0;                    // SCK is LOW
        Delay_us(1);                // 1 us delay
    }
    Transmission_Start_Sequence();  // Send Transmission-start-sequence
}
```

### Transmission Start Sequence

Before a temperature or relative humidity conversion command is sent to the SHT11, the transmission start sequence must be sent. This sequence consists of lowering the DATA line while SCK is HIGH, followed by a pulse on the SCK and rising DATA again while the SCK is still HIGH.

The C code to implement the transmission start sequence is given below:

```c
void Transmission_Start_Sequence()
{
    SDA_Direction = 1;              // Set SDA HIGH
    SCK = 1;                        // SCK HIGH
    Delay_us(1);                    // 1 us delay
    SDA_Direction = 0;              // SDA as output
    SDA = 0;                        // Set SDA LOW
    Delay_us(1);                    // 1 us delay
    SCK = 0;                        // SCK LOW
    Delay_us(1);                    // 1 us delay
    SCK = 1;                        // SCK HIGH
    Delay_us(1);                    // 1 us delay
    SDA_Direction = 1;              // Set SDA HIGH
    Delay_us(1);                    // 1 us delay
    SCK = 0;                        // SCK LOW
}
```
