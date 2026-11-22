# ## 8.5 UNIVERSAL ASYNCHRONOUS RECEIVERS/TRANSMITTERS (UARTs)

The Universal Asynchronous Receivers and Transmitters (UART) provide asynchronous serial data communications for MCU- and UART-compatible devices. The UART is very similar to Synchronous Serial Interface (SSI) in working principle and structure, but the only difference is that the former belongs to the asynchronous communications and the latter is the synchronous serial communication interface.

The UART performs the parallel-to-serial functions in the transmitting mode and serial-to-parallel conversions in the receiving mode. It is very similar in functionality to a popular UART, but is not register-compatible with any UART.

Some of important features of the Tiva™ UART include:

+   * A 16 × 12-bit receive FIFO (16 × 8-bit data with 4 control-bit) and a 16 × 8-bit transmit FIFO.
+   * Programmable baud rate generator.
+   * Automatic generation and stripping of Start, Stop, and Parity bits.
+   * Line break generation and detection.
+   * Programmable serial interface with
+     * 5, 6, 7, or 8 data bits.
+     * Even, Odd, Stick, or no parity bit generation and detection.
+     * 1 or 2 stop bits generation.
+     * Baud rate generation, from 0 to processor clock/16.
+   * Modem control/flow control.
+   * IrDA serial-IR (SIR) encoder/decoder.
+   * DMA interface and 9-bit operation.

First let's take a look at the asynchronous serial data communication protocols.

# ## 8.5.1 Asynchronous Serial Communication Protocols and Data Framing

We have provided detailed discussions about the asynchronous serial data communication protocols and data framing in Section 8.3.1. Unlike SSI, in which both transmitter and receiver use the same clock rate as the data operation timing base to ensure both master and slave to transmit and receive data correctly, in asynchronous serial data communications, the transmitter and receiver use its own clock as the timing base, and therefore the pre-defined data communication protocols and data framing are necessary to make this kind of data transmitting and receiving successful.

As shown in Figure 8.3, each piece of serial data to be transmitted should be configured as follows:

+   1. A logic High is appeared on the communication line when the transmission line is idle.
+   2. A High-to-Low transaction starts an asynchronously data communication.
+   3. The data can be 5, 6, 7, or 8 bits long attached with 0 or 1 parity bit and 1 or 2 stop bits.