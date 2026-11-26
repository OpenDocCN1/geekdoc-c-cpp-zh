```
this.assertIsAddress(arg1, op)
if (this.reg[arg0] == 0) {
    this.ip = arg1
}
break
```

# 19.3 What do assembly programs look like?

We could figure out numerical op codes by hand, and in fact that's what the first programmers did. However, it is much easier to use an assembler, which is just a small compiler for a language that very closely represents actual machine instructions.

Each command in our assembly language matches an instruction in the VM. Here's an assembly language program to print the value stored in R1 and then halt:

```
# Print initial contents of R1.
prr R1
hlt
```

Its numeric representation is:

```
00010a
000001
```

One thing the assembly language has that the instruction set doesn't is labels on addresses. The label loop doesn't take up any space; instead, it tells the assembler to give the address of the next instruction a name so that we can refer to that address as @loop in jump instructions. For example, this program prints the numbers from 0 to 2 (Figure 19.3):

```
# Count up to 3.
# - R0: loop index.
# - R1: loop limit.
ldc R0 0
ldc R1 3
loop:
prr R0
ldc R2 1
add R0 R2
cpy R2 R1
sub R2 R0
bne R2 @loop
hlt
```

```
000002
030102
00000a
010202
020006
010204
020207
020007
020209
000001
```

Let's trace this program's execution (Figure 19.4):