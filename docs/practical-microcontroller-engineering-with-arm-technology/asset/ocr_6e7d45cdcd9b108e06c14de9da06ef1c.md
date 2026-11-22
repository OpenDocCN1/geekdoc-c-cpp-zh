```
// DRAFPU.c - Main Application File for the DRAFPU Project
//*********************************************************************************
//*********************************************************************************
#include <stdio.h>
#include <stdbool.h>
#include "TM4C123GH6PM.h"
#define M_PI 3.14159265358979323846
#define length 100
int main(void)
{
  intx2_count = 0;
  float Radians, gSData[length];
  FPU->FPCCR |= 0x00000000;       // set ASPEN & LSPEN bits to enable auto HW & Lazy state restore
  SCB->CPACR |= 0x00F00000;       // enable FPU
  Radians = (2 * M_PI) / length;
  while(count < length)
  {
    gSData[count] = sin(Radians * count);
    count++;
  }
  while(1){}
}
```

Figure 11.10. The detailed codes for the project DARFPU.

value holder as well as the data collector of the calculated results for the floating-point data.

5. The ASPEN and the LSPEN bits on the FPU Context Control Register (FPCCR) are set to 1 to enable the hardware state and the lazy state to be automatically preserved and restored for the floating-point context in line 14.

6. In line 15, the bit field CP11 and CP10 in the Coprocessor Access Control Register (CPACR) are set to 0xF to enable the co-processor (FPU) to begin its normal operations.

7. The unit radian degree Radians is calculated as 2π / SLength, which is 0.2π, in line 16.

8. A limited while() loop starts at line 17. This loop is to repeatedly update the unit radian degree fRadians by incrementing it by 0.2π, calculate the sinusoidal result for that updated fRadians, and assign them to the data array gSData[] in lines 17–19. Then the loop counter count updated by 1 in line 20. This loop can be replaced by a for() loop. The difference between the sin() and the sinf() function in the C codes is that the former accepts only a double-precision value and return a double-precision value. However, the latter only accepts the single floating point value and returns a single floating-point value.

9. In line 22, an infinite while() loop is used to enable users to check the calculation results stored in the data array gSData[] from the Call Stack + Locals window.

Before the project can be run, one needs to set up the environment to build and run the project to check the running results for this project. The only environment set up is to select the correct debugger driver for this project. Perform the following operations to select the correct debugger driver:

+   • Going to Project|Options for Target ‘Target 1’ menu item to open the Options wizard.

+   • On the opened Options wizard, click on the Debug tab.