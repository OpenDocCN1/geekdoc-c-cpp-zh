
The length of the synchronization jump width SJW is set to the least of 4, Phase1 or Phase2.

CAN nodes with different system clocks require different configurations to come to the same bit rate. The calculation of the propagation time in the CAN network, based on the nodes with the longest delay times, is done once for the whole network.

An example for bit timing at low baud rate is shown in Figure 10.6. In this example, the frequency of the CAN clock is 50 MHz and the bit rate is 100 Kbps.

Since the bit rate is 100 Kbps, the bit time is 1/bit = 0.000001 seconds = 10 µs.

- In line 1, we allow bit time 10µs = 10×tq to get tq = 1µs in line 2.
- The baud rate prescaler (BRP) can be calculated based on the equations in lines 4 and 5, which is 50.
- In line 6, the Sync is obtained since it is a fixed number with 1 tq value.
- The calculations in lines 7–9 are for the total CAN system propagation time delay, which is 500ns or 0.5µs. This value is rounded to a nearest integer value of 1 for the Prop in line 10.
- The programmed and function values for these timing parameters are shown in lines 11 and 12.
- Based on line 12, the Phase1 and Phase2 values are calculated in lines 16 and 17, and both are 4.
- Starting at line 18, three bit-field values, TSEG1, TSEG2, and SJW, in the CANBIT register are calculated. The results are: BRP = 50, TSEG1 = 5, TSEG2 = 4 and SJW = 4.

However, each of the actual values put into these bit fields in the CANBIT register should be one less than the calculated values shown above since all of them are counted starting from 0, not 1; therefore the final values put into these bit fields are BRP = 49, TSEG1 = 4, TSEG2 = 3, and SJW = 3. The final value programmed into the CANBIT register is 0x34F1.

During this calculation, the Information Processing Time (IPT) is assumed to be 0 and can be neglected in this case. For the propagation time delay parameter Prop, the maximum possible value is used.

```
1 bit time = 10 µs = n * tq = 10 * tq // n = 10
2 tq = 1 µs
3 tq = (Baud Rate Prescaler)/CAN Clock Freq
4 Baud Rate Prescaler = tq * CAN Clock Freq
5 Baud Rate Prescaler = 1E-6 * 50E6 = 50
6 Sync = 1 * tq = 1 µs // fixed at 1 time quanta
7 delay of bus driver 200 ns
8 delay of bus receiver circuit 80 ns
9 delay of bus line (40m) 220 ns
10 Prop = 1µs + 1 * tq // 1 µs is next integer multiple of tq
11 bit time = Sync + TSeg1 + TSeg2 = 10 * tq // programmed values
12 bit time = Sync + Prop + Phase1 + Phase2 // function values
13 Phase1 = Phase2 = bit time - Sync - Prop
14 Phase1 = Phase2 = (10 * tq) - (1 * tq) - (1 * tq)
15 Phase1 = Phase2 = 8 * tq
16 Phase1 = 4 * tq
17 Phase2 = 4 * tq // Phase1 = Phase2
18 TSEG1 = Prop + Phase1
19 TSEG1 = (1 * tq) + (4 * tq)
20 TSEG1 = 5 * tq // TSeg1 = 5
21 TSEG2 = Phase2
22 TSEG2 = 4 * tq // TSeg2 = 4 (assumes IPT=0)
23 TSEG2 = 4 * tq
24 SJW = 4 * tq // SJW = 4 (<= Phase1 or Phase2)
```

## 10.2.6 The CAN Module Registers

As we discussed in Section 10.2.4, all CAN-module-related registers can be categorized into three groups: the CAN Global Control and Status Registers, the CAN Interface Registers, and Message Object Registers. Because of the similarity between the CAN Interface 1 Registers and CAN Interface 2 Registers group, we only concentrate on the CAN Interface 1 Registers group.

### 10.2.6.1 The CAN Global Control and Status Registers

The following registers are involved in this group:

- CANCTL — Interrupt enable, error interrupt enable and initialization enable.
- CANTS — Bus-On or Bus-Off, error upper bound of the error counter.
- CANERR — Error Counter, accumulate the error numbers.
- CANBIT — Bit time width and amount.
- CANST — CAN Test function.
- CANBRPE — Prescale Extension.
- CANINT — Indicate the interrupt source (which message object).

### 10.2.6.1.1 The CAN Global Control Register (CANCTL)

The CANCTL is a global control register for all CAN modules and its bit field configuration is shown in Figure 10.7. The bit field and functions are shown in Table 10.2.

This is a 32-bit register but only the lower 7 bits are used to initialize the CAN module and enable test mode and CAN interrupts.

When the initialization process starts, the CAN device is Bus-Off and the INIT bit (bit 0) is set to stop all bus activities to enable the initialization and configuration process to start.

Once the initialization process is complete, the INIT bit is cleared immediately by the processor and the device then waits for 129 occurrences of Bus Idle (129 * 11 consecutive High bits) before resuming normal operations. At the end of the Bus-Off recovery sequence, the Error Management Counters are reset.

During the waiting time after INIT is cleared, each time a sequence of 11 High bits has been monitored, a BITTERRO code is written to the CANTS register by setting the LEC

| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | TEST | CCE | DAR | Reserved | EIE | SIE | IE | INIT |

Figure 10.7. The bit-field configuration of the CANCTL register.

