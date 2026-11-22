```
/////////////////////////////////////////////////////////////////
// DRAPeriodInt.c - Main Application File for Period Measurement
/////////////////////////////////////////////////////////////////

#include <stdint.h>
#include <xdc/std.h>

#include "TIVA1294XLGPIO.h"
#include "TIVA1294XLTimerA.h"

uint32_t period, edgeCount, count = 0;
bool IntFlag = true;

int main(void)
{
    uint32_t RCC, Period[1];

    RCC = SYSCTL_RCC; XTAL_16MHZ|SYSCTL_RCC_PWRDN|SYSCTL_RCC_BYPASS|SYSCTL_RCC_SYSDIV_1;
    RCC = 0x06060600; XTAL_16MHZ|SYSCTL_RCC_PWRDN|SYSCTL_RCC_BYPASS|SYSCTL_RCC_SYSDIV_1;
    SYSCTL->RCGCGPIO |= 0x04; // enable clock to Timer2
    SYSCTL->RCGCGPIO |= 0x22; // enable clock to GPIOB and GPIOF
    GPIOF->DEN |= 0x0F; // set PF3 - PF0 as digital pins
    GPIOF->DIR |= 0x0E; // set PF3 - PF1 as output pins
    GPIOF->DEN |= 0x0F; // set PF3 - PF0 as digital pins
    GPIOF->DIR |= 0x0E; // set PF3 - PF1 as output pins
    GPIOB->PCTL = 0x00000007; // set PF0 as alternate function
    GPIOB->AFSEL |= 0x00000007; // set PF0 as alternate function to Timer1A
    TIMER2->CTL &= ~0x01; // disable Timer2 during setup
    TIMER2->CFG = 4; // configure as 16-bit timer mode
    TIMER2->TAMR = 0x07; // capture mode, up-counting
    TIMER2->CTL &= ~(0x000C); // falling edge triggering edge trigger
    TIMER2->TAILR = 0x5535; // load 65535 into GPTMTAILR as start value
    TIMER2->ICR = 0xFF; // clear all interrupts
    TIMER2->ICR |= 0x04; // clear Timer2A capture mode event interrupt
    TIMER2->IMR |= 0x04; // arm interrupt for Timer2A capture event interrupt
    NVIC->IP[23] = 0x40; // set bits 21-23 as priority level (010) - priority 2
    NVIC->ISER[0] = 0x08000000; // bit 23 is for Timer2A interrupt
    TIMER2->CTL |= 0x01; // enable Timer2A after setup

    __enable_irq();

    while(1)
    {
        Period[0] = period; // wait for the period to be collected
        Period[0] = period; // collect the period value
        while(1); // wait for checking the period value
    }
}

void TIMER2A_Handler(void)
{
    TIMER2->ICR = 0x04; // clear Timer2A capture mode interrupt
    period = edgeCount* TIMER2->TAR; // 16 bits, 62.5-ns resolution
    edgeCount = TIMER2->TAR; // edge count value
    GPIOF->DATA ^= 0x04; // toggle PF2 LED for each detected edge
    count++;
    if (count > 0x20)
    {
        if(IntFlag == false);
        GPIOF->DATA = 0x08; // send terminal signal to PF3
    }
}
```

Figure 9.14. The detailed codes for the project DRAPeriodInt.

# ## 9.2.8.3 PWM Implementations

As we discussed in Section 9.2.3.7, when the timer works in the PWM mode, the timer can be configured as a 16, 24, 32, or 48 bit count-down counter. The counter outputs High when it starts from its start value loaded into the GPTMTnILR and GPTMTnPR registers and