# "Pointers" Project: Memory Layout and Registers

In our debugging project, we have two memory addresses (locations), "a" and "b". We can think about "a" and "b" as names of addresses (locations). We remind that notation [a] means contents at the memory address (location) "a".

We also have registers RAX and RBX as pointers to "a" and "b". These registers contain addresses of "a" and "b" respectively. The notation [RAX] means contents of a memory cell whose address is in the register RAX.

In C and C++ languages we declare and define pointers to "a" and "b":

```
int *a, *b;
```

Our project memory layout before program execution is shown in Picture x64.4.2. Addresses always occupy 64-bit memory cells or full 64-bit registers like RAX or RBX (they cannot fit in EAX or EBX or a 32-bit memory cell).

![](bbox=[0.112, 0.402, 0.888, 0.822])

Picture x64.4.2