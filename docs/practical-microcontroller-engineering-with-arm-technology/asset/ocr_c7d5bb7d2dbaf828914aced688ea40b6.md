```
/////////////////////////////////////////////////////////////////
// DRALED.c - Main Application File for the LED Project
/////////////////////////////////////////////////////////////////
#include <stdlib.h>
#include <at89x51.h>
#include "TMC467xGPIO.H"
void delay_ms(int time);
void LED_init(void);
void SSI2_Write(unsigned char data);

int main(void)
{
    LED_init();
    while(1)
    {
        SSI2_Write(0x5B); // initialize SSI2 that connects to the shift registers
        SSI2_Write(0x7F); // write num 2 to the seven segments
        delay_ms(4);
        SSI2_Write(0x43); // select digit 3
        SSI2_Write(0x43); // write num 0 to the seven segments
        delay_ms(4);
        SSI2_Write(0x4F); // select digit 2
        SSI2_Write(0x6D); // write num 1 to the seven segments
        delay_ms(4);
        SSI2_Write(0x4D); // select digit 1
        SSI2_Write(0x66); // write num 5 to the seven segments
        delay_ms(4);
    }
}

void LED_init(void)
{
    SYSCTL->RCGCGPIO |= 0x02(0x04; // enable clock to GPIOB & GPIOC
    SYSCTL->RCGCSSI |= 0x04; // enable clock to SSI2
    GPIOB->AFSEL |= 0xf0; // PB7 & PB4 for alternate function
    GPIOB->PCTL = 0x00FF0000; // PB7 & PB4 for SSI2 Tx & PB4
    GPIOB->PDEN |= 0x00200000; // PB7 & PB4 as digital pins
    GPIOB->DEN |= 0xf0; // PB7 & PB4 as digital pins
    GPIOB->DIR |= 0xf0; // set PCT as digital pin
    GPIOB->ODR |= 0x00; // set PCT as digital pin
    SSI2->CR1 = 0; // disable SSI2 during configuration
    SSI2->CC = 0; // use system clock
    SSI2->CPSR = 16; // SSI2Clk is divided by 16 gates 1 MHz clock
    SSI2->CR0 = 0x0007; // clock rate div by 1, phase=0, mode freescale, data size 8
    SSI2->CR1 = 2; // enable SSI2 as master
}

void SSI2_Write(unsigned char data)
{
    GPIOB->DATA &= ~0x80; // select the slave and clear STCP to Low
    SSI2->DR = data; // output the serial data
    while((SSI2->SR & 0x10) {} // wait for transmit complete by checking the BSY bit in SSISR
    GPIOB->DATA |= 0x80; // set STCP to High to trigger serial-to-parallel conversion
}

void delay_ms(int time)
{
    int i, j;
    for(i = 0; i < time; i++)
        for(j = 0; j < 3100; j++) {}
}
```