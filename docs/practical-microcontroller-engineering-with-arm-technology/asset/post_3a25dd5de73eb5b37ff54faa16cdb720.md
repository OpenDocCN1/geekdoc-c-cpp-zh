
```c
//
// DRAKeyPadPoll.c - Main Application File
//
//
#include <stdlib.h>
#include <stdbool.h>
#include "TM4C123GH6PM.h"
void InitKeypad(void);
char ReadKeypad(void);

int main(void)
{
    char keyCode, keyNum;

    InitKeypad();    // initialize ports A, B & D
    while(1)
    {
        keyCode = ReadKeypad();    // try to read a key from keypad
        if (keyCode == 0)        // if no key is pressed...
        {
            keyNum = keyCode;        // reassume the key code
            keyCode = ReadKeypad();    // try to get the key again
            if (keyCode == keyNum)    // is the same key?
            {
                GPIOB->DATA = keyNum;    // display key code on port B
            }
        }
    }
}

void InitKeypad(void)
{
    SYSCTL->RCGCGPIO |= 0x01|0x02|0x08;    // enable GPIO Ports A, B & D
    GPIOB->DIR |= 0x0F;        // set PORTB 3-0 as output pins
    GPIOB->DEN |= 0x0F;        // set PORTB 3-0 as digital pins
    GPIOD->DIR |= 0xF0;        // set PORTD 7-4 as input pins (rows 0-3)
    GPIOD->DEN |= 0x3C;        // set PORTD 5-2 as digital pins
    GPIOD->DIR |= 0x0F;        // set PORTD 3-0 as output pins (cols 0-3)
    GPIOD->DEN |= 0x0F;        // set PORTD 3-0 as digital pins
}

char ReadKeypad(void)
{
    int row = 0, col, rowNum = 4;
    const char row_select[] = {0x01, 0x02, 0x04, 0x08};
    while(row < rowNum)
    {
        GPIOB->DIR = 0x0F;        // disable all rows
        GPIOB->DIR = row_select[row];    // enable one row
        GPIOB->DATA = row_select[row];    // drive the selected row high
        col = GPIOD->DATA & 0x3C;    // read all columns
        if (col != 0) break;        // if one of the input is high, some key is pressed.
        row++;
    }
    GPIOB->DIR &= ~0x0F;        // disable all rows
    if (row == 0) return 0;        // if no key pressed, return 0
    if (col == 0x04) return row * 4 + 1;    // key in column 0
    if (col == 0x08) return row * 4 + 2;    // key in column 1
    if (col == 0x10) return row * 4 + 3;    // key in column 2
    if (col == 0x20) return row * 4 + 4;    // key in column 3
    return 0;
}
```

Figure 7.7. The codes for the source file DRAKeyPadPoll.c.

