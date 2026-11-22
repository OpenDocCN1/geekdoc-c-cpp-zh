
- The codes in lines 6~8 are to enable the GPIO Port B and configure the lower 4 pins as the digital output pins since these pins are connected to 4 LEDs in the EduBASE Trainer.
- The EEPROM Interrupt (EEINT) register is configured to enable the EEPROM interrupt to occur by setting its INT bit (bit[0]) to 1 in line 14.
- Any previous EEPROM interrupt is cleared by writing 1 to the EMISC bit (bit[2]) in the FCMISC register to be ready for the future EEPROM interrupt to be coming in line 15.
- The EEPROM interrupt is enabled or unmasked by writing 1 to the EMASK bit (bit[2]) in the FCMISC register in line 16. After this unmask operation, the ERIS bit in the FCRIS register can be set to 1 when the WORKING bit in the EEDONE register is reset to 0, and an EEPROM interrupt can be generated and sent to the NVIC to be processed if the INT bit in the EEINT register is set to 1 (enabled).
- Inside the while(uiCount) loop, the data writing operation starts. First the global variable EEIntFlag is incremented by 1 (its initial value is 0 in the header file DRAEEPROMInt.h) in line 19. This value will be as a loop condition for a while() loop in line 21 to wait for a data-writing-complete interrupt to occur.
- After a data word is written into the EEPROM, a while() loop is executed in line 21 to wait for a data-writing-complete interrupt to occur. This loop will not be terminated until the loop condition EEIntFlag becomes 0, and this will happen in the interrupt handler FLASH_Handler() later.
- After all data words have been written into the EEPROM, the EEPROM interrupt is disabled by resetting the INT bit in the EEINT register to 0 in line 28.

Now let's take care of the codes in the interrupt handler FLASH_Handler(). Just under the EEPROMWrite() function, enter the codes shown in Figure 6.41 to create this interrupt handler.

```c
void FLASH_Handler(void)
{
    uint32_t uILoop;
    wCount++;
    if((FLASH_FCRIS & FLASH_FCRIS_ERIS) // increment the global variable wCount by 1
    { // check if an EEPROM interrupt occurred
        switch(wCount) // check which word-writing interrupt occurred...
        {
            case 1: // 1st word-writing-complete interrupt occurred
                HWREG(GPIO_PORTB_DATA) = 0x1; // set PB0 to HIGH to indicate this
                EEIntFlag--; // stop while(EEIntFlag) loop in EEPROMWrite()
                break;
            case 2: // 2nd word-writing-complete interrupt occurred
                HWREG(GPIO_PORTB_DATA) = 0x3; // turn on LEDs PB0 & PB1
                EEIntFlag--; // stop the while(EEIntFlag) loop in EEPROMWrite()
                break;
            case 3: // 3rd word-writing-complete interrupt occurred
                HWREG(GPIO_PORTB_DATA) = 0x7; // turn on LEDs PB0 & PB1 & PB2
                EEIntFlag--; // stop the while(EEIntFlag) loop in EEPROMWrite()
                break;
            case 4: // 4th word-writing-complete interrupt occurred
                HWREG(GPIO_PORTB_DATA) = 0xF; // turn on LEDs PB0 ~ PB3
                EEIntFlag--; // stop the while(EEIntFlag) loop in EEPROMWrite()
                break;
        }
        for(uILoop = 0; uILoop < 2000000; uILoop++);
        HWREG(FLASH_FCMISC) = FLASH_FCMISC_EMISC; // clear EMISC and ERIS bits to reset interrupt
    }
}
```

Figure 6.41. The codes for the interrupt handler FLASH_Handler().

Let's have a closer look at this handler to see how it works.

