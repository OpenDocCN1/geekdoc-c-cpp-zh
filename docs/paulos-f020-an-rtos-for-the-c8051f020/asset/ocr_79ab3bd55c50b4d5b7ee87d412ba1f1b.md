```
/* T4CON Bits */
#define CP_RL4  0x01  /* Timer 4 Capture/Reload select */
#define C_T4    0x02  /* Timer 4 Counter/Timer Select */
#define TR4     0x04  /* Timer 4 Run Control */
#define EXEN4   0x08  /* Timer 4 External Enable */
#define TCLK1   0x10  /* Transmit clock flag for UART 1 */
#define RCLK1   0x20  /* Receive clock flag for UART 1 */
#define EXF4    0x40  /* Timer 4 External Flag */
#define TF4     0x80  /* Timer 4 Overflow Flag */
```

```
/* SMB0CR */
/* REF0CN Bits */
#define REFBF   0x01  /* Internal reference buffer enable bit */
#define BIASE   0x02  /* ADC/DAC Bias generator enable bit */
#define TEMPE   0x04  /* Temperature sensor enable bit */
#define AD1VRS  0x08  /* ADC1 Voltage reference select */
#define AD0VRS  0x10  /* ADC0 Voltage reference select */
```

```
/* DAC0CN Bits */
#define DAC0D0F0 0x01  /* DAC0 Data format bits, bit 0 */
#define DAC0D0F1 0x02  /* DAC0 Data format bits, bit 1 */
#define DAC0D0F2 0x04  /* DAC0 Data format bits, bit 2 */
#define DAC0MD0  0x08  /* DAC0 Mode bits, bit 0 */
#define DAC0MD1  0x10  /* DAC0 Mode bits, bit 1 */
#define DAC0EN   0x80  /* DAC0 enable bit */
```

```
/* DAC1CN Bits */
#define DAC1IDF0 0x01  /* DAC1 Data format bits, bit 0 */
#define DAC1IDF1 0x02  /* DAC1 Data format bits, bit 1 */
#define DAC1IDF2 0x04  /* DAC1 Data format bits, bit 2 */
#define DAC0MD0  0x08  /* DAC0 Mode bits, bit 0 */
#define DAC0MD1  0x10  /* DAC0 Mode bits, bit 1 */
#define DAC0EN   0x80  /* DAC0 enable bit */
```

```
/* PCA0MD Bits */
#define ECF     0x01  /* PCA Counter/Timer Overflow Interrupt enable */
#define CPS0    0x02  /* PCA0 Counter/Timer Pulse Select, bit 0 */
#define CPS1    0x04  /* PCA0 Counter/Timer Pulse Select, bit 1 */
#define CPS2    0x08  /* PCA0 Counter/Timer Pulse Select, bit 2 */
#define CIDL    0x80  /* PCA0 Counter/Timer Idle control */
```