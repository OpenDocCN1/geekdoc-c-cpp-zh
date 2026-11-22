
- 15. Use the MOV instruction to move the R0 into the SP to set up the SP to point to the written address WADDRESS.
- 16. Use the MOV instruction to move the argument #uidata to the register R2.
- 17. Use the STR instruction to store the data stored in the R2 into the SP with an immediate offset #uidata multiplied by 4. The reason to multiply by 4 is to align each data to a word (4 bytes). If you do not do this alignment, each data item would be a byte to be stored in each memory address.
- 18. Put an ending brace to finish this inline assembler block.
- 19. Put another ending brace to finish the first function.
- 20. Create the second C function named popdata() with one argument int uidata and returning a void value
- 21. Inside the function popdata(), create four local integer variables, R0, R1, R3, and SP.
- 22. Put an inline assembler sign, __asm, to tell the compiler that the following codes are assembly codes, not C codes.
- 23. Put a starting brace under the __asm inline assembler sign to start this assembler block.
- 24. Use the MOV instruction to move the WADDRESS into the register R0 (#WADDRESS).
- 25. Use the MOV instruction to move the RADDRESS into the register R1 (#RADDRESS).
- 26. Use the MOV instruction to move the R0 into the SP to set up the SP to point to the written address WADDRESS.
- 27. Use the LDR instruction to load data from the SP with an immediate offset #uidata multiplied by 4 into the register R3.
- 28. Use the STR instruction to store the data in the R3 into the R1 with an immediate offset #uidata multiplied by 4.
- 29. Put an ending brace to finish this inline assembler block. Put another ending brace to finish the second function.
- 30. Put int main(void) to start our main program and put a starting brace under this main function to begin our main program.
- 31. Declare a uint32_t local variable uiData.
- 32. Use a for loop with uiData as the loop counter, starting at 0 and ending at less than 10. Put a starting brace under this for loop to start this loop.
- 33. Call pushdata() function to perform the data pushing operation with the argument uiData.
- 34. Put an ending brace to finish this for loop block.
- 35. Use another for loop with the same argument uiData to call popdata() function to perform data popping operation.
- 36. Put another ending brace to finish the main program.

## 4.1.4 Demonstrate Your Program by Testing the Running Result

Now you can compile your program by going to Project|Build target menu item. However, before you can download your program into the flash memory in the EVB, make sure that the debugger you are using is the Stellaris ICDI. You can do this checking as follows:

- Go to Project|Options for Target 'Target 1' menu item to open the Options wizard.
- On the opened Options wizard, click on the Debug tab.
- Make sure that the debugger shown in the 'Use: box is Stellaris ICDI. Otherwise you can click on the dropdown arrow to select this debugger from the list.

Perform the following operations to run your program and check the running results:

- Go to the Flash/Download menu item to download your program into the flash ROM.
- Go to the Debug/Start/Stop Debug Session to begin debugging your program. Click on the OK button on the 32-KB memory size limitation message box to continue.
- Then go to Debug/Run menu item to run your program.
- To check your running result, do the following checks:
  - Click on the Memory 1 tab on the Memory window located at the lower-right corner of your screen.
  - Enter the address 0x20002000 into the Address : box and press the Enter key.
  - You can find that all 10 data items, from 0 to 9, have been stored in this piece of memory space (00 00 00 00 01 00 00 00 02 00 00 00 03 00 00 00 04 00 00 00 ...).
  - Enter another address 0x20003000 into the Address : box and press the Enter key again, and you would find the same result in that piece of memory space.
  - Go to Debug/Start/Stop Debug Session again to stop your program.

Based on these results, try to answer the following questions:

- Can you tell me whether these results are correct or not? If they are right, why are these data items arranged in this way?
- Can you modify your codes to remove all multiplied by 4 for each immediate offset? What is the result of your program after this modification?
- What did you learn from this project?

## 4.2 Lab4_2

### 4.2.1 Goal
This project is to build a C code program to access and control a single LED with a DIP switch in the EduBASE Trainer. Refer to Figure 4.39 to get more details about the hardware configuration for some popular peripherals installed in the EduBASE Trainer. In this lab, we try to use DIP switch 1 to control the LED PB0 with a combined programming model.

### 4.2.2 Data Assignment
It can be found from Figure 4.39 that the DIP switch 1 is connected to the PD3 pin and the LED PB0 is connected to the PB0 pin of the GPIO Ports in the TM4C123GXLV EVB. To enable and set the clock for these two GPIO Ports, the following data and registers should be used:

- Bits 1 and 3 in the RCGC2 register should be set to 1 to enable Port B and Port D (refer to Figure 4.28).
- Bit 3 in the Port D Direction register should be reset to 0 to enable PD3 to work as an input pin, and bit 0 in the Port B Direction register should be set to 1 to enable PB0 to work as an output pin.

### 4.2.3 Development of the Project and the Header File
Following the steps below to develop this project. Both the header and C source files are used in this project since this project is a little more complicated. Create the project and develop the header file with the following steps:

- 1. Create a new folder Lab4_2 under the folder C:\ARM Lab Projects\Chapter 4 in the Windows Explorer.
- 2. Open the Keil® ARM-MDK μVersion5 and go to Project|New μVision Project menu item to create a new μVision Project. On the opened wizard, browse to our new folder Lab4_2 that is created in step 1 above. Enter Lab4_2 into the File name box and click on the Save button to create this project in the folder Lab4_2 created in step 1.
- 3. On the next wizard, we need to select the device (MCU) for this project. Expand three icons, Texas Instruments, Tiva C Series and TM4C123x Series, and select the target device TM4C123GH6PM from the list by clicking on it. Click on the OK to close this wizard.
- 4. Next the Software Components wizard is opened, and you need to set up the software development environment for your project with this wizard. Expand two icons, CMSIS and Device, and check the CORE and Startup checkboxes in the Sel. column, and click on the OK button since we need these two components to build our project.
- 5. In the Project pane, expand the Target folder and right click on the Source Group 1 folder and select the Add New Item to Group 'Source Group 1'.
- 6. Select the Header File (.h) and enter Lab4_2 into the Name : box, and click on the Add button to add this header file into the project.
- 7. On the top of this header file, first let's include two system header files, <stdint.h> and <stdbool.h>.
- 8. Using the #define macros to define the following constants to be used in this project:

| Macro | Definition |
|---|---|
| #define SYSCTL_RCGC2_R | (((volatile uint32_t *)0x400FE108)) |
| #define GPIO_PORTD_DATA_R | (((volatile uint32_t *)0x400073FC)) |
| #define GPIO_PORTE_DATA_R | (((volatile uint32_t *)0x400243FC)) |
| #define SYSCTL_RCGC2_GPIOB | 0x00000002//Port B Clock Gating Control |
| #define SYSCTL_RCGC2_GPIOD | 0x00000008//Port D Clock Gating Control |

The top three macros can be found from the system header file tm4c123gh6pm.h that is located at the folder C:\ti\TivaWare_C_Series-2.0.1.11577\inc in your host computer.

### 4.2.4 Development of the C Source File

- 1. In the Project pane, expand the Target folder and right click on the Source Group 1 folder and select the Add New Item to Group 'Source Group 1'.
- 2. Select the C File (.c) and enter Lab4_2 into the Name : box, and click on the Add button to add this source file into the project.
- 3. Include the following header files into this source file first:
  - “Lab4_2.h”
  - “inc/hw_memmap.h”
  - “inc/hw_types.h”
  - “driverlib/gpio.h”
  - “driverlib/sysctl.h”
- 4. Place the int main(void) to start our main program and put a starting brace under this main function to begin our main program.
- 5. Declare a uint32_t local variable ui32Input and a bool variable res to receive and hold the returning values for calling some GPIO API functions later.
- 6. Use the system control API function SysCtlClockSet() to setup the clock for our project with the following arguments:
  - SYSCTL_SYSDIV_10|SYSCTL_USE_PLL|SYSCTL_XTAL_16MHZ|SYSCTL_OSC_MAIN
