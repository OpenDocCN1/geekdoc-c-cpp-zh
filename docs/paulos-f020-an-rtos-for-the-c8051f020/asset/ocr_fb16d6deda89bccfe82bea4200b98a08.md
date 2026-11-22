We should therefore stick to the rule that any user developed software should not write anything to these unimplemented locations, since they may be used in future products to invoke new features. All unimplemented addresses in the SFR range (80h through FFh) are considered invalid and writing to or reading from these non-existent register locations may produce undefined values or behaviour.

# 1.7.2 SFR Types

In this section we shall only mention some special SFRs which are appreciably different from the basic 8051 SFR. The standard 8051 SFRs are still available and work in exactly the same way even on this device, and details about these 'old' SFRs can be found in an earlier book (Debono, 2013a).

In general, as mentioned in Table 1-3 itself, some SFRs are used to control the operation or the configuration of some aspect of the 8051. For example, TCON and TMOD control the timers while SCON0 controls serial port (UART0) operations.

The other SFRs can be thought of as auxiliary SFRs in the sense that they do not directly configure the 8051 but obviously the 8051 cannot operate without them. For example, once the serial port UART0 has been configured using SCON0, the program may read or write data characters or bytes to the serial port using the SBUF0 register.

![](bbox=[0.12, 0.5, 0.93, 0.89])