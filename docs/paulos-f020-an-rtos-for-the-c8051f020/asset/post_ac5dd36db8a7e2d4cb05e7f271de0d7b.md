
```
/* PCA0CPM2 Bits */
#define EECF2 0x01 /* ECCF2 Capture/Compare Flag Interrupt enable */
#define PWM2 0x02 /* PWM2 Pulse Width Modulation Mode enable */
#define TOG2 0x04 /* TOG2 Toggle Function enable */
#define MAT2 0x08 /* MAT2 Match Function enable */
#define CAPN2 0x10 /* CAPN2 Capture negative function enable */
#define CAPP2 0x20 /* CAPP2 Capture positive function enable */
#define ECOM2 0x40 /* ECOM2 Comparator function enable */
#define PWM162 0x80 /* PWM162 16-bit PWM enable */
```

```
/* PCA0CPM3 Bits */
#define EECF3 0x01 /* ECCF3 Capture/Compare Flag Interrupt enable */
#define PWM3 0x02 /* PWM3 Pulse Width Modulation mode enable */
#define TOG3 0x04 /* TOG3 Toggle Function enable */
#define MAT3 0x08 /* MAT3 Match Function enable */
#define CAPN3 0x10 /* CAPN3 Capture negative function enable */
#define CAPP3 0x20 /* CAPP3 Capture positive function enable */
#define ECOM3 0x40 /* ECOM3 Comparator function enable */
#define PWM163 0x80 /* PWM163 16-bit PWM enable */
```

```
/* PCA0CPM4 Bits */
#define EECF4 0x01 /* ECCF4 Capture/Compare Flag Interrupt enable */
#define PWM4 0x02 /* PWM4 Pulse Width Modulation Mode enable */
#define TOG4 0x04 /* TOG4 Toggle Function enable */
#define MAT4 0x08 /* MAT4 Match Function enable */
#define CAPN4 0x10 /* CAPN4 Capture negative function enable */
#define CAPP4 0x20 /* CAPP4 Capture positive function enable */
#define ECOM4 0x40 /* ECOM4 Comparator function enable */
#define PWM164 0x80 /* PWM164 16-bit PWM enable */
```

```
/* XBR0 bits, PORT I/O Crossbar Reg 0 */
#define SMB0EN 0x01 /* SMBus 0 Bus I/O Enable bit */
#define SPI0EN 0x02 /* SPIBus 0 Bus I/O Enable bit */
#define UART0EN 0x04 /* UART0 I/O Enable bit */
#define PCA0ME0 0x08 /* PCA0 Module I/O Enable bits, bit 0 */
#define PCA0ME1 0x10 /* PCA0 Module I/O Enable bits, bit 1 */
#define PCA0ME2 0x20 /* PCA0 Module I/O Enable bits, bit 2 */
#define ECI0E 0x40 /* PCA0 External Counter Input Enable bit */
#define CP0E 0x80 /* Comparator 0 Output Enable bit */
```

```
/* XBR1 bits, PORT IO Crossbar Reg 1 */
#define CPIE 0x01 /* CP1 output enable bit */
#define T0E 0x02 /* T0 input enable bit */
#define INT0E 0x04 /* /INT0 input enable bit */
#define T1E 0x08 /* T1 input enable bit */
#define INT1E 0x10 /* /INT1 input enable bit */
#define T2E 0x20 /* T2 input enable bit */
#define T2EXE 0x40 /* T2EX input enable bit */
#define SYSCKE 0x80 /* /SYSCLK output enable bit */
```

```
/* XBR2 bits, PORT IO Crossbar Reg 2 */
#define CNVSTE 0x01 /* External Convert Start enable bit */
#define EMIFLE 0x02 /* External Memory Interface low port enable bit */
#define UART1E 0x04 /* UART1 I/O enable bit */
#define T4E 0x08 /* T4 input enable bit */
#define T4EXE 0x10 /* T4EX input enable bit */
#define XBARE 0x40 /* Crossbar enable bit */
#define WEAKPUD 0x80 /* Weak pull-up disable bit */
```

```
/* EIE1 bits, Extended Interrupt Enable 1 */
#define ESP10 0x01 /* Enable SPI0 interrupt */
#define ESMB0 0x02 /* Enable SMBus0 interrupt */
#define EWADC0 0x04 /* Enable Window Comparison ADC0 interrupt */
#define EPCA0 0x08 /* Enable PCA0 interrupt */
#define ECP0F 0x10 /* Enable comparator 0 (CP0) Falling edge interrupt */
#define ECP0R 0x20 /* Enable comparator 0 (CP0) rising edge interrupt */
#define ECP1F 0x40 /* Enable comparator 1 (CP1) Falling edge interrupt */
#define ECP1R 0x80 /* Enable comparator 1 (CP1) Rising edge interrupt */
```

```
/* EIE2 bits, Extended Interrupt Enable 2 */
#define EIE3 0x01 /* Enable timer 3 interrupt */
#define EADC0 0x02 /* Enable ADC0 End of conversion interrupt */
#define ET4 0x04 /* Enable timer 3 interrupt */
#define EADC1 0x08 /* Enable ADC1 End of conversion interrupt */
#define EX6 0x10 /* Enable External interrupt 6 */
#define EX7 0x20 /* Enable External interrupt 7 */
#define ESI 0x40 /* Enable UART1 interrupt */
#define EXVLD 0x80 /* Enable External Clock source valid interrupt */
```