- A local variable uiLoop is declared first in line 3, and this variable works as a loop counter to delay the handler a period of the time to keep the related LED to be displayed a period when a certain handler has been written into the EEPROM, and an interrupt has been triggered and transferred into this handler.
- The global variable wCount is incremented by 1 in line 4. As you remember, this variable is created in the header file DRAEEPROMInt.h and initialized to 0 in that file. The function of this variable is to identify which data word has been written into the EEPROM and triggered this interrupt.
- In line 5, an if() condition instruction is used to identify whether this interrupt is triggered by an EEPROM word-writing-complete interruption. Since both flash and EEPROM use the same interrupt vector and handler, we need to check the bit ERIS (bit[2]) in the FCRIS register to confirm this.
- If this interrupt is triggered by an EEPROM data-writing-complete action, a switch-case structure is used to check which word-writing-complete action triggered this interrupt in coding lines 7 and 25. The checking variable is the global variable wCount.
- When the first word-writing-complete action triggered this interrupt, the wCount should be equal to 1 since it has just been incremented by 1 in line 4 as the interrupt triggered this handler in the first time. Then the LED PB0 is set to ON to indicate this and the global variable EEIntFlag, which is incremented by 1 in the EEPROMWrite() function, is decremented by 1 here to make it 0 to terminate the while(EEIntFlag) loop in that function to continue writing the next data word. These codes are in lines 9~12.
- The codes in lines 13~24 are used to check the second, the third, and the fourth word-writing-complete actions, and set related LEDs ON to indicate those situations and clear the global variable EEIntFlag to enable the EEPROMWrite() function to continue to write the next word into the EEPROM.
- The code in line 26 is to use a for() loop to delay a period of time to keep the LEDs ON.
- In line 27, after each interrupt has been responded and handled, the EMISC bit (bit[2]) in the FCMISC register is cleared to enable the future interrupt to be generated. Otherwise the future interrupt cannot be generated if these bits are not cleared to 0.

Now we have completed the modifications to this project.

## 6.7.4.2.3 Set Up the Environment to Build and Run the Project

Perform the following operations to set up the running environment for this project:

- Include the system header file path "C:\\TivaWare_C_Series-2.0.1.11577" in the C/C++ tab under the Project|Options for Target Target 1 menu item. Since we used five system header files, hw_eeprom.h, hw_sysctl.h, eeprom.h, interrupt.h, and hw_flash.h, in this project, we need to include the path for these header files.
- Select the debug adapter Stellaris ICDI in the Debug tab under the Project|Options for Target Target 1 menu item.
- Add the TivaWare™ Peripheral Driver Library driverlib.lib into this project since we used two API functions, IntRegister() and IntEnable(), in this project. Right click on the Source Group 1 in the Project pane and select Add Existing Files to Group 'Source Group 1' item. Browse to the folder "C:\\TivaWare_C_Series-2.0.1.11577\\driverlib\\src\\mdk". Select the library file driverlib.lib and click on the Add button to add this file into the project.

![](img/29c1e26d256d271a32813b5132218e81_456_0.png)

Figure 6.42. The read back data stored in the prData[] array. (Reproduced with permission from ARM® Limited. Copyright © ARM Ltd.)

Now build the project by going to Project|Build target menu item. If everything is fine, go to the Flash|Download item to download the image file of the project into the flash memory. Before we can run the project to test its function, we need first to insert a breakpoint in line 15 in the main() program. The reason we do this is because we need to check 4 read back data from the array prData[] to confirm the success of the data writing function during the project runs. All of these data would be gone after the project is terminated. Therefore we have to do this checking when the project is running. Click on line 14 in the main() program and go to the Debug|Insert/Remove Breakpoint item to insert this breakpoint in line 15. Now go to Debug|Start/Stop Debug Session and Debug|Run item to run the project.

During the project runs, four LEDs on the EduBASE Trainer will be turned ON one by one to show that each word has been written into the EEPROM and the related word-writing-complete interrupt has been generated and handled in the FLASH_Handler(). When the project stops at the breakpoint, open the Call Stack + Locals window by clicking on it. Then expand the prData array by clicking the plus symbol in front of it. You can find that all 4 data words have been read out and stored in this array, as shown in Figure 6.42.

## 6.8 CHAPTER SUMMARY

In this chapter we discussed and analyzed all kinds of memory devices used in the TM4C123GH6PM MCU system. The memory devices we discussed include:

- SRAM (32 KB)
- Flash Memory (256 KB)
- Internal ROM
- EEPROM (2 KB)

Starting with an introduction to the memory architecture used in the TM4C123GH6PM MCU system, each memory device is discussed and analyzed in detail with all related control registers used by those devices.
