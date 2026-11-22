
## Using Pointers to Assign Numbers to Memory Cells

First, the following sequence of pseudo-code instructions means that we interpret contents of EAX register as the address of a memory cell and then assign a value to that memory cell:

```
eax := address a
[eax] := 1
```

In C language, it is called “dereferencing a pointer” and we write:

```
int *a; // declaration and definition of a pointer
*a = 1; // get a memory cell (dereference
// a pointer) and assign a value to it
```

In assembly language we write:

```
lea eax, a ; load the address a into eax
mov [eax], 1 ; use eax as a pointer
```

In WinDbg disassembly output we would see something like this:

```
0040101e 8d05434040500 lea eax, [PointersProject!a (00453044)]
00401024 c60001 mov byte ptr [eax],1
```

The project for this chapter can be downloaded from:

http://patterndiagnostics.com/Training/PFWWDR/x86/Chapter4/PointersProject.zip

The executable is located under PointersProject\Debug subfolder. We can load it into WinDbg and disassemble its main function as described in Chapter x86.2. From now on we will not see screenshots of WinDbg windows but the output from command window instead.

First we load PointersProject.exe using File\Open Executable... menu option in WinDbg and get the following output:

```
Commandline: C:\PF\WDD\x86\Chapter4\PointersProject\Debug\PointersProject.exe
Symbol search path is: *** Invalid ***
**********************************************************************
* Symbol loading may be unreliable without a symbol search path. *
* Use .symfix to have the debugger choose a symbol path. *
* After setting your symbol path, use .reload to refresh symbol locations. *
**********************************************************************
Executable search path is:
ModLoad: 00400000 00456000 PointersProject.exe
ModLoad: 77320000 774a0000 ntdll.dll
ModLoad: 76e10000 76f20000 C:\windows\syswow64\kernel32.dll
ModLoad: 76650000 76697000 C:\windows\syswow64\KERNELBASE.dll
(4d8.cac): Break instruction exception - code 80000003 (first chance)
*** ERROR: Symbol file could not be found. Defaulted to export symbols for ntdll.dll -
eax=00000000 ebx=00000000 ecx=72480000 edx=0008e3c8 esi=ffffffff edi=00000000
eip=773c103b esp=0018fb08 ebp=0018fb34 iopl=0 nv up ei pl zr na pe nc
cs=0023 ss=002b ds=002b es=002b fs=0053 gs=0000 efl=00000246
ntdll!LdrVerifyImageMatchesChecksum+0x96c:
773c103b cc int 3
```

We notice that Symbol search path is invalid and correct this by specifying a location where to put the required symbol files from Microsoft internet symbol server:

```
0:000> .symfix c:\ms
```

```
0:000> .reload
```

Then we put a breakpoint to main function and run the program until WinDbg breaks in:

```
0:000> bp PointersProject!main
```

```
0:000> g
Breakpoint 0 hit
eax=00330668 ebx=7ffd6000 ecx=00000001 edx=00333108 esi=01b841d0 edi=01c8f558
eip=00401000 esp=0012ff70 ebp=0012ffb8 iopl=0 nv up ei pl zr na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000246
PointersProject!main:
00401000 55 push ebp
```

For visual clarity we disable the output of binary codes before disassembling main function:

```
0:000> .asm no_code_bytes
Assembly options: no_code_bytes

0:000> uf main
PointersProject!main [c:\pointersproject\pointersproject.cpp @ 4]:
 4 00401000 push ebp
 4 00401001 mov ebp,esp
 4 00401003 sub esp,0C0h
 4 00401009 push ebx
 4 0040100a push esi
 4 0040100b push edi
 4 0040100c lea edi,[ebp-0C0h]
 4 00401012 mov ecx,30h
 4 00401017 mov eax,0CCCCCCCCh
 4 0040101c rep stos dword ptr es:[edi]
 7 0040101e lea eax,[PointersProject!a (00453044)]
 8 00401024 mov byte ptr [eax],1
10 00401027 lea ebx,[PointersProject!b (00453040)]
11 0040102d mov byte ptr [ebx],1
13 00401030 mov eax,dword ptr [eax]
14 00401032 add dword ptr [ebx],eax
16 00401034 inc eax
18 00401035 imul byte ptr [ebx]
19 00401037 mov dword ptr [ebx],eax
22 00401039 xor eax,eax
23 0040103b pop edi
23 0040103c pop esi
23 0040103d pop ebx
23 0040103e add esp,0C0h
23 00401044 cmp ebp,esp
23 00401046 call PointersProject!_RTC_CheckEsp (00401050)
23 0040104b mov esp,ebp
23 0040104d pop ebp
23 0040104e ret
```

