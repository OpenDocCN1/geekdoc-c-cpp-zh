
## BIT definitions for bits held in SFRs that are not bit-addressable and hence not directly accessible

### TMOD Bits
```c
#define TM00 0x01
#define TM01 0x02
#define C_T0 0x04
#define GATE0 0x08
#define T1M0 0x10
#define T1M1 0x20
#define C_T1 0x40
#define GATE1 0x80
```

### KCON Bits
```c
#define T0M 0x08 /* Timer 0 clock select */
#define T1M 0x10 /* Timer 1 clock select */
#define T2M 0x20 /* Timer 2 clock select */
#define T4M 0x40 /* Timer 4 clock select */
```

### PSCTL Bits
```c
#define PSWE 0x01 /* Program Store Write Enable */
#define PSEE 0x02 /* Program Store Erase Enable */
#define SFLE 0x04 /* Scratch pad Flash memory access enable */
```

### TMR3CN Bits
```c
#define T3XCLK 0x01 /* Timer 3 external clock select */
#define T3M 0x02 /* Timer 3 clock select */
#define TR3 0x04 /* Timer 3 Run control */
#define TF3 0x80 /* Timer 3 overflow flag */
```

### P7 Bits
```c
#define P7_0 0x01
#define P7_1 0x02
#define P7_2 0x04
#define P7_3 0x08
#define P7_4 0x10
#define P7_5 0x20
#define P7_6 0x40
#define P7_7 0x80
```

### SPI0CFG Bits
```c
#define SPIFRS0 0x01 /* SPI0 Frame Size, bit 0 */
#define SPIFRS1 0x02 /* SPI0 Frame Size, bit 1 */
#define SPIFRS2 0x04 /* SPI0 Frame Size, bit 2 */
#define BC0 0x08 /* SPI0 Bit Count, bit 0 */
#define BC1 0x10 /* SPI0 Bit Count, bit 1 */
#define BC2 0x20 /* SPI0 Bit Count, bit 2 */
#define CKPOL 0x40 /* SPI0 Clock polarity */
#define CKPHA 0x80 /* SPI0 Clock phase */
```

### SPI0DAT Bits, data only no bits

### ADC1 Bits, data word register, no bits

### SPI0CKR Bits
```c
#define SCR0 0x01 /* SPI0 Clock Rate */
#define SCR1 0x02
#define SCR2 0x04
#define SCR3 0x08
#define SCR4 0x10
#define SCR5 0x20
#define SCR6 0x40
#define SCR7 0x80
```

### CPT0CN Bits
```c
#define CPT0HYN0 0x01 /* Comparator 0 negative hysteresis control, bit 0 */
#define CPT0HYN1 0x02 /* Comparator 0 negative hysteresis control, bit 1 */
#define CPT0HYP0 0x04 /* Comparator 0 positive hysteresis control, bit 0 */
#define CPT0HYP1 0x08 /* Comparator 0 positive hysteresis control, bit 1 */
#define CPT0FIF 0x10 /* Comparator 0 Falling Edge Interrupt Flag */
#define CPT0RIF 0x20 /* Comparator 0 rising Edge Interrupt Flag */
#define CPT0OUT 0x40 /* Comparator 0 Output state flag */
#define CPT0EN 0x80 /* Comparator 0 Enable bit */
```

### CPT1CN Bits
```c
#define CPT1HYN0 0x01 /* Comparator 1 negative hysteresis control, bit 0 */
#define CPT1HYN1 0x02 /* Comparator 1 negative hysteresis control, bit 1 */
#define CPT1HYP0 0x04 /* Comparator 1 positive hysteresis control, bit 0 */
#define CPT1HYP1 0x08 /* Comparator 1 positive hysteresis control, bit 1 */
#define CPT1FIF 0x10 /* Comparator 1 Falling Edge Interrupt Flag */
#define CPT1RIF 0x20 /* Comparator 1 rising Edge Interrupt Flag */
#define CPT1OUT 0x40 /* Comparator 1 Output state flag */
#define CPT1EN 0x80 /* Comparator 1 Enable bit */
```

