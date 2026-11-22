```
0:000> uf arithmetic
FunctionParameters!arithmetic [c:\dumps\wpf-x64\functionparameters\arithmetic.cpp @ 2]:
    2 00000001`40010020 mov     dword ptr [rsp+10h],edx
    2 00000001`40010024 mov     dword ptr [rsp+8],ecx
    2 00000001`40010028 push    rdi
    3 00000001`40010029 mov     eax,dword ptr [rsp+10h]
    3 00000001`4001002d mov     ecx,dword ptr [rsp+18h]
    3 00000001`40010031 add     ecx,eax
    3 00000001`40010033 mov     eax,ecx
    3 00000001`40010035 mov     dword ptr [rsp+18h],eax
    4 00000001`40010039 mov     eax,dword ptr [rsp+10h]
    4 00000001`4001003d add     eax,1
    4 00000001`40010040 mov     dword ptr [rsp+10h],eax
    5 00000001`40010044 mov     eax,dword ptr [rsp+10h]
    5 00000001`40010048 imul    eax,dword ptr [rsp+18h]
    5 00000001`4001004d mov     dword ptr [rsp+18h],eax
    7 00000001`40010051 mov     eax,dword ptr [rsp+18h]
    8 00000001`40010055 pop     rdi
    8 00000001`40010056 ret

0:000> bp 00000001`40010029

0:000> g
Breakpoint 1 hit
rax=00000000cccccccc rbx=0000000000000000 rcx=0000000000000001
rdx=0000000000000001 rsi=0000000000000000 rdi=000000000012feb0
rip=0000000140010029 rsp=000000000012fe70 rbp=0000000000000000
 r8=0000000000962a10  r9=0000000000000000 r10=0000000000000000
r11=0000000000000286 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl nz na pe nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000202
FunctionParameters!arithmetic+0x9:
00000001`40010029 mov     eax,dword ptr [rsp+10h] ss:00000000`0012fe80=00000001
```