Because we remember that assigning addresses to registers is most likely done by an LEA (Load Effective Address) instruction, we put a breakpoint on the address of the first such instruction in the code of main function and then resume the program:

```
0:000> bp 0040101e
0:000> g
Breakpoint 1 hit
eax=cccccccc ebx=7ffd6000 ecx=00000000 edx=00333108 esi=01b841d0 edi=0012ff6c
eip=0040101e esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
PointersProject!main+0x1e:
0040101e lea eax,[PointersProject!a (00453044)]
```

Now we examine variables a and b to verify memory layout shown previously in Picture x86.4.2 using dc WinDbg command:

```
0:000> dc PointersProject!a 11
00453044 00000000 ....
0:000> dc PointersProject!b 11
00453040 00000000 ....
```

We also clear values of EAX, EBX and EDX registers in accordance to Picture x86.4.2:

```
0:000> r eax = 0
0:000> r ebx = 0
0:000> r edx = 0
```

We can verify registers by using r WinDbg command:

```
0:000> r
eax=00000000 ebx=00000000 ecx=00000000 edx=00000000 esi=01b841d0 edi=0012ff6c
eip=0040101e esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
PointersProject!main+0x1e:
0040101e lea eax,[PointersProject!a (00453044)]
```

Now we execute the first four instructions that correspond to our pseudo-code using t WinDbg command (the output of t command also shows the instruction to be executed next):

| | |
|---|---|
| eax := address a | lea eax, a |
| [eax] := 1 ; [a] = 1 | mov [eax], 1 |
| ebx := address b | lea ebx, b |
| [ebx] := 1 ; [b] = 1 | mov [ebx], 1 |
| [ebx] := [ebx] + [eax] ; [b] = 2 | |
| [ebx] := [ebx] * 2 ; [b] = 4 | |

```
0:000> t
eax=00453044 ebx=00000000 ecx=00000000 edx=00000000 esi=01b841d0 edi=0012ff6c
eip=00401024 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000286
PointersProject!main+0x24:
00401024 mov byte ptr [eax],1 ds:0023:00453044=00
```

```
0:000> t
eax=00453044 ebx=00000000 ecx=00000000 edx=00000000 esi=01b841d0 edi=0012ff6c
eip=00401027 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000286
PointersProject!main+0x27:
00401027 lea ebx,[PointersProject!b (00453040)]
```

```
0:000> t
eax=00453044 ebx=00453040 ecx=00000000 edx=00000000 esi=01b841d0 edi=0012ff6c
eip=0040102d esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000286
PointersProject!main+0x2d:
0040102d mov byte ptr [ebx],1 ds:0023:00453040=00
```

```
0:000> t
eax=00453044 ebx=00453040 ecx=00000000 edx=00000000 esi=01b841d0 edi=0012ff6c
eip=00401030 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000286
PointersProject!main+0x30:
00401030 mov eax,dword ptr [eax] ds:0023:00453044=00000001
```

We also see that values of a and b have changed as expected:

```
0:000> dc PointersProject!a 11
00453044  00000001 ....
0:000> dc PointersProject!b 11
00453040  00000001 ....
```

All this corresponds to a memory layout shown in Picture x86.4.3.

![](img/05e7aa1d2978b09bed405ae37ede5062_64_0.png)

Picture x86.4.3

## Adding Numbers Using Pointers

Now we look at the next pseudo-code statement:

```
[ebx] := [ebx] + [eax]
```

Recall that [eax] and [ebx] mean contents of memory cells whose addresses (locations) are stored in EAX and EBX CPU registers. The statement above is equivalent to the following C or C++ language expression where “*” operator means to get memory contents pointed to by pa or pb pointer (also called pointer dereference):

```
*pb = *pb + *pa;
```

In assembly language we use the instruction ADD for ‘+’ operator but we cannot use both memory addresses in one step instruction:

```
add [ebx], [eax]
```

We can only use one memory reference, and therefore, we need to employ another register as a temporary variable:

```
register := [eax]
[ebx] := [ebx] + register
```

In assembly language we write this sequence of instructions:

```
mov eax, [eax]
add [ebx], eax
```

In WinDbg disassembly output we see these instructions indeed:

```
00401030 mov eax,dword ptr [eax]
00401032 add dword ptr [ebx],eax
```
