
Or very large local variables:

```
int func()
{
    int array[100000] = { 1 };
    printf("%d", array[100000-1]);
    // use array to prevent the compiler to optimize it away
}
```

## Jumps

Another instruction we need to know and understand before we look deeper into C and C++ functions is called JMP (Jump). Picture x64.9.6 shows instructions in memory and corresponding values of RIP register.

![](img/05e7aa1d2978b09bed405ae37ede5062_297_0.png)

Picture x64.9.6

We see that JMP instruction changes RIP to point to another memory address, and the program execution continues from that location. The code shown in Picture x64.9.6 loops indefinitely: this can be considered as a hang and CPU spike.

Here is a pseudo-code for absolute JMP instructions adopted from Intel manuals and some examples:

```
; Format and arguments:
JMP r/mem64
; Pseudo-code:
RIP := DEST ; new destination address for execution
; Examples:
JMP RAX
JMP [RAX]
```

The jump is called absolute because we specify full memory addresses and not a relative +/- number to the current RIP value. The latter jump is called relative.

## Calls

Now we discuss two very important instructions that make the implementation of C and C++ function calls much easier. They are called CALL and RET. Picture x64.9.7 shows instructions in memory and corresponding values of RIP and RSP registers.

![](img/05e7aa1d2978b09bed405ae37ede5062_299_0.png)

Picture x64.9.7

We see that CALL instruction pushes the current value of RIP to the stack and changes RIP to point to another memory address. Then the program execution continues from the new location. RET instruction pops the saved RIP value from the stack to RIP register. Then the program execution resumes at the memory location after CALL instruction.

Here is a pseudo-code for CALL instructions and some examples adopted from Intel manuals:

```
; Format and arguments:
CALL r/mem64
; Pseudo-code:
PUSH (RIP)
RIP := DEST
; Examples:
CALL RAX
CALL [RAX]
```

Here is a pseudo-code for RET instruction adopted from Intel manuals:

```
; Format:
RET
; Pseudo-code:
RIP := POP()
```

## Call Stack

If one function (the caller) calls another function (the callee) in C and C++, the resulting code is implemented using CALL instruction and during its execution the return address is saved on the stack. If the callee calls another function the return address is also saved on the stack, and so on. Therefore, we have the so-called call stack of return addresses. Let’s see this with a simple but a trimmed down example.

Suppose we have 3 functions with their code occupying the following addresses:

```
func1 00000001'40001000 - 00000001'40001100
func2 00000001'40001101 - 00000001'40001200
func3 00000001'40001201 - 00000001'40001300
```

We also have the following code where func calls func2, and func2 calls func3:

```
void func()
{
    func2();
}
void func2()
{
    func3();
}
```

When func calls func2, the caller return address is pushed to the stack, and RSP points to some value in 00000001'40001000 – 00000001'40001100 range, say 00000001'40001020. When func2 calls func3, the caller return address is also pushed to the stack and RSP points to some value in 00000001'40001101 – 00000001'40001200 range, say 00000001'40001180. If we interrupt func3 with a debugger and inspect RIP we would find its value in the range of 00000001'40001201 – 00000001'40001300, say 00000001'40001250. Therefore, we have the following memory and register layout shown in Picture x64.9.8 (usual function prolog is not shown: we will learn about it in the next chapter).

![](img/05e7aa1d2978b09bed405ae37ede5062_301_0.png)

Picture x64.9.8

The debugger examines the value of RIP and the values on top of the stack and reconstructs this call stack:

```
func3
func2
func
```

The debugger gets address ranges corresponding to func, func2, and func3 from the so called symbol files, which have .PDB extension. This is why we previously used .symfix command to download necessary symbol files for our test programs. Downloaded projects also contain .PDB files corresponding to .EXE files to allow WinDbg debugger to understand the memory location of main function, for example.

## Exploring Stack in WinDbg

To see call stack in real action we have a project called “SimpleStack”, and it can be downloaded from:

http://patterndiagnostics.com/Training/PFWDDR/x64/Chapter9/SimpleStack.zip

The executable is located in SimpleStack\Release subfolder. We load SimpleStack.exe using File\Open Executable... menu option in WinDbg and get the following output:

```
Microsoft (R) Windows Debugger Version 10.0.10240.9 AMD64
Copyright (c) Microsoft Corporation. All rights reserved.

Commandline: C:\PFWDDR\x64\Chapter9\SimpleStack\Release\SimpleStack.exe
Symbol search path is: *** Invalid ***
**********************************************************************
* Symbol loading may be unreliable without a symbol search path. *
* Use .symfix to have the debugger choose a symbol path. *
* After setting your symbol path, use .reload to refresh symbol locations. *
**********************************************************************
Executable search path is:
ModLoad: 00000001`40000000 00000001`40010000   SimpleStack.exe
ModLoad: 00000000`77140000 00000000`772e9000   ntdll.dll
ModLoad: 00000000`76f20000 00000000`7703f000   C:\windows\system32\kernel32.dll
ModLoad: 0000007f`fd400000 0000007f`fdac0000   C:\windows\system32\KERNELBASE.dll
(2350.1f80): Break instruction exception - code 80000003 (first chance)
*** ERROR: Symbol file could not be found.  Defaulted to export symbols for ntdll.dll -

ntdll!CsrSetPriorityClass+0x40:
00000000`771ecb70 cc                   int     3
```

We notice that Symbol search path is invalid and correct this by specifying a location where to put the required symbol files from Microsoft internet symbol server and then reloading symbols:

```
0:000> .symfix c:\mss

0:000> .reload
Reloading current modules
...
```

We also allow the output of registers:

```
0:000> .prompt_allow +reg
Allow the following information to be displayed at the prompt:
(Other settings can affect whether the information is actually displayed)
    sym - Symbol for current instruction
    dis - Disassembly of current instruction
    ea - Effective address for current instruction
    reg - Register state
    src - Source info for current instruction
Do not allow the following information to be displayed at the prompt:
    None
```

Then we put a breakpoint to main function and run the program until WinDbg breaks in:

```
0:000> bp SimpleStack!main

0:000> g
Breakpoint 0 hit
rax=0000000000000000 rbx=0000000000000000 rcx=0000000000000001
rdx=000000000972840 rsi=0000000000000006 rdi=0000000000001772
rip=0000000140007850 rsp=00000000012ff8 rbp=0000000000000000
r8=0000000009728b0 r9=000000000972858 r10=0000000000000000
r11=0000000000000286 r12=0000000000000000 r13=0000000000000002
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl zr na po nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000246
SimpleStack!main:
00000001`40007850 4889542410        mov     qword ptr [rsp+10h],rdx
ss:00000000`0012ff18=0000000000000000
```

The function func3 has a breakpoint instruction inside that allows a debugger to break in and stop the program execution to inspect its state. We resume our program execution from our breakpoint in main function to allow main function to call func, func to call func2, func2 to call func3, and inside func3 to execute the explicit breakpoint:

```
0:000> g
(1374.f50): Break instruction exception - code 80000003 (first chance)
rax=0000000000000000 rbx=0000000000000000 rcx=0000000000000001
rdx=0000000000972840 rsi=0000000000000006 rdi=0000000000001772
rip=0000000140007822 rsp=000000000012fe78 rbp=0000000000000000
r8=00000000009728b0 r9=0000000000972858 r10=0000000000000000
r11=0000000000000286 r12=0000000000000000 r13=0000000000000002
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl nz na pe nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000202
SimpleStack!func3+0x2:
00000001`40007822 cc              int     3
```

Now we can inspect the top of the stack:

```
0:000> dq rsp
00000000`0012fe78 00000001`40007839 00000000`00000000
00000000`0012fe88 00000001`400021ea 00000000`00000000
00000000`0012fe98 00000000`00000002 00000000`00000000
00000000`0012fea8 00000001`40007849 00000001`40008218
00000000`0012feb8 00000000`00000006 00000001`40008218
00000000`0012fec8 00000001`40008218 00000001`40008200
00000000`0012fed8 00000001`40007862 00000000`00000001
00000000`0012fee8 00000000`00000012 00000000`0012ff18
```

The data is meaningless for us and we use another command called dqs to dump memory with corresponding symbols from PDB files:

```
0:000> dqs rsp
00000000`0012fe78 00000001`40007839 SimpleStack!func2+0x9
00000000`0012fe80 00000000`00000000
00000000`0012fe88 00000001`400021ea SimpleStack!parse_cmdline+0x8a
00000000`0012fe90 00000000`00000000
00000000`0012fe98 00000000`00000002
00000000`0012fea0 00000000`00000000
00000000`0012fea8 00000001`40007849 SimpleStack!func+0x9
00000000`0012feb0 00000001`40008218 SimpleStack!_xi_z
00000000`0012feb8 00000000`00000006
00000000`0012fec0 00000001`40008218 SimpleStack!_xi_z
00000000`0012fec8 00000001`40008218 SimpleStack!_xi_z
00000000`0012fed0 00000001`40008200 SimpleStack!pinit
```
