```
BEGIN
    Create SEGMENT table
    Configure PORTA as digital outputs
    Configure PORTD as digital outputs
    Initialize CNT to 25
    DO FOREVER
        Find MSD digit
        Enable bit pattern from SEGMENT
        Enable digit 2
        Wait for a while
        Disable digit 2
        Find LSD digit
        Enable bit pattern from SEGMENT
        Enable digit 1
        Wait for a while
        Disable digit 1
    END
ENDDO
```

Figure 5.52: PDL of the Project.

# Project PDL

At the beginning of the program, PORTA and PORTD pins are configured as outputs. The program then enters an endless loop where first of all the most significant digit (MSD) of the number is calculated, function **Display** is called to find the bit pattern, and then sent to the display and digit 1 is enabled. Then, after a small delay digit 1 is disabled, the LSD of the number is calculated, function **Display** is called to find the bit pattern and then sent to the display, and digit 2 is enabled. Then, again after a small delay, digit 2 is disabled and the above process repeats indefinitely. Figure 5.52 shows the PDL of the project.

# Project Program

*mikroC Pro for PIC*

The mikroC Pro for the PIC program is called MIKROC-LED9C, and the program listing is given in Figure 5.53. **DIGIT1** and **DIGIT2** are defined to be equal to bit 0 and bit 1 of PORTA, respectively. The value to be displayed (number 25) is stored in variable **Cnt**. An endless loop is formed using a **for** statement. Inside the loop, the MSD of the number is calculated by dividing the number by 10. Function **Display** is then called to find the bit pattern to send to PORTD. Then, digit 2 is enabled by setting DIGIT2 = 1, and the program waits for 10 ms. After this, digit 2 is disabled, and the LSD of the number is calculated using the mod operator (“%”) and sent to PORTD. At the same time, digit 1 is enabled by setting DIGIT1 = 1, and the program waits for 10 ms. After this time, digit 1 is disabled, and the program repeats forever.