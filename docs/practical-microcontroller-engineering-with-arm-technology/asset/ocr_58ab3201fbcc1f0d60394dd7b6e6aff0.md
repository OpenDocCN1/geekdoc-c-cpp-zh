# Table 10.12. Some data structures and enumerations in CAN controller programming.

| Data Structure/Enumerator | Data Member Function |
| :--- | :--- |
| `typedef struct { uint32_t ui32SyncPropPhase1Seg; uint32_t ui32Phase2Seg; uint32_t ui32SJW; uint32_t ui32QuantumPrescaler; } tCANBitClkParms` | `ui32SyncPropPhase1Seg: Hold the sum of the Synchronization, Propagation, and Phase Buffer 1 segments, measured in time quanta. The valid values for this setting range from 2 to 16.
ui32Phase2Seg: Hold the Phase Buffer 2 segment in time quanta. The valid values for this setting range from 1 to 8.
ui32SJW: Hold the Resynchronization Jump Width in time quanta. The valid values for this setting range from 1 to 4.
ui32QuantumPrescaler: Holds the CAN_CLK divider used to determine time quanta. The valid values for this setting from 1 to 1023.` |
| `typedef struct { uint32_t ui32MsgID; uint32_t ui32MsgIDMask; uint32_t ui32Flags; uint32_t ui32MsgLen; uint8_t pui8MsgData; } tCANMsgObject` | `ui32MsgID: The CAN message identifier used for 11- or 29-bit identifiers.
ui32MsgIDMask: The message identifier mask used when identifier filtering is enabled.
ui32Flags: This value holds various status flags and settings specified by the MSG_OBJ_* flags.
ui32MsgLen: This value is the number of bytes of data in the message object.
pui8MsgData: This is a pointer to the message object's data.` |
| `tCANIntStsReg` | `CAN_INT_STS_CAUSE: Read the CAN interrupt status information.
CAN_INT_STS_STATUS: Read a message object's interrupt status.` |
| `tCANStsReg` | `CAN_STS_TXOK: Read the full CAN controller status.
CAN_STS_TXCAN: Read the full 32-bit mask of message objects with a transmit request set.
CAN_STS_RXCAN: Read the full 32-bit mask of message objects with new data available.
CAN_STS_EOW: Read the full 32-bit mask of message objects that are enabled.` |
| `tMsgObjType` | `MSG_OBJ_TYPE_TX: Transmit message object.
MSG_OBJ_TYPE_TX_REMOTE: Transmit remote request message object.
MSG_OBJ_TYPE_RX: Receive message object.
MSG_OBJ_TYPE_RX_REMOTE: Receive remote request message object.
MSG_OBJ_TYPE_RX_REMOTE_TX: Receive frame receive remote, with auto-transmit message object.` |

# 10.2.8.2 CAN Module Initialization and Configuration Functions

Generally, a normal initialization and configuration process for any CAN module includes the following operational sequence:

+   1. Before any CAN module can be initialized and configured, the selected CAN module must be enabled and clocked by calling the related SysCtlPeripheralEnable() functions. Also, the related GPIO pins should be enabled and clocked by using the same function.
+   2. The CAN module is disabled by default after a reset, so the CANInit() function must be called before any other CAN functions can be called. This call initializes the message objects to a safe state prior to enabling the controller on the CAN bus.
+   3. Then the bit timing values must be programmed prior to enabling the CAN controller. The CANBitTimingSet() function should be called with the appropriate bit timing values for the CAN bus. An alternative way to setup the bit timing is to use another API function CANBitRateSet() to simplify this process.
+   4. Once these two functions have been called, a CAN controller is ready to go and can be enabled by using the CANEnable() function.
+   5. The CANDisable() function does not reinitialize a CAN controller, so it can be used to temporarily remove a CAN controller from the bus.