
## 7.6.6.3 Initialize and Configure the PWM Module and Generators

Perform the following operations to fulfill this initialization and configuration:

- 1. Configure the PWM generator for countdown mode with immediate updates to the parameters.
    - a. Write the PWM1CTL register with a value of 0x00000000 (see Section 7.6.3.1).
    - b. Write the PWM1GENA register with a value of 0x0000008C (see Section 7.6.3.6).
    - c. Write the PWM1GENB register with a value of 0x0000080C (see Section 7.6.3.7).
- 2. Set the period for the counter. For a 5 kHz input frequency, the period = 1/5000, or 200 µs. The PWM clock source is 20 MHz. Thus there are 20 MHz/5 kHz = 4000 clock ticks per period.
    - a. Use this value to set the PWM1LOAD register. In Count-Down mode, set the LOAD field in the PWM1LOAD register to the requested period minus one (4000 - 1 = 3999).
- 3. Set the pulse width of the M1PWM4 pin for a 25 % duty cycle. Write the PWM1CMPA register with a value of 3000.
- 4. Set the pulse width of the M1PWM5 pin for a 75 % duty cycle. Write the PWM1CMPB register with a value of 1000.
- 5. Start the counters in PWM1 generator 2. Write the PWM1CTL register with a value of 0x00000001.
- 6. Enable PWM outputs. Write the PWMENABLE register with a value of 0x00000003.

In the above configuration operations, steps 1, 3, and 4 are easy to be confused. Let’s have a closer look at these steps.

Refer to Sections 7.6.3.6 and 7.6.3.7 for PWM1GENA and PWM1GENB registers. To generate a pwmA signal for the Comparator A Down mode, the bit fields ACTCMPAD (bits 7:6), ACTLOAD (bits 3:2), and ACTZERO (bits 1:0), are important and need to be configured. As shown in Figure 7.46, in order to make the pwmA a Low when the counter matches the value in the PWM1CMPA register when it is counting down, the bit field ACTCMPAD (bits 7:6) should be set to 0x2 (10). In order to make the pwmA a High when the counter matches the LOAD value in the PWM1LOAD register, the bit fields ACTLOAD (bits 3:2) should be set to 0x3 (11). For the counter equaling 0, no action should be taken, and therefore the bit fields ACTZERO (bits 1:0) should be 0x00 (00). So the PWM1GENA register should be initialized to 0x008C.

![](img/29c1e26d256d271a32813b5132218e81_549_0.png)

Figure 7.46. The initialization and configuration process for the PWM Module0.

Similarly for the PWM1GENB register, in order to make the pwmB output a Low when the counter matches the value in the PWM1CMPB register when it is counting down, the bit field ACTCMPBD (bits 11:10) should be set to 0x2 (10). In order to make the pwmB a High when the counter matches the LOAD value in the PWM1LOAD register, the bit fields ACTLOAD (bits 3:2) should be set to 0x3 (11). For the counter equaling 0, no any action should be taken, and therefore the bit fields ACTZERO (bits 1:0) should be 0x0 (00). Thus the PWM1GENB register should be initialized to 0x080C.

For the PWM1CTL register, since we do not use any fault source and condition, any debug with local synchronization mode, and any immediate update mode with disabling this PWM generator block, all bit fields are 0. The point to be noted is that in order to initialize and configure any PWM generator, the generator must be first disabled. No any PWM generator can be configured when it is enabled.

For steps 3 and 4, a 25% duty cycle is calculated as 4000 * 0.75 = 3000. A 75% duty cycle is 4000 * 0.25 = 1000. Refer to Figure 7.46: The higher the duty cycle value, the lower the setup value installed in the PWM1CMPA or PWM1CMPB registers. This is just opposite to the common sense.

In step 5, after the PWM generator has been configured, the PWM1CTL is set by 0x01 to enable this generator. In step 6, the PWM Master Control register PWMENABLE register is configured with 0x03 to enable the pwm0A' signal of output to the M1PWM4 pin and enable the pwm0B' signal to output to the M1PWM5 pin, respectively.

Now let's have a look at the hardware configuration of the PWM modules in the EduBASE ARM® Trainer since we may use this trainer to connect to some motors via PWM modules.

## 7.6.7 PWM Module Architecture in the EduBASE ARM® Trainer

In the EduBASE ARM® Trainer, a quad half-H-bridge motor driver TB6612FNG is used to support and interface PWM modules to control and drive two servo or DC motors. A functional block diagram and hardware connection between the PWM modules and this motor driver TB6612FNG is shown in Figure 7.47. Table 7.34 shows the input and output relationship for this motor driver.

