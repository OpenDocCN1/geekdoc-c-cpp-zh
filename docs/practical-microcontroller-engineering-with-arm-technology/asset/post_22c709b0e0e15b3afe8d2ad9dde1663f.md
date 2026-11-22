
### Glitch Suppression in Multi-Master Configuration.

When a multi-master configuration is used, the GFE bit in the I2C Master Configuration Register (I2CMCR) can be set to enable glitch suppression on the SCL and SDA lines to assure proper signal values. The filter can be programmed to different filter widths using the GFEPW bit in the I2C Master Configuration Register 2 (I2CMCR2). The glitch suppression value is based on the buffered system clocks. Note that all signals will be delayed internally when glitch suppression is applied. For example, if GFEPW is set to 0x7, 31 clocks should be added onto the calculation for the expected transaction time.

## 8.4.6 I2C Module Running Speeds (Clock Rates) and Interrupts

As we mentioned in the introduction section, four I2C modules can operate at four speeds: Standard (100 kbps), Fast (400 kbps), Fast-mode Plus (1 Mbps), and High Speed (3.33 Mbps). These speeds can be selected by using the I2C Master Timer Period (I2CMTPR) register.

The I2C clock rate is determined by four parameters: CLK_PRD, TIMER_PRD, SCL_LP, and SCL_HP. The definitions for these parameters are as follows:

- CLK_PRD is the system clock period.
- SCL_LP is the low period of SCL (fixed at 6).
- SCL_HP is the high period of SCL (fixed at 4).
- TIMER_PRD is a programmed value in the I2CMTPR register. This value is determined by using the equation below and solving for TIMER_PRD.

The I2C clock period is calculated as follows:

```
SCL_PERIOD = 2 x (1 + TIMER_PRD) x (SCL_LP + SCL_HP) x CLK_PRD
```

For example, if CLK_PRD = 50ns, TIMER_PRD = 1, SCL_LP = 6, and SCL_HP = 4. This yields a SCL period as 2000 ns = 2 µs with a frequency of 1/SCL_PERIOD = 500 kHz.

Table 8.21 shows some examples of the timer periods (TIMER_PRD) that should be used to generate Standard, Fast mode, and Fast mode plus SCL frequencies for various system clocks.

Table 8.21. Examples of I2C master timer period versus speed mode.

| System Clock | Period | Standard Mode | Period | Fast Mode | Period | Fast mode Plus |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 4 MHz | 0x01 | 100 Kbps | - | - | - | - |
| 6 MHz | 0x02 | 100 Kbps | - | - | - | - |
| 12.5 MHz | 0x06 | 89 Kbps | 0x01 | 312 Kbps | - | - |
| 16 MHz | 0x07 | 100 Kbps | 0x02 | 278 Kbps | - | - |
| 20 MHz | 0x09 | 100 Kbps | 0x02 | 333 Kbps | - | - |
| 25 MHz | 0x0C | 96.2 Kbps | 0x03 | 312 Kbps | - | - |
| 33 MHz | 0x10 | 97.1 Kbps | 0x04 | 330 Kbps | - | - |
| 40 MHz | 0x13 | 100 Kbps | 0x04 | 400 Kbps | 0x01 | 1000 Kbps |
| 50 MHz | 0x18 | 100 Kbps | 0x06 | 357 Kbps | 0x02 | 833 Kbps |
| 80 MHz | 0x27 | 100 Kbps | 0x09 | 400 Kbps | 0x03 | 1000 Kbps |

## 8.4.6.1 I2C Module High-Speed Mode

The TM4C123GH6PM I2C peripheral provides support for High-speed operation as both a master and a slave. High-Speed mode is configured by setting the HS bit in the I2C Master Control/Status (I2CMCS) register. High-Speed mode transmits data at a high bit rate with a 33.3% duty cycle, but communication and arbitration are done at Standard, Fast mode, or Fast-mode plus speed, depending on which is selected by the user. When the HS bit in the I2CMCS register is set, current mode is enabled.

The clock period can be calculated using the equation below. But in the High-Speed mode, both SCL_LP and SCL_HP are fixed as SCL_LP = 2 and SCL_HP = 1.

```
SCL_PERIOD = 2 x (1 + TIMER_PRD) x (SCL_LP + SCL_HP) x CLK_PRD
```

