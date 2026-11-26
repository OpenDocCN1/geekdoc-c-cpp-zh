```
01 if (OperandSize == 8) {
02 AX = AL * SRC;
03 else {
04 if (OperandSize == 16) {
05 DX:AX = AX * SRC;
06 }
07 else // OperandSize == 32
08 EDX:EAX = EAX * SRC;
09 }
10 }
```