![](bbox=[0.1, 0.08, 0.75, 0.16])

Figure 8.61. 7 Bits + Parity + 1 Stop Bit data framing.

Figure 8.61 shows an example of using 7 data bits with 1 parity and 1 stop bit protocol. The TM4C123GH6PM MCU system provides eight UART modules (UART0–UART7), and each module can work independently to perform asynchronous serial data communications. Each module can be programmed to transmit (TX) and receive (RX) data by using the different baud rates, and each module can be driven by using the System Clock or the Internal Precision Oscillator PIOSC.

The data to be transmitted is first converted from the parallel format to the serial format and is then placed into the transmit FIFO via UARTDR. Then the data can be serially transmitted to the communication line via the transmit logic. When receiving data, the data stream is first converted from the serial to the parallel format and is then placed into the receive FIFO. Then the data can be picked up from the receive FIFO and loaded into the MCU via UARTDR.

The UART can be configured for transmit or receive via the TXE and RXE bits in the UART Control1 (UARTCTL) register. Transmit and receive are both enabled after a system reset. Before any control registers can be programmed, the UART must be disabled by clearing the UARTEN bit in UARTCTL register. If the UART is disabled during a TX or RX operation, the current transaction is completed prior to the UART stopping.

The UART module also includes a serial IR (SIR) encoder/decoder block that can be connected to an infrared transceiver to implement an IrDA SIR physical layer. The SIR function is programmed using the UARTCTL register.

# 8.5.2 Asynchronous Serial Interface Architecture and Functional Block Diagram

The functional block diagram for one UART module is shown in Figure 8.62.

Each UART module can be configured and controlled by four groups of registers: the Clock Control and Baud Rate Generation registers, the Control/Status registers (including FIFOs), the Interrupt Control and DMA Control registers, and Identification registers. The functions and properties of these registers can be described in terms of each group.

+   1. Clock Control and Baud Rate Generation Register Group:
+      - UART Clock Configuration (UARTCC) Register: Configure UART clock source.
+      - UART Control (UARTCTL) Register: Control the operations of UART.
+      - UART Integer Baud Rate Divisor (UARTIBRD) Register: Provide integer divider.
+      - UART Fractional Baud Rate Divisor (UARTFBRD) Register: Provide fraction divider.

+   2. Control/Status Register Group:
+      - UART Control (UARTCTL) Register: Control the operations of UART.
+      - UART Line Control Register (UARTLCRH): Setup data framing parameters.
+      - UART Data Register (UARTDR): Provide a temporary data storage for FIFO.
+      - UART Receive Status/Error Clear Register (UARTRSR/UARTECR): Provide data receive status and clear data framing, break, and overrun errors.