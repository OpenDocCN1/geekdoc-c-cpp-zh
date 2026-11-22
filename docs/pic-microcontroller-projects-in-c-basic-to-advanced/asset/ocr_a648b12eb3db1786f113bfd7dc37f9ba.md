# Reaction Timer

This project is a reaction timer. Basically an LED is connected to RC0, a push-button switch is connected to RC7 and an LCD is connected to PORTB.

The LED turns ON after a random delay (between 1 and 10 s) and the user is expected to press the button as soon as he/she sees the LED. The elapsed time between the LED turning ON and the button being pressed is displayed in milliseconds on the LCD

The project can measure reaction times from 1 ms to just over 8.3 s (In practice it is not possible for any person to react in more than a few seconds). A message is sent to the LCD if the maximum reaction time is exceeded.

Programmer: Dogan Ibrahim
Date: September 2013
File: MIKROC-REACT.C

```
/******************************************************************/
// LCD module connections
sbit LCD_RS at RB4_bit;
sbit LCD_EN at RB5_bit;
sbit LCD_D4 at RB0_bit;
sbit LCD_D5 at RB1_bit;
sbit LCD_D6 at RB2_bit;
sbit LCD_D7 at RB3_bit;

sbit LCD_RS_Direction at TRISB4_bit;
sbit LCD_EN_Direction at TRISB5_bit;
sbit LCD_D4_Direction at TRISB0_bit;
sbit LCD_D5_Direction at TRISB1_bit;
sbit LCD_D6_Direction at TRISB2_bit;
sbit LCD_D7_Direction at TRISB3_bit;
// End LCD module connections

#define LED PORTB.RC0
#define SWITCH PORTC.RC7

void main()
{
    unsigned char T_Low, T_High, Txt[11];
    unsigned int No;
    unsigned long Cnt;

    ANSELB = 0;     // Configure PORTB as digital
    ANSELC = 0;     // Configure PORTC as digital
    TRISC.RC0 = 0;  // Configure RC0 as output
    TRISC.RC7 = 1;  // Configure RC7 as input

    Lcd_Init();     // Initialize LCD
}
```

Figure 6.65: mikroC Pro for PIC Program Listing.