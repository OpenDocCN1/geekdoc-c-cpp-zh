![](bbox=[0.1, 0.08, 0.85, 0.43])

Figure 4.12. Function description about the reverse instructions.

a register. The bit-field operation is a brand new technology in the Cortex-M4 microcontroller. The ARM® Cortex®-M4 processor contains the following five popular bit-field instructions:

+   - Bit-Field Clear (BFC)
+   - Bit-Field Insert (BFI)
+   - Count Leading Zero (CLZ)

```
CONVERT_REVERSE.s
; DEMO PROGRAM TO USE CONVERT & REVERSE INSTRUCTIONS TO PERFORM SOME OPERATIONS

Perform Data Assignment Operations
MOVS    R0, #0x12345678      ;R0 = 0x12345678, Set R0 initial value = 0x12345678
MOV     R1, #0x11223344      ;R1 = 0x11223344, Set R1 initial value = 0x11223344

Perform Data Conversion & Reverse Operations
SXTB    R2, R0               ;R2 = Sign extends R0[7:0] to 32-bit
SXTB16  R3, R0               ;R3 = Sign extends R0[15:0] to 32-bit
SXTH    R4, R0               ;R4 = Sign extends R0[15:0] to 32-bit
UXTH    R4, R1, ROR #2       ;Rotate R1 right 2 bits, R4 = Unsign extends R1[15:0] to 32-bit
REV     R5, R0               ;R5 = Reverse bytes order in Word for R0
REV16   R6, R0               ;R6 = Reverse bytes order in the lower half-word in R1
REVSH   R7, R0               ;R7 = Reverse byte order in Word for R0 with sign extension
RBIT    R0, R1               ;R0 = Reverse bit order in Word for R1
```

Figure 4.13. An example of using some Reversion instructions.