```
void initPWM(void)
{
    SYSCTL->RCGCPWM |= 0x2;    // enable PWM1 with clock
    while((SYSCTL->PRPWM & 0x2) == 0);    // wait for PWM1 ready
    SYSCTL->RCC |= 0x00100000|0x00000000;    // 20 MHz clock
    GPIO->LOCK = 0x4C4F434B;    // unlock GPTM commit register
    GPIO->PORTC CR |= 0x2;    // enable PF1 to be committed
    GPIO->LOCK = 0x0;    // lock GPIOC commit register
    // PWM2_2B - PF1 - M1PWM5 pin - Module 2 Generator 2 - pwm2on
    PWM1->_2_CTL = 0x0;    // disable PWM1_2B or M1PWM5
    PWM1->_2_CTL = 0x0000000C;    // enable in down-count mode
    PWM1->_2_LOAD = 39999;    // load = 4000-1
    PWM1->_2_CMPA = 0x2;    // PF1 - Alternate Function: PWM1_2B
    GPIO->AFSEL |= 0x00000050;    // M1PWM5 on PF1 0x00000050
    GPIO->PCTL |= 0x002;    // disable analog function on PF1
    GPIO->DATA |= 0x1;    // enable PB0 for motor CW rotation
}
void initQEI(void)
{
    SYSCTL->RCGCQEI |= 0x1;    // enable and clock QEIO module
    GPIO->LOCK = 0x4C4F434B;    // unlock GPTOD commit register
    GPIO->PORTD_CR |= 0x80;    // enable PD7 to be committed
    GPIO->LOCK = 0x0;    // lock GPIOD commit register
    GPIO->PinConfigure(GPIO_PD6_PHA0);    // set PD6 as PHA0 pin
    GPIO->PinConfigure(GPIO_PD7_PHB0);    // set PD7 as PHB0 pin
    GPIO->PinConfigure(GPIO_PORTD_BASE, GPIO_PIN_5);    // set PD5 as IDX0 pin
    QEIO->CTL = 0x0;    // disable QEIO to enable configuration
    QEIO->CTL = 0x88;    // enable QEIO quadrature A & B mode
    QEIO->LOAD = 2499;    // set the max number of clock cycles
    QEIO->CTL |= (QEIO_BASE);    // enable the QEIO velocity mode
    QEIEnable(QEIO_BASE);    // enable the quadrature encoder.
}
}
```

Figure 10.34. The second part of the codes for the project CaliEncoder.c.

Now let's have a closer look at the second part of the codes for this encoder calibration project, which is shown in Figure 10.34.

12. The detailed codes for the function InitPWM() start at line 44.

13. The PWM module 1 is clocked and enabled in line 46.

14. A while() loop is used to wait for this clock and enable process to be completed and the PWM module 1 to be stable in line 47.

15. In line 48, the register RCC is configured to enable to use the PWMDIV parameter to make the PWM module-driven clock to be 20 MHz.

16. In lines 49 and 50, the lock register for the Port F is unlocked to enable the PF1 pin to be committed by setting bit 1 in the GPIOCR register to 1. Then in line 51, this register is locked again to prevent it from modifying again in the future.

17. The codes in lines 52~55 are used to configure the related registers in the PWM1 module. First the PWMCTL register is disabled to start this configuration process in line 53.

18. Then the PWMGENB register is configured to output High when loading and output Low when performing compare-down operations in line 54.