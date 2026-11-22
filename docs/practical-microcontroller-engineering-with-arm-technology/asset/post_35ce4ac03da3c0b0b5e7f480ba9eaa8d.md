
- 11. Use the NVIC structure pointer to setup the interrupt priority level of PF4 pin as 5, and enable this pin based on its IRQ number with the following codes:

   ```
   NVIC->IP[30] = 0xA0; //set interrupt priority to 5
   NVIC->ISER[0] = 0x40000000; //enable IRQ30
   ```

   Refer to Tables 5.5 and 5.9-5.12 to get more details about these bit values.

- 12. Call the intrinsic function __enable_irq() to globally enable all interrupts.

- 13. Use an infinite while() loop to wait for any interrupt to occur. During this waiting period, all four LEDs, PB0-PB3, at the EduBASE Trainer should be turned off by sending 0x00 to the GPIO Port B Data Register (GPIOB->DATA).

- 14. Now let's develop the codes for our first user-defined function Ports_Init(). The purpose of this function is to:

   - a. Configure four lower pins, PB3-PB0, on the GPIO Port B as output pins and enable the digital function for those pins. Those pins are numbered as 0xF.

   - b. Configure one pin, PC4, on the GPIO Port C as an output pin and enable the digital function for that pin. This pin is numbered as 0x10.

   - c. Configure one pin, PD0, on the GPIO Port D as an input pin and enable the digital function for that pin. This pin is numbered as 0x01.

   - d. Configure one pin, PF4, on the GPIO Port F as an input pin and enable the digital function for that pin. This pin is numbered as 0x10.

   - e. Configure pin PF4 to work as a pull-up mode to enable the SW1 to connect to a pull-up resistor to work properly to provide either HIGH or LOW input signals.

   The point to be noted is in step (e) above. When using the PF4 pin that is connected to a user switch SW1 in the TM4C123GXL EVB as an input pin to receive any interrupt, the PF4 pin by default is connected to the SW1 in an open-collector mode, which means that the PF4 is in the tri-state and the SW1 must be configured by software to either in the pull-up or the pull-down connection mode to enable the SW1 to act as a normal switch to generate a HIGH or a LOW voltage output signal to the PF4 pin. To do this, program the GPIO Port F with its PUR register as GPIOF->PUR = 0x10;. This coding is very important and the SW1 may not work if you missed this code line.

- 15. The codes for the second function Delay() are:

   ```c
   void delay(int time)
   {
     int i;
     for(i = 0; i < time; i++);
   }
   ```

- 16. The codes for the third function SetSound() are:

   ```c
   void SetSound(int period)
   {
     GPIOC->DATA = 0x10; //send high half-cycle
     Delay(period);
     GPIOC->DATA = 0x00; //send low half-cycle
     Delay(period);
   }
   ```

- 17. The codes for the GPIO Port D handler are:

   ```c
   void GPIOD_Handler(void)
   {
       GPIOB->DATA = 0x6;        //turn on LED PB1 & PB2 in Trainer
       SetSound(25000);          //send 400 Hz signal to speaker
   }
   ```

- 18. The codes for the GPIO Port F handler are:

   ```c
   void GPIOF_Handler(void)
   {
       GPIOB->DATA = 0x9;        //turn LED PB0 & PB3 in Trainer
       SetSound(25000);          //send 800 Hz signal to speaker
   }
   ```

## 5.3.5 Set Up the Include Path

Now you need to include the system header files by adding the include path. Perform the following operations to include the header file TM4C123GH6PM.h in your project:

- Go to the Project/Options for Target 'Target 1' menu item.

- Then click on the C/C++ tab.

- Go to the Include Paths box and browse to the folder where our header file TM4C123GH6PM.h is located, which is C:\Keil_v5\ARM\Pack\Keil\TM4C_DFP\1.0.0\Device\Include\TM4C123. Select this folder and click on the OK button.

Now you can compile your program by going to the Project/Build target menu item. However, before you can download your program into the flash ROM in the EVB, make sure that the debugger you are using is the Stellaris ICDI. You can do this checking as follows:

- Go to Project/Options for Target 'Target 1' menu item to open the Options wizard.

- On the opened Options wizard, click on the Debug tab.

