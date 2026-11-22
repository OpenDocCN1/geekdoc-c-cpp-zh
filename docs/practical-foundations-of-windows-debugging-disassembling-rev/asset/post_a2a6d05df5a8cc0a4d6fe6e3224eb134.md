
## Raw Stack (No Local Variables and Function Parameters)

Now we can understand additional data that appear on the raw stack together with function return addresses that we saw in Chapter x86.9 project "SimpleStack":

```
0:000> r
eax=00333058 ebx=7ffde000 ecx=00000001 edx=0040b170 esi=7c9118f1 edi=00011970
eip=00401023 esp=0012ff60 ebp=0012ff60 iopl=0         nv up ei pl zr na pe nc
cs=001b  ss=0023  ds=0023  es=0023  fs=003b  gs=0000             efl=00000246
SimpleStack!func3+0x3:
00401023 cc              int     3

0:000> dds esp
0012ff60  0012ff68
0012ff64  00401018 SimpleStack!func2+0x8 [c:\wdpf\simplestack\func2.c @ 6]
0012ff68  0012ff70
0012ff6c  00401008 SimpleStack!func3+0x8 [c:\wdpf\simplestack\func.c @ 6]
0012ff70  0012ff78
0012ff74  00401038 SimpleStack!main+0x8 [c:\wdpf\simplestack\simplestack.c @ 6]
0012ff78  0012ffc0
0012ff7c  00401160 SimpleStack!_mainCRTStartup+0xfb
[f:\dd\vctools\crt_bld\self_x86\crt\src\crt0.c @ 266]
0012ff80  00000001
0012ff84  00333008
0012ff88  00333058
```

## Function Prolog

The sequence of instructions resulting in the initialization of EBP register and making the room for local variables is called function prolog. One example of it is shown in Picture x86.10.3 where func calls func2 which has one local variable var. Sometimes saving necessary registers is also considered as the part of a function prolog.

```
func(){ func2(); } func2(){ int var; }
```

![](img/05e7aa1d2978b09bed405ae37ede5062_140_0.png)

Picture x86.10.3

## Function Epilog

Before the function code makes a return to the caller, it must restore the previous value of EBP register to allow the caller to continue addressing its own stack frame properly. This sequence of instructions is called function epilog, and it is shown in Picture x86.10.10.4.

![](img/05e7aa1d2978b09bed405ae37ede5062_141_0.png)

Picture x86.10.10.4

## "Local Variables" Project

The project for this chapter can be downloaded from:
http://patterndiagnostics.com/Training/PFWDD/R/x86/Chapter10/LocalVariables.zip

The executable is located in LocalVariables\Debug subfolder. We load it into WinDbg and disassemble its main function.

First we load LocalVariables.exe using File\Open Executable... menu option in WinDbg and get the following output:

```
Microsoft (R) Windows Debugger Version 10.0.10240.9 X86
Copyright (c) Microsoft Corporation. All rights reserved.

CommandLine: C:\PFWDDR\x86\Chapter10\LocalVariables\Debug\LocalVariables.exe
Symbol search path is: *** Invalid **********************************************************************
* Symbol loading may be unreliable without a symbol search path. *
* Use .symfix to have the debugger choose a symbol path. *
* After setting your symbol path, use .reload to refresh symbol locations. *
**********************************************************************
Executable search path is:
ModLoad: 00400000 00499000 LocalVariables.exe
ModLoad: 77320000 774a0000 ntdll.dll
ModLoad: 76e10000 76f20000 C:\windows\syswow64\kernel32.dll
ModLoad: 76650000 76697000 C:\windows\syswow64\KERNELBASE.dll
(1e68.124c): Break instruction exception - code 80000003 (first chance)
*** ERROR: Symbol file could not be found. Defaulted to export symbols for ntdll.dll -
eax=00000000 ebx=00000000 ecx=6a7a0000 edx=0008e3c8 esi=ffffffff edi=00000000
eip=773c1c3b esp=0018fb08 ebp=0018fb34 iopl=0 nv up ei pl zr na pe nc
cs=0023 ss=002b ds=002b es=002b fs=0053 gs=002b efl=00000246
ntdll!LdrVerifyImageMatchesChecksum+0x96c:
773c103b cc int 3
```

We notice that Symbol search path is invalid and correct this by specifying a location where to put the required symbol files from Microsoft internet symbol server:

```
0:000> .symfix c:\mss

0:000> .reload
```

Then we put a breakpoint to `main` function and run the program until WinDbg breaks in:

```
0:000> bp LocalVariables!main

0:000> g
Breakpoint 0 hit
eax=003330c0 ebx=7ffd7000 ecx=00000001 edx=00333138 esi=7c9118f1 edi=00011970
eip=0042d600 esp=0012ff70 ebp=0012ffb8 iopl=0         nv up ei pl zr na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000             efl=00000246
LocalVariables!main:
0042d600 55              push    ebp
```

Next we disassemble our `main` function:

