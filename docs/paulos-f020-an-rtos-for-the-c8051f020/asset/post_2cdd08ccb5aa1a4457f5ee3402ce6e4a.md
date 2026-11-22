
When programming, we may get the illusion that the SFRs are Internal Memory. This is because they are directly addressable. For example, if we want to write the value 1 to Internal RAM location 50 hex we would execute the instruction:

```
MOV 50h, #01h
```

Similarly, if we want to write the letter ‘A’ to its UART0 we would write this value to the SBUF0 SFR, which has an SFR address of 99 Hex. Thus, to write the value ‘A’, which has an ASCII code of 65 decimal; to the serial port we would execute the instruction:

```
MOV 99h, #41h or MOV SBUF0, #41h or MOV SBUF0, ‘A’
```

When using this method of memory access (called direct addressing mode), any instruction that has an address of 00h through 7Fh refers to an Internal RAM memory address while any instruction with an address of 80h through FFh refers to an SFR control register. Quoting from the KEIL uV4 IDE online user manual:

...... The Cx51 Compiler provides access to SFRs with the **sfr**, **sfr16**, and **sbit** data types. SFRs are declared in the same fashion as other C variables. The only difference is that the type specified is sfr rather than char or int. For example:

```
sfr P0 = 0x80; /* Port-0, address 80h */
sfr P1 = 0x90; /* Port-1, address 90h */
sfr P2 = 0xA0; /* Port-2, address 0A0h */
sfr P3 = 0xB0; /* Port-3, address 0B0h */
```

...... end of quote.

**P0, P1, P2, and P3** are the SFR name declarations. Names for sfr variables are defined just like other C variable declarations. Any symbolic name may be used in an sfr declaration.

The address specification after the equal sign (=) must be a numeric constant. Expressions with operators are not allowed. Classic 8051 devices support the SFR address range 0x80-0xFF.

The Cx51 Compiler is a ‘big endian’ compiler in the sense that it stores the variables with the high byte occupying the lowest memory address. However, since the 8051 has some SFRs (such as TL2 and TH2) stored in ‘little endian’ format, the Keil compiler provides the **sfr16** data type to access two consecutive 8-bit SFRs as a single 16-bit SFR in ‘little endian’ style.

Access to 16-bit SFRs using sfr16 is possible only when the low byte immediately precedes the high byte (little endian) and when the low byte can be written last without affecting the functionality of the device. Certain devices might require the low byte to be written first when setting up the particular peripheral. The low byte is used as the address in the sfr16 declaration. For example:

```
sfr16 T2REG = 0xCC; /* comprising the 2 SFRs TL2 at 0CCH, TH2 at 0CDH */
sfr16 RCAP2 = 0xCA; /* RCAP2L at 0CAH, RCAP2H at 0CBh */
```

Elsewhere in the program, we can then write and execute:

```
T2REG = 0x1234; /* resulting in TH2=0x12, TL2=0x34 with TL2 written last */
RCAP2 = 0x5678; /* resulting in RCAP2H=0x56, RCAP2L=0x78 with RCAP2L written last */
```

The sbit type defines a bit within a special function register (SFR) or any variable in the bit addressable area. It is used in one of the following ways, taking an SFR as an example:

```
sbit name = sfr-name ^ bit-position;
sbit name = sfr-address ^ bit-position;
sbit name = sbit-address;
```

![](img/916e12cdc2251a7cd262f5f07fa7bd16_24_0.png)

where:
- name is the name of the SFR bit
- sfr-name is the name of the previously-defined SFR
- bit-position is the position of the bit in the SFR
- sfr-address is the address of the SFR
- sbit-address is the address of the SFR bit.

### 1.7.1 SFR Addresses

The C8051F020 is a flexible micro-controller with a relatively large number of peripherals having different modes of operation. In order to be able to make full use of these different modes or ways of using the built in peripherals of this versatile micro-controller, our program may inspect and/or change their operating mode by manipulating the values of some specific SFRs. They are accessed just as if they were normal Internal RAM. The only difference is that Internal RAM for the 8051 resides from address 00h through 7Fh whereas the SFR registers exist in the address range of 80h through FFh. Each SFR has an address (80h through FFh) and a name.

Table 1-3 provides a tabular representation of the 8051's SFRs, their name, and their address in hexadecimal. Although the address range is from 80h through FFh, thus offering 128 possible addresses, there are 6 locations which are not used. Moreover, reading data from these empty addresses will in general return some meaningless random data while writing data to these addresses will have no effect at all. In fact the actual memory cell of these free locations might not be physically present on the chip. These free locations are reserved for future enhanced and upgraded versions of this family of micro-controllers, and certain versions (such as the C8051F040) need much more SFRs than can be fitted in 128 bytes. These therefore make use of more than one 128-byte page of SFRs thus having to switch SFR pages in order to set the correct SFR

