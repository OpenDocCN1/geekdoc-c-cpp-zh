
audio signals for transmission along the telephone line, and this process is called modulation. For receiving the modem converts the audio signals back to digital signals, and this process is called demodulation. The modem also uses handshaking control to fulfill its functions.

## 8.3.2 Synchronous Serial Interface Architecture and Functional Block Diagram

The Synchronous Serial Interface (SSI) module provides the functionality for synchronous serial communications with peripheral devices and can be configured to use different transmission protocols, such as Freescale SPI, MICROWIRE, or the Texas Instruments™ synchronous serial interface frame formats. The size of the data frame can be configured to be between 4 and 16 bits.

The SSI module performs serial-to-parallel data conversion on the data received side and performs parallel-to-serial conversion on the data transmitted side. The Tx and Rx paths are buffered with internal FIFOs allowing up to eight 16-bit values to be stored independently.

The SSI module can be configured as either a master or a slave device. As a slave device, the SSI module can also be configured to disable its output, which allows a master device to be coupled with multiple slave devices.

The SSI module also includes a programmable bit rate clock divider and prescaler to generate the output serial clock derived from the SSI module's input clock. Some devices can use the Precision Internal Oscillator (PIOSC) as the serial bit clock. Bit rates are generated based on the input clock and the maximum bit rate supported by the connected peripheral.

For parts that include a DMA controller, the SSI module also provides a DMA interface to facilitate data transfer via DMA.

Figure 8.4 shows the architecture and functional block diagram for a single SSI module used in the TM4C123GH6PM MCU system. For all four SSI modules, each module contains an identical and independent set of these registers to control and configure each SSI module's data transmitting and receiving functions.

![](img/29c1e26d256d271a32813b5132218e81_590_0.png)

Figure 8.4 Functional block diagram of the SSI module. (Reprinted with the permission of the Texas Instruments Incorporated.)

Each SSI module can be configured and controlled by the following groups of registers:

- 1. Control/Status Register Group:
  - SSI Control 0 Register (SSICR0): Set up protocol mode, clock rate, and data size.
  - SSI Control 1 Register (SSICR1): Set up master/slave mode.
  - SSI Status Register (SSISR): Provide SSI working status (busy, FIFO empty or full).
  - SSI Data Register (SSIDR): 16-bit register used to store data to be written or read.
  - Transmit FIFO (TxFIFO): Store 8 x 16-bit data to be transmitted.
  - Receive FIFO (RxFIFO): Store 8 x 16-bit data to be received.
- 2. Clock Control Group:
  - SSI Clock Configure Register (SSICC): Control and select the clock source for the SSI.
  - SSI Clock Prescale Register (SSICPSR): Determine the divisor for the system clock.
- 3. Interrupt and DMA Control Group:
  - SSI Interrupt Mask Register (SSIIM): Enable (unmask)/disable (mask) SSI interrupt.
  - SSI Raw Interrupt Status Register (SSIRIS): Provide SSI raw interrupt status.
  - SSI Interrupt Clear Register (SSICR): Clear SSI interrupts.
  - SSI Masked Interrupt Status Register (SSIMIS): Provide masked SSI interrupt status.
  - SSI DMA Control Register (SSIDMACTL): Provide DMA control.
- 4. Transmit/Receive Logic: Provide four data communication control/handshaking signals:
  - SSInClk: SSI Module n Clock.
  - SSInFss: SSI Module n Frame.
  - SSInRx: SSI Module n Receive.
  - SSInTx: SSI Module n Transmit.
- 5. Identification Group:
  - Twelve registers in this group are used to provide identification numbers for all used SSI peripherals.

We discuss these registers and their functions one by one in the following sections.

First let’s have a closer look at the data transmission format or frame used in the serial data communications.

## 8.3.3 The Synchronous Data Transmission Format and Frame

The general transmission and receiving process for synchronous serial data are as follows:

- 1. Under the control and configuration of related SSI control registers, each piece of data to be transmitted is first stored into the FIFO via SSIDR.
- 2. When the transmission and reception process begins, each transmitted data is sent from the FIFO to the serial communication line via SSInTx pin.
- 3. The transmission/reception speed is controlled by the baud rate determined by the SSICC and SSICPSR registers.
- 4. The data transmission/reception frame is controlled by the SSInFss and the SSInClk signals together.

Each data frame is between 4 and 16 bits long, depending on the size of data programmed and is transmitted starting with the MSB. There are three basic frame types that can be selected by programming the FRF bit in the SSICR0 register:

