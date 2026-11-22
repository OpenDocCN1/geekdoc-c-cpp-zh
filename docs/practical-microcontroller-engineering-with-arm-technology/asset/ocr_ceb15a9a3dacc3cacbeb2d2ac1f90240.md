```
/////////////////////////////////////////////////
// DRAFlashInt.c - Main Application File
/////////////////////////////////////////////////
#include "DRAFlashInt.h"
int main(void)
{
}
```

Figure 6.29. The initial codes of the source file DRAFlashInt.c.

+   4. Now go to Project|Build target menu item to build the project to get the project map file, DRAFlashInt.map. The reason we need this map file is to determine the starting address for erasing and writing data in the flash memory block, because in order to run our project, our project image file will also be downloaded into this flash memory later. Therefore we must make sure that the flash memory block we try to erase and write is not the same block in which our project image file will be downloaded.

+   5. Similarly as we did in steps 5 and 6 in Section 6.1.1.3, we can open this map file to identify the starting address of the flash memory block to be erased and written is 0x2000.

Now let's develop the full source codes for this DRAFlashInt.c file. First add the first part of the codes shown in Figure 6.30 into this file.

Then enter the second part codes shown in Figure 6.31 into this source file. Now let's have a closer look at the entire codes to see how they work.

+   - The user header file DRAFlashInt.h is included in line 4 since this header file contains most declarations for flash memory control registers, operation parameters, and macros.
+   - The code in line 7 is used to declare all used local variables. The variables uiCount and uiAddress are unsigned integer variables used to define the number of words to be written into the flash memory block starting at the address stored in uiAddress variable. The proData is a pointer variable pointing to the first data to be written.
+   - In line 8, a new data array Data[] with three data words is created and initialized with three 32-bit data values.
+   - The codes in lines 9~10 are used to initialize these variables, including the uiCount, uiAddress, and pointer proData.
+   - The code lines between 11 and 13 are used to configure GPIO Port B to connect the system clock to it and make PB0~PB3 as output pins. We need these pins to drive 4 LEDs on the EduBase Trainer to indicate the erase and write completion states.
+   - In line 14, the bit PMISC in the FCMISC register and the bit PRIS in the FCRIS register are reset to 0 by writing a 1 to bit PMISC to enable any future interrupt to be occur as an erasing or writing operation is complete.
+   - The bit PMASK in the FCIM register is set to 1 to enable or unmask the PRIS interrupt to be sent to the interrupt controller NVIC when an erase or a write operation complete interrupt is signaled in line 15.
+   - The code lines 16 and 17 are used to call two API functions, IntRegister() and IntEnable(), to register the flash memory interrupt handler FLASHM_Handler() and to enable this interrupt.