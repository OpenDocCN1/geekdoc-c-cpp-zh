# POP instruction

We can pop a value stored on the top of a stack to a register or to a memory address:

```
POP r/mem
```

Here is POP simplified pseudo-code adopted from Intel manual:

```
IF OperandSize = 64
    THEN
        OperandValue := [RSP] ; quad word
        RSP := RSP + 8
    ELSE
        OperandValue := [RSP] ; word
        RSP := RSP + 2
FI
```

Examples:

```
pop rax
pop word ptr [rbx]
```