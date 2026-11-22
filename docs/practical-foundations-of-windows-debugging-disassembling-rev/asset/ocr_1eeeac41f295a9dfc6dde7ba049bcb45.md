```
0:000> t
eax=004944a8 ebx=004944a4 ecx=00000000 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d657 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
MemoryPointers!main+0x37:
0042d657 mov byte ptr [ebx],1 ds:0023:004944a4=00
```

```
0:000> t
eax=004944a8 ebx=004944a4 ecx=00000000 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d65a esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
MemoryPointers!main+0x3a:
0042d65a mov ecx,dword ptr [eax] ds:0023:004944a8=00000001
```

```
0:000> dc MemoryPointers!b ll
004944a4 00000001
....
```

```
0:000> dc @ebx ll
004944a4 00000001
....
```

```
0:000> t
eax=004944a8 ebx=004944a4 ecx=00000001 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d65c esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
MemoryPointers!main+0x3c:
0042d65c add ecx,dword ptr [ebx] ds:0023:004944a4=00000001
```

```
0:000> t
eax=004944a8 ebx=004944a4 ecx=00000002 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d65e esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na po nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000202
MemoryPointers!main+0x3e:
0042d65e mov dword ptr [ebx],ecx ds:0023:004944a4=00000001
```