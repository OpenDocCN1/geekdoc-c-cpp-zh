# UARTIFLS Register

![](bbox=[0.19, 0.105, 0.9, 0.165])

Figure 8.70. Bits configurations for UARTIFLS register.

+   - UART Interrupt Mask (UARTIM) Register.
+   - UART Masked Interrupt Status (UARTMIS) Register.
+   - UART Interrupt Clear Register (UARTICR).
+   - UART DMA Control (UARTDMACTL) Register.

Now let's have a closer look at these registers one by one.

# 8.5.3.9.1 UART Interrupt FIFO Level Select (UARTIFLS) Register

The UARTIFLS register is the interrupt FIFO level select register. This register can be used to define the FIFO level at which the TXRIS and RXRIS bits in the UARTRIS register are triggered.

The interrupts are generated based on a transition through a level rather than being based on the level. This means that the interrupts are generated when the fill level progresses through the trigger level. For example, if the receive trigger level is set to the half-way mark, the interrupt is triggered as the module is receiving the 9th character.

After a system reset, the TXIFLSEL and RXIFLSEL bits are configured so that the FIFOs trigger an interrupt at the half-way mark.

Figure 8.70 shows the bit configurations of the UARTIFLS register, and Table 8.34 shows the bit field and functions for this register.

# 8.5.3.9.2 UART Raw Interrupt Status (UARTRIS) Register

This is a 32-bit register, but only the lower 9 bits are used to indicate the raw interrupt status for related UART events or errors. If any of these bits is set to 1, it means that a corresponding raw interrupt has occurred. Otherwise if that bit is 0, no related interrupt has occurred. Figure 8.71 shows the bit configurations for this register.

# 8.5.3.9.3 UART Interrupt Mask (UARTIM) Register

Similar to UARTRIS register, this register is used to enable and disable the related raw interrupt to be sent to the interrupt controller to be further processed. The bit configurations for this register are also shown in Figure 8.71. If a bit is set to 1, the corresponding raw interrupt set in the UART RIS register is unmasked and can be sent to the NVIC to be further handled. If a bit is 0, the corresponding raw interrupt cannot be sent to the NVIC.

Table 8.34. Bit-field value and its function for the UARTIFLS register.

| Bit | Name | Reset | Function |
|---|---|---|---|
| 31:6 | Reserved | 0x000 | Reserved |
| 5:3 | RXIFLSEL | 0x0 | UART Receive Interrupt FIFO Level Select.
0x0: RX FIFO >= 1/8 full; 0x1: RX FIFO >= 1/4 full; 0x2: RX FIFO >= 1/2 full (default)
0x3: RX FIFO >= 3/4 full; 0x4: RX FIFO >= 7/8 full; 0x5-0x7 Reserved. |
| 2:0 | TXIFLSEL | 0x0 | UART Transmit Interrupt FIFO Level Select.
0x0: TX FIFO <= 1/8 empty; 0x1: TX FIFO <= 1/4 empty; 0x2: TX FIFO <= 1/2 empty (default)
0x3: TX FIFO <= 3/4 empty; 0x4: TX FIFO <= 7/8 empty; 0x5-0x7 Reserved. |