
## 10.2.4 The CAN Functional Block Diagram in the TMC4123GH6PM System

The functional block diagram of the CAN module used in the TMC4123GH6PM MCU system is shown in Figure 10.3.

Two CAN modules are provided in this system, and both have the identical architecture and function. In the TMC4123GH6PM MCU system, the CAN controller provides supports to the CAN protocol version 2.0 (parts A and B).

Like standard or extended CAN frames, each piece of transferred message includes data, remote, error, and overload frames with an 11-bit identifier (standard) or a 29-bit identifier (extended). Transfer rates can be programmed up to 1Mbps.

The CAN module consists of three major groups:

- CAN global protocol controller and message handler
- Message memory used to store 32 message objects
- CAN interface registers used to interface between the CPU and the message memory

![](img/29c1e26d256d271a32813b5132218e81_842_0.png)

Figure 10.3. Functional block diagram of the CAN modules. (Reprinted with the permission of the Texas Instruments Incorporated.)

A data frame contains data for transmission, whereas a remote frame contains no data and is used to request the transmission of a specific message object.

Each group contains a set of related registers used to perform the associated functions.

There are two sets of interface registers, one is for the CAN data transmit and the other is for the CAN data receive function.

## 10.2.5 The CAN Components and Operational Procedures

Two sets of CAN Interface Registers (CANTF1x and CANTF2x) are used to access the message objects in the Message RAM. The CAN controller coordinates transfers to and from the Message RAM to and from the registers. The two sets are independent and identical and can be used to queue transactions.

Figure 10.4 shows an illustration of the CAN operational procedure for data transfer. The registers in the CAN global control group control and coordinate all CAN operations. The CANERR register is exactly an error counter used to accumulate the total number of errors occurred. The CANSTS register is a global CAN status register used to provide the working status of the CAN module, such as CAN controller working in the bus-on or bus-off status, CAN transmit OK (TXOK), or CAN receive OK (RXOK). The CANINT register is used to hold and indicate the interrupt source via its message object ID.

- In order to enable the CAN module to perform normal functions, the first step is the CAN initialization and configuration process. The bit TINIT (bit 0) and bit CCE (bit 6) in the CANCTL register must be set to 1 to start this initialization process. Also, these two bits must be kept in the set status during the entire initialization and configuration process until this process is done. The initialization process includes the setup and configuration of the CAN bit timing and baud rate, along with configuration of the message objects stored in the message memory.

- The basic CAN operation is to transmit or receive information composed as a group or a sequence of message objects in the standard or extended frames via CAN bus. As shown in Figure 10.4, each transmit message object is configured during the initialization process by the CPU via the CAN interface registers.

![](img/29c1e26d256d271a32813b5132218e81_843_0.png)

Figure 10.4. CAN Operational procedure.

- The MSK bit field in the CAN1FIFMSK1 register is used to enable or disable the ID filtering function for the message object to be transmitted. The DATA and the ID bit fields in the CAN1FIFDA1 and the CAN1FIFDAB1 registers are used to contain and hold the data to be transmitted and ID for each of 32 message objects to be sent.

- Based on the CAN1FIFMSK1 register's configuration, the CAN1F1CMSK register is used to determine the data transfer direction and data source or target, such as the message object or the interface register. The bit WRNDR (bit 7) is a key bit and it is used to determine the data transfer direction, either a reading (WRNDR=0) or a writing (WRNDR=1). When the bit WRNDR is cleared, the data bytes 0~3 in the CAN1FIFDA1 and CAN1FIFDA2 registers are sent to the message object, otherwise they are transferred in the opposite way.

- After the message object has been configured and ready to be transmitted, the bit TXRQST (bit 8) in the CAN1FIFMCTL register is set to 1 to request a data transmit. The bit NEWDAT (bit 15) in this register is also set to 1 to indicate that a new data has been written into the message object. If a valid message number is written into the bit field MNUM in the CAN1FIFCRQ register, the message object is transmitted immediately.

- Also the bit BUSY (bit 15) in the CAN1FIFCRQ register is set to 1 to indicate that a data transmit process is started. This bit is cleared to 0 when the message object has been successfully transmitted.