- In line 19, the ReadKeypad( ) function is called again to try to get the second pressed key.
- Now compare the second reading key-code with the first one. If both are the same, this means that a key has been really pressed and it is not a bouncing or a vibration. Then the key code is assigned to the Port B to display it in line 21.
- The InitKeypad( ) function starts at line 25.
- In line 27, the RCGC2 register is initialized and configured to enable GPIO Ports A, B, and D by setting its bits 0, 1 and 3 to 1. This setting can be done by using an OR operator to combine all of these bits together (refer to Figure 4.28 in Chapter 4 for RCGC2 register). A pointer is used since the system control register RCGC2 has been defined as an element in a SYSCTL structure pointer in the TM4C123GH6PM.h header file.
- The codes in lines 28~33 are used to configure GPIO Ports to provide different input/output functions. The ports B and D are configured as output ports, and the port A is configured to work as an input port.
- The ReadKeypad( ) function starts at line 35.
- Three local variables, col, row, and rowNum, are declared in line 37. These variables are used to scan the keypad to get the row and the column number for the pressed key. The variables row and rowNum represent the current row number and the maximum row number and they are initialized to 0 and 4, respectively.
- A constant char array row_select[ ] is declared in line 38. This array contains 4 rows starting from 0x1 to 0x8, which are corresponding to four pins, PD0~PD3, in the GPIO Port D. This array is used to continuously provide a row number to scan all four rows in the keypad to get a column from which the key is pressed.
- A while( ) loop is used in line 39 with the rowNum as the loop condition. In this way, this loop will be executed until all four rows have been scanned and the row number gets its maximum value rowNum.
- Inside the while( ) loop, first all rows are disabled in line 41 by assigning 0xF0 to the Port D Direction register. This step is necessary since we try to avoid any hardware vibration and bouncing caused by pressing any key. Therefore before we can start our scanning process, all rows are disabled to avoid any possible bouncing.
- In line 42, a row number in the row_select[ ] array is sent to the Port D Direction register to enable that row and set that row to HIGH.
- Then a 0xF is sent to the Port D Data register to try to set all lower four pins, PD0~PD3, to HIGH in line 43. In fact, only one row (pin) is set to HIGH since only one row is selected by row_select[ ] array in line 42.
- In line 44, four pins at Port A, PA5~PA2, are read back and assigned to the local variable col to check if any column is HIGH, which means that a key is pressed.
- If one of the columns is HIGH or the col is nonzero, break and stop the while( ) loop in line 45.
- If the col equals to 0, which means that no column is HIGH and no key is pressed, the row number row is incremented by 1 to continue the next loop in line 46.
- In line 48, if the col is nonzero and a key is pressed, first all rows are disabled to avoid any vibration and bouncing caused by the hardware.
- If all four rows have been scanned and no any column is HIGH, which means that no key has been pressed, the function returns a 0 in line 49.
- For the nonzero value in the col, the key code or key number is calculated based on the column number col in lines 51~54 and returned to the main program.
- In line 55, the return 0 has nothing to do with this function and is just for the requirement of the protocol of this function.

Now let's build and run the project to test the function of this project. Before we can do this, we need first to set up the environment for this project to enable the compiler and debug to locate our software sources.

## 7.4.3 Set Up the Environment to Build and Run the Project

The only environment setup is to select the correct debugger adapter for this project, which is Stellaris ICDI. Go to the Project|Options for Target 'Target 1' menu item to finish this setup.

Now build the project and download the image file of this project to the flash memory. Run the project by going to Debug|Start/Stop Debug Session and then the Debug|Run menu item.

During the project runs, press any key on the keypad and you can find that the corresponding LED with the related key number should be ON. Press the 0 key to turn off all LEDs.

Go to the Debug|Stop and Debug|Start/Stop Debug Session to stop the project. Our keypad project is very successful.

We leave a similar keypad project, but one that is driven by the interrupt as a lab for the users.

## 7.5 ANALOG-TO-DIGITAL CONVERTER PROGRAMMING PROJECT

There are two ADC modules in the TM4C123GH6PM MCU system, ADC0 and ADC1, respectively. Each ADC module contains four sample sequencers, and these two modules can share 12 analog input channels.

In the EduBASE ARM® Trainer, the first channel (AIN0) in the module ADC0 is connected to a potentiometer VR2 and the second channel (AIN1) is connected to a photosensor Q1.

In order to have a clear picture about the ADC modules in the TM4C123GH6PM MCU system, we had better provide a detailed discussion about these modules.

### 7.5.1 ADC Modules in the TM4C123GH6PM MCU System

The TM4C123GH6PM microcontroller contains two identical Analog-to-Digital Converter modules. These two modules, ADC0 and ADC1, provide 12-bit conversion precision and share the same 12 analog input channels. Each ADC module operates independently and can therefore execute different sample sequences, sample any of the analog input channels at any time, and generate different interrupts and triggers.

These two ADC modules provide the following features:

- 12 shared analog input channels
- 12-bit precision ADC
- Single-ended and differential-input configurations
- On-chip internal temperature sensor
