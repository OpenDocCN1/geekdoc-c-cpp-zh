# VOLTMETER WITH LED DISPLAYS

In this project 5 LEDs are connected to PORTD. Also, input port RA0 (AN0) is used as analog input. Voltage to be measured is applied to this pin. The microcontroller reads the analog voltage, converts into digital, and then turns ON one of the LEDs to indicate the voltage range.

Analog input range is 0 to 5 V. A PIC18F45K22 type microcontroller is used in this project, operated with an 8 MHz crystal.

Analog data is read using the MPLAB XC8 built-in functions.

+   Author: Dogan Ibrahim
+   Date: August 2013
+   File: XC8-LED11.C

```
#include <xc.h>
#include <plib/adc.h>
#pragma config MCLRE = EXTMCLR, WDTEN = OFF, FOSC = HSHP
#define _XTAL_FREQ 80000000
#define LED10V PORTDbits.RD0
#define LED5V PORTDbits.RD1
#define LED23V PORTDbits.RD2
#define LED34V PORTDbits.RD3
#define LED45V PORTDbits.RD4
void main()
{
    unsigned long mV, mVn;
    ANSELD = 0;       // Configure PORTD as digital
    ANSELA = 1;       // Configure RA0 as analog
    TRISD = 0;        // Configure PORTD as outputs
    TRISA = 1;        // Configure RA0 as input
// Configure A/D converter
//
OpenADC(ADC_FOSC_2 & ADC_RIGHT_JUST & ADC_12_TAD,
    ADC_CH0 & ADC_INT_OFF,
    ADC_REF_VDD_VREF & ADC_VREF_VSS);
for(;;)    // Endless loop
{
    PORTD = 0;        // Clear LEDs to start with
    SetChanConvADC(ADC_CH0); // Select channel 0 and start conversion
    while(BusyADC()); // Wait for completion
    mV = ReadADC();   // Read converted data
    mVn = (mV * 5000) >> 10; // mV = Vin X 5000/1024
}
```

# Figure 5.64: MPLAB XC8 Program Listing.