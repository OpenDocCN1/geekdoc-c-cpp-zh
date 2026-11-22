```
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
    const char row_selct[] = {0x01, 0x02, 0x04, 0x08};
    while(1 > 0 < rowNum)
    {
        GPIOB->DIR = 0x0F;        // disable all rows
        GPIOB->DIR = row_selct[row];    // enable one row
        GPIOB->DATA = row_selct[row];    // drive the selected row high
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