For example: If CLK_PRD = 25 ns and TIMER_PRD = 1, it yields a SCL period as 300 ns with a frequency of 1/T = 3.33 MHz.

Table 8.22 shows some examples of timer period and system clock in High-Speed mode. Note that the HS bit in the I2CMTPR register needs to be set for the TPR value to be used in High-Speed mode.

When working as a master, the master is responsible for sending a master-code-byte in either Standard (100 Kbps) or Fast-mode (400 Kbps) before it begins transferring in High-speed mode.

The master-code byte must contain data in the form of 00001XXX and is used to tell the slave devices to prepare for a High-speed transfer. The master-code byte should never be acknowledged by a slave since it is only used to indicate that the upcoming data is going to be transferred at a higher-speed data rate. To send the master-code byte, software should place the value of the master-code byte into the I2CMSA register and write the I2CMCS register with a value of 0x13. This places the I2C master peripheral in High-speed mode, and all subsequent transfers are carried out at High-speed data rate using the normal I2CMCS command bits, without setting the HS bit in the I2CMCS register. Again, setting the HS bit in the I2CMCS register is only necessary during the master-code byte.

When operating as a High-speed slave, there is no additional software required.

## 8.4.6.2 I2C Module Interrupts Generation and Processing

The I2C module can generate interrupts when the following conditions are observed:

- Master transaction completed
- Master arbitration lost
- Master transaction error
- Master bus timeout

Table 8.22. Examples of master timer period in High-Speed mode.

| System Clock | Period | Transmit Speed |
|---|---|---|
| 40 MHz | 0x01 | 3.33 Mbps |
| 50 MHz | 0x02 | 2.77 Mbps |
| 80 MHz | 0x03 | 3.33 Mbps |

- Slave transaction received
- Slave transaction requested
- Stop condition on bus detected
- Start condition on bus detected

The I2C master and slave modules have separate interrupt signals. While both modules can generate interrupts for multiple conditions, only a single interrupt signal can be sent to the interrupt controller.

## 8.4.6.2.1 I2C Master Interrupts

The I2C master module generates an interrupt when a transaction completes in either transmit or receive mode, when arbitration is lost, or when an error occurs during a transaction. To enable the I2C master interrupt, software must set the IM bit in the I2C Master Interrupt Mask Register (I2CMIMR).

When an interrupt condition is met, software must check the ERROR and ARBLST bits in the I2C Master Control/Status (I2CMCS) register to verify that an error didn't occur during the last transaction and to ensure that arbitration has not been lost. An error condition is asserted if the last transaction was not acknowledged by the slave. If an error is not detected and the master has not lost arbitration, the application can proceed with the transfer. The interrupt is cleared by writing a 1 to the IC bit in the I2C Master Interrupt Clear Register (I2CMICR).

If the application does not need to use interrupts, the raw interrupt status is always visible in the I2C Master Raw Interrupt Status (I2CM RIS) register.

## 8.4.6.2.2 I2C Slave Interrupts

The slave module can generate an interrupt when data has been received or requested. This interrupt is enabled by setting the DATAIM bit in the I2C Slave Interrupt Mask Register (I2CSIMR).

As an interrupt occurs, the software determines whether the module should write (transmit) or read (receive) data from the I2C Slave Data Register (I2CSDR), by checking the RREQ and TREQ bits of the I2C Slave Control/Status Register (I2CSR). If the slave module is in receive mode and the first byte of a transfer is received, the FBR bit is set along with the RREQ bit. The interrupt is cleared by setting the DATAIC bit in the I2C Slave Interrupt Clear Register (I2CSICR).

As we mentioned, the slave module can generate an interrupt when a START and a STOP state is detected. These interrupts are enabled by setting the STARTIM and STOPIM bits in the I2C Slave Interrupt Mask Register (I2CSIMR) and cleared by writing a 1 to the STOPIC and STARTIC bits of the I2C Slave Interrupt Clear Register (I2CSICR).

If the application does not need to use any interrupt, the raw interrupt status is always visible via the I2C Slave Raw Interrupt Status (I2CSRIS) register.

## 8.4.7 I2C Interface Control Signals and GPIO I2C Control Registers

As we know, all peripheral devices used in the TM4C123GH6PM MCU system are interfaced to MCU via related GPIO Ports and pins, and this is also true to I2C modules. Table 8.23 lists the external signals of the I2C interface and related function.
