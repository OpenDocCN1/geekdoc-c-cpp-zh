+   4. Using GPIO API functions to configure and initialize GPIO Ports D to enable PD0 on Port D as an input pin since it is connected to a position switch SW5 in the Trainer.
+   5. Using GPIO API functions to initialize pin PD0 on the GPIO Port D as a falling-edge-detected interrupt source. This initialization process includes the priority level setup using NVIC API function and port enable functions.
+   6. Using GPIO Interrupt-related API function GPIOIntRegister() to register the interrupt handler to enable processor to know this handler.
+   7. Using NVIC API functions to globally enable all interrupts in the system.
+   8. Developing the codes for the interrupt handler to respond to the PD0 interrupt to toggle 4 LEDs in the Trainer and a three-color LED in the TM4C123GXL EVB. The PD0 interrupt flag should also be cleared in this interrupt handler.

Now let's start our sample project developing process.

# 5.4.4.4 Create a New Project SDInt and Add the C Code File

Refer to Sections 4.5.7.2.5.1 and 4.5.7.2.52 in Chapter 4 to create a new µVersion5 project named SDInt. Because this project is simple, no header file is needed.

Refer to Section 4.5.7.2.5.3 in Chapter 4 to create a new C File named SDInt . c and add it into the project SDInt . Enter the codes shown in Figure 5.24 into this file.

Let's have a closer look at this file to see how it works.

+   - Some system header files, such as `<stdint.h>`, `<stdbool.h>` and "tm4c123gh6pm.h", are declared first to enable the compiler to know most integer and Boolean data types used in this project. All GPIO Ports and all CMSIS Core macros of the NVIC Interrupt Control Registers are defined in the eighth header file, and we need to use them to initialize and configure system clock and enable GPIO Ports B, D, and F. The header files between lines 6 and 10 include all definitions for memory mapping addresses for peripherals, system control macros, GPIO macros, and GPIO interrupt-related macros.
+   - In line 12, the interrupt handler for Port D is declared. This declaration is necessary since we need to use `GPIOIntRegister()` to register this handler in line 22. Therefore we need to enable the compiler to know this handler before we can register it.
+   - The main program starts at line 13.
+   - The system clock is generated in line 15 with the clock setting parameters as follows: the PLL is used with a user divider of 10, and the main oscillator is adopted with the 16 MHz crystal as the clock source. The system clock used for this project is 400 MHz/10 / 2 = 20 MHz.
+   - The code lines between 16 and 18 are used to set up the clock for three GPIO Ports, Ports B, D, and F, and enable these ports. Refer to Section 4.5.7.3.1 in Chapter 4 to get more details about this System Control API function.
+   - Two GPIO API functions, `GPIOIntTypeGPIOOutput()` and `GPIOIntTypeGPIOInput()`, are used in lines 19–21 to configure PF3, PF2, and PF1 as output pins, PB3–PB0 as output pins, and PD0 as an input pin. Since PF3–PF1 are connected to a three-color LED in the TM4C123GXL EVB and PB3–PB0 are connected to four LEDs in the EduBASE Trainer, PD0 is connected to a position switch SW5 in the EduBASE Trainer.
+   - In line 22, a GPIO interrupt-related API function `GPIOIntRegister()` is called to register the interrupt handler used for the GPIO PD0 falling-edge-detected interrupt, and