| Bit | Name | Reset | Function |
| :--- | :--- | :--- | :--- |
| 31:8 | Reserved | 0x00 | Reserved |
| 7 | TEST | 0 | Test Mode Enable:
0: The CAN controller is operating normally; 1: The CAN controller is in test mode. |
| 6 | CCE | 0 | Configuration Change Enable:
0: Write accesses to the CANBIT register are not allowed.
1: Write accesses to the CANBIT register are allowed if the INIT bit is 1. |
| 5 | DAR | 0 | Disable Automatic-Retransmission:
0: Automatic retransmission of disturbed messages is enabled; 1: Auto-retransmission is disabled. |
| 3 | EIE | 0 | Error Interrupt Enable:
0: No error status interrupt is generated.
1: A change in the BOFF or EWARN bits in the CANSTS register generates an interrupt. |
| 2 | SIE | 0 | Status Interrupt Enable:
0: No status change interrupt is generated.
1: An interrupt is generated when a message has successfully been transmitted or received, or a CAN bus error has been detected. A change in the TXOK, RXOK or LEC bits in the CANSTS register generates an interrupt. |
| 1 | IE | 0 | CAN Interrupt Enable:
0: Interrupts disabled; 1: Interrupts enabled. |
| 0 | INIT | 1 | Initialization Enable:
0: Normal operation; 1: Initialization started. |

field as 0x5 to enable the CPU to readily check whether the CAN bus is stuck Low or continuously disturbed and to monitor the proceeding of the bus-off recovery sequence.

### 10.2.6.1.2 The CAN Global Status Register (CANSTS)

This is a 32-bit register but only the lower 8 bits are used to contain and hold information for interrupt servicing such as Bus-Off, error count threshold, and error types. The bit-field configuration of this register is shown in Figure 10.8, and bit functions are shown in Table 10.3.

The LEC field holds the code that indicates the type of the last error to occur on the CAN bus. This field is cleared when a message has been transferred or received without error. The unused error code 0x7 may be written by the CPU to manually set this field to an invalid error so that it can be checked for a change later.

An error interrupt is generated by the BOFF and EWARN bits, and a status interrupt is generated by the RXOK, TXOK, and LEC bits if the corresponding enable bits in the CANCTL register are set. A change of the EPASS bit or a write to the RXOK, TXOK, or LEC bits does not generate any interrupt. Three bits, BOFF, EWARN, and EPASS, are read-only bits without writing ability.

A point to be noted is that a reading this register (CANSTS) clears the CAN Interrupt (CANINT) register if any interrupt is pending.

![](img/29c1e26d256d271a32813b5132218e81_857_0.png)

Figure 10.8. The bit-field configuration of the CANSTS register.

### Table 10.3. Bit value and its function for CANSTS register.

| Bit | Name | Reset | Function |
| :--- | :--- | :--- | :--- |
| 31:8 | Reserved | 0x0 | Reserved |
| 7 | BOFF | 0 | Bus-Off Status:
0: The CAN controller is not in Bus-Off state; 1: The CAN controller is in Bus-Off state. |
| 6 | EWARN | 0 | Warning Status:
0: Both error counters are below the error warning limit of 96.
1: At least one of the error counters has reached the error warning limit of 96. |
| 5 | EPASS | 0 | Error Passive:
0: The CAN module is in Error Active state, it means, the receive or transmit error counter is less than or equal to 127.
1: The CAN module is in the Error Passive state, that is, the receive or transmit error counter is greater than 127. |
| 4 | RXOK | 0 | Received a Message Successfully:
0: No message has been successfully received.
1: A message is successfully received, independent of the result of the acceptance filtering.
This bit must be cleared by writing a 0 to it. |
| 3 | TXOK | 0 | Transmitted a Message Successfully:
0: no message has been successfully transmitted.
1: a message is successfully transmitted error-free and acknowledged by one other node.
This bit must be cleared by writing a 0 to it. |
| 2:0 | LEC | 0x0 | Last Error Code:
0x0: No Error.
0x1: Stuff Error - More than 5 equal bits in a sequence have occurred in a part of a received message where this is not allowed.
0x2: Form Error - A fixed format part of the received frame has the wrong format.
0x3: Ack Error - The message transmitted by this device was not acknowledged by another node.
0x4: Bit1 Error - During the transmission of a message (with the exception of the arbitration field), the device wanted to send a high level (dominant or recessive), but the monitored bus level was dominant.
0x5: Bit0 Error - During the transmission of a message (with the exception of the arbitration field), the device wanted to send a low level (dominant or recessive), but the monitored bus level was high. During bus-off recovery, this status is set each time a sequence of 11 High bits has been monitored. By checking for this status, software can distinguish between CRC errors and bus-off recovery without any disturbances in the bus.
0x6: CRC Error - In this case, the CRC calculated for the received message did not match the calculated CRC of the data.
0x7: No Event - When the LEC bit shows this value, no CAN bus event was detected since this value was written to the LEC field. |

### 10.2.6.1.3 The CAN Error Counter Register (CANERR)

This is a 32-bit register but only the lower 16 bits are used to contain and hold the error counter values that can be used to analyze the cause of an error. The bit field configuration of this register is shown in Figure 10.9 and bit functions are shown in Table 10.4.

### 10.2.6.1.4 The CAN Bit Timing Register (CANBIT)

This is a 32-bit register but only the lower 15 (bits 14:0) are used to program the bit width and bit quantum utilized for the message

![](img/29c1e26d256d271a32813b5132218e81_858_0.png)

Figure 10.9. The bit-field configuration of the CANERR register.
