```
// DRAFlash.c: Main Application for programming Flash Memory with DRA Method
//-------------------------------------------------------------
#include <stdint.h>
#include <stdbool.h>
#include "tm4c123gh6pm.h"
int main(void)
{
    volatile uint32_t ui32Loop;
    unsigned long DataCount=0;
    uint32_t Address, TypData;
    uint32_t Data[1]={0x768563412,0x86874523,0xA3456789};
    protoData = Data;
    uiAddress = 0x1000; uiCount = 3;
    SYSCTL_RCGC2_R = SYSCTL_RCGC2_GPIOF; // Starting address and number of words to be written
    GPIO_PORTF_DIR_R = 0x0E; // Enable PORTF in RCGC2
    GPIO_PORTF_DEN_R = 0x0E; // Set PF1 - PF3 pins as output pins
    // Erase flash memory 1 KB block starting at 0x1000
    FLASH_FMC1_R = FLASH_FMC1WRKEY|0x000; // Clear the flash access interrupt
    FLASH_FMC2_R = Address; // Erase the block
    FLASH_FMC_R = FLASH_FMC_WRKEY | FLASH_FMC_ERASE;
    // Wait for the erase complete...
    while(FLASH_FMC_R & FLASH_FMC_ERASE)
    {
    }
    GPIO_PORTF_DATA_R = 0x08; // Set PF3 to HIGH to indicate erasing done
    for(ui2Loop = 0; ui2Loop < 200000; ui2Loop++) // Delay a period to keep PF3 on
    {
    }
    // Loop to perform word programming
    while(uiCount)
    {
        FLASH_FMA_R = uiAddress;
        FLASH_FMD_R = *protoData;
        FLASH_FMC_R = FLASH_FMC_H_WRKEY | FLASH_FMC_WRITE;
        // Wait until the word has been programmed
        while(FLASH_FMC_R & FLASH_FMC_WRITE)
        {
        }
        // Increment to the next word.
        protoData++;
        uiAddress += 4;
        uiCount--;
    }
    GPIO_PORTF_DATA_R = 0x04; // Set PF2 to HIGH to indicate writing done
}
```

Figure 6.25. The codes for the source file DRAFlash.c.

+   • Then the Flash Memory Address Register (FMA), whose macro is FLASH_FMA_R defined in Figure 6.21, is assigned with the starting address of the flash memory block to be erased and stored in the local variable uiAddress in line 19.

+   • Finally the Flash Memory Control Register (FMC), whose macro is FLASH_FMC_R defined in Figure 6.21, is configured and initialized. The bits [31:16] of the FMC (Figure 6.5) are assigned with the Write Key (0xA442), whose macro is FLASH_FMC_WRKEY defined in Figure 6.22. Also, the bit[1] of the FMC, whose macro is FLASH_FMC_ERASE (Figure 6.22), is set to 1 to enable the FMC to begin to perform the erase operation in line 20.

+   • Starting from coding line 22, a while() loop is executed to poll or wait for the erasing operation to be completed. As we learned from Section 6.2.2.7, especially in Table 6.2, the value of the bit[1] of the FMC register, ERASE whose macro is FLASH_FMC_ERASE, can be