- 1. Texas Instruments™ Synchronous Serial
- 2. Freescale SPI
- 3. MICROWIRE

For all three formats, the serial transmission/reception clock SSInClk is held inactive while the SSI is idle, and it becomes active and transitions at the programmed frequency only during the active transmission or reception of data. The idle state of SSInClk is used to provide a receive timeout indication that occurs when the receiving FIFO still contains data after a timeout period.

Table 8.2 lists some important properties for three data frames used in the synchronous serial interface.

| Frame | Mode | SSInClk Active level | SSInFss Active level | Function |
| :--- | :--- | :--- | :--- | :--- |
| TI Synchronous Serial | Full-Duplex 4 wires | LOW | One pulse at one clock period | The SSInFS is pulled High for one SSInClk period. The value to be transmitted is transferred from the transmit FIFO to the serial shift register of the transmit logic. On the next rising edge of SSInClk, the MSB of the 4- to 16-bit data frame is shifted out on the SSInTx pin. The MSB of the received data is latched on the SSInRx pin by the off-chip serial slave device. |
| Freescale SPI | Full-Duplex 4 wires | Programmed by SPO & SPH | LOW | The Freescale SPI interface is a four-wire interface where the SSInFS signal behaves as a slave select. The main feature of the Freescale SPI format is that the clock and the gated signals are controlled through the programmable control registers SSICR0, SSICPSR and SSICR control register. |
| MICROWIRE | Half-Duplex 4 wires | Rising Edge | LOW | MICROWIRE format is very similar to SPI format, except that transmission is half-duplex instead of full-duplex and uses a master-slave message passing technique. Each serial transmission consists of an 8-bit control word that is transmitted from the SSI to the off-chip slave device. During this transmission, no incoming data is received by the SSI. After the message has been sent, the off-chip slave device transmits a 4- to 16-bit piece of data back to the SSI. After the last bit of the 8-bit control message has been sent, responds with the required data. The returned data is 4 to 16 bits in length, making the total frame length anywhere from 13 to 25 bits. |

In summary, when transmitting/receiving data with three different data frames, the SSInFss pin is forced to LOW to provide an active signal to enable the data to be transmitted/received between master and slave devices. The SSInFss is also used to select the slave device. The differences between these three frames are:

- For the TI Synchronous Serial frame, the rising edge of the SSInClk is always an active edge used to trigger the transmitter or receiver to latch the data bit into the SSInTx or SSInRx line.
- For the Freescale SPI frame, the active level or the polarity of the SSInClk and the active triggering edge or the phase of the SSInClk can be programmed by using two bits, SPO (Serial Clock Polarity) and SPH (Serial Clock Phase) controls, in the SSICR0 register.
- For the MICROWIRE frame, it is very similar to TI Synchronous Serial format except that its transmission is half-duplex instead of full-duplex and uses a master–slave message passing technique.

Now let’s have a closer look at three frames.

### 8.3.3.1 Texas Instruments™ Synchronous Serial Frame

Figure 8.5 shows an illustration for the data transmission/reception using the TI Synchronous Serial frame. The operational sequence for data transmitting/receiving in this frame is as follows:

- 1. When the SSI is idle, the transmission line SSInTx is in tri-state and the SSInClk and the SSInFss signals are forced to LOW.
- 2. Once the transmit FIFO contains any data, the SSInFss is pulsed High for one SSInClk period to indicate that a transmission begins. Then the SSInFss is kept in LOW for the entire data transmission/reception period. The value to be transmitted is also transferred from the transmit FIFO to the serial shift register of the transmit logic.
- 3. On the next rising edge of SSInClk, the MSB of the 4- to 16-bit data frame is shifted out on the SSInTx pin. Likewise, the MSB of the received data is shifted onto the SSInRx pin by the off-chip serial slave device at the same time.
- 4. Both the SSI and the off-chip serial slave device then clock each data bit into their serial shifter on each falling edge of SSInClk.
- 5. After the LSB has been latched, the entire received data (4-16 bits) that are located at the serial shifter is then transferred from the serial shifter to the receive FIFO on the next rising edge of SSInClk.

### 8.3.3.2 Freescale SPI Frame

Similar to the TI Synchronous Serial frame, the Freescale SPI interface is also a four-wire interface where the SSInFss signal works as a slave select. The special feature of the

![](img/29c1e26d256d271a32813b5132218e81_592_0.png)

Figure 8.5. Operational timing sequence of the TI synchronous serial frame. (Reprinted with the permission of the Texas Instruments Incorporated.)