- Two sets of message object registers, CANTXRQ1 and CANTXRQ2, and CANWDTA1 and CANWDTA2, are used to provide the data transmitting and data status of all 32 message objects. The bits fields TXRQST, which are the lower 16 bits on both CANTXRQ1 and CANTXRQ2 registers, contains transmit request pending status for all 32 message objects. A value of 1 on a bit indicates that the corresponding message object has been transmitted, and a 0 indicates that the transmit request is still pending. Also the bits NEWDAT in both CANWDTA1 and CANWDTA2 registers indicate whether a new data has been written to the data portion on the related message object.

The CAN message object receive procedure is similar to this transmit procedure. In the following sections, let's have a closer look at these procedures.

### 10.2.5.1 CAN Initialization and Configuration Process

To initialize the CAN controller, the peripheral clock must be enabled using the RCGC0 register, or the bits CAN0 or CAN1 on the RCGC0 register must be set to 1. In addition, the clock to the appropriate GPIO module must be enabled via the RCGC2 register. Set the GPIO AFSEL bits for the appropriate pins and configure the PMCx fields in the GPIO PCTL register to assign the CAN signals to the appropriate pins.

As we discussed in the previous section, the CAN software initialization is started by setting the INIT bit in the CANCTL register or by going bus-off, which occurs when the transmitter's error counter exceeds a count of 255. When the bit INIT is set, all message transfers to and from the CAN bus are stopped and the CANnTx signal is held High. Doing the initialization does not change the configuration of the CAN controller, the message objects, and the error counters. However, some configuration registers are only accessible while in the initialization state.

The first job in the initialization process is to configure the bit timing or the baud rate by setting the CAN Bit Timing (CANBit) register and configuring each message object. If a message object is not needed, label it as not valid by clearing the MSGVAL bit in the CAN IFn Arbitration 2 (CANFnARB2) register. Otherwise, the whole message object must be initialized since some fields of the message object may not have valid information and this may cause unexpected results.

Both the INIT and CCE bits in the CANCTL register must be set in order to access the CANBit Register and the CAN Baud Rate Prescaler Extension (CANBRPE) register to configure the bit timing.

To finish the initialization process and leave the initialization state, the INIT bit must be cleared. Then, the CAN synchronizes itself to the data transfer on the CAN bus by waiting for the occurrence of 11 consecutive recessive bits (bus idle condition) before it takes part in bus activities and starts message transfers. Message object initialization does not require the CAN to be in the initialization state and can be done on the fly. However, message objects should all be configured to particular identifiers or set to not valid before message transfer starts.

To change the configuration of a message object during normal operation, clear the MSGVAL bit in the CANIFnARB2 register to indicate that the message object is not valid during the change. When the configuration is completed, set the MSGVAL bit again to indicate that the message object is once again valid.

### 10.2.5.2 Transmit Message Objects

The transmission of message objects is under the control of the software that is managing the CAN hardware. Message objects can be used for one-time data transfers or multi-time transfers message objects used to respond in a more periodic manner. At the start of transmission, the appropriate TXRQST bit in the CAN Transmission Request n (CANTXRQn) register and the NEWDAT bit in the CANNew Data n (CANNWDAt) register are set. If several transmit messages are assigned to the same message object as the number of message objects is not sufficient, the whole message object has to be configured before the transmission of this message is requested.

The transmission of any number of message objects may be requested at the same time; they are transmitted according to their internal priority that is based on the message number (MNUM) for the message object, with 1 being the highest priority and 32 being the lowest priority. Messages may be updated or set to not valid any time, even when their requested transmission is still pending.

A message transmission can be automatically started by the reception of a matching remote frame. Set the RTMEN bit in the CAN IFn Message Control (CANIFnMCTL) register to enable this mode. The TXRQST bit is set when a matching received remote frame is detected, and the message object automatically transfers its data or generates an interrupt. The CAN mask registers, CANIFnMSKn, configure which groups of frames are identified as remote frame requests. The UMSK bit in the CANIFnMCTL register enables the MSK bits in the CANIFnMSKn register to filter which frames are identified as a remote frame request. The MXTD bit in the CANIFnMSK2 register should be set if a remote frame request is expected to be triggered by 29-bit extended identifiers.

Usually, a message object is transmitted in the following sequence:

- If the internal transmit shift register of the CAN module is ready for loading, and if a data transfer is not occurring between the CAN Interface Registers and message RAM, the valid message object with the highest priority that has a pending transmission request is loaded into the transmit shift register by the message handler and the transmission is started.