### EMI0TC Bits
```c
#define EAH0 0x01 /* EMIF Address Hold, bit 0 */
#define EAH1 0x02 /* EMIF Address Hold, bit 1 */
#define EWR0 0x04 /* EMIF /WR and /RD Pulse Width Control, bit 0 */
#define EWR1 0x08 /* EMIF /WR and /RD Pulse Width Control, bit 1 */
#define EWR2 0x10 /* EMIF /WR and /RD Pulse Width Control, bit 2 */
#define EWR3 0x20 /* EMIF /WR and /RD Pulse Width Control, bit 3 */
#define EAS0 0x40 /* EMIF Address setup time, bit 0 */
#define EAS1 0x80 /* EMIF Address setup time, bit 1 */
```

### EMI0CF Bits
```c
#define EALE0 0x01 /* ALE pulse width select, bit 0 */
#define EALE1 0x02 /* ALE pulse width select, bit 1 */
#define EMD0 0x04 /* EMIF operating mode select bit 0 */
#define EMD1 0x08 /* EMIF operating mode select, bit 1 */
#define EMD2 0x10 /* EMIF Multiplex mode select */
#define PRTSEL 0x20 /* EMIF Port Select */
```

Need help with your dissertation?

Get in-depth feedback & advice from experts in your topic area. Find out what you can do to improve the quality of your dissertation!

![](img/916e12cdc2251a7cd262f5f07fa7bd16_163_0.png)

Get Help Now

Go to www.helpmyassignment.co.uk for more info Helpmyassignment

### FLSCL Bits
```c
#define FLWE 0x01 /* Flash Read/Write Enable */
#define FRAE 0x40 /* Flash Read Always Enable */
#define FOSE 0x80 /* Flash One shot timer enable */
```

### ADC1CN Bits
```c
#define ADC1CM0 0x02 /* ADC1 Start of conversion mode select, bit 0 */
#define ADC1CM1 0x04 /* ADC1 Start of conversion mode select, bit 1 */
#define ADC1CM2 0x08 /* ADC1 Start of conversion mode select, bit 2 */
#define AD1BUSY 0x10 /* ADC1 Busy bit */
#define AD1INT 0x20 /* ADC1 Conversion complete interrupt flag */
#define AD1TM 0x40 /* ADC1 Track mode bit */
#define AD1EN 0x80 /* ADC1 Enable */
```

### ADC1CF Bits
```c
#define AMPIGN0 0x01 /* ADC1 Internal amplifier Gain, bit 0 */
#define AMPIGN1 0x02 /* ADC1 Internal amplifier Gain, bit 1 */
#define AD1SC0 0x08 /* ADC1 SAR Conversion clock period bit 0 */
#define AD1SC1 0x10 /* ADC1 SAR Conversion clock period bit 1 */
#define AD1SC2 0x20 /* ADC1 SAR Conversion clock period bit 2 */
#define AD1SC3 0x40 /* ADC1 SAR Conversion clock period bit 3 */
#define AD1SC4 0x80 /* ADC1 SAR Conversion clock period bit 4 */
```

### SMB0STA Bits

### SMB0ADR Bits
```c
#define GC 0x01 /* General call address enable */
#define SLV0 0x02 /* Slave address, bit 0 */
#define SLV1 0x04 /* Slave address, bit 1 */
#define SLV2 0x08 /* Slave address, bit 2 */
#define SLV3 0x10 /* Slave address, bit 3 */
#define SLV4 0x20 /* Slave address, bit 4 */
#define SLV5 0x40 /* Slave address, bit 5 */
#define SLV6 0x80 /* Slave address, bit 6 */
```