```
/* RSTSRC Bits */
#define PINRSF 0x01 /* Hardware Pin Reset flag */
#define PORSF 0x02 /* Power-on Reset force and flag */
#define MCDRSF 0x04 /* Missing clock detector flag */
#define WDTRSF 0x08 /* Watchdog Timer reset flag */
#define SWRSF 0x10 /* Software Reset Force and flag */
#define CORSEF 0x20 /* Comparator 0 (CPO) Reset enable and flag */
#define CNVRSEF 0x40 /* Convert Start Reset source enable and flag */
```

```
/* SCON1 Bits */
#define RI1 0x01 /* UART1 Receive interrupt flag */
#define TI1 0x02 /* UART1 Transmit interrupt flag */
#define RB81 0x04 /* UART1 9th bit receive */
#define TB81 0x08 /* UART1 Ninth transmit bit */
#define REN1 0x10 /* UART1 Receiver enable */
#define SM21 0x20 /* UART1 Multiprocessor communication enable */
#define TXCOL1 0x20 /* UART1 Transmit Collision bit */
#define SM11 0x40 /* UART1 Receive Overflow bit */
#define RXOV1 0x40 /* UART1 Receive Overflow bit */
#define SM01 0x80 /* UART1 mode bit */
#define FE1 0x80 /* UART1 Frame Error bit */
```

![](img/916e12cdc2251a7cd262f5f07fa7bd16_169_0.png)

```
/* EIP1 Bits */
#define PSPI0 0x01       /* SPI0 interrupt priority control */
#define PSMB0 0x02       /* SMBus0 interrupt priority control */
#define PWADC0 0x04      /* ADC0 Window comparator interrupt priority control */
#define PPCA0 0x08       /* PCA0 interrupt priority control */
#define PCP0F 0x10       /* Comparator 0 (CP0) Falling interrupt priority control */
#define PCP0R 0x20       /* Comparator 0 (CP0) Rising interrupt priority control */
#define PCP1F 0x40       /* Comparator 1 (CP1) Falling interrupt priority control */
#define PCP1R 0x80      /* Comparator 1 (CP1) Rising interrupt priority control */
```

```
/* EIP2 Bits */
#define PT3 0x01         /* Timer 3 interrupt priority control */
#define PADC0 0x02       /* ADC0 End of Conversion interrupt priority control */
#define PT4 0x04         /* Timer 4 interrupt priority control */
#define PADC1 0x08       /* ADC1 End of Conversion interrupt priority control */
#define PX6 0x10         /* External interrupt 6 Priority Control */
#define PX7 0x20         /* External interrupt 7 Priority Control */
#define EP1 0x40         /* UART1 interrupt Priority Control */
#define PXVLD 0x80       /* External Clock Source valid interrupt priority control */
```

```
/* PCON bits */
#define IDLE 0x01        /* Idle mode select */
#define STOP 0x02        /* Stop mode select */
#define SSTATA1 0x08     /* UART1 Enhanced status mode select */
#define SMOD1 0x10       /* UART1 Baud Rate doubler enable */
#define SSTATA0 0x40     /* UART0 Enhanced status mode select */
#define SMOD0 0x80       /* UART0 Baud Rate doubler enable */
```

```
#endif // C8051F020_H_
```

```
/* ============================================ */
```

## Appendix B Further Examples

We list some interesting examples for the 8032 microprocessor. Some of them do not use any RTOS at all, but rely solely on interrupts. Other valuable examples can be found in the application note AN122 for the C8051F02x family (Silicon Labs, 2003a).

### B.1 Timer 0 in Mode 3 (split timer) and Timer 1 as a baud rate generator

The first example is a program showing how we can use Timer 0 in the split mode. This is not often found detailed in most books, probably because nowadays, most of the advanced versions of the 8051 have 4 or more timers available. However, if still using the original 8051, this mode 3 would effectively increase the number of timers available.

In this example, the two timers from Timer 0 (here labelled as Timer 00 and Timer 000) both run as an 8-bit timer, generating interrupts. The main program checks whether the required number of interrupts have been generated, and prints a statement accordingly.

Timer 1 is used as a baud rate generator and since Timer 0 is running in mode 3, the only way to switch on and off this timer 1 is by changing its mode. If timer 1 is set to mode 3, it is stopped. Thus as an example, we are starting the timer only before printing and switching it off once we are done with the printing command.

```
/* TimersMode3.c */

/*
    Timer 0 runs in mode 3 mode, thus splitting it into two timers,
            which we shall call Timer00 and Timer000

    Assuming that we are using a 22.1184MHz clock, then if the timers       are using sysclk/12
    as their counting pulse:
    Timer 00 generates interrupts every 78.125us,
            since it is set to count 144 times before it overflows
            hence 12800 interrupts would be equivalent to 1 second (using TLO, TF0)

    Timer 000 generates interrupts every 117.1875us,
            since it is set to count 216 times before it overflows
            hence 25600 interrupts would be equivalent to 3 seconds (using TH0, TF1)

    Timer 1 is used as the baud-rate generator, switching it on and off
            by switching it out of and into its own mode 3. No interrupts available.
```
