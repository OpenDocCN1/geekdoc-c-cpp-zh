+   2. In line 8, the CAN0->INT instruction is used to access the CANINT register to get the interrupt source to this handler and assign the source to the variable ui32Status.

+   3. If the returned interrupt source is a status interrupt (0x8000), the red color LED connected to the PF1 pin is turned on to indicate this status, and the CAN->STS instruction is used to perform a reading operation to the CANSTS register to clear this interrupt and all other pending interrupts in the CANINT register. Also, the error flag errFlag is set to 1 to record this error information that can be used later by the main() program. The codes related to these operations are involved in lines 9 and 14.

+   4. If this interrupt is caused by the message object 1, which means that a message object has been successfully transmitted and it is ready to be picked up, the blue color LED connected to the PF2 pin is turned on to indicate this situation in line 17.

+   5. In line 18, the CLRTINTPND bit (bit 3) in the CANIFC1MSK register is set to clear this message object 1 interrupt in the message buffer.

+   6. Also, this interrupt pending clear instruction is sent to the CAN controller with the message object number (1) in line 19.

+   7. In line 20, a while() loop is used to check the BUSY bit (bit 15) in the CANIFC1CRQ register to wait for the clearing instruction in line 19 to be complete.

+   8. The receiving flag rcvFlag is set to 1 to indicate to the main program that a message object is ready to be picked up in line 21, and the error flag errFlag is reset to 0 in line 22.

+   9. The main() program starts at line 25.

+   10. Some local variables, data structure, and data arrays are declared first. The sCANMsg and rcANMsg are special CAN data structures and tCANMsgObject we discussed in Section 10.2.8.1. The sMsgData[] and rMsgData[] are two data arrays used to reserve the data to be transmitted to and received from the CAN bus.

+   11. In line 30, the system API function SysCtlClockSet() is called to set up the system clock with 16-MHz frequency.

+   12. The user-defined function InitCAN() is called in line 31 to initialize and configure the CAN module 0 and related GPIO ports and pins.

+   13. In lines 32 and 33, the TEST bit (bit 7) in the CANCTL register and the LBACK bit (bit 4) in the CANTST register are set to 1 to begin the test mode and loop back function.

+   14. The user-defined function SetTMsgObj() is called in line 34 to set up the message object to be transmitted to the CAN bus.

+   15. Another user-defined function TransMsg() is executed in line 35 to transmit the message object out via the CAN bus.

+   16. In line 36, the RecvMsg() function is called to pick up the transmitted message object.

+   17. The green color LED connected to the PF3 pin is turned on to indicate that both the transmission and receiving processes have been completed in line 37.

+   18. The codes between lines 38 and 45 are used to display received data on the PB3~PB0 LEDs in the EduBASE ARM™ Trainer. A SimplyDelay() function is executed to place certain time intervals between each data item to be displayed in those LEDs.

+   19. An infinite while() loop is executed in line 43 to enable users to check the received data and compare them with the transmitted data via the Call Stack + Locals window as the project runs.

Now let's take a closer look at the second through the fifth part codes for this source file. These parts include the CAN module 0 initialization function InitCAN(), the CAN