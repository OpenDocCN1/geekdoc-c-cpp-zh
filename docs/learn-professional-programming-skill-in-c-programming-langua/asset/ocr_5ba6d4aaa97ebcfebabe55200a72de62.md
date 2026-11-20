| | Input Values: AH = 0x02 DX = Port interface number (0 to 3). | error, printer selected, printer out of papers, acknowledgment, and printer not busy. |

# Printer Management using Library Functions

The C++ programming language provides two library functions that are used to manage the printer device and perform different operations on it. These functions are declared in the header file BIOS.H. Following are the details of these functions:

+   - The biosprint() Function
+   - The _bios_printer() Function

These functions use the BIOS interrupt 17h and perform various operations on the printer identified by the port. Following are the general declarations of these functions:

```
int biosprint(int cmd, int abyte, int port);
unsigned _bios_printer(int cmd, int port, int abyte);
```

The above both the functions have three arguments. The first argument cmd specifies the printer function to be performed. There are three printer functions declared in the header file BIOS.H. Following are the details of these functions:

| Value | Function | Description |
|---|---|---|
| 0 | PRINTER_WRITE | It prints the character in byte |
| 1 | PRINTER_INIT | It initializes the printer port |
| 2 | _PRINTER_STATUS | It reads the printer status |

The cmd argument of the biosprint( ) function uses the numeric values from 0 to 2 while the cmd argument of the _bios_printer( ) function uses the constant values. The second argument abyte specifies the character to be printed. Its value is from 0 to 255. The third argument port specifies the printer port such as 0 = LPT1, 1 = LPT2, 2 = LPT3, 3 = LPT4.