```
0:000> dd PointersProject!a 11
00000001`40040004  00000000
```

```
0:000> dd PointersProject!b 11
00000001`40040000  00000000
```

We also clear values of RAX and RBX registers in accordance to Picture x64.4.2:

```
0:000> r rax = 0
```

```
0:000> r rbx = 0
```

We can verify registers by using r WinDbg command:

```
0:000> r
rax=0000000000000000 rbx=0000000000000000 rcx=00000007fffffd7000
rdx=0000000140001095 rsi=0000000000000000 rdi=0000000000000000
rip=0000000140001010 rsp=000000000012ff58 rbp=0000000000000000
r8=000007fffffd7000 r9=0000000140001085 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl zr na po nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000246
PointersProject!main:
00000001`40001010 lea     rax,[PointersProject!a (00000001`40040004)]
```

Now we execute the first four instructions that correspond to our pseudo-code using t WinDbg command (the output of t command also shows the instruction to be executed next):

| rax := address a | lea rax, a |
|---|---|
| [rax] := 1      ; [a] = 1 | mov dword ptr [rax], 1 |
| rbx := address b | lea rbx, b |
| [rbx] := 1      ; [b] = 1 | mov dword ptr [rbx], 1 |
| [rbx] := [rbx] + [rax] | |
|                 ; [b] = 2 | |
| [rbx] := [rbx] * 2 | |
|                 ; [b] = 4 | |