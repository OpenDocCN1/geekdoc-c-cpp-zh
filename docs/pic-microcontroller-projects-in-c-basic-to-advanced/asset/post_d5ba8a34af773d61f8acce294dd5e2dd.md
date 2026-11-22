
Also,

T_BIT = 8 * T_Q = 8 * 0.2 = 1.6 µs

and

NBR = 1/T_BIT = 1/1.6 µs = 625,000 bits/s or 625 Kb/s.

To compensate for phase shifts between the oscillator frequencies of the nodes on the bus, each CAN controller must synchronize to the relevant signal edge of the received signal. Two types of synchronization are defined: hard synchronization and resynchronization. Hard synchronization is done only at the beginning of a message frame, when each CAN node aligns the Sync_Seg of its current bit time to the recessive or dominant edge of the transmitted SOF. According to the rules of synchronization, if a hard synchronization occurs, there will not be a resynchronization within that bit time. With resynchronization, the Phase_Seg1 may be lengthened or Phase_Seg2 may be shortened. The amount of change of the phase buffer segments has an upper bound given by the Synchronization Jump Width (SJW). The SJW is programmable between 1 and 4, and its value is added to Phase_Seg1, or subtracted from Phase_Seg2.

## PIC Microcontroller CAN Interface

PIC microcontrollers can be used in CAN bus-based projects. In general, any type of PIC microcontroller can be used, but some PIC microcontrollers (e.g. PIC18F258) have built-in CAN modules that simplify the design of CAN bus-based systems. Microcontrollers with no built-in CAN modules can also be used in CAN bus applications, but additional hardware and software are required, making the design costly and also more complex.

Figure 7.142 shows the block diagram of a PIC microcontroller-based CAN bus application. Here, a PIC microcontroller with no built-in CAN module is used.

![](img/1211a917271e756b4192a7e17be95088_558_0.png)

Figure 7.142: CAN Node with Any PIC Microcontroller.

![](img/1211a917271e756b4192a7e17be95088_559_0.png)

Figure 7.143: CAN Node with an Integrated CAN Module.

The microcontroller is connected to the CAN bus using an external MCP2515 CAN controller chip and an MCP2551 CAN bus transceiver chip. This configuration is suitable for a quick upgrade to an existing design using any PIC microcontroller.

For new CAN bus-based designs, it is easier to use a PIC microcontroller with a built-in CAN module. As shown in Figure 7.143, such devices include built-in CAN controller hardware on the chip. All that is required to make a CAN node is then to add a CAN transceiver chip.

In this project, the PIC18F258 microcontroller is used in a CAN bus-based project. The description and operating principles given in this section are in general applicable to other PIC microcontrollers with CAN modules.

## PIC18F258 Microcontroller

PIC18F258 is a high performance 8-bit microcontroller with an integrated CAN module. The device has the following features:

- A 32 k flash program memory,
- A 1536-byte RAM data memory,
- A 256-byte EEPROM memory,
- Twenty-two I/O ports,
- Five-channel 10-bit A/D converters,
- Three timers/counters,
- Three external interrupt pins,
- High current (25-mA) sink/source,
- Capture/compare, Pulse Width Modulation (PWM) module,
- SPI/I²C module,
- CAN 2.0A/B module,
- Power-on reset and power-on timer,
- Watchdog timer,
- Priority level interrupts,
- DC to 40-MHz clock input,
- An 8 × 8 hardware multiplier,
- Wide operating voltage (2.0–5.5 V),
- Power saving sleep mode.

It is important to understand the architecture of the CAN module. In this section, we shall be looking at the CAN module features of the PIC18F258 microcontroller.

PIC18F258 microcontroller CAN module has the following features:

- Compatible with CAN 1.2, CAN 2.0A and CAN 2.0B,
- Supports standard and extended data frames,
- Programmable bit rate up to 1 Mbit/s,
- Double buffered receiver,
- Three transmit buffers,
- Two receive buffers,
- Programmable clock source,
- Six acceptance filters,
- Two acceptance filter masks,
- Loop-back mode for self-test,
- Low-power sleep mode,
- Interrupt capabilities.

The CAN module uses port pins RB3/CANRX and RB2/CANTX for CAN bus receive and transmit functions, respectively. These pins are connected to the CAN bus via an MCP2551 type CAN bus transceiver chip.

PIC18F258 microcontroller supports the following frame types:

- Standard data frame,
- Extended data frame,
- Remote frame,
- Error frame,
- Overload frame,
- Interframe space.

