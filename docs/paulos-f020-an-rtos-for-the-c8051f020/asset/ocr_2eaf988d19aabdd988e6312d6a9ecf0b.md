Bit variables 00h through 7Fh are mainly intended for user-defined bit variables used in the program. These are not the only bit variables available on the 8051. Other bits in certain SFRs (those which have their address ending with a 0 or an 8) can also be addressed individually as explained in the next section. These bits variables have an address of 80h or higher and are actually used to access certain Special Function Registers (SFRs) on a bit-by-bit basis so as to program and control certain peripherals of the 8051. For example, if output lines P0.0 through P0.7 are all cleared (0) and we want to turn on the P0.0 output line (set bit 0 of port 0 to logic 1) we may either execute:

| Assembly | Note | C Equivalent |
| :--- | :--- | :--- |
| MOV P0, #01h | or in C: | P0 = 1; |
| ORL P0, #01h | ; logically OR P0 with 00000001 binary | or in C: P0 |= 1; |
| SETB 80h | or in C: | P0_1 = 1; /*** |
| SETB P0.0 | ; the assembler knows that P0.0 = 80h | or in C: P0_1 = 1; /*** |
| ** assuming that you declare in C the following: | | |
| sbit P0_1 = P0^0; | // name bit 0 of port P0 as P0_1 | |
| or sbit P0^1 = 0x80; | | |

All these instructions listed above accomplish the same thing, although there are some slight differences. Using the SETB or the ORL command will turn on (set to 1) the P0.0 line without affecting the status of any of the other P0 output lines. The MOV command effectively would indeed turn on (1) the P0.0 line but it would also turn off (0) all the other seven output lines (P0.1 to P0.7) which in some cases, may not be what is actually required. Hence caution has to be taken to ensure that we use the correct and most efficient method when setting or clearing bits.

Naturally, if no bit variables are required this bit-addressable area can be used to store other variables (bytes, integers etc). It is not restricted to storing just bits!

# 1.7 Special Function Register (SFR) Memory

Special Function Registers (SFRs) reside in areas of internal memory that control specific functionality of the C8051F020 chip, as shown in Table 1-3. For example, eight SFRs permit access to the 8 I/O port P0-P7. Another two SFRs (SBUF0 and SBUF1) allow a program to read from or write to its two serial ports which are called UART0 and UART1 (Universal Asynchronous Receiver/ Transmitter). Other SFRs allow the user to set the serial baud rates, control and access timers, ADC, DAC etc. and also configure the 8051's interrupt system.