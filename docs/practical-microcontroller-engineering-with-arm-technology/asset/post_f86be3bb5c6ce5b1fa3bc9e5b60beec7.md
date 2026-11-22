
```
/*
 * DRALCD.h - Header Files for the LCD Project - DRALCD
 * =======================================================
 */
#include <stdint.h>
#include <stdbool.h>
#include "TM4C123GH6PM.h"
#define RS 1 // 74VHCT595 Q0 bit for RS (Reg Select)
#define EN 2 // 74VHCT595 Q1 bit for (Enable LCD)
#define BL 4 // 74VHCT595 Q2 bit for BL (Backlight)
void delay_ms(int time);
void lcd_us(int time);
void LCD_Cd(int);
void LCD_Cd_Wr(char data, unsigned char control);
void LCD_Cmd(unsigned char cmd);
void LCD_Data(unsigned char data);
void LCD_Init(void);
void SSI2_Write(unsigned char data);
```

Figure 8.27. The codes for the header file DRALCD.h.

shift register 74VHCT595. The RS is bit 0 (Q0) whose value is 1, the EN is bit 1 (Q1) whose value is 2, and the BL is bit 2 (Q2) whose value is 4 (Figure 8.18).

- 3. The codes in lines 10–16 are used to declare seven user-defined subroutines to perform different functions to be used in the project.

## 8.3.5.4.3 Create the C Source File DRALCD.c

Create a new C file named DRALCD.c and enter the first part codes shown in Figure 8.28 into this C file. Let’s have a closer look at this first part source file to see how it works.

- 1. The user-defined header file DRALCD.h is first included in this source file in line 4.
- 2. Before we can do any writing to the LCD, first we need to reset and initialize the LCD via the LCD controller SPLC780. A user defined subroutine LCD_Init( ) is used for this purpose in line 7.
- 3. Then another user-defined subroutine LCD_Cmd(0x1) is called to clear the LCD and set the cursor at the home position on the LCD panel in line 8.
- 4. The codes between lines 10 and 12 are used to write some letters, such as WELCOME TO JCSU!, to the LCD panel by calling a user defined subroutine LCD_Data( ).
- 5. The user defined subroutine LCD_Init( ) starts at line 14.
- 6. As we discussed in Section 8.3.4.6.2, to initialize the SSI module, first we need to enable the clock for that module. In line 16, the bit R2 (bit 2) in the RCGCSSI register is accessed and assigned 0x4 to enable SSI2 clock.
- 7. In line 17, both GPIO Ports B and C are enabled with the associated clocks.
- 8. The codes between lines 19 and 23 are used to configure GPIO Port B to enable it’s pins PB7 and PB4 to work as alternate function. PB7 is for SSI2Tx and PB4 is for SSI2Clk. Therefore a value of 0x90 (1001) is used to configured AMSel and AFSEL registers to make PB7 and PB4 to work as SSI2Tx and SSI2Clk pins with the alternate functions. In line 22, the PCTL register in the GPIO Port B is configured to enable PB7 and PB4 to transfer the data/control signals for SSI2Tx and SSI2Clk pins.
- 9. Similarly, the codes in lines 25~27 are used to configure PC6 as a digital output pin to enable it to transfer a CS_LCD control signal (a positive-going-edge) to the 74VHCT595 to enable all 8-bit serial data stored in 8 serial flip-flops to be converted to 8-bit parallel data and stored in the output latches.

```c
////////////////////////////////////////////////////////
// DRALCD.c - Main Application File for LCD Project – The First Part Codes
////////////////////////////////////////////////////////

#include "DRALCD.H"

int main(void)
{
 LCD_Init(); // initialize LCD controller
 LCD_Cmd(0x1); // clear screen, move cursor to home
 // Write "WELCOME TO JCSU!" on LCD
 LCD_Data('W'); LCD_Data('E'); LCD_Data('L'); LCD_Data('C'); LCD_Data('O'); LCD_Data('M'); LCD_Data('E');
 LCD_Data('M'); LCD_Data('E'); LCD_Data(' '); LCD_Data('T'); LCD_Data('O'); LCD_Data(' '); LCD_Data('J');
 LCD_Data('"'); LCD_Data('J'); LCD_Data('C'); LCD_Data('S'); LCD_Data('U'); LCD_Data('"'); LCD_Data('!');

void LCD_Init(void) // initialize SSI2 then initialize LCD controller
{
 SYSCTL->RCGCSSI |= 0x04; // enable clock to SSI2
 SYSCTL->RCGCGPIO |= 0x02 | 0x04; // enable clock to Port B and Port C
 // PB7 & PB4 for SSI2Tx and SSI2Clk
 GPIOB->AFSEL |= 0x90; // set PB7 & PB4 for alternate functions
 GPIOB->PCTL &= ~0x00FF0000; // clear PCTL for PB7 & PB4
 GPIOB->PCTL |= 0x02000000; // set PB7 & PB4 for SSI2 function
 GPIOB->DEN |= 0x90; // set PB7 & PB4 as digital function pins
 // PC6 for SSI2Clk alternate and CL_LCD (STCP) clock
 GPIOC->AMSEL &= ~0x40; // disable PC6 analog function
 GPIOC->DIR |= 0x40; // set PC6 as output pin
 GPIOC->DEN |= 0x40; // set PC6 as digital pin
 SSI2->CR1 = 0; // make SSI2 as master and disable SSI2
 SSI2->CPSR = 16; // clock divider as 16 MHz
 SSI2->CR0 = 16; // clock prescaler divide by 16 to get 16 MHz SSI2Clk clock
 SSI2->CR0 = 0x0007; // clock data rate by 1, phase=polarity=0, freescale, data size 8
 SSI2->CR1 = 2; // enable SSI2

 LCD_Cmd_Write(0x30, 0); // LCD controller reset sequence
 delay_ms(5); // send reset code 1 two times to SPLC780
 LCD_Cmd_Write(0x30, 0);
 delay_ms(1);
 LCD_Cmd_Write(0x30, 0); // send reset code 2 to SPLC780
 delay_ms(1);
 LCD_Cmd_Write(0x20, 0); // use 4-bit data mode
 delay_ms(1);
 LCD_Cmd_Write(0x28); // set 4-bit data, 2-line, 5x7 font
 LCD_Cmd_Write(0x06); // move cursor right
 LCD_Cmd_Write(0x0C); // turn on display, cursor off - no blinking
 LCD_Cmd_Write(0x01); // clear screen, move cursor to home
}

void SSI2_Write(unsigned char data)
{
 GPIOA->DATA &= ~0x40; // clear STCP (CS_LCD) in 74VHCT595 to Low (PC6)
 SSI2->DR = data; // write serial data into 74VHCT595
 while(SSI2->SR & 0x10) ; // wait for 74VHCT595 serial data shift done
 GPIOA->DATA |= 0x40; // set CS_LCD (STCP) to High to simulate a positive-going-edge
}
```

