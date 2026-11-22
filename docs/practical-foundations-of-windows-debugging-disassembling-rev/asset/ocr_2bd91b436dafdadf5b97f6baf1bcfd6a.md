Then we put a breakpoint to `main` function and run the program until WinDbg breaks in:

```
0:000> bp MemoryPointers!main
```

For visual clarity we disable the output of binary codes:

```
0:000> .asm no_code_bytes
Assembly options: no_code_bytes
```

```
0:000> g
Breakpoint 0 hit
rax=000000007742be30 rbx=0000000000000000 rcx=000007fffd8d000
rdx=0000000140001005 rsi=0000000000000000 rdi=0000000000000000
rip=0000000140001010 rsp=000000000012ff58 rbp=0000000000000000
r8=000007fffffd8000 r9=0000000140001005 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl zr na po nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000246
MemoryPointers!main:
00000001`40001010 lea     rax,[MemoryPointers!sla (00000001`40040404)]
```

We disassemble main function:

```
0:000> uf main
MemoryPointers!main (C:\\Dumps\\WDPF-X64\\MemoryPointers\\MemoryPointers.asm @ 14):
 14 00000001`40001010 lea     rax,[MemoryPointers!sla (00000001`40040404)]
 17 00000001`40001017 mov     qword ptr [MemoryPointers!pa (00000001`40040410)],rax
 19 00000001`4000101e mov     rax,qword ptr [MemoryPointers!pa (00000001`40040410)]
 20 00000001`40001025 mov     dword ptr [rax],1
 22 00000001`4000102b mov     rbx,qword ptr [MemoryPointers!pb (00000001`40040408)]
 23 00000001`40001032 mov     dword ptr [rbx],1
 25 00000001`40001038 mov     ecx,dword ptr [rax]
 26 00000001`4000103a add     ecx,dword ptr [rbx]
 28 00000001`4000103c mov     dword ptr [rbx],ecx
 30 00000001`4000103e ret
```

Then we clear RAX, RBX and RCX registers to set up memory layout that is easy to follow:

```
0:000> r rax = 0
```

```
0:000> r rbx = 0
```