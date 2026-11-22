FMC2 register. When the buffer writing is complete, the WRBUF bit is cleared to 0, and this will terminate this while() loop to indicate the completion of this buffer writing.

+   A zero is returned to the operating system to indicate that the main program is done with no any error in line 25.

+   The user-defined function InitFWBN() starts at line 27. This function is used to initialize and configure 32 buffer registers with 32 data words.

+   First a local loop counter variable uiLoop and a base word wData is declared, and the latter is initialized with the initial value 0x78563412 in line 29.

+   The codes in lines 30~33 are used to initialize 32 FWBN registers. This job is done by using a for() loop to access each FWBN register by adding an offset 4 x uiLoop to the base address FLASH_FWBN (0x400FD100) and assign a word value to each FWBN register by adding the base data word wData with an offset 4 x uiLoop, too.

One point to be noted is that when we perform this adding offset to the base address process, the base address must be a real address (0x400FD100), not an address pointer, like FLASH_FWBN_R. The latter is a pointer (*((volatile uint32_t *) 0x400FD100)), not a real address.

# 6.7.1.3.3 Build and Set Up the Environment to Run the Project

Perform the following operations to set up the running environment for this project:

+   Include the system header file path C:\ti\TivaWare_C_Series-2.0.1.11577\inc in the C/C++ tab under the Project|Options for Target 'Target 1' menu item.

+   Select the debug adapter Stellaris ICDI in the Debug tab under the Project|Options for Target 'Target 1' menu item.

Now build the project by going to the Project|Build target menu item. If everything is fine, go to the Flash|Download item to download the image file of the project into the flash memory. Then go to Debug|Start/Stop Debug Session and Debug|Run item to run the project.

To confirm this buffer writing operation, open the Memory 1 window and enter 1000 into the Address box. Scroll down the address until the 0x00000FF7. You can find that 32 words have been successfully written into the flash memory block starting at 0x1000, as shown in Figure 6.34. The 32 words take 32 x 4 = 128 bytes, and this is equivalent to an address range from 0x1000 to 0x107F, as shown in Figure 6.34.

![](bbox=[0.195, 0.73, 0.905, 0.88])

Figure 6.34. The running result of the project DRAFlashBuffer. (Reproduced with permission from ARM Limited. Copyright © ARM Limited.)