```
0:000> .asm no_code_bytes
Assembly options: no_code_bytes

0:000> uf main
LocalVariables!main [c:\wdpf\localvariables\localvariables.cpp @ 2]:
    2 0042d600 push    ebp
    2 0042d601 mov     ebp,esp
    2 0042d603 sub     esp,0D8h
    2 0042d609 push    ebx
    2 0042d60a push    esi
    2 0042d60b push    edi
    2 0042d60c lea     edi,[ebp-0D8h]
    2 0042d612 mov     ecx,36h
    2 0042d617 mov     eax,0CCCCCCCCh
    2 0042d61c rep stos dword ptr es:[edi]
    5 0042d61e mov     dword ptr [ebp-8],1
    6 0042d625 mov     dword ptr [ebp-14h],1
    8 0042d62c mov     eax,dword ptr [ebp-14h]
    8 0042d62f add     eax,dword ptr [ebp-8]
    8 0042d632 mov     dword ptr [ebp-14h],eax
    9 0042d635 mov     eax,dword ptr [ebp-8]
    9 0042d638 add     eax,1
    9 0042d63b mov     dword ptr [ebp-8],eax
   10 0042d63e mov     eax,dword ptr [ebp-8]
   10 0042d641 imul    eax,dword ptr [ebp-14h]
   10 0042d645 mov     dword ptr [ebp-14h],eax
   12 0042d648 xor eax,eax
   13 0042d64a pop edi
   13 0042d64b pop esi
   13 0042d64c pop ebx
   13 0042d64d mov esp,ebp
   13 0042d64f pop ebp
   13 0042d650 ret
```

Its source code is the following:

```
int main(int argc, char* argv[])
{
    int a, b;
    a = 1;
    b = 1;
    b = b + a;
    ++a;
    b = a * b;
    return 0;
}
```

Below is the same assembly language code but with comments showing operations in pseudo-code and highlighting function prolog and epilog:

```
LocalVariables!main:
push ebp ; establishing stack frame
mov ebp,esp ;
sub esp,0xd8 ; creating stack frame for locals
push ebx ; saving registers that might be used
push esi ; outside
push edi ;
lea edi,[ebp-0xd8] ; getting the lowest address of stack frame
mov ecx,0x36 ; filling stack frame with 0xCC byte
mov eax,0xcccccccc ;
rep stosd ;
mov dword ptr [ebp-0x8],0x1 ; [a] = 1 ([ebp-0x8])
mov dword ptr [ebp-0x14],0x1 ; [b] = 1 ([ebp-0x14])
mov eax,[ebp-0x14] ; eax := [b]
add eax,[ebp-0x8] ; eax := eax + [a]
mov [ebp-0x14],eax ; [b] := eax (b = b + a)
mov eax,[ebp-0x8] ; eax := [a]
```

| add | eax, 0x1 | ; eax := eax + 1 |
| mov | [ebp-0x8],eax | ; [a] := eax (++a) |
| mov | eax,[ebp-0x8] | ; eax := [a] |
| imul | eax,[ebp-0x14] | ; eax := eax * [b] |
| mov | [ebp-0x14],eax | ; [b] := eax (b = a * b) |
| xor | eax,eax | ; eax := 0 (return value) |
| pop | edi | ; restoring registers |
| pop | esi | ; |
| pop | ebx | ; |
| mov | esp,ebp | ; restoring previous stack pointer |
| pop | ebp | ; restoring previous stack frame |
| ret | | ; return 0 |

The following assembly language fragment is explained visually in Picture x86.10.5.

| sub | esp, 0xd8 | ; creating stack frame for locals |
| push | ebx | ; saving registers that might be used |
| push | esi | ; outside |
| push | edi | ; |
| lea | edi,[ebp-0xd8] | ; getting the lowest address of stack frame |
| mov | ecx, 0x36 | ; filling stack frame with 0xCC byte |
| mov | eax, 0xcccccccc | ; |
| rep | stosd | ; |
| mov | dword ptr [ebp-0x8], 0x1 | ; [a] = 1 ([ebp-0x8]) |
| mov | dword ptr [ebp-0x14], 0x1 | ; [b] = 1 ([ebp-0x14]) |

![](img/05e7aa1d2978b09bed405ae37ede5062_146_0.png)

Picture x86.10.5

## Disassembly of Optimized Executable (Release Configuration)

If we load LocalVariables.exe from Release project folder we would see very simple code that just returns 0:

```
0:000> uf main
LocalVariables!main [c:\wdf\localvariables\localvariables.cpp @ 2]:
  2 00401000 xor     eax,eax
  13 00401002 ret
```

Where is all the code we have seen in Debug version? It was optimized away by Visual C++ compiler because the results of our calculation are never used. Variables a and b are local to main function, and their values are not accessible outside when we return from the function.

## Advanced Topic: FPO

FPO stands for Frame Pointer Omission; a kind of 32-bit code optimization where only ESP register is used to address local variables and parameters but EBP is used as a general purpose register like EAX.

Here is the same project assembly language code when compiled with FPO optimization enabled with comments showing operations in pseudo-code:

```
LocalVariables!main:
    sub     esp,0x8         ; allocating stack space for locals
    mov     eax,0x1         ; eax := 1
    mov     [esp],eax       ; [a] := eax ((esp))
    mov     [esp+0x4],eax   ; [b] := eax ([esp+0x4])
    mov     eax,[esp+0x4]   ; eax := [b]
    add     eax,[esp]       ; eax := eax + [a]
    mov     [esp+0x4],eax   ; [b] := eax (b = b + a)
    mov     ecx,[esp]       ; ecx := [a]
    inc     ecx             ; ecx += 1
    mov     [esp],ecx       ; [a] := ecx (++a)
    mov     edx,[esp+0x4]   ; edx := [b]
    mov     eax,[esp]       ; eax := [a]
    imul    edx,eax         ; edx := edx * eax
    mov     [esp+0x4],edx   ; [b] := edx (b = b * a)
    xor     eax,eax         ; eax := 0
    add     esp,0x8         ; clearing stack space
    ret                     ; return 0
```