Figure 8.28. The first part source codes for the project DRALCD.

- 10. The codes between lines 28 and 32 are used to configure the SSI Module 2 to enable it to transfer serial data to the serial shift register 74VHCT595 in a correct way. This includes the resetting the SSI Clock Configuration (SSICC) register to 0 to enable it to use the system clock (16MHz), configuring the SSICPSR to divide the system clock by 16 to get a 1 MHz working clock for the SSI2CLK, setting the SSICR0 register to set up the freescale mode with SP and SO as 0, and an 8-bit data size. In line 32, the SSI2 is enabled by setting the SSE bit (bit-1) in the SSICR1 register by 1. A point to be noted is that the SSI module 2 must be disabled before it can be configured, and this is done by the codes in line 28.

- 11. The codes in lines 34~39 are used to reset the LCD controller by sending two reset codes, Reset Code 1 and Reset Code 2, respectively. Refer to Section 8.3.5.3.3.1 and Figure 8.24, the LCD reset process needs two Reset Codes. This reset job is fulfilled by calling a user-defined subroutine LCD_cd_Write(). This cd means that both LCD commands and Data can be processed by using this function. The first argument of this subroutine is an LCD data and the second is a LCD command. These two arguments will be broken first and then recombined together to be sent out via that subroutine.

- 12. In line 40, this subroutine is called again to transfer 0x20 to the LCD controller to configure LCD to use 4-bit data mode. Refer to step 4 in Figure 8.24 in Section 8.3.5.3.3.1 to get a clearer picture for this configuration.

- 13. The codes in lines 42~45 are used to set function mode, select display mode, set entry mode and clear the display for the LCD. Refer to Section 8.3.5.3.3.2 and Figure 8.26 to get the meaning for each coding line in this part. A user-defined subroutine LCD_Cmd() is used to process and transfer these commands to the LCD controller one by one. Each command is first broken into two pieces of 4-bit commands, combined with the RS, E, and BL control bits together to form a final 8-bit command to be sent to the LCD controller via the serial shift register 74VHCT595.

- 14. The codes in lines 45~73 are used to perform writing an 8-bit serial data via SSI2Tx pin to the SPLC780 via 74VHCT595. A user-defined subroutine SSI2_Write() is used to fulfill this function.

- 15. In line 49, an inverting code of 0x40 (10111111) is sent to the GPIO Port C or PC6 to clear STCP to make it Low as CS_LCD signal. Then the transmitted data is sent to the SSI2Tx pin via SSIDR (SSI2 → DR) register in line 50.

- 16. In line 51, a while() loop is used to wait for this serial data transmission to be completed. This can be done by monitoring the BSY bit (bit 4) in the SSISR register (SSI2 → SR & 0x10). When the data transmission is done, this bit is cleared to 0. As soon as this is happened, which means that all 8-bit serial data have been shifted into the 8-bit flip-flop registers in the 74VHCT595. Then in line 52, a 0x40 is sent to the PC6 to make the STCP to High to get a positive-going edge to trigger the transferring of 8-bit data in the serial shift flip-flops into the 8-bit parallel output registers, and furthermore to output to the LCD controller SPLC780 via Q4~Q7 (DB7~DB4) and Q0~Q2 (RS, E, and BL).

Now let's take care of the second part of the source codes, which is shown in Figure 8.29.

- 17. The user-defined subroutine LCD_cd_Write() starts at line 57. Two arguments are involved in this subroutine: The first one is the LCD data and the second is the LCD command.

- 18. The codes in lines 58~59 are used to get the upper 4-bit data and the lower 4-bit control from two arguments by ANDing 0xF0 and 0x0F, for data and control respectively.

- 19. The codes in lines 61~64 are used to combine each piece of data with related control commands, such as RS, E, and BL, to form an 8-bit serial data and then send it out via SSI2Tx pin. An OR operator is used to combine data and commands together. These codes are also used to create a simulated Low-to-High pulse for the E control signal to enable the LCD controller SPLC780 to get that serial data (see Figure 8.25).

- 20. Another user-defined subroutine LCD_Cmd() starts at line 67. This subroutine is used to break the input command into two pieces of 4-bit command and then combine with the related control signal, RS, E, and BL, to form an 8-bit serial data to be sent out via the LCD_cd_Write() subroutine in two times.
