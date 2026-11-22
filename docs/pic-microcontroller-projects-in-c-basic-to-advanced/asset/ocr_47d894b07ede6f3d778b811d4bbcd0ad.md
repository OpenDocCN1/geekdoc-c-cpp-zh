# BIPOLAR STEPPER MOTOR ROTATION

In this project a 39HS model bipolar stepper motor is connected to PORTB of a PIC18F45K22 microcontroller through an A3967SLB type bipolar motor controller chip

The program rotates the motor clockwise 10 revolutions, stops for 5 s, and then rotates anticlockwise for 10 turns and stops.

39HS motor has step angle of 1.8 degrees, thus, a complete revolution requires 200 pulses (steps) to be sent to the motor. For 10 revolutions, we have to send 2000 pulses. The DIR input controls the direction of rotation.

Author: Dogan Ibrahim
Date: October 2013
File: MIKROC.BSTP.C

```
/******************************************************************/
#define ENABLE PORTB.RB0 // A3967SLB ENABLE input
#define STEP PORTB.RB1 // A3967SLB STEP input
#define RST PORTB.RB2 // A3967SLB RESET input
#define SLP PORTB.RB3 // A3967SLB SLEEP input
#define MS1 PORTB.RB4 // A3967SLB MS1 input
#define MS2 PORTB.RB5 // A3967SLB MS2 input
#define DIR PORTB.RB6 // A3967SLB DIR input
//
// This is the main program. The motor turns 10 revolutions clockwise with 1ms delay
// between each step. Then the motor stops for 5 seconds. The motor then rotates
// anticlockwise for 10 revolutions and then stops.
//
void main()
{
  unsigned int i;

  ANSELB = 0; // Configure PORTB as digital
  TRISB = 0; // Configure PORTB as digital

  // A3967SLB chip configuration
  //
  ENABLE = 0; // Enable the controller chip
  RST = 1; // Disable RESET
  SLP = 1; // Disable SLEEP
  MS1 = 0; // Full-step sequence
  MS2 = 0;
  STEP = 0; // Step = 0 to start with

  // First rotate clockwise 10 revolutions
  //
  DIR = 0;
  for(i = 0; i < 2000; ++)
  {

```

Figure 7.170: mikroC for the PIC Program.