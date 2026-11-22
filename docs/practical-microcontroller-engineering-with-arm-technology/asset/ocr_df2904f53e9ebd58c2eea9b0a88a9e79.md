communications and operations. Because the TM4C123GH6PM MCU contains quite a few peripherals related to serial interface and communications, we only introduced and discussed three major serial peripherals, SSI, I2C, and UART. We leave some other serial peripherals to be introduced in the following chapters, such as USB and CANs.

We started our discussion from the Synchronous Serial Interface (SSI) that is also called Synchronous Peripheral Interface (SPI) in this chapter. Three example projects related to SSI are introduced and discussed with line-by-line illustrations:

+   - On-Board LCD Interface Programming Project
+   - On-Board 7 Segment LED Interface Programming Project
+   - Digital to Analog Converter Programming Project

These projects are built by using the Direct Register Access (DRA) model and method.

Also some important and popular API functions provided by the TivaWare™ Peripheral Driver Library are discussed in Section 8.3.8. An SSI-related project using the API function, SDLDC, is analyzed and discussed with details in that part.

Following the discussions about the SSI, we began our discussion about the I2C bus with a real project to interface the BQ32000 Real Time Clock via the I2C bus.

The I2C API functions provided by TivaWare™ Peripheral Driver Library are discussed in Section 8.4.11. A lab project Lab8_5 is assigned as a part of home work for the readers.

The Universal Asynchronous Receivers and Transmitters (UART) are discussed at Section 8.5. This is an asynchronous serial data communication protocol and widely applied in most data communication implementations. A real project that is about the loop back test for the UART is built with the DRA model.

The API functions provided by TivaWare™ Peripheral Driver Library are discussed in Section 8.5.7. An example UART project developed by using the UART API functions is provided as a lab project Lab8_6, which belongs to a part of homework.

# HOMEWORK

# 1. True/False Selections

+   1. In order to enable a GPIO pin to work as an alternate function pin, the related bit on the GPIO Alternate Function Select register (GPIOAFSEL) should be cleared to 0.
+   2. The SSI and I2C belong to synchronous serial interface or bus, but the UART is an asynchronous serial data communication system.
+   3. Generally, the SCI belongs to the asynchronous serial communication interface and SSI or SPI belongs to the synchronous serial communication interface.
+   4. Both full-duplex and half-duplex communication mode use two data lines to transmit and receive data in the serial format.
+   5. A basic asynchronous serial data framing is composed of Start signal, number of data bits, number of stop bits, and parity bit.