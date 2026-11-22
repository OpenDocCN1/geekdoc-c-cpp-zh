
The following codes are used to configure and set up PWM Module 1 Generator 2 or M1PWM5 pin to enable it to output a PWM signal.

- 17. Disable the PWM1_2B or M1PWM5 pin by assigning 0x0 to the PWM Module 1 Generator 2 Control Register macro PWM1_2_CTL.
- 18. Configure the PWM Module 1 Generator 2 register PWM1GENB by assigning a value of 0x0000080C to the PWM1GENB register macro (PWM1_2->_2_GENB). This configuration enables the M1PWM5 pin to output High when the counter equals the LOAD value and output Low when the counter matches the CMPB value when it is counting down.
- 19. Load the period value 3999 (4000-1) to the PWM1 LOAD register (PWM1_2->_2_LOAD).
- 20. Enable the PWM1_2B or M1PWM5 pin by assigning 0x1 to the PWM Module 1 Generator 2 Control Register macro PWM1_2->_2_CTL.
- 21. Enable the PWM1 module by assigning 0x20 to the PWM Master Control register macro PWM1->ENABLE (refer to Section 7.6.4.2.1 to get more details about this register).

The following codes are used to initialize and configure GPIO Ports B, D, and F.

- 22. Configure the PF1 pin to work as an output and digital function pin by assigning appropriate values to the Port F Direction and Digital Enable registers (GPIOF->DIR and GPIOF->DEN).
- 23. Configure the PF1 pin to work as an alternate function. M1PWM5 output pin, by assigning an appropriate value to the GPIO Port F AFSEL register GPIOF->AFSEL (refer to Figure 7.2 and Table 7.1 in Section 7.2 to get more details about this register).
- 24. Configure PF1 pin to work as a PWM output pin by assigning 0x00000050 to the Port F Port Control register macro GPIOF->PCTL.
- 25. Disable analog function on PF1 pin by ANDing and assigning (&=) an inverse value of 0x02 to the Port F Analog Mode Select register macro GPIOF->AMSEL.
- 26. Configure PD3~PD0 pins to work as input and digital function pins by assigning appropriate values to the Port D Direction and Digital Enable registers (GPIOD->DIR and GPIOD->DEN).
- 27. Configure PB1~PB0 pins to work as output and digital function pins by assigning appropriate values to the Port B Direction and Digital Enable registers (GPIOB->DIR and GPIOB->DEN).
- 28. Set PB0 to 1 to make AIN1 as HIGH to enable DC motor to rotate in the CW direction. This setup can be accomplished by assigning 0x1 to the Port B DATA register.
- 29. Clear the Port D by assigning 0x0 to the Port D DATA register.

The following codes are used to monitor two switch buttons SW2 and SW3 to perform related duty cycle increment or decrement operations based on these two buttons.

- 30. An infinite while( ) loop is used to start this process.
- 31. First read the GPIO Port D DATA register and assign the reading value to the RCC variable.
- 32. Use the if( ) selection structure to check whether the SW2 is pressed (PD3 = 1) or the SW3 is pressed (PD2 = 1). The first checking condition is (RCC & 0x8) and the second checking condition is (RCC & 0x4).
- 33. If the first checking condition is true, the SW2 is pressed. The variable pw is incremented by 1. If this value is greater than 3999, adjust it to 3990. Then assign this pw value to the PWM Module 1 Generator 2 Compare B register macro PWM1_2->_2_CMPB.
- 34. If the second checking condition is true, the SW3 is pressed. The variable pw is decremented by 1. If this value is less than 100, adjust it to 100. Then assign this pw value to the PWM Module 1 Generator 2 Compare B register macro PWM1_2->_2_CMPB.
- 35. Call Delay(1000) function to delay the program a period of time.
- 36. For the Delay() function, just put a blank for() loop to repeat looping a certain time.

### 7.3.6 Set Up the Environment to Build and Run the Project

The only environment to be set is to make sure that the debugger shown in the Use: box in the Debug tab under the Project/Options for Target 'Target 1' menu item is Stellaris ICDI. Otherwise you can click on the dropdown arrow to select this debugger from the list.

### 7.3.7 Demonstrate Your Program

Perform the following operations to run your program and check the running results:

- Go to Flash/Download menu item to download your program into the flash ROM.
- Go to Debug/Start/Stop Debug Session to begin debugging your program. Click on the OK button on the 32KB memory size limitation message box to continue.
- Then go to Debug/Run menu item to run your program.

As the project runs, when you pressed SW2 button, the duty cycle is incremented and the rotation speed of the DC motor becomes faster. As you pressed the SW3 button, the duty cycle is decreased and the rotating speed of the DC motor is reduced.

