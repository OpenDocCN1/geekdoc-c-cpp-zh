
```
0:000> t
rax=0000000140004004 rbx=0000000140004000 rcx=0000007fffffff000
rdx=0000000140001095 rsi=0000000000000000 rdi=0000000000000000
rip=000000014000102a rsp=000000000012ff58 rbp=0000000000000000
r8=0000007fffffff000 r9=0000000140001095 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl zr na po nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000246
PointersProject!main+0x1a:
00000001`4000102a mov eax,dword ptr [rax] ds:00000001`40004004=00000001
```

We also see that values of “a” and “b” have changed as expected:

```
0:000> dd PointersProject!a 11
00000001`40004004  00000001

0:000> dd PointersProject!b 11
00000001`40004000  00000001
```

All this corresponds to a memory layout shown in Picture x64.4.3.

Location: b
(Address 00000001'40004000)

Location: a
(Address 00000001'40004004)

0
1
1
0
0

Register RBX
00000001'40004000

Register RAX
00000001'40004004

## Adding Numbers Using Pointers

Now we look at the next pseudo-code statement:

```
[rbx] := [rbx] + [rax]
```

Recall that [rax] and [rbx] mean contents of memory cells whose addresses (locations) are stored in RAX and RBX CPU registers. The statement above is equivalent to the following C or C++ language expression where “*” operator means to get memory contents pointed to by pa or pb pointer (also called pointer dereference):

```
*pb = *pb + *pa;
```

In assembly language we use the instruction ADD for ‘+’ operator but we cannot use both memory addresses in one step instruction:

```
add [rbx], [rax]
```

We can only use one memory reference, and therefore, we need to employ another register as a temporary variable:

```
register := [rax]
[rbx] := [rbx] + register
```

In assembly language we write this sequence of instructions:

```
mov eax, dword ptr [rax]
add dword ptr [rbx], eax
```

In WinDbg disassembly output we see these instructions indeed:

```
00000001`4000102a mov eax, dword ptr [rax]
00000001`4000102c add dword ptr [rbx], eax
```

We add them to our pseudo-code table:

| rax := address a | lea rax, a |
| --- | --- |
| [rax] := 1 ; [a] = 1 | mov dword ptr [rax], 1 |
| rbx := address b | lea rbx, b |
| [rbx] := 1 ; [b] = 1 | mov dword ptr [rbx], 1 |
| [rbx] := [rbx] + [rax] | mov eax, dword ptr [rax] |
| ; [b] = 2 | add dword ptr [rbx], eax |
| [rbx] := [rbx] * 2 | |
| ; [b] = 4 | |

Now we execute these two instructions (we remind that the output of `t` command shows the next instruction to be executed when we use `t` command again):

```
[From the previous output]
rax=0000000140004004 rbx=0000000140004000 rcx=0000007fffffdff000
rdx=0000000140001005 rsi=0000000000000000 rdi=0000000000000000
rip=000000014000102a rsp=000000000012ff58 rbp=0000000000000000
r8=0000007fffffdff000 r9=0000000140001005 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl zr na po nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000246
PointersProject!main+0x1a:
00000001`4000102a mov eax,dword ptr [rax] ds:00000001`40004004=00000001
```

```
0:000> t
rax=0000000000000001 rbx=0000000140004000 rcx=0000007fffffd000
rdx=0000000140001095 rsi=0000000000000000 rdi=0000000000000000
rip=000000014000102c rsp=000000000012ff58 rbp=0000000000000000
r8=0000007fffffd000 r9=0000000140001095 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl zr na po nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000246
PointersProject!main+0x1c:
00000001`4000102c add     dword ptr [rbx],eax   ds:00000001`40004000=00000001
```

```
0:000> t
rax=0000000000000001 rbx=0000000140004000 rcx=0000007fffffd000
rdx=0000000140001095 rsi=0000000000000000 rdi=0000000000000000
rip=000000014000102e rsp=000000000012ff58 rbp=0000000000000000
r8=0000007fffffd000 r9=0000000140001095 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl nz na pe nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000202
PointersProject!main+0x1e:
00000001`4000102e eax
```

We also check the memory location of b variable to see that it really changed its value:

```
0:000> dd PointersProject!b 11
00000001`40004000  00000002
```

All this corresponds to a memory layout shown in Picture x64.4.4.

Location: b
(Address 00000001'40004000)

Location: a
(Address 00000001'40004004)

0
2
1
0
0

Register RBX
00000001'40004000

Register RAX
1

Picture x64.4.4

## Multiplying Numbers Using Pointers

Our next pseudo-code statement does multiplication:

```
[rbx] := [rbx] * 2
```

This statement means that we multiply contents of the memory whose address is stored in RBX register by 2. In C or C++ language we write similar expression as the addition statement we have seen in the previous section (note that we have two distinct meanings of “*” operator, pointer dereference and multiplication):

```
*pb = *pb * 2; // or
*pb *= 2;
```

The latter is a shorthand notation. In assembly language we use instruction IMUL (Integer MULtiply):

```
imul eax, dword ptr [rbx]
```

This instruction is equivalent to the following pseudo-code:

```
eax := eax * [rbx]
```

Therefore, we have to put 2 into EAX register, but we already have 1 in EAX, so we use INC EAX instruction before IMUL to increment EAX by 1.

In WinDbg disassembly output we would see this:

```
00000001`4000102e inc eax
00000001`40001030 imul eax,dword ptr [rbx]
00000001`40001033 mov dword ptr [rbx],eax
```

We add instructions to our pseudo-code table:

| rax := address a | lea rax, a |
| :--- | :--- |
| [rax] := 1 ; [a] = 1 | mov dword ptr [rax], 1 |
| rbx := address b | lea rbx, b |
| [rbx] := 1 ; [b] = 1 | mov dword ptr [rbx], 1 |
| [rbx] := [rbx] + [rax] | mov eax, dword ptr [rax] |
| ; [b] = 2 | add dword ptr [rbx], eax |
| [rbx] := [rbx] * 2 | inc eax |
| ; [b] = 4 | imul eax, dword ptr [rbx] |
| | mov dword ptr [rbx], eax |

Now we execute these instructions (we remind that the output of `t` command shows the next instruction to be executed when we use `t` command again):

```
[From the previous output]
0:000> t
rax=0000000000000001 rbx=0000000140004000 rcx=000007fffdfffd00
rdx=0000000140001005 rsi=0000000000000000 rdi=0000000000000000
rip=000000014000102e rsp=000000000012ff58 rbp=0000000000000000
r8=000007fffdfffd00 r9=0000000140001005 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0 nv up ei pl nz na pe nc
cs=0033 ss=002b ds=002b es=002b fs=0053 gs=002b efl=00000202
PointersProject!main+0x1e:
00000001`4000102e inc eax
```

```
0:000> t
rax=0000000000000002 rbx=0000000140004000 rcx=000007fffffffdf000
rdx=0000000140001005 rsi=0000000000000000 rdi=0000000000000000
rip=0000000140001030 rsp=000000000012ff58 rbp=0000000000000000
r8=000007fffffffdf000 r9=0000000140001005 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl nz na pe nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000202
PointersProject!main+0x20:
00000001`40001030 imul eax,dword ptr [rbx] ds:00000001`40004000=00000002
```

```
0:000> t
rax=0000000000000004 rbx=0000000140004000 rcx=000007fffffffdf000
rdx=0000000140001005 rsi=0000000000000000 rdi=0000000000000000
rip=0000000140001033 rsp=000000000012ff58 rbp=0000000000000000
r8=000007fffffffdf000 r9=0000000140001005 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl nz na pe nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000202
PointersProject!main+0x23:
00000001`40001033 mov dword ptr [rbx],eax ds:00000001`40004000=00000002
```

```
0:000> t
rax=0000000000000004 rbx=0000000140004000 rcx=000007fffffffdf000
rdx=0000000140001005 rsi=0000000000000000 rdi=0000000000000000
rip=0000000140001035 rsp=000000000012ff58 rbp=0000000000000000
r8=000007fffffffdf000 r9=0000000140001005 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl nz na pe nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000202
PointersProject!main+0x25:
00000001`40001035 ret
```

We check again the memory location of b variable to see that it really changed its value:

```
0:000> dd PointersProject!b 11
00000001`40004000  00000004
```
