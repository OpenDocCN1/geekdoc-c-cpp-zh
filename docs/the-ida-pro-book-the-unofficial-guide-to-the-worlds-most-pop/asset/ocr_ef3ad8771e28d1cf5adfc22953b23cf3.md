it would understand that the first argument to the function (a in this case) is being loaded into the EAX register (refer to Figure 6-4). Through careful analysis of the stack frame structure, IDA can distinguish between memory references that access function arguments (those that lie below the saved return address) and references that access local variables (those that lie above the saved return address). IDA takes the additional step of determining which memory locations within a stack frame are directly referenced. For example, while the stack frame in Figure 6-4 is 96 bytes in size, there are only seven variables that we are likely to see referenced (four locals and three parameters).

Understanding the behavior of a function often comes down to understanding the types of data that the function manipulates. When reading a disassembly listing, one of the first opportunities that you will have to understand the data a function manipulates is to view the breakdown of the function's stack frame. IDA offers two views into any function's stack frame: a summary view and a detail view. In order to understand these two views, we will refer to the following version of demo_stack_frame, which we have compiled using gcc.

```
void demo_stack_frame(int a, int b, int c) {
    int x = c;
    char buffer[64];
    int y = b;
    int z = 10;
    buffer[0] = 'A';
    bar(z, y);
}
```

In this example, local variables x and y are initialized from parameters c and b, respectively. Local variable z is initialized with the constant value 10, and the first character in the 64-byte local array, named buffer, is initialized to the letter 'A'. The corresponding IDA disassembly of this function appears here.

```
.text:00401090 ; ---------------- S U B R O U T I N E ----------------
.text:00401090
.text:00401090 ; Attributes: Bp-based frame
.text:00401090
.text:00401090 demo_stack_frame proc near ; CODE XREF: sub_4010C1+41↓p
.text:00401090
.text:00401090 var_60        = dword ptr -60h
.text:00401090 var_5C        = dword ptr -5Ch
.text:00401090 var_58        = byte ptr -58h
.text:00401090 var_C         = dword ptr -0Ch
.text:00401090 arg_4         = dword ptr  0Ch
.text:00401090 arg_8         = dword ptr  10h
.text:00401090
.text:00401090                 push    ebp
.text:00401091                 mov     ebp, esp
.text:00401093                 sub     esp, 0B78h
.text:00401096                 mov     eax, [ebp+arg_8]
```