### T4CON Bits
```c
#define CP_RL4 0x01 /* Timer 4 Capture/Reload select */
#define C_T4 0x02 /* Timer 4 Counter/Timer Select */
#define TR4 0x04 /* Timer 4 Run Control */
#define EXEN4 0x08 /* Timer 4 External Enable */
#define TCLK1 0x10 /* Transmit clock flag for UART 1 */
#define RCLK1 0x20 /* Receive clock flag for UART 1 */
#define EXF4 0x40 /* Timer 4 External Flag */
#define TF4 0x80 /* Timer 4 Overflow Flag */
```

### SMB0CR

### REF0CN Bits
```c
#define REFBF 0x01 /* Internal reference buffer enable bit */
#define BIASE 0x02 /* ADC/DAC Bias generator enable bit */
#define TEMPE 0x04 /* Temperature sensor enable bit */
#define AD1VRS 0x08 /* ADC1 Voltage reference select */
#define AD0VRS 0x10 /* ADC0 Voltage reference select */
```

### DAC0CN Bits
```c
#define DAC0D0F0 0x01 /* DAC0 Data format bits, bit 0 */
#define DAC0D0F1 0x02 /* DAC0 Data format bits, bit 1 */
#define DAC0D0F2 0x04 /* DAC0 Data format bits, bit 2 */
#define DAC0MD0 0x08 /* DAC0 Mode bits, bit 0 */
#define DAC0MD1 0x10 /* DAC0 Mode bits, bit 1 */
#define DAC0EN 0x80 /* DAC0 enable bit */
```

### DAC1CN Bits
```c
#define DAC1IDF0 0x01 /* DAC1 Data format bits, bit 0 */
#define DAC1IDF1 0x02 /* DAC1 Data format bits, bit 1 */
#define DAC1IDF2 0x04 /* DAC1 Data format bits, bit 2 */
#define DAC1MD0 0x08 /* DAC1 Mode bits, bit 0 */
#define DAC1MD1 0x10 /* DAC1 Mode bits, bit 1 */
#define DAC1EN 0x80 /* DAC1 enable bit */
```

### PCA0MD Bits
```c
#define ECF 0x01 /* PCA Counter/Timer Overflow Interrupt enable */
#define CPS0 0x02 /* PCA0 Counter/Timer Pulse Select, bit 0 */
#define CPS1 0x04 /* PCA0 Counter/Timer Pulse Select, bit 1 */
#define CPS2 0x08 /* PCA0 Counter/Timer Pulse Select, bit 2 */
#define CIDL 0x80 /* PCA0 Counter/Timer Idle control */
```

### PCA0CPM0 Bits
```c
#define ECCF0 0x01 /* ECCF0 Capture/Compare Flag Interrupt enable */
#define PWM0 0x02 /* PWM0 Pulse Width Modulation Mode enable */
#define TOG0 0x04 /* TOG0 Toggle Function enable */
#define MAT0 0x08 /* MAT0 Match Function enable */
#define CAPN0 0x10 /* CAPN0 Capture negative function enable */
#define CAPP0 0x20 /* CAPP0 Capture positive function enable */
#define ECOM0 0x40 /* ECOM0 Comparator function enable */
#define PWM160 0x80 /* PWM160 16-bit PWM enable */
```

### PCA0CPM1 Bits
```c
#define ECCF1 0x01 /* ECCF1 Capture/Compare Flag Interrupt enable */
#define PWM1 0x02 /* PWM1 Pulse Width Modulation Mode enable */
#define TOG1 0x04 /* TOG1 Toggle Function enable */
#define MAT1 0x08 /* MAT1 Match Function enable */
#define CAPN1 0x10 /* CAPN1 Capture negative function enable */
#define CAPP1 0x20 /* CAPP1 Capture positive function enable */
#define ECOM1 0x40 /* ECOM1 Comparator function enable */
#define PWM161 0x80 /* PWM161 16-bit PWM Enable */
```

![](img/916e12cdc2251a7cd262f5f07fa7bd16_166_0.png)