| F8 | SFR0CN | PCA0H | PCA0CPH0 | PCA0CPH1 | PCA0CPH2 | PCA0CPH3 | PCA0CPH4 | WDT0CN |
|---|---|---|---|---|---|---|---|---|
| F0 | B | SCON0 | SBUF0 | SADDR0 | TL4 | TH4 | EIP1 | EIP2 |
| E8 | ADC0CN | PCA0L | PCA0CPL0 | PCA0CPL1 | PCA0CPL2 | PCA0CPL3 | PCA0CPL4 | RSTSRC |
| E0 | ACC | XBR0 | XBR1 | XBR2 | PCA4P0 | PCA4P1 | EIE1 | EIE2 |
| D8 | PCA0CN | PCA0MD | PCA0CPM0 | PCA0CPM1 | PCA0CPM2 | PCA0CPM3 | PCA0CPM4 | |
| D0 | PSW | REF0CN | DAC0L | DAC0H | DAC0CN | DAC1L | DAC1H | DAC1CN |
| C8 | T2CON | T4CON | RCAP2L | RCAP2H | TL2 | TH2 | | SMB0CR |
| C0 | SMB0CN | SMB0STA | SMB0DAT | SMB0ADR | ADC0GTL | ADC0GTH | ADC0LTL | ADC0LTH |
| B8 | IP | SADEN0 | AMX0CF | AMX0SL | ADC0CF | P1MDIN | ADC0L | ADC0H |
| B0 | P3 | OSCXCN | OSCICN | | | P04OUT | FLSCL | FLACL |
| A8 | IE | SADDR1 | ADC1CN | ADC1CF | AMX1SL | P3IF | SADEN1 | EMI0CN |
| A0 | P2 | EMI0TC | | EMI0CF | P0MDOUT | P1MDOUT | P2MDOUT | P3MDOUT |
| 98 | SCON0 | SBUF0 | SPI0CFG | SPI0DAT | ADC1 | SPI0CKR | CPT0CN | CPT1CN |
| 90 | P1 | TMR3CN | TMR3RLL | TMR3RLH | TMR3L | TMR3H | P7 | |
| 88 | TCON | TMOD | TL0 | TL1 | TH0 | TH1 | CKCON | PSCTL |
| 80 | P0 | SP | DPL | DPH | P4 | P5 | P6 | PCON |
| | 0(8) | 1(9) | 2(A) | 3(B) | 4(C) | 5(D) | 6(E) | 7(F) |

Table 1-3 C8051F020 Special Function Registers (SFRs)-DIRECT addressing ONLY

We should therefore stick to the rule that any user developed software should not write anything to these unimplemented locations, since they may be used in future products to invoke new features. All unimplemented addresses in the SFR range (80h through FFh) are considered invalid and writing to or reading from these non-existent register locations may produce undefined values or behaviour.

### 1.7.2 SFR Types

In this section we shall only mention some special SFRs which are appreciably different from the basic 8051 SFR. The standard 8051 SFRs are still available and work in exactly the same way even on this device, and details about these 'old' SFRs can be found in an earlier book (Debono, 2013a).

In general, as mentioned in Table 1-3 itself, some SFRs are used to control the operation or the configuration of some aspect of the 8051. For example, TCON and TMOD control the timers while SCON0 controls serial port (UART0) operations.

The other SFRs can be thought of as auxiliary SFRs in the sense that they do not directly configure the 8051 but obviously the 8051 cannot operate without them. For example, once the serial port UART0 has been configured using SCON0, the program may read or write data characters or bytes to the serial port using the SBUF0 register.

![](img/916e12cdc2251a7cd262f5f07fa7bd16_26_0.png)

The SFRs whose address has an asterisk (*) in the Table 1-3 above, are special SFRs that may also be accessed via bit operations (i.e., using the SETB and CLR instructions). The other SFRs cannot be accessed using bit operations but have to be handled using byte operations. As we can see, all SFRs whose addresses are divisible by 8 (having an address ending with a 0h or an 8h) can be accessed with bit operations, meaning that they are bit-addressable.

## 1.8 SFR Descriptions

As already mentioned in section 1.7.2 the basic 8051 SFRs were all fully described in a previous book (Debono, 2013a) and will not be covered here. Instead we shall mainly deal here with some important new SFRs specific to the C8051F020. For a full description of all the SFRs, such as those dealing with the ADC, DAC, etc it would be best to consult the manual/data sheet (Silicon Labs, 2003b).

### 1.8.1 System Clock (OSCXCN, OSCICN) registers

SFRs OSCXCN and OSCICN are used to select and configure the system clock. The routine listed in Figure 1-3 SYSCLK initialisation routine sets the system clock to use a 22.1184MHz crystal as its clock source.

```
void SYSCLK_Init (void)
{
    unsigned int i;       // delay counter
    OSCXCN = 0x67;        // start external oscillator with 22.1184MHz crystal
    for (i=0; i < 256; i++);   // wait for oscillator to start
    while ((OSCXCN & 0x80));   // Wait for crystal osc. to settle, not need if in simulator mode
    OSCICN = 0x88;        // select external oscillator as SYSCLK
                          // source and enable missing clock detector
}
```

Figure 1-3 SYSCLK initialisation routine

Note that the

```
while ((OSCXCN & 0x80));
```

is a delay instruction, waiting for the crystal oscillator to settle is not required if running the KEIL IDE in simulation mode and in certain cases the simulation would hang on this line if the simulation is not emulating the oscillator function perfectly. It could be conditionally compiled by defining SIMULATOR in the C51 Target tab when running in simulation mode and then using:
