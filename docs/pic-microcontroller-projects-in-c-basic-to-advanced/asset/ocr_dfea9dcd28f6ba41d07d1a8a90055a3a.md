# SIMPLE DICE

In this project 7 LEDs are connected to PORTC of a PIC18F45K22 microcontroller and the microcontroller is operated from an 8 MHz crystal. The LEDs are organized as the faces of a real dice. When a push-button switch connected to RB0 is pressed a dice pattern is displayed on the LEDs. The display remains in this state for 3 s and after this period the LEDs all turn OFF to indicate that a system is ready for the button to be pressed again.

In this program a pseudorandom number generator function is used to generate the dice numbers between 1 and 6.

```
/*
Author: Dogan Ibrahim
Date: August 2013
File: MIKROC-LEDs-1.C
**************************************************/
#define Switch PORTB.RB0
#define Pressed 0
//
// This function generates a pseudorandom integer number
// between 1 and Lim
//
unsigned char Number(unsigned char Lim, int Y)
{
  unsigned char Result;
  static unsigned int Y;
  Y = (Y * 32719 + 3) ^ 32749;
  Result = ((Y % Lim) + 1);
  return Result;
}
```

```
void main()
{
  unsigned char J, Pattern, Seed = 1;
  unsigned char DICE[] = {0x08,0x0D,0x22,0x0A,0x55,0x5D,0x77};
  ANSELC = 0;       // Configure PORTC as digital
  ANSELB = 0;       // Configure PORTB as digital
  TRISC = 0;        // Configure PORTC as outputs
  TRISB = 1;        // Configure RB0 as input
  PORTC = 0;        // Turn Off all LEDs
  for(;;)           // Endless loop
  {
    if(Switch == Pressed)   // Is switch pressed ?
    {
```

Figure 5.27: Modified mikroC Pro for the PIC Dice Program.