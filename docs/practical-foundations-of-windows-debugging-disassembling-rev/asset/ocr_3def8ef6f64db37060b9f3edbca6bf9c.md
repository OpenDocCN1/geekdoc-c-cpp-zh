# Instruction Pointer

Consider these two execution steps from the previous chapter project:

```
0:000> t
eax=004944a8 ebx=004944a4 ecx=00000002 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d65e esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na po nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000202
Memory Pointers!main+0x3e:
0042d65e mov dword ptr [ebx],ecx ds:0023:004944a4=00000001
0:000> t
eax=004944a8 ebx=004944a4 ecx=00000002 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d660 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na po nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000202
Memory Pointers!main+0x40:
0042d660 xor eax,eax
```

When MOV instruction at 0042d65e address is being executed another CPU register EIP points to the next instruction at 0042d660 address to be executed. This is shown in Picture x86.7.1.

![](bbox=[0.183, 0.522, 0.817, 0.8])

Picture x86.7.1