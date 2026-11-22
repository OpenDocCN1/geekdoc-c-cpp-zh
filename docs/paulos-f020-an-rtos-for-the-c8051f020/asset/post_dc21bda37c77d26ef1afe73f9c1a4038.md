
The 256 bytes of internal RAM is subdivided as shown on the memory map in Table 1-2. The first eight bytes (00h–07h) are referred to as register bank 0. By manipulating certain SFR bits (in the PSW special function register), a program may choose to use register banks 1, 2, or 3. These alternative register banks, each bank having a set of 8 registers R0 to R7, are located in internal RAM occupying addresses 08h through 1Fh. We will discuss register banks in more detail in section 1.5. For now it is sufficient to know that they are part of the internal RAM.

Bit Memory is also another part of internal RAM, which as the name implies is able to store and manipulate bit variables. We will say more about the bit memory area later (see section 1.6), but for now we just have to keep in mind that the bit memory actually resides in internal RAM, ranging from address 20h through address 2Fh.

The 80 bytes that remain in Direct and Indirectly addressable Internal RAM, from address 30h through address 7Fh, and the other 128 Indirectly addressable bytes may be used to store any user variables that need to be accessed frequently or at high-speed during the execution of the program. This area is also utilised by the micro-controller as a storage area for the operating stack, which is always accessed indirectly using the Stack Pointer (SP) SFR to store the address of the location to be read/written.

![](img/916e12cdc2251a7cd262f5f07fa7bd16_17_0.png)

| Hex Byte Address | Hex Bit Address | Notes |
|---|---|---|
| FFH | Indirectly Addressable General Purpose RAM | Used as a STACK Area and to store user variables |
| 80H | | |
| 7FH | Directly and Indirectly Addressable General Purpose RAM | Used as a STACK Area and to store user variables |
| 30H | | |
| 2FH | 7F 7E 7D 7C 7B 7A 79 78 | Bit Addressable Section (Bit Addresses shown are in hex) |
| 2EH | 77 76 75 74 73 72 71 70 | |
| 2DH | 6F 6E 6D 6C 6B 6A 69 68 | |
| 2CH | 67 66 65 64 63 62 61 60 | |
| 2BH | 5F 5E 5D 5C 5B 5A 59 58 | |
| 2AH | 57 56 55 54 53 52 51 50 | |
| 29H | 4F 4E 4D 4C 4B 4A 49 48 | |
| 28H | 47 46 45 44 43 42 41 40 | |
| 27H | 3F 3E 3D 3C 3B 3A 39 38 | |
| 26H | 37 36 35 34 33 32 31 30 | |
| 25H | 2F 2E 2D 2C 2B 2A 29 28 | |
| 24H | 27 26 25 24 23 22 21 20 | |
| 23H | 1F 1E 1D 1C 1B 1A 19 18 | |
| 22H | 17 16 15 14 13 12 11 10 | |
| 21H | 0F 0E 0D 0C 0B 0A 09 08 | |
| 20H | 07 06 05 04 03 02 01 00 | |
| 1FH 18H | Register Bank 3 (R0 – R7) | Bank is Selected Using RS0 and RS1 in the PSW Register. See SFRs. |
| 17H 10H | Register Bank 2 (R0 – R7) | |
| 0FH 08H | Register Bank 1 (R0 – R7) | |
| 07H 00H | Register Bank 0 (R0 – R7) | |

The stack is used automatically by the processor in order to save the return addresses when functions and subroutines are called by the program either directly or indirectly via an interrupt in the case of an Interrupt Service Routine (ISR). It is also used to store some temporary values of registers or variables until they are retrieved again when needed. It should be noted, as illustrated in the memory map of Table 1-2, the area used for the stack is also shared with any user variables stored in 'DATA'. If more stack space is required, the variables can be moved to 'XDATA' area either when declaring the variable or by setting the global default in the 'Target Option' tab of the IDE as explained in (Debono, 2013a, pp. 174,175,180).

### 1.5 Register Banks

This device uses eight so-called R registers which are used in many of its instructions. These R registers are numbered from 0 through 7 (R0, R1, R2, R3, R4, R5, R6, and R7) and are generally used to assist in manipulating values and moving data from one memory location to another. For example, to add the value of R4 to the Accumulator, we would execute the following instruction:

```
ADD A, R4
```

Thus if the Accumulator (A) contained the value 6 and R4 contained the value 3, the Accumulator would contain the value 9 after this instruction was executed.

