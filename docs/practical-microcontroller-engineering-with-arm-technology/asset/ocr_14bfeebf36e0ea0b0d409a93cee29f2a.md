# SSI Interrupt Mask (SSIM) Register

![](bbox=[0.18, 0.12, 0.85, 0.19])

Figure 8.16. The bit field and value in SSIM register.

+   2. Set related bits in the SSI Interrupt Mask (SSIM) register to enable selected SSI interrupts.

+   3. When interrupt events occurred, the related bits in the SSI Raw Interrupt Status (SSRIS) register are set to 1 to indicate this situation.

+   4. Whether these interrupts indicated in the SSIRIS register can be sent to the NVIC interrupt controller or not, it depends on the bit values in the SSIM register. If a bit set to 1, which means that the related interrupt is enabled, it can be transferred to the NVIC. Otherwise if a bit is cleared to 0, it has been masked and cannot be sent out.

+   5. If interrupts have been accepted and handled in the ISR, the SSI Interrupt Clear Register (SSICR) should be used to clear those interrupts, such as SSI receive timeout or overrun interrupt. Some other interrupts can be automatically cleared when the interrupt sources are recovered or modified, such as the FIFO's status being modified.

+   6. The SSI Masked Interrupt Status Register (SSMIS) is used to provide the interrupt status of masked interrupt sources.

Now let's have a closer look at these control registers and their bits functions.

# 8.3.4.4.1 SSI Interrupt Mask Register (SSIM)

Figure 8.16 shows the bit field and functions of the SSIM register. Table 8.7 shows the bit value and its function of this register.

The lowest 4 bits on this register are used to control whether these 4 related interrupt sources are enabled or disabled by setting or clearing the related bits.

Table 8.7. Bit value and its function for SSIM register.

| Bit | Name | Reset | Function |
| :--- | :--- | :--- | :--- |
| 31:4 | Reserved | 0x0 | Reserved |
| 3 | TXIM | 0 | SSI Transmit FIFO Interrupt Mask.
0: The transmit FIFO interrupt is masked (Disabled).
1: The transmit FIFO interrupt is not masked (Enabled). |
| 2 | RXIM | 0 | SSI Receive FIFO Interrupt Mask.
0: The receive FIFO interrupt is masked (Disabled).
1: The receive FIFO interrupt is not masked (Enabled). |
| 1 | RTIM | 0 | SSI Receive Time-Out Interrupt Mask.
0: The receive FIFO time-out interrupt is masked (Disabled).
1: The receive FIFO time-out interrupt is not masked (Enabled). |
| 0 | RORIM | 0 | SSI Receive Overrun Interrupt Mask.
0: The receive FIFO overrun interrupt is masked (Disabled).
1: The receive FIFO overrun interrupt is not masked (Enabled). |