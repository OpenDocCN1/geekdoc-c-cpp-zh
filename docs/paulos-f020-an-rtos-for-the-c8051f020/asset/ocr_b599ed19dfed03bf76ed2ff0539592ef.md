# 1.6 Bit Memory

The C8051F020, being a communications and control oriented micro-controller, gives the user the ability to access a number of bit variables. These variables may only take the value of either a 1 or a 0.

There are 128 bit variables available to the user (see Table 1-2); individually have an address 00h through 7Fh. We may make use of these variables with assembly language commands such as SETB bit address and CLR bit address. For example, to set bit number 24 (hex) to 1 we would execute the instruction:

```
SETB 24h
```

It is important to note that the Bit Memory area is really a part of the Internal RAM. In fact, the 128 bit variables occupy the 16 bytes of Internal RAM from address 20h through address 2Fh. Thus, if we write the value FFh to Internal RAM address 20h we have effectively set bits 00h through 07h to 1 with just one instruction. For example we can use:

```
MOV 20h, #0FFh
```

![](bbox=[0.118, 0.51, 0.93, 0.885])