Based on these results, try to answer the following questions:

- When either SW2 or SW3 button is pressed as the project runs, the rotation speed of the DC motor is changed, going either up or down. Why has this happened?
- What did you learn from this project?

## 7.4 Lab7_4

### 7.4.1 Goal

This project allows students to build a PWM project using the Software Driver method to drive a DC motor with a modified-duty-cycle mode. In this project, some API functions provided by the TivaWare™ Peripheral Driver Library are utilized to simplify the coding process. Two switch buttons, SW4 and SW5 installed in the EduBASE ARM™ Trainer, are used as two trigger sources to change the duty cycle of the PWM output via M1PWM5 pin or PWM Module 1 Generator 2.

### 7.4.2 Data Assignment and Hardware Configuration

Refer to Section 7.6.8 and Figure 7.48 to configure and connect the hardware, including an external 12V DC power supply connected to terminal T3, a 12V DC motor with a fan connected to terminals M1 and M2, and a jumper wire connected between 1 and 2 on the jumper J4. The GPIO Ports and pins to be used in this project are as follows:

- PF1 is used to provide the PWM driving signal to the motor (PWMA) via M1PWM5.
- PB0 (AIN1) and PB1 (AIN2) are used to provide the rotating direction signal (PB1 : PB0 = 01 → CW and PB1 : PB0 = 10 → CCW) for the motor. In this project, we use the first rotating direction PB1 : PB0 = 01 since the motor can be rotated in a single direction.
- PD1 is connected to the switch button SW4 and PD0 is connected to the switch button SW5 in the EduBASE ARM™ Trainer (refer to Figure 7.3). Both PD1 and PD0 pins are Low if no any of these two buttons are pressed. However, a High is applied on either pin if either button is pressed.

### 7.4.3 Development of the Project

Using steps below to develop this project. Only a C source file is used in this project since it is not complicated. Create a new project with the following steps:

- 1. Create a new folder Lab7_4 under the folder C:\ARM Lab Projects\Chapter 7 in the Windows Explorer.
- 2. Open the Keil® ARM-MDK μVision5, create a new project named Lab7_4, and save this project in the folder Lab7_4 created in step 1.
- 3. On the next wizard, you need to select the device (MCU) for this project. Expand three icons, Texas Instruments, Tiva C Series, and TM4C123X series, and select the target device TM4C123GH6PM from the list by clicking on it. Click on the OK to close this wizard.
- 4. Next the Software Components wizard is opened, and you need to set up the software development environment for your project with this wizard. Expand two icons, CMSIS and Device, and check the CORE and Startup checkboxes in the Sel_1 column, and click on the OK button since we need these two components to build our project.

### 7.4.4 Development of the C Source File

- 1. In the Project pane, expand the Target folder and right click on the Source Group 1 folder and select the Add New Item to Group 'Source Group 1'.
- 2. Select the C File (.c) and enter Lab7_4 into the Name: box, and click on the Add button to add this source file into the project.
- 3. Include the following system header files and macros:
  - `#include <stdint.h>`
  - `#include <stdbool.h>`
  - `#include "inc/hw_memmap.h"`
  - `#include "inc/hw_types.h"`
  - `#include "inc/hw_gpio.h"`
  - `#include "driverlib/sysctl.h"`
  - `#include "driverlib/gpio.h"`
  - `#include "driverlib/pwm.h"`
  - `#define GPIO_PF1_M1PWM5 0x00050405`
- 4. Inside the main(void) program, declare three unsigned 32-bit integer local variables, ui32Load, uiInput, and uiPWM. The first variable is used to set up and maintain the LOAD value. The second one works as a temporary value holder for different inputs. The third one is used as a PWM value holder for the PWM GENB register.
- 5. Use the following macros to set up a 40 MHz system clock. ORing them together and assign it as an argument to the API function SysCtlClockSet().
  - SYSCTL_SYSDIV_5
  - SYSCTL_USE_PLL
  - SYSCTL_OSC_MAIN
  - SYSCTL_XTAL_16MHZ
- 6. Use the macro SYSCTL_PWMDIV_2 as an argument to call the function SysCtlPWMClockSet() to select the PWMDIV field as 2 to divide the system clock by 2 to get a 20 MHz PWM clock.
- 7. Use the macro SYSCTL_PERIPH_PWM1 as an argument to call the API function SysCtlPeripheralEnable() to enable the PWM Module 1.
- 8. Use the macro SYSCTL_PERIPH_GPIOB as an argument to call the API function SysCtlPeripheralEnable() to enable the GPIO Port B.
