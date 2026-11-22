# PUSH Instruction

We can push a value stored in a register, a value stored at a memory address or a constant (immediate operand):

```
PUSH r/mem/imm
```

Here is PUSH simplified pseudo-code adopted from Intel manual:

```
IF OperandSize = 64
    THEN
        RSP := RSP - 8
        [RSP] := OperandValue ; quad word
    ELSE
        RSP := RSP - 2
        [RSP] := OperandValue ; word
FI
```

Examples:

```
push rax
push word ptr [rbx]
push 0
```