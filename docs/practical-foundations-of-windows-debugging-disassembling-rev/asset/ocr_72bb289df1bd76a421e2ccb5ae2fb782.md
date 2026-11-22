```
0:000> t
eax=004944a4 ebx=004944a4 ecx=00000002 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d660 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na po nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000202
MemoryPointers!main+0x40:
0042d660 xor eax,eax
```

```
0:000> dc MemoryPointers!b l1
004944a4 00000002 ...
```

```
0:000> dc @ebx l1
004944a4 00000002
```

Final memory layout and registers are shown in Picture x86.6.7.

![](bbox=[0.15, 0.4, 0.85, 0.85])