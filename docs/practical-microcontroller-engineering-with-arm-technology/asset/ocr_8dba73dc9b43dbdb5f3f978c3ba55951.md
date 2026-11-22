+   5. Enable the PF1 pin to be committed by assigning an appropriate value to the GPIO Port F commit register via the instruction GPIO_PORTF_CR_R |=.

+   6. Lock the GPIOF commit register CR again by assigning an appropriate value to the GPIO Port F LOCK register via the instruction GPIOF_LOCK.

+   7. Disable the PWM1_2B or M1PWM5 output by assigning an appropriate value to the PWM1 CTL register via the instruction PWM1_2_CTL to enable this output to be configured.

+   8. Configure the PWM1 GENB register to generate High on LOAD and Low on CMPB down by assigning an appropriate value to the GENB register via the instruction PWM1_2_GENB.

+   9. Load the PWM1 LOAD register with the upper bound value 3999 via the instruction PWM1_2_LOAD.

+   10. Configure the PF1 pin as an alternate function pin by assigning an appropriate value to the GPIO Port F AFSEL register via the instruction GPIOF_AFSEL |=.

+   11. Configure the PF1 pin as the PWM1_2B or M1PWM5 PWM output pin by assigning an appropriate value to the PWM1 PCTL register via the instruction GPIOF_PCTL.

+   12. Disable the analog function on PF1 pin by assigning an appropriate value to the GPIO Port F AMSEL register via the instruction GPIOF_AMSEL &~.

+   13. Set up the PB0 pin as 0x1 to enable the motor to rotate in the CW direction.

# 10.4.5 Set Up the Environment to Build and Run the Project

Make sure that the debugger you are using is the Stellaris ICDI.

# 10.4.6 Demonstrate Your Program

Build and run the project if everything is fine.

As the project runs, the motor should rotate in the CW direction. Now use your hand and fingers to cover the photosensor Q1 in the EduBASE ARM Trainer; the motor should stop and the Blue color LED in the TMC4C123GXL EVB should be on. Also a 400 Hz audio signal is sent to the speaker to make some noises. The motor will continue to rotate as soon as your hand is removed from the photosensor. This is very similar to a robot controlled by the photosensor to enable it to move or stop.

Based on these results, try to answer the following questions:

+   • When the photosensor is not covered and the motor is rotating, the Green color LED in the TMC4C123GXL EVB should be on. But the color is not green, why?

+   • When the motor is stopped, it cannot be stopped immediately, why?

+   • What did you learn from this project?

# 10.5 Lab10_5

# 10.5.1 Goal

Program Lab10_5, or project ACMP1 enables students to design and implement the analog comparator module 1 to control and compare a sequence of analog input signals or waveforms with a programmable reference voltage to display the comparison results on a group of LEDs.

# 10.5.2 Data Assignment and Hardware Configuration

In this project, students need to build a project named ACMP1, which is very similar to the project ACMP0 built in Section 10.6.7 in Chapter 10.

The analog input connected to the Vin- or C1- still comes from the potentiometer VR2 via PE2 pin. But this analog input needs to be connected to the C1- input terminal in this project via the PC4 pin since the ACMP1 module is adopted now. The only modification in the hardware