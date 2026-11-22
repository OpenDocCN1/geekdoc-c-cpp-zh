connection is to connect the PE2 pin in the J3 connector to the PC4 pin in the J4 connector in the TMC4C123GXL EVB.

Students need to use the PF1 pin, not the PF0 pin, as the analog comparison output pin for the ACMP1 module, and they also need to program the Vref to make it varied in an increment sequence to make the output varied with that sequence. The varied outputs can be displayed in four LEDs PB3~PB0 in the ARM® Trainer.

# ## 10.5.3 Development of the Project

Create a new project ACMP1 in the folder C:\ARM Lab Projects\Chapter 10\ACMP1 with a new C source file ACMP1 .c, and follow the steps below to complete the coding process for this project.

# ## 10.5.4 Development of the C Source File

Perform the following operations to complete this project with API functions:

+   1. Declare the following header files and user-defined functions.
+   
+   ```c
+   #include <stdint.h>
+   #include <stdbool.h>
+   #include "driverlib/sysctl.h"
+   #include "driverlib/gpio.h"
+   #include "driverlib/gpio.h"
+   #include "TM4C123GH6PM.h"
+   
+   void InitACMP1(void);
+   void SimpleDelay(double ms)
+   {
+     SysCtlDelay((ms * 16000)/3);
+   }
+   ```

Two user-defined functions, InitACMP1(), and SimpleDelay() are used to initialize the ACMP1 module and delay the program by a certain period of time.

+   2. Inside the main() function, create two local uint32_t variables, status and index. The former is used to get and hold the running status of the ACMP1, and the latter works as a loop counter.

+   3. Use the SYSCTL->RCGC2 instruction to assign an appropriate value to the RCGC2 register to clock and enable GPIO Ports B, C, and F.

+   4. Use the GPIOB->DEN and GPIOB->DIR instructions to assign two appropriate values to the GPIO Port B DEN and DIR registers to set the PB3~PB0 pins as digital function and output pins.

+   5. Use the GPIOC->DEN and GPIOC->DIR instructions to assign two appropriate values to the GPIO Port C DEN and DIR registers to set the PC5 and PC4 pins as analog and input pins.

+   6. Use the GPIOF->DEN and GPIOF->DIR instructions to assign two appropriate values to the GPIO Port F DEN and DIR registers to set the PF3~PF0 pins as digital function and output pins.

+   7. Call the InitACMP1() user-defined function to initialize and configure the ACMP1 module.

+   8. Use the COMP->ACREFCTL instruction to assign an appropriate value to the ACREFCTL register to connect the power VDDA to the resistor ladder (EN=1), enable the Vref to be in the High-range (RNG=0), and set Vref=0.785 V (VREF=0000).