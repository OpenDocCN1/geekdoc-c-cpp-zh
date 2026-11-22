
## Reconstructing C/C++ Code: Part 2

```
rax := address of a       ; int a; int *pa;
[pa] := rax               ; pa = &a;
rax := address of b       ; int b; int *pb;
[pb] := rax               ; pb = &b;
rax := [pa]               ; *pa = 1;
[rax] := 1
rax := [pb]               ; *pb = 1;
[rax] := 1
rax := [pb]               ; eax = *pb;
eax := [rax]
rcx := [pa]               ; eax = eax + *pa;
eax := eax + [rcx]
rcx := [pb]               ; *pb = eax;
[rcx] := eax
rax := [pb]               ; eax = *pb;
eax := [rax]
eax := eax * 2            ; eax = eax * 2;
rcx := [pb]               ; *pb = eax;
[rcx] := eax
```

## Reconstructing C/C++ Code: Part 3

```
int a, b;
int *pa, *pb;

pa = &a;
pb = &b;

*pa = 1;
*pb = 1;

eax = *pb;
eax = eax + *pa;
*pb = eax;      ; *pb = *pb + *pa;

eax = *pb;
eax = eax * 2;
*pb = eax;      ; *pb = *pb * 2;
```

## Reconstructing C/C++ Code: C/C++ program

```
int a, b;
int *pa, *pb;

pa = &a;
pb = &b;

*pa = 1;
*pb = 1;

*pb = *pb + *pa;
*pb = *pb * 2;
```

If we look at the project source code PointersAsVariables.cpp, we would see exactly the same code that was compiled into our executable file that we were disassembling.

## Example of Disassembly Output: Optimized Program

Fully optimized program from Release project folder contains fewer CPU instructions:

```
0:000> uf main
PointersAsVariables!main [c:\dumps\wdfp-x64\pointersasvariables\pointersasvariables.cpp @ 5]:
00000001`40001000 lea rax,[PointersAsVariables!a (00000001`4000cedc)]
00000001`40001007 mov dword ptr [PointersAsVariables!a (00000001`4000cedc)],1
00000001`40001011 mov dword ptr [PointersAsVariables!b (00000001`4000ce80)],4
00000001`4000101b mov qword ptr [PointersAsVariables!pa (00000001`4000ced0)],rax
00000001`40001022 lea rax,[PointersAsVariables!b (00000001`4000ce80)]
00000001`40001029 mov qword ptr [PointersAsVariables!pb (00000001`4000cee0)],rax
00000001`40001030 xor eax,eax
00000001`40001032 ret
```

We see that Visual C++ compiler was able to figure out the result of computation: a = 1; b = 4; However, one question remains, why did the compiler not optimize away the first two instructions initializing pa and pb variables? The answer lies in the nature of separate compilation model in C and C++. We can compile several compilation units (.c or .cpp) files separately and independently. Therefore, there is no guarantee that another compilation unit would not reference our globally declared and defined pa and pb variables.

We can also see that the compiler reordered instructions. This can be seen in pseudo code:

```
rax := address of a
[a] := 1
[b] := 4
[pa] := rax
```

This is because pa initialization with the address of the variable a is independent with assigning 1 to the memory the variable a points to and the reordered sequence of instructions could be executed faster on modern processors.

## Chapter x64.9: Memory and Stacks

### Stack: A Definition

A stack is a simple computational device with two operations, push and pop, that allows us to pile up data to remember it in LIFO (Last In First Out) manner and help in easy retrieval of the last piled data item as shown in Picture x64.9.1.

![](img/05e7aa1d2978b09bed405ae37ede5062_287_0.png)

Picture x64.9.1

### Stack Implementation in Memory

CPU RSP register (Stack Pointer) points to the top of a stack. As shown in Picture x64.9.2 a stack grows towards lower memory addresses with every push instruction, and this is implemented as RSP register decrement by 8. We can read the top stack value using the following instruction: mov rax, [rsp].

![](img/05e7aa1d2978b09bed405ae37ede5062_288_0.png)

Picture x64.9.2

The opposite POP instruction increments the value of RSP register as shown in Picture x64.9.3.

![](img/05e7aa1d2978b09bed405ae37ede5062_289_0.png)

| Value | Address |
|---|---|
| 0 | 00000000'00130000 |
| 3 | 00000000'00130008 |
| 2 | 00000000'00130010 |
| 1 | 00000000'00130018 |
| 0 | 00000000'00130020 |

Picture x64.9.3

### Things to Remember

Here is the summary of what we have learned about stacks with the last 3 points covered in the subsequent chapters of this book:

- Stack operations are LIFO – Last In First Out
- Stack grows down in memory
- RSP register points to the top of a stack
- Stacks are used to store return address for CALL instructions
- Stacks are used to pass additional parameters to functions
- Stacks are used to store local and temporary variables

### PUSH Instruction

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

### POP instruction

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

### Register Review

So far we have seen and used general purpose CPU registers:

- RAX (among its specific uses is to contain function return values)
- RBX
- RCX
- RDX

We also have special purpose registers:

- RIP (Instruction Pointer)
- RSP (Stack Pointer)

AMD64 and Intel EM64T architectures introduced additional general purpose registers: R8, R9, R10, R11, R12, R13, R14, R15

These additional registers are used a lot in x64 code. More general purpose registers allow faster code execution because temporary computation results can be stored there instead of memory locations. Here is a disassembly fragment from memmove function:

```
0:000> uf memmove
ntdll!memmove:
00000000`77654690 mov     r11,rcx
00000000`77654693 sub     rdx,rcx
00000000`77654696 jb      ntdll!memmove+0x1aa (00000000`7765483a)
[...]
ntdll!memmove+0xb0:
00000000`77654740 mov     rax,qword ptr [rdx+rcx]
00000000`77654744 mov     r10,qword ptr [rdx+rcx+8]
00000000`77654749 add     rcx,20h
00000000`7765474d mov     qword ptr [rcx-20h],rax
00000000`77654751 mov     qword ptr [rcx-18h],r10
00000000`77654755 mov     rax,qword ptr [rdx+rcx-10h]
00000000`7765475a mov     r10,qword ptr [rdx+rcx-8]
00000000`7765475f mov     r9
00000000`77654762 mov     qword ptr [rcx-10h],rax
00000000`77654766 mov     qword ptr [rcx-8],r10
00000000`7765476a jne     ntdll!memmove+0xb0 (00000000`77654740)
[...]
```

### Application Memory Simplified

When an executable file is loaded into memory, its header and sections are mapped to memory pages. Some data and code are copied unmodified, but some data is initialized and expanded. The first stack is also created at this stage. RIP register is set to point to the first program instruction and RSP points to the top of the stack. This simplified process is shown in Picture x64.9.4.

![](img/05e7aa1d2978b09bed405ae37ede5062_294_0.png)

Picture x64.9.4

### Stack Overflow

By default stack size is 1Mb (compiler dependent). This limit can be changed by linker /STACK option or done via Visual C++ project Linker \\ System options as shown in Picture x64.9.5.

![](img/05e7aa1d2978b09bed405ae37ede5062_295_0.png)

Picture x64.9.5

If a stack grows beyond the reserve limit, then stack overflow exception occurs (exception code C00000FD). This might be caused by an unlimited recursion or very deep recursion:

```
int func()
{
    func();
    return 0;
}
```
