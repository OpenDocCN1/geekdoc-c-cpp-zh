Access to 16-bit SFRs using sfr16 is possible only when the low byte immediately precedes the high byte (little endian) and when the low byte can be written last without affecting the functionality of the device. Certain devices might require the low byte to be written first when setting up the particular peripheral. The low byte is used as the address in the sfr16 declaration. For example:

```
sfr16 T2REG = 0xCC; /* comprising the 2 SFRs TL2 at 0CCH, TH2 at 0CDH */
sfr16 RCAP2 = 0xCA; /* RCAP2L at 0CAH, RCAP2H at 0CBh */
```

Elsewhere in the program, we can then write and execute:

```
T2REG = 0x1234. /* resulting in TH2=0x12, TL2=0x34 with TL2 written last */
RCAP2 = 0x5678. /* resulting in RCAP2H=0x56, RCAP2L=0x78 with RCAP2L written last */
```

The sbit type defines a bit within a special function register (SFR) or any variable in the bit addressable area. It is used in one of the following ways, taking an SFR as an example:

```
sbit name = sfr-name ^ bit-position;
sbit name = sfr-address ^ bit-position;
sbit name = sbit-address;
```

![](bbox=[0.11, 0.5, 0.93, 0.89])