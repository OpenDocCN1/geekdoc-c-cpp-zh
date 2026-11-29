slaves. The external Quad-SPI memory can be accessed by the Cortex-M4 processor through the S-bus. The Quad-SPI peripheral is accessible by all the masters on the AHB bus matrix such as DMA1, DMA2, USB OTG HS, MAC Ethernet, LTDC, and DMA2D. Access to the Quad-SPI can be either a registers-based access or a memory-mapped region access and can use DMA where necessary.

The schematic in Figure 6-6 illustrates how the QSPI device fits into the processor architecture.

![](bbox=[0.18, 0.315, 0.85, 0.605])

# Figure 6-6. QSPI in STM32 processors

The driver code for working with QSPI flash in Nordic devices is in the source code file zephyr/drivers/flash/nrf_qspi_nor.c, and that for working with QSPI flash in STM32 devices is in the source code file zephyr/drivers/flash/flash_stm32_qspi.c.