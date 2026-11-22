# # Stack Structure

Recall from the previous chapter that EBP register is used to address stack memory locations. This was illustrated by Picture x86.10.1. Here we provide an example of the stack memory layout for the following function:

```
```c
void func(int Param1, int Param2)
{
    int var1, var2;
    // stack memory layout at this point
    // ...
    // [EBP-8] = var2 (DWORD)
    // [EBP-4] = var1 (DWORD)
    // [EBP] = previous EBP (DWORD)
    // [EBP+4] = return address (DWORD)
    // [EBP+8] = Param1 (DWORD)
    // [EBP+C] = Param2 (DWORD)
    // ...
}
```
```

The stack frame memory layout for the function with 2 arguments and 2 local variables is illustrated by Picture x86.11.1.