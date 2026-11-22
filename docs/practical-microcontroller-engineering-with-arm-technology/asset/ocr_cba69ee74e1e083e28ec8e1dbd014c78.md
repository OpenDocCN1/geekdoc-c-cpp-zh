+   4. Use SysCtlPeripheralEnable() API function to enable and clock the GPIO Port F.

+   5. Use SysCtlPeripheralEnable() API function to enable and clock the UART1 module.

+   6. Use GPIO_PinTypeGPIOOutput() API function to define PF2 as an output pin.

+   7. Use GPIO_PinTypeUART() API function to setup PB1 and PB0 as UART function pins.

+   8. Use GPIO_PinConfigure() API function to configure PB1 as U1TX pin. The macro defined above, GPIO_PB1_U1TX, should be used as the argument for this function.

+   9. Use GPIO_PinConfigure() API function to configure PB0 as U1RX pin. The macro defined above, GPIO_PB0_U1RX, should be used as the argument for this function.

+   10. Use UARTDisable() to disable the UART1 module since we need to start the initialization and configuration process for this UART module 1.

+   11. Call the UARTConfigSetExpClk() API function to setup the UART1 module to work as a master with a baud rate of 115200. Four parameters are used for this function. The first is the base address of this mode, UART1_BASE. The second can be directly typed with the real system clock frequency, such as 16000000 (16 MHz) or obtained by calling the system function SysCtlClockGet(). The third is the baud rate used by this UART1 module, here one can directly type 115200 for this parameter. The fourth is an ORed combination of multiple framing parameters, such as data length, number of stop bits, and parity bits. Here one can use some macros for these parameters and OR them together, such as UART_CONFIG_WLEN_8|UART_CONFIG_STOP_ONE|UART_CONFIG_PAR_NONE.

+   12. Call the UARTFIFOLevelSet() API function to set the interrupt triggering levels for both transmit and receive FIFOs. Three parameters are used for this function. The first is the UART1_BASE, the second and third are the interrupt triggering levels for transmit and receive FIFOs. We prefer to trigger both transmit and receive interrupt levels to 1/8, which means that a transmit or a receive interrupt would be generated if only one character is placed into the transmit FIFO or received from the receive FIFO. Two macros, UART_FIFO_TX1_8 and UART_FIFO_RX1_8, can be used for these two parameters.

+   13. Call the UARTEnable() API function to enable the UART1 module after this initialization.

+   14. Use UARTIntRegister() API function to register an interrupt handler for either interrupt. Two parameters are used for this function. The first is the UART1_BASE and the second is a pointer point to the interrupt handler. This handler has been declared at the beginning on this source code, void UARTIntHandler(void);. So just place the name of this handler UARTIntHandler as the second parameter for this function.

+   15. Call the IntEnable() API function with the INT_UART1 as the unique argument to enable the UART1 interrupt sources.

+   16. Call the UARTIntEnable() API function to enable specified UART1 interrupt sources. Here we only take care of data receiving and data receiving timeout, therefore two macros, UART_INT_RX|UART_INT_RT can be ORed together as the second parameter for this function. The first parameter is the UART1_BASE.

+   17. Call the IntMasterEnable() API function to globally enable all maskable interrupts.

+   18. A for() loop is used to continuously transmit 26 English letters, from 'A' to 'Z' to the slave. The local variable s_data can be used as the loop counter starting from 'A' and ending at 'Z'.

+   19. The loop body for the for() loop is to call the UARTCharPut() API function to write the s_data to the transmit FIFO.

+   20. Use a while() loop with the intFlag as the loop condition to wait all 26 English letters have been received inside the UART1 interrupt handler. The intFlag is a global Boolean