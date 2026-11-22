```
Mod = Cnt/10;
    PORTD = Display(Mod);        // MSD digit
                                 // Send to PORTD
    DIGIT2 = 1;                  // Enable digit 2
    _delay_ms(10);               // Wait a while
    DIGIT2 = 0;
                                 // Disable digit 2
    Lsd = Cnt % 10;
    PORTD = Display(Lsd);        // LSD digit
                                 // Send to PORTD
    DIGIT1 = 1;                  // Enable digit 1
    _delay_ms(10);               // Wait a while
    DIGIT1 = 0;                  // Disable digit 1
}
```

# Figure 5.54
cont'd

loop. Inside this loop, the digits of the number to be displayed (1234) are extracted, sent to PORTD, and the corresponding digits are enabled.

Function Display extracts the bit pattern corresponding to a number. Each digit is displayed for 5 ms.

# Project Program

# mikroC Pro for PIC

The mikroC Pro for the PIC program is called MIKROC-LED10.C and the program listing is given in Figure 5.58. DIGIT1–DIGIT4 are defined to be equal to bit 0–bit 3 of PORTA, respectively. The value to be displayed (number 1234 in this example) is stored in variable Cnt. An endless loop is formed using a for statement. Inside this loop, a digit is

![](bbox=[0.29, 0.66, 0.73, 0.88])

# Figure 5.55: Block Diagram of the Project.