# 1.4 External Data Address Space (XRAM)

As an obvious opposite of Internal RAM, the C8051F020 also supports what is called External Data Address Space (XRAM). This is accessible using the MOVX assembly code instruction. For example, to increment an Internal RAM location by 1 (such as INC R1) requires only one instruction which is executed in one instruction cycle. To increment a 1-byte value stored in External RAM requires four assembly language instructions, namely:

| Instruction | Cycles |
| :--- | :--- |
| MOV DPTR, #ADDRESS | (2 instruction cycles) |
| MOVX A, @DPTR | (2 instruction cycles) |
| INC A | (1 instruction cycle) |
| MOVX @DPTR, A | (2 instruction cycles) |

These are executed in seven instruction cycles and in this case, external memory is seven times slower!

What External RAM loses in speed and flexibility it gains in quantity. While the Internal RAM is limited to 128 bytes (256 bytes with an 8032/8052), the 8051 supports an External RAM of up to 64KB.

Modern devices now also have this so-called external RAM actually residing physically on the same chip, but it is still referred to as external (or XDATA) RAM and as such it is still compatible with the basic 8051 in this respect.

# 1.4.1 Internal Data Address Space (RAM)

The on-chip internal memory data address space can be Directly or Indirectly addressable, or both. Internal RAM is usually used to store variables, where the lower 128 bytes can be addressed in both modes (Direct and Indirect), while the upper 128 bytes, address range 80H to FFH can be only accessed by the Indirect Addressing. The Special Function Register (SFR) memory, which also lies in the address range 80H to FFH, can only be accessed by Direct addressing, so as to enable these locations to be discriminated from the other RAM bytes with the same address. It is used to store the system SFRs which control the mode of operation of the various built-in peripherals. The layout of the C8051F020’s internal memory is presented in the memory map shown in Table 1-2 which is identical with that of the basic 8051 except of course that it now has more SFRs since this device is much more capable that the basic 8051, with a much larger list of peripherals.

The C8051F020 has a bank of 256 bytes of Internal RAM. This Internal RAM is found on-chip on the device itself so it is the fastest RAM available, and it is also the most flexible in terms of reading, writing, and modifying its contents. Internal RAM is volatile, so that when the device is reset or powered off this memory is lost.