- Make sure that the debugger shown in the Use: box is Stellaris ICDI. Otherwise you can click on the dropdown arrow to select this debugger from the list.

## 5.3.6 Demonstrate Your Program

Perform the following operations to run your program and check the running results:

- Go to the Flash/Download menu item to download your program into the flash ROM.

- Go to the Debug/Start/Stop Debug Session to begin debugging your program. Click on the OK button on the 32-KB memory size limitation message box to continue.

- Then go to the Debug/Run menu item to run your program.

As the project runs, the LEDs PB1 and PB2 will be ON and a 400 Hz signal is sent to the speaker when you press and hold down the position switch SW5 in the EduBASE Trainer. But both LEDs will be OFF when you release SW5. This means that a high-level-triggered interrupt occurs when the SW5 is pressed. The LEDs PB0 and PB3 will be ON and an 800 Hz signal is sent to the speaker when you press and hold down the user switch SW1 in the TM4C123GXL EVB. This means that a low-level-triggered interrupt occurs when the SW1 is pressed. Based on these results, try to answer the following questions:

- Now try to press and hold down the switch SW1 first, and then press and hold SW5. What happened? Why?

- Now try to press and hold down the switch SW5 first, and then press and hold SW1. What happened? Why?

- What did you learn from this project?

## 5.4 Lab_5_4

### 5.4.1 Goal

This project is similar to Lab5_3 but it provides students with another way to use both PD0 and PF4 pins to handle two level-triggered interrupts to control two different sets of LEDs, PB0 and PB3, PB1 and PB2, in the EduBASE Trainer. In this project, students need to use the NVIC Set Priority Grouping and NVIC Encoder Priority functions to configure two interrupts coming from GPIO Ports D and F to replace the CMSIS NVIC->IRQ[] macros to set up the priority levels for these two interrupts.

### 5.4.2 Data Assignment and Hardware Configuration

Refer to project Lab5_3 above to get details about the hardware configurations for this project. In this project, students need to use two NVIC API functions to configure and set up the priority levels for PD0 and PF4. These functions are as follows:

- 1. void NVIC_SetPriorityGrouping(uint32 PriorityGroup). This function can be used to split the three-priority group used in the TM4C123GH6PM MCU system into two regions: the group priority and the sub-priority. Only four possible group levels (PriorityGroup) are available in the TM4C123GH6PM MCU system (refer to Table 5.7), which are:
   - Group 4: Bits 7~5 work as group bits, no bit (0 bit) works as the sub-priority bit.
   - Group 5: Bits 7~6 work as group bits, bit 5 (1 bit) works as the sub-priority bit.
   - Group 6: Bit 7 works as group bit, bits 6~5 (2 bits) work as the sub-priority bits.
   - Group 7: No bits work as group bit, bits 7~5 (3 bits) work as the sub-priority bits.
   - In this project, students are recommended to use group 5 to make 2 bits, bits 7~6, as group bits (4 group options) and 1 bit, bit 5, as a sub-priority bit (1 sub-priority option).

- 2. uint32_t NVIC_EncodePriority(uint32_t PriorityGroup, uint32_t GroupPriority, uint32_t SubPriority). This function is used to generate encoded priority levels for GroupPriority and SubPriority under the same group. The smaller the number, the higher the priority level. In this project, students are recommended to use 2 as the group priority level for PD0 and 3 as the group priority level for PF4, but both have the same sub-priority level of 1. Then students can change these priority levels to make both pins have the same group priority level but different sub-priority levels.

### 5.4.3 Development of the Project

Refer to 5.3.3 and 5.3.4 in Lab5_3 part to create a new project Lab5_4 and add a new C code file Lab5_4.c into this project. Copy all codes in the file Lab5_3.c and paste them into the Lab5_4.c file. Perform the following modifications to this file:

- 1. Before the code lines to set priority and enable PD0, use the NVIC_SetPriorityGrouping() function to set the priority group to 5 for both PD0 and PF4 interrupt sources.

- 2. Replace the code line NVIC->IPR[3] = 0x60; with NVIC_SetPriority(GPIOF_IRQn, NVIC_EncodePriority(5, 2, 1));

- 3. Replace the code line NVIC->IPR[30] = 0xA0; with NVIC_SetPriority(GPIOF_IRQn, NVIC_EncodePriority(5, 3, 1));
