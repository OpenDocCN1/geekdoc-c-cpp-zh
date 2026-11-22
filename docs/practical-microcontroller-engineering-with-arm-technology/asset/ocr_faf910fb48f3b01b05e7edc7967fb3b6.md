![](bbox=[0.19, 0.09, 0.86, 0.18])

Figure 8.50. The bit configurations in the I2CMCS register (Reading).

# ## 8.4.8.1.2 I2C Master Control/Status Register (I2CMCS)

This is a 32-bit register and provides double functions for the I2C module to perform either a reading or a writing operation. When reading, this register uses the lower 8-bits to indicate the current running status of the I2C module. When writing, this register uses the lower 5 bits to set up the operational parameters for the next data operation.

Figure 8.50 shows the bit-field configurations in the reading status, and Table 8.24 shows the bit-field values and functions in the reading status. Figure 8.51 shows the bit field configurations in the writing status, and Table 8.25 shows the bit field values and functions in the writing status.

# ## 8.4.8.1.3 I2C Master Data Register (I2CMDR)

This is a 32-bit register with lowest 8-bit (byte) used to contain the data to be transmitted when in the Master Transmit state and the data received when in the Master Receive state.

# ## 8.4.8.1.4 I2C Master Timer Period Register (I2CMTPR)

This register is programmed to set the timer period for the SCL clock and assign the SCL clock to either standard or high-

# Table 8.24. Bit-field value and its function for I2CMCS register (Reading Status).

| Bit | Name | Reset | Function |
|---|---|---|---|
| 31:8 | Reserved | 0x0 | Reserved |
| 7 | CLKTO | 0x0 | Clock Timeout Error.
0: No clock timeout error occurred.
1: A clock timeout error has occurred. |
| 6 | BUSBSY | 0x0 | Bus Busy.
0: The I2C bus is idle.
1: The I2C bus is busy. The bits changes based on the START and STOP conditions. |
| 5 | IDLE | 0x0 | 0: The I2C controller is not idle.
1: The I2C controller is idle |
| 4 | ARBLST | 0x0 | Arbitration Lost.
0: The I2C controller won arbitration.
1: The I2C controller lost arbitration |
| 3 | DATAACK | 0x0 | Acknowledge Data.
0: The received data was acknowledged.
1: The transmitted data was NOT acknowledged. |
| 2 | ADRACK | 0x0 | Acknowledge Address.
0: The transmitted address was acknowledged.
1: The transmitted address was NOT acknowledged. |
| 1 | ERROR | 0x0 | 0: No error was detected on the last operation.
1: An error occurred on the last operation. |
| 0 | BUSY | 0x0 | 0: The I2C controller is idle.
1: The I2C controller is busy. |