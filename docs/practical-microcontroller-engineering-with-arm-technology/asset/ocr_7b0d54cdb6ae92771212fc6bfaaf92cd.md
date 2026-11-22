signals. The AFSEL bit field in the GPIO Alternate Function Select (GPIOAFSEL) register should be set to 1 to choose the UART function. The number in parentheses is the encoding that must be programmed into the PMCx field in the GPIO Port Control (GPIOPCTL) register to assign the UART signal to the specified GPIO pin.

# 8.5.5 UART Module Initializations and Configurations

Before any UART module can perform any data operations, either transmit or receive, the selected UART module must be initialized and configured properly to enable the module to perform its normal data operations.

This initialization and configuration job can be divided into the following three parts based on their functions on different peripherals:

+   1. Initialize and configure the UART-related GPIO ports and pins.
+   2. Initialize and configure the clock source and baud rate for the UART module.
+   3. Initialize and configure UART module.

Let's use an example to illustrate how to initialize and configure a UART module with an assumption of using a default 16-MHz system clock as the clock source for the UART module 1.

# 8.5.5.1 Initialize and Configure the UART-Related GPIO Ports and Pins

Perform the following operations to complete the configurations for the UART-related GPIO Ports and GPIO pins:

+   - Enable and clock the appropriate GPIO module via the RCGCGPIO register. Here since we use UART module 1, enable and clock the GPIO Port B (see Table 8.36).
+   - Set the AFSEL bits on the GPIOB_AFSEL register for the appropriate pins. Here since we use PB0 and PB1, set 0x03 to this register to select and set PB0 and PB1.
+   - Configure the PMCx fields in the GPIO_PCTL register to assign the UART signals to the appropriate pins. Here since PB1 and PB0 are used for U1TX and U1RX pins, a 0x00000011 should be set to the GPIOB_PCTL register (see number in the parentheses on Table 8.36).
+   - Set GPIO Port B, exactly PB1 and PB0, as digital function pins.

# 8.5.5.2 Initialize and Configure Clock Source and Baud Rate for the UART Module

Perform the following operations to complete these configurations:

+   - Enable the clock for the UART module using the RCGCUART register.
+   - The following asynchronous communication parameters are selected and used for this UART module 1 operations:
+   - 115,200 baud rate.
+   - 8-bit data length.
+   - One Stop bit.
+   - No parity.
+   - FIFOs disabled.
+   - No interrupts.