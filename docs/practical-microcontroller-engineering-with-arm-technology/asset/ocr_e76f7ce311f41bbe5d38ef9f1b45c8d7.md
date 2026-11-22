![](bbox=[0.09, 0.09, 0.85, 0.17])

# Figure 8.66. Bits configurations for UARTLCRH register.

+   4. Reprogram to modify the control register.

+   5. Enable the UART.

# 8.5.3.8.2 UART Line Control Register (UARTLCRH)

The UARTLCRH register is the line control register, and it is used to configure serial data communication parameters such as data length, parity, and stop bit.

When updating the baud-rate divisor (UARTIBRD and/or UARTIFRD), the UARTLCRH register must also be written. The bit configuration for the UARTLCRH register is shown in Figure 8.66. The bit field and bit function for this register are shown in Table 8.32.

# 8.5.3.8.3 UART Receive Status/Error Clear Register (UARTRSR/UARTECR)

The UARTRSR/UARTECR is a 32-bit register, but only the lowest 4/8 bits are used to indicate the data operation status and all of these status bits can be cleared by writing any value to this register. Therefore this register has two functions: When reading, the data operational status and error status are displayed; when writing, all error bits are cleared.

In addition to the UARTDR registers, receive status can also be read from this UARTRSR register. If the status is read from this register, then the status information corresponds to the entry read from UARTDR prior to reading UARTRSR. The status information for overrun is set immediately when an overrun condition occurs.

# Table 8.32. Bit-field value and its function for the UARTLCRH register.

| Bit | Name | Reset | Function |
| :--- | :--- | :--- | :--- |
| 31:8 | Reserved | 0x000 | Reserved |
| 7 | SPS | 0x0 | UART Stick Parity Select. When bits 1, 2, and 7 of UARTLCRH are set, the parity bit is transmitted and checked as a 0. When bits 1 and 2 are set and bit 7 is cleared, the parity bit is transmitted and checked as a 1. When bits 1 and 2 are cleared, stick parity is disabled. |
| 6:5 | WLEN | 0x0 | The bus indicates the number of data bits transmitted or received in a frame as follows: 0x0: 5 bits (default); 0x1: 6 bits; 0x2: 7 bits; 0x3: 8 bits. |
| 4 | FEN | 0x0 | UART FIFOs Enable. 0: The FIFOs are disabled (Character mode). The FIFOs become 1-byte-deep holding registers. 1: The transmit and receive FIFO buffers are enabled (FIFO mode). |
| 3 | STP2 | 0x0 | UART 2 Stop Bits Select. 0: 1 stop bit is used. 1: 2 stop bits are used. |
| 2 | EPS | 0x0 | UART Even Parity Select. 0: Odd parity is selected. 1: Even parity is selected. |
| 1 | PEN | 0x0 | UART Parity Enable. 0: No parity is used. 1: Parity is enabled. |
| 0 | BRK | 0x0 | UART Send Break. 0: Normal operation. 1: A low level is continually output on the UnTx signal, after completing transmission of the current character. For the proper execution of the break command, software must set this bit for at least two frames (character periods). |