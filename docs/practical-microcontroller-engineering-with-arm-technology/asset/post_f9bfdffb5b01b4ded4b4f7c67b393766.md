
- 9. Enable and set up a clock source for GPIO Ports D and F using an OR operation via the code SYSCTL_RCGC2_R = SYSCTL_RCGC2_GPIOD|SYSCTL_RCGC2_GPIOF;.
- 10. Set up three pins, PF3~PF1 on the GPIO Port F, to output pins using the code line GPIO_PORTF_DIR_R = 0xE;.
- 11. Enable three pins, PF3~PF1, to work as digital function pins via the code line GPIO_PORTF_DEN_R = 0xE;.
- 12. Use the similar codes to configure the pin PD1 as an input pin and enable this pin to perform digital function. A 0 should be assigned to the pin to configure that pin as an input pin.
- 13. Use five GPIO interrupt-related registers, GPIO_PORTD_IS_R, GPIO_PORTD_IBE_R, GPIO_PORTD_IEV_R, GPIO_PORTD_ICR_R, and GPIO_PORTD_IM_R, to configure PD1 as a HIGH-level triggered interrupt, clearing the previous interrupt on this pin and unmasking this pin. All of these registers should be set to 0x2 except for the IBE register that should be reset to 0. The pin PD1 is corresponding to bit 2 (0x2) in the Port D data register.
- 14. Use NVIC Priority Register NVIC_PRI0_R to set up the priority level for the GPIO Port D as 3. The code could be NVIC_PRI0_R = 0x60000000;
- 15. Use NVIC Set Enable Register NVIC_EN0_R to enable the GPIO Port D to be triggered by an interrupt source. The GPIO Port D is located at bit 3 in the NVIC_EN0_R register, and this bit should be set to 1 (0x8).
- 16. Use an intrinsic function __enable_irq(); to globally enable all interrupts.
- 17. Use an infinite while() loop to wait for any interrupt to occur. During the waiting time, the three-color LED connected to PF3~PF1 in the TM4C123GXL EVB should be turned off, and therefore the GPIO_PORTF_DATA_R should be reset to 0 (0x0).
- 18. Now you need to develop the codes for the interrupt handler, GPIO_Handler(). Use the code void GPIO_Handler(void) to start this handler.
- 19. Inside this handler, you need to turn on the three-color LED via PF3~PF1 pins. In fact, you need to set these three bits to 1 to turn on this LED. Equivalently, sending 0xE to the GPIO_PORTF_DATA_R can complete this job.

### 5.1.4 Demonstrate Your Program by Testing the Running Result

Now you can compile your program by going to Project->Build target menu item. However, before you can compile your project, you need to set the correct path for all header files you used in the project to enable the compiler to know where these files are located. Perform the following operations to include this header file path in your project:

- Go to the Project/Options for Target 'Target 1' menu item.
- Then click on the C/C++ tab.
- Go to the Include Paths box and browse to the folder where our header file tm4c123gh6pm.h is located, which is C:\ti\TivaWare_C_Series-2.0.1.11577\incl. Select this folder and click on the OK button.

Before you can download your program into the flash ROM in the EVB, make sure that the debugger you are using is the Stellaris ICDI. You can do this checking as follows:

- Go to Project/Options for Target 'Target 1' menu item to open the Options wizard.
- On the opened Options wizard, click on the Debug tab.
- Make sure that the debugger shown in the Use: box is Stellaris ICDI. Otherwise you can click on the dropdown arrow to select this debugger from the list.

Perform the following operations to run your program and check the running results:

- Go to Flash/Download menu item to download your program into the flash ROM.
- Go to Debug/Start/Stop Debug Session to begin debugging your program. Click on the OK button on the 32-KB memory size limitation message box to continue.
- Then go to Debug/Run menu item to run your program.
- As the project runs, you can press the SW4 position switch and the three-color LED on the TM4C123GXL EVB will be on, and it will be off as you release the SW4 switch.
- Go to Debug/Start/Stop Debug Session to stop your program.

Based on these results, try to answer the following questions:

- Can you tell me what color is displayed on this three-color LED? Why?
- Why are there no codes used to initialize and set up the system clock for this project? What is the default system clock?
- What did we learn from this project?

## 5.2 Lab5_2

### 5.2.1 Goal

This project enables students to build a high-level-triggered interrupt on GPIO PD2 pin by using the CMSIS Core macros defined for NVIC Interrupt Control Registers to access and control a single LED PB0 with a DIP switch 2 in the EduBase Trainer. A 400 Hz signal is also sent to the speaker to make a sound for this interrupt.

