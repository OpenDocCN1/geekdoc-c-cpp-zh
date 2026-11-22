# SSI Control 1 (SSICR1) Register

![](bbox=[0.19, 0.105, 0.82, 0.15])

# Figure 8.12. The bit field and functions of the SSICR1 Register.

# 8.3.4.3 SSI Module Control/Status and FIFO Control

As we discussed in Section 8.3.2, the following control registers belong to SSI module control and status group:

+   - SSI Control 0 Register (SSICR0): Setup protocol mode, clock rate and data size.
+   - SSI Control 1 Register (SSICR1): Setup master/slave mode.
+   - SSI Status Register (SSISR): Provide SSI working status (busy, FIFO empty or full).
+   - SSI Data Register (SSIDR): 16-bit register used to store data to be written or read.
+   - Transmit FIFO (TxFIFO): Store 8x16-bit data to be transmitted.
+   - Receive FIFO (RxFIFO): Store 8x16-bit data to be received.

The SSICR0 register has been discussed in the last section. Let's start our discussion from the SSICR1 register.

# 8.3.4.3.1 SSI Control 1 Register (SSICR1)

This register is used to provide additional control for the SSI data transmission and reception functions. Figure 8.12 shows the bit field and functions of this register. Table 8.5 shows the bit value and its function of this register.

Two points to be noted when using this register: (1) The EOT bit is only valid when the SSI works as a master device (MS = 0x0), and (2) The SSE bit must be cleared to 0 to disable the SSI when it is in the initialization or configuration process.

# Table 8.5. Bit value and its function for SSICR1 register.

| Bit | Name | Reset | Function |
|---|---|---|---|
| 31:5 | Reserved | 0x0 | Reserved |
| 4 | EOT | 0 | End Of Transmission
0: Bit is only valid for Master mode devices and operations (MS = 0x0).
1: The TXRIS interrupt indicates that the transmit FIFO is half-full or less.
1: The End of Transmit interrupt mode for the TXRIS interrupt is enabled. |
| 3 | Reserved | 0 | Reserved |
| 2 | MS | 0 | SSI Master/Slave Select.
Select Master or Slave mode and can be modified only when the SSI is disabled (SSE = 0).
0: The SSI is configured as a Master.
1: The SSI is configured as a Slave. |
| 1 | SSE | 0 | SSI Serial Port Enable.
0: SSI operation is disabled.
1: SSI operation is enabled.
This bit must be cleared before any control registers are reprogrammed. |
| 0 | LBM | 0 | SSI Loopback Mode.
0: Normal serial port operation enabled.
1: Inverted or looped back serial shift register is connected internally to the input of the receive serial shift register. |