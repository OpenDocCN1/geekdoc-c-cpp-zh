# Frequency Counter

This project is a frequency counter. The signal whose frequency is to be measured is applied to pin RA4 (T0CKI) of a PIC18F45K22 microcontroller, operating from an 8 MHz crystal. The project measures the frequency and displays on an LCD in Hz.

The resolution of the measurement is 1 Hz. The project can measure frequencies from 1 Hz to several MHz.

The project uses 2 timers, TIMER0 and TIMER1. TIMER1 is used to open a time window of 1 s width. The pulses of the external signal increment the counter during this 1 s window. At the end of 1 s both timers are stopped. The count in TIMER0 gives us directly the frequency in Hz.

Both timers generate interrupts for higher accuracy. TIMER0 uses a variable called “Overflow” to find out how many times it has overflowed (if any). This variable is used in calculating the total count. TIMER1 interrupts at every 250 ms and a variable called Cnt is incremented at each interrupt. When Cnt = 4 then it is assumed that 1 s has elapsed.

Programmer: Dogan Ibrahim
Date: September 2013
File: MIKROC-FREQ01.C

```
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

#define PULSE PORTA.RA4

unsigned int Overflow;
unsigned char Cnt;
// Timer interrupt service routineProgram jumps here at every 10 ms
//
void interrupt (void)
{
```

Figure 6.61: mikroC Pro for PIC Program Listing.