### 5.2.2 Data Assignment and Hardware Configuration

It can be found from Figure 5.11 that the DIP switch 2 is connected to the PD2 pin, the LED PB0 is connected to the PB0 pin, and the speaker is connected to the PC4 pin of the GPIO Ports in the TM4C123GXL EVB. To enable and set the clock for these three GPIO Ports, the following data and registers should be used:

- Bits 1, 2, and 3 in the RCGC2 register should be set to 1 to enable Ports B, C, and D (refer to Figure 4.28).
- Bit 2 in the Port D Direction register should be reset to 0 to enable PD2 to work as an input pin, bit 4 in the Port C Direction register should be set to 1 to enable PC4 pin to work as an output pin, and bit 0 in the Port B Direction register should be set to 1 to enable PB0 pin to work as an output pin.

### 5.2.3 Development of the Project

Follow the steps below to develop this project. Only a C code source file is used in this project since this project is simple. Create the project and develop the C source file with the following steps:

- 1. Create a new folder Lab5_2 under the folder C:\ARM Lab Projects\Chapter 5 in the Windows Explorer.
- 2. Open the Keil® ARM®-MDK µVision5, create a new project named Lab5_2, and save this project into the folder Lab5_2 created in step 1.
- 3. On the next wizard, you need to select the device (MCU) for this project. Expand three icons, Texas Instruments, Tiva C Series, and TM4C123X Series, and select the target device TM4C123GH6PM from the list by clicking on it. Click on the OK to close this wizard.
- 4. Next the Software Components wizard is opened, and you need to set up the software development environment for your project with this wizard. Expand two icons, CMSIS and Device, and check the CORE and Startup checkboxes in the Sel. column, and click on the OK button since we need these two components to build our project.

### 5.2.4 Development of the C Source File

- 1. In the Project pane, expand the Target folder and right click on the Source Group 1 folder and select the Add New Item to Group ‘Source Group 1’.
- 2. Select the C File (.c) and enter Lab5_2 into the Name: box, and click on the Add button to add this source file into the project.
- 3. Include the following header files into this source file first:
  - `#include <stdio.h>`
  - `#include "tm4c123gh6pm.h"`
  - `#include "tm4c123gh6pm.h"`
- 4. Create two user-defined functions, void Delay(int time) and void SetSound(int period), since we need to use these functions to generate a 400 Hz signal.
- 5. Inside the function Delay(), declare an integer local variable i that works as a loop count, and use for() loop to delay a period of time. The starting value for the loop count is 0, and the ending value is the input argument time.
- 6. Inside the function SetSound(), set PC4 to 1 to generate the first half-cycle of the 400 Hz signal by using the GPIO structure pointer (GPIOC->DATA = 0x10;). Then call the function Delay() to delay a period. Reset the PC4 to 0 to generate the second half-cycle of the 400 Hz signal by using another GPIO structure pointer (GPIOC->DATA=0x00). Call the function Delay() to delay another period.
- 7. Place the int main(void) to start the main program and put a starting brace under this main function to begin the main program.
- 8. Use the System Control structure pointer to set up the RCGCGPIO register to enable the GPIO Ports B, C, and D:
  `SYSCTL->RCGCGPIO = 0x08|0x04|0x02;`
- 9. Use the GPIO Port B structure pointer to set PB0 as an output pin (GPIOB->DIR) and enable its digital function (GPIOB->DEN). PB0 should be located at 0x1.
- 10. Use the GPIO Port C structure pointer to set PC4 as an output pin (GPIOC->DIR) and enable its digital function (GPIOC->DEN). PC4 should be located at 0x10.
- 11. Use the GPIO Port D structure pointer to set PD2 as an input pin (GPIOD->DIR) and enable its digital function (GPIOD->DEN). PD2 should be located at 0x4.
- 12. Use the GPIO Port D structure pointer to configure PD2 as a HIGH-level-triggered interrupt pin. Five interrupt control registers should be used, including GPIOIS->IS, GPIOIBE->IBE, GPIOIEV->IEV, GPIOICR->ICR, and GPIOIM->IM. PD2 should be located at 0x4.
- 13. Use the NVIC structure pointer (NVIC->IP[3]) to set up the priority level for the Port D as priority level 3. Refer to Tables 5.5, 5.11 and 5.12 to get more details about this setting.
- 14. Use the NVIC structure pointer (NVIC->ISER[0]) to enable the Port D interrupt. Refer to Tables 5.5, 5.11, and 5.12 to get more details about this setting.
