+   - Slave transaction received
+   - Slave transaction requested
+   - Stop condition on bus detected
+   - Start condition on bus detected

The I2C master and slave modules have separate interrupt signals. While both modules can generate interrupts for multiple conditions, only a single interrupt signal can be sent to the interrupt controller.

# 8.4.6.2.1 I2C Master Interrupts

The I2C master module generates an interrupt when a transaction completes in either transmit or receive mode, when arbitration is lost, or when an error occurs during a transaction. To enable the I2C master interrupt, software must set the 1M bit in the I2C Master Interrupt Mask Register (I2CMIMR).

When an interrupt condition is met, software must check the ERROR and ARBLST bits in the I2CMaster Control/Status (I2CMCS) register to verify that an error didn't occur during the last transaction and to ensure that arbitration has not been lost. An error condition is asserted if the last transaction was not acknowledged by the slave. If an error is not detected and the master has not lost arbitration, the application can proceed with the transfer. The interrupt is cleared by writing a 1 to the IC bit in the I2C Master Interrupt Clear Register (I2CMICR).

If the application does not need to use interrupts, the raw interrupt status is always visible in the I2C Master Raw Interrupt Status (I2CM RIS) register.

# 8.4.6.2.2 I2C Slave Interrupts

The slave module can generate an interrupt when data has been received or requested. This interrupt is enabled by setting the DATAIM bit in the I2C Slave Interrupt Mask Register (I2CSIMR).

As an interrupt occurs, the software determines whether the module should write (transmit) or read (receive) data from the I2C Slave Data Register (I2CSDR), by checking the RREQ and TREQ bits of the I2C Slave Control/Status Register (I2CSR). If the slave module is in receive mode and the first byte of a transfer is received, the FBR bit is set along with the RREQ bit. The interrupt is cleared by setting the DATAIC bit in the I2C Slave Interrupt Clear Register (I2CSICR).

As we mentioned, the slave module can generate an interrupt when a START and a STOP state is detected. These interrupts are enabled by setting the STARTIM and STOPIM bits in the I2C Slave Interrupt Mask Register (I2CSIMR) and cleared by writing a 1 to the STOPIC and STARTIC bits of the I2C Slave Interrupt Clear Register (I2CSICR).

If the application does not need to use any interrupt, the raw interrupt status is always visible via the I2C Slave Raw Interrupt Status (I2CSRIS) register.

# 8.4.7 I2C Interface Control Signals and GPIO I2C Control Registers

As we know, all peripheral devices used in the TM4C123GH6PM MCU system are interfaced to MCU via related GPIO Ports and pins, and this is also true to I2C modules. Table 8.23 lists the external signals of the I2C interface and related function.