![](img/29c1e26d256d271a32813b5132218e81_550_0.png)

Figure 7.47. The hardware configuration of the PWM driver TB6612FNG.

### Table 7.34. Input and output of the TB6612FNG driver.

| IN1 | IN2 | PWM | STBY | OUT1 | OUT2 | MODE |
|---|---|---|---|---|---|---|
| H | H | H/L | H | L | L | Short Brake |
| L | H | H | H | L | H | CCW |
| | | L | H | L | L | Short Brake |
| H | L | H | H | H | L | CW |
| | | L | H | L | L | Short Brake |
| L | L | H | H | OFF (High Impedance) | | Stop |
| H/L | H/L | H/L | L | OFF (High Impedance) | | Standby |

Each TB6612FNG driver has two control and driver blocks and each block can be used to drive one servo or DC motor. Therefore totally two motors can be driven by using this driver.

As shown in Figure 7.47 and Table 7.34, each control block in the TB6612FNG driver has three inputs and two outputs:

- Two inputs, IN1 and IN2, are used to control the rotating direction of the motor. When the input value is IN1 = L and IN2 = H (01), the motor is rotated in the counter-clockwise direction when the PWM is in High pulse. When IN1 = H and IN2 = L (10), the motor is rotated in the clockwise direction as a High pulse is obtained from the PWM input.
- The PWM input is used to control the rotating speed of the motor. The longer or the wider the High pulse, the higher of the motor rotating speed.
- Two outputs, OUT1 and OUT2, are directly connected to a motor to provide the driving power to the motor.
- The Standby signal STBY should always be High to make the driver work. If this signal is Low, it makes the driver to stand by with high output impedances on two outputs.

Now we are ready to build our example project to use PWM modules to control some DC motors to test the control and driving ability of the PWM modules.

## 7.6.8 Build an Example PWM Programming Project

In this example project, we need to use a DC motor fan (model number: EE8025152-000U-999) as our target motor to drive. The hardware connection is shown in Figure 7.48. The hardware and software configuration for this example project include:

- We use the first control and driving block, block A, in this motor driver TB6612FNG to control and drive our target 12V DC motor and fan.
- The DC motor with a fan is a 12-V DC motor with single rotating direction.
- The GPIO Ports and pins to be used include:
    - PF1 is used to provide the PWM driving signal to the motor (PWMA).
    - PB0 (AIN1) and PB1 (AIN2) are used to provide the rotating direction signal (PB1 : PB0 = 01 ← CW and PB1 : PB0 = 10 ← CCW) for the motor. In this project, we use the first rotating direction PB1:PB0 = 01 since the motor can be rotated in a single direction.
    - Connect the DC motor to two blue interfacing blocks M1 and M2 in the EduBASE ARM® Trainer with positive (red color) wire to M1 and reference (black color) wire to M2.
    - Connect an external 12V DC power supply to the blue block T3 with positive wire to the + terminal on the T3.
    - Change the jumper on the J4 to connect 1 and 2 pins together on the J4 to connect the external power supply to the TB6612FNG motor driver.

![](img/29c1e26d256d271a32813b5132218e81_552_0.png)

Figure 7.48. Hardware configurations for the example project.

In this example project, we use Module 1 PWM Generator 2 (M1PWM5) to generate a duty-modified PWM signal to control this DC motor via pwm2B' (PWM5) pin (refer to Figure 7.41) since the PF1 pin is connected to this pwm2B' output pin for this generator in the EduBASE Trainer. The system clock we used is 40 MHz; after dividing by 2, a 20 MHz clock is applied for the PWM module 1. The input frequency to the counter is 5 kHz. Now let's start to create this project DRAPWM.

## 7.6.8.1 Create a PWM Application Project DRAPWM

In this example project, we use Direct Register Access (DRA) method to implement the PWM peripheral to control a DC motor. Let's create a new MDK-ARM μVision5 project DRAPWM under the folder C:\ARM Class Projects\Chapter 7, and add a new C file named DRAPWM.c into this project.

Enter the codes shown in Figure 7.49 into this source file. Let's have a closer look at this piece of codes to see how works.

- 1. The code lines 4~7 are used to declare some useful header files used in this project.
- 2. In line, a user defined function Delay() is declared and this function is used to delay some time for the project to keep the LEDs on as the project runs.
- 3. Two local variables, pw and RCC, are declared at the beginning of this main program.
- 4. The codes in lines 12~13 are used to set up the system clock to be used for this project. The SYSCTL_SYSDIV_5 is used to divide the PLL clock output by 5 to get a 40 MHz clock.
