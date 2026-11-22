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
00401027 lea ebx,[PointersProject!lb (00453040)]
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