# VOLTMETER WITH LED DISPLAYS

In this project 5 LEDs are connected to PORTD. Also, input port RA0 (AN0) is used as analog input. Voltage to be measured is applied to this pin. The microcontroller reads the analog voltage, converts into digital, and then turns ON one of the LEDs to indicate the voltage range.

Analog input range is 0 to 5 V. A PIC18F45K22 type microcontroller is used in this project, operated with an 8 MHz crystal.

Analog data is read using the mikroC Pro for PIC built-in function Adc_Read.

Author: Dogan Ibrahim
Date: August 2013
File: MIKROC-LED11.C

```
#define LED01V PORTD.RD0
#define LED12V PORTD.RD1
#define LED23V PORTD.RD2
#define LED34V PORTD.RD3
#define LED45V PORTD.RD4

void main()
{
    unsigned long mV, mV;

    ANSELD = 0;                 // Configure PORTD as digital
    ANSELA = 1;                 // Configure RA0 as analog
    TRISD = 0;                  // Configure PORTD as outputs
    TRISA = 1;                  // Configure RA0 as input

    //
    // Configure A/D converter. Channel 0 (RA0, or AN0) is used in this project.
    //
    ADCON2 = 0x80;              // Right justify the result

    for(;;)                     // Endless loop
    {
        PORTD = 0;              // Clear all LEDs to start with
        Vm = Adc_Read(0);       // Read from channel 0 (AN0)
        mV = (Vm * 5000) >> 10; // mV = Vm * 5000/1024

        //
        // Find which LED to turn ON
        //
        if(mV > 0 && mV <= 1000)  // Between 1-2 V
        {
            LED01V = 1;         // Turn ON LED0-1 V
        }
        else if(mV > 1000 && mV <= 2000)  // Between 2-3 V
        }
```

Figure 5.63: mikroC Pro for PIC Program Listing.