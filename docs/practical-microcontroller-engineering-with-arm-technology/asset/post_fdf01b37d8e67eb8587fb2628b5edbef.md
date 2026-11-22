
////////////////////////////////////////////////////////////////
// DRAUART.c - Main Application File for UART Module 1 Self-Loop Test
//
//
#include <stdint.h>
#include <stdlib.h>
#include "TM4C123GH6PM.h"
void UART_init(void);
void UART_Transmit(char sdata);
char UART_Receive(void);
int main(void)
{
    uint8_t num = 0;
    char s_data, chr[26];
    UART_Init();
    for(s_data = 'A'; s_data <= 'Z'; s_data = s_data + 1)
    {
        UART_Transmit(s_data);        // transmit a byte of data
        chr[num] = UART_Receive();   // receive a byte of data
        num++;
    }
    while(1);
        // keep program running...
}
void UART_Init(void)
{
    SYSCTL->RCGCGPIO |= 0x02|0x20;    // enable clock to GPIOB & GPIOF
    SYSCTL->RCGCUART |= 0x02;         // enable clock to UART1
    GPIOB->AFSEL = 0x03;              // PB1 & PB0 for UART1 Tx & UART1 Rx
    GPIOB->PCTL = 0x00000011;
    GPIOB->DEN = 0x03;                // PB1 & PB0 as digital pins
    GPIOB->DIR = 0x02;                // PB1 - PF0 as digital output pins
    GPIOB->DIR = 0x0F;
    UART1->CTL &= ~0xFFFFFFFF;        // disable UART1
    UART1->IBRD = 0x8;                // set the integer baud rate part (IBRD = 8)
    UART1->FBRD = 0x2C;               // set fractional baud rate part (FBRD = 44)
    UART1->LCRH = 0x70;               // set frame, 8 data bits, 1 stop, no parity
    UART1->CC = 0x0;                  // set UARTCC as 0 to select System Clock as source
    UART1->CTL |= 0x1;                // enable UART1
}
void UART_Transmit(char sdata)
{
    while((UART1->FR & 0x20) != 0);
    UART1->DR = sdata;
}
char UART_Receive(void)
{
    uint32_t ret;
    char data;
    while((UART1->FR & 0x10) != 0);
    ret = UART1->DR;                  // error occurred...
    if (ret & 0x0F) { GPIOF->DATA = 0xF; }
    else data = (char)(UART1->DR & 0xFF);
    return data;
}

- 5. A for() loop is used in line 15 to continuously transmit 26 uppercase letters from A to Z via UART_Transmit() subroutine and the U1TX pin.
- 6. In line 18, the subroutine UART_Receive() is executed to receive the uppercase letter from the receive UARTDR register that is connected to the transmit UARTDR register. The received letter is sent to the array chr[] to be stored.
- 7. The index of the array num is updated by 1 in line 19.
- 8. In line 21, an infinite while() loop is executed to keep the project running to enable us to check the received letters via Call Stack + Locals windows later.
- 9. The UART_Init() subroutine starts at line 23.
- 10. In line 25, both GPIOB and GPIOF are enabled and clocked since we need to use PB1 and PB0 as U1TX and U1RX pins to transfer and receive data via this UART Module 1. We also need to use PF3~PF1 to display any possible error if they occurred.
- 11. The UART Module 1 is enabled and clocked in line 26.
- 12. The codes in lines 27~29 are used to configure GPIO Ports B, exactly PB1 and PB0, to work as alternate function pins, or U1TX and U1RX pins.
- 13. The codes in lines 30 and 31 are used to set the PF3~PF1 as digital and output pins.
- 14. In line 32, the UART Module 1 is disabled first to enable us to configure it. One point to be noted is that after a system reset, both TXE and RXE bits (bits 8 and 9) in the UARTCTL register are set to 1. You cannot assign a 0x0 to this register to disable it since both TXE and RXE bits would be cleared to 0 to disable both functions if you did that.
- 15. The codes in lines 33 and 34 are used to configure UARTIBRD and UARTFBRD registers to set up correct Baud Rate Period (BRD) value.
- 16. In line 35, the UARTLCRH register is configured to setup the desired asynchronous serial data communication parameters and framing for this UART Module 1. Both FIFOs are disabled based on this setting (0x60) and both FIFOs now work as a single byte holder.
- 17. The UARTCC register is configured with 0x00 to select the System Clock as the clock source for this UART Module 1 in line 36.
- 18. The UART Module 1 is enabled in line 37 by ORing this register with 0x1 to set the UARTEN bit (bit 0) in this register.
- 19. The codes in lines 39~43 are used to transmit a byte of data to the transmit UARTDR register. First a while() loop is used to check whether the transmitter is empty by ANDing the UARTFR register with 0x20 to confirm if the bit TXFF (bit 5) is 0. If this bit is 1, it means that the transmitter is full. This while() is used to checking this bit until it becomes to 0.
- 20. If this bit is 0, the data item sdata is sent to the transmit UARTDR in line 42.
- 21. The subroutine UART_Receive() starts at line 44.
- 22. Since the receive UARTDR is 12 bits long, we need to create a 32-bit local variable ret to receive and hold this 12-bit received value in line 46. The local variable rdata is used to get and hold the received 8-bit data.
- 23. In line 48, another while() loop is used to check and wait the RXFE bit (bit 4) in the UARTFR register until it becomes 0, which means that the receive UARTDR is not empty and a valid data item is ready to be picked up.
- 24. If the RXFE bit is 0, the received data with 4 status bits is sent to the local variable ret first.
- 25. Then we need to check whether any error has been occurred by ANDing 0xF00 with the variable ret in line 50. If this ANDing operation result is 1, which means some error occurred, the PF3~PF0 pins are set to light the three-color LED to indicate this situation.
- 26. Otherwise if no error, the received data is sent to the local variable rdata and returns to the main program in line 52. A point to be noted is that since this received data is a 12-bit data item with 4 status bits, this value is ANDed with 0xFF to mask the higher 4 bits to get only the lower 8-bit data and is sent to the rdata.

![](img/29c1e26d256d271a32813b5132218e81_698_0.png)

Figure 8.74. Running result of the project DRAUART. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

### 8.5.6.3 Set Up the Environment to Build and Run the Project

Before the project can be built, make sure that the following issue has been setup correctly:

- The debug adapter used for this project is Stellaris ICDI. This adapter can be configured in the Debug tab under the menu item Project|Options for Target 'Target 1'.

Now go to the Project|Build target menu item to build the project. Then go to the menu item Flash|Download to download the project image file into the flash memory. Run the project by going to Debug|Start/Stop Debug Session and Run menu items.

After the project runs, go to Debug|Stop menu item to stop the project. Then open the Call Stack + Locals windows and expand the chr variable. You can find that all 26 uppercase letters have been transmitted and received as shown in Figure 8.74.

## 8.5.7 The UART API Functions Provided by the TivaWare™ Peripheral Driver Library

The Universal Asynchronous Receiver/Transmitter (UART) API provides a set of functions for using the Tiva™ UART modules. Functions are provided to configure and control the UART modules, to send and receive data, and to manage interrupts for the UART modules.

There are more than 40 UART API functions provided by this library. In this section we only introduce and discuss some popular and important API functions.

The UART API function set can be divided into four groups of functions: configure and control the UART modules, send and receive data, and deal with interrupt handling.

The clock source for the baud rate generator is handled by

- UARTClockSourceSet()
- UARTClockSourceGet()

Configuring and control the UART can be handled by

- UARTConfigSetExpClk()
- UARTEnable()
- UARTDisable()
- UARTParityModeSet()
- UARTDMAEnable()
- UARTDMADisable()

Sending and receiving data via the UART can be handled by

- UARTCharPut() and UARTCharGet()
- UARTCharPutNonBlocking()
- UARTCharGetNonBlocking()
- UARTCharsAvail()
- UARTSpaceAvail()
- UARTBreakCtl()

Managing the UART interrupts can be handled by

- UARTIntRegister()
- UARTIntUnregister()
- UARTIntEnable()
- UARTIntDisable()
- UARTIntStatus()
- UARTIntClear() and UARTFIFOLevelSet()

Let's have a closer look at these API functions based on their groups.

### 8.5.7.1 Clock Source for the Baud Rate Generator API Functions

Two API functions are included in this group and Table 8.37 shows the function body and arguments of these two functions. The function UARTClockSourceSet() is used to select the clock source for the selected UART module, either UART_CLOCK_SYSTEM or UART_CLOCK_PIOSC. The UARTClockSourceGet() just performs the opposite function, and it is used to get back the current clock source for the selected UART module. If a default clock source is used, it is unnecessary to use these functions. An optional way is to use the SysCtlClockGet() function to get the clock.