However, as the memory map of Table 1-2 shows, register R4 is really part of Internal RAM. Specifically, R4 (of bank 0) is located at address 04h. Thus the above instruction accomplishes the same thing as the following operation:

```
ADD A, 04h
```

This instruction adds the value found in Internal RAM address 04h (the contents of location 04h) to the value of the Accumulator, leaving the result in the Accumulator. Since R4 is really residing in Internal RAM address 04h, the above instruction has therefore effectively accomplished the same thing as the ADD A, R4 instruction.

But we must be careful since as the memory map shows, the 8051 has four distinct register banks. When the 8051 is first booted up, register bank 0 (addresses 00h through 07h) is used by default. However, our program may instruct the 8051 to use one of the alternate register banks; i.e., register banks 1, 2, or 3. In this case, R4 will no longer be in Internal RAM address 04h but somewhere else. For example, if our program instructs the 8051 to use register bank 3, register R4 will now be located at Internal RAM address 1Ch (see Table 1-2).

The concept of register banks adds a great level of flexibility to the 8051, especially when dealing with interrupts, where we can allocate a specific register bank to a particular interrupt, so as not to corrupt other main program information stored in another bank of registers. However we must always remember that the register banks really reside in the first 32 bytes of Internal RAM.

### 1.6 Bit Memory

The C8051F020, being a communications and control oriented micro-controller, gives the user the ability to access a number of bit variables. These variables may only take the value of either a 1 or a 0.

There are 128 bit variables available to the user (see Table 1-2); individually have an address 00h through 7Fh. We may make use of these variables with assembly language commands such as SETB bit address and CLR bit address. For example, to set bit number 24 (hex) to 1 we would execute the instruction:

```
SETB 24h
```

It is important to note that the Bit Memory area is really a part of the Internal RAM. In fact, the 128 bit variables occupy the 16 bytes of Internal RAM from address 20h through address 2Fh. Thus, if we write the value FFh to Internal RAM address 20h we have effectively set bits 00h through 07h to 1 with just one instruction. For example we can use:

```
MOV 20h, #0FFh
```

![](img/916e12cdc2251a7cd262f5f07fa7bd16_20_0.png)

This is equivalent to the following 8 instructions, where we are setting the bits one at a time:

```
SETB 00h
SETB 01h
SETB 02h
SETB 03h
SETB 04h
SETB 05h
SETB 06h
SETB 07h
```

To use bit variables in C, there is a special operator **bit** which is used to declare a bit variable. The bit type may be used for variable declarations, argument lists, and function-return values. A bit variable is declared like other C data types. For example:

```
static bit ready_flag = 0; /* bit variable */
```

Another possibility would be to declare a byte variable in the bit addressable area, and then we also have the capability to name and address the individual bits of this variable. For example:

```
char bdata Alarm; /* Alarm is declared as a one byte variable, residing in the */
/* bit addressable area (bdata). */
sbit fire = Alarm^0; /* bit 0 of variable Alarm, is named 'fire' and can be used */
/* as a normal bit variable */
sbit smoke = Alarm^1; /* bit 1 is named 'smoke' */
```

As illustrated in Table 1-2, the bit memory is not a new type of memory but it is just a subset of Internal RAM. Since the 8051 provides special instructions to access these 16 bytes (or 128 bits) of memory on a bit by bit basis it is useful to think of it as a separate type of memory. However, since it is just a subset of Internal RAM then we must remember that any operations performed on the Internal RAM can change the values of these bit variables.

Bit variables 00h through 7Fh are mainly intended for user-defined bit variables used in the program. These are not the only bit variables available on the 8051. Other bits in certain SFRs (those which have their address ending with a 0 or an 8) can also be addressed individually as explained in the next section. These bit variables have an address of 80h or higher and are actually used to access certain Special Function Registers (SFRs) on a bit-by-bit basis so as to program and control certain peripherals of the 8051. For example, if output lines P0.0 through P0.7 are all cleared (0) and we want to turn on the P0.0 output line (set bit 0 of port 0 to logic 1) we may either execute:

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

### 1.7 Special Function Register (SFR) Memory

Special Function Registers (SFRs) reside in areas of internal memory that control specific functionality of the C8051F020 chip, as shown in Table 1-3. For example, eight SFRs permit access to the 8 I/O port P0-P7. Another two SFRs (SBUF0 and SBUF1) allow a program to read from or write to its two serial ports which are called UART0 and UART1 (Universal Asynchronous Receiver/Transmitter). Other SFRs allow the user to set the serial baud rates, control and access timers, ADC, DAC etc. and also configure the 8051's interrupt system.