A node uses filters to decide whether or not to accept a received message. Message filtering is applied to the whole identifier field, and mask registers are used to specify which bits in the identifier are to be examined with the filters.

The CAN module in the PIC18F258 microcontroller has six modes of operation:

- Configuration mode,
- Disable mode,
- Normal operation mode,
- Listen-only mode,
- Loop-back mode,
- Error recognition mode.

### Configuration Mode

The CAN module is initialized in the configuration mode. The module is not allowed to enter the configuration mode while a transmission is taking place. In the configuration mode, the module will not transmit or receive, the error counters are cleared, and the interrupt flags remain unchanged.

### Disable Mode

In the disable mode, the module will not transmit or receive. In this mode, the internal clock is stopped unless the module is active. If the module is active, the module will wait for 11 recessive bits on the CAN bus, detect that condition as an IDLE bus, and then accept the module disable command. The WAKIF interrupt (wake-up interrupt) is the only CAN module interrupt that is active in the disable mode.

### Normal Operation Mode

This is the standard operating mode of the CAN module. In this mode, the module monitors all bus messages and generates acknowledge bits, error frames, etc. This is the only mode that will transmit messages.

### Listen-only Mode

This mode allows the CAN module to receive messages, including messages with errors. This mode can be used to monitor the bus activities or for detecting the baud rate on the bus. For autobaud detection, there must be at least two other nodes communicating with each other. The baud rate can be determined by testing different values until valid messages are received. No messages can be transmitted in the listen-only mode.

### Loop-back Mode

In this mode, messages can be directed from internal transmit buffers to receive buffers, without actually transmitting messages on the CAN bus. This mode can be used during system developing and testing.

### Error Recognition Mode

This mode is used to ignore all errors and receive all messages. In this mode, all messages, valid or invalid, are received and copied to the receive buffer.

### CAN Message Transmission

PIC18F258 microcontroller implements three dedicated transmit buffers: TXB0, TXB1, and TXB2. Pending transmittable messages are in a priority queue. Prior to sending the SOF, the priority of all buffers that are queued for transmission is compared. The transmit buffer with the highest priority will be sent first. If two buffers have the same priorities, the buffer with the highest buffer number will be sent first. There are four levels of priority.

### CAN Message Reception

Reception of a message is a more complex process. PIC18F258 microcontroller includes two receive buffers RXB0 and RXB1 with multiple acceptance filters for each (Figure 7.144). All received messages are assembled in Message Assembly Buffer (MAB). Once a message is received, regardless of the type of identifier and the number of data bytes received, the entire message is copied into MAB.

![](img/1211a917271e756b4192a7e17be95088_562_0.png)

Received messages have priorities. RXB0 is the higher priority buffer, and it has two message acceptance filters RXF0 and RXF1. RXB1 is the lower priority buffer, and it has four acceptance filters RXF2, RXF3, RXF4, and RXF5. There are also two programmable acceptance filter masks RXM0 and RXM1 available, one for each receive buffer.

The CAN module uses message acceptance filters and masks to determine if a message in the MAB should be loaded into a receive buffer. Once a valid message is received by the MAB, the identifier field of the message is compared to the filter values. If there is a match, that message will be loaded into the appropriate receive buffer. The filter masks are used to determine which bits in the identifier are examined with the filters.

### Calculating the Timing Parameters

Setting the timing parameters of the nodes are very important for the reliable operation of the bus. Given the microcontroller clock frequency and the required CAN bus bit rate, we need to calculate the values of the following timing parameters:

- Baud rate prescaler value,
- Prop_Seg value,
- Phase_Seg1 value,
- Phase_Seg2 value,
- SJW value.

Correct timing requires that

- Prop_Seg + Phase_Seg1 ≥ Phase_Seg2,
- Phase_Seg2 ≥ SJW.

An example is given below to illustrate how the various timing parameters can be calculated.

### Example 7.2

Assuming that the microcontroller oscillator clock rate is 20 MHz, and the required CAN bit rate is 125 kHz, calculate the timing parameters.

### Solution 7.2

With a 20-MHz clock rate, the clock period is 50 ns. Choosing a baud rate prescaler value of 4, from Eqn (7.4),

T_Q = 2 * (BRP + 1) * T_OSC

gives a time quantum of T_Q = 500 ns. To obtain a NBR of 125 kHz, the nominal bit time must be

T_BIT = 1/0.125 MHz = 8 µs, or 16T_Q.
