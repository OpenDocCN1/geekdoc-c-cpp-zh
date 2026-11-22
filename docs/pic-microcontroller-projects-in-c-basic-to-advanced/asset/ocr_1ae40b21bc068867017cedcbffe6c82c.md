interrupt service routine. For example, in Figure 4.9, assuming that function DISPLY is an interrupt service routine, the function body can be written as

```
BEGIN/ISR/DISPLY
    Turn ON L
    Wait 2 s
    Turn OFF L
    Wait 2 s
END/ISR/DISPLY
```

# 4.2 Examples

Some examples are given in this section to show how the PDL and flow charts can be used in program development.

# Example 4.1

It is required to write a program to convert hexadecimal numbers "A" to "F" into the decimal format. Show the algorithm using a PDL and also draw the flow chart. Assume that the number to be converted is called HEX_NUM, and the output number is called DEC_NUM.

# Solution 4.1

The required PDL is

```
BEGIN
    IF HEX_NUM = "A" THEN
        DEC_NUM = 10
    ELSE IF HEX_NUM = "B" THEN
        DEC_NUM = 11
    ELSE IF HEX_NUM = "C" THEN
        DEC_NUM = 12
    ELSE IF HEX_NUM = "D" THEN
        DEC_NUM = 13
    ELSE IF HEX_NUM = "E" THEN
        DEC_NUM = 14
    ELSE IF HEX_NUM = "F" THEN
        DEC_NUM = 15
    ENDIF
END
```

The required flow chart is shown in Figure 4.10. Note that it is much easier to write PDL statements than it is to draw flow chart shapes and write text inside them.