

## 原始堆栈（无局部变量和函数参数）

现在我们可以理解在原始堆栈上与我们在 x86.9 章节项目 "SimpleStack" 中看到的函数返回地址一起出现的其他数据：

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

## 函数序言

初始化 EBP 寄存器并为局部变量腾出空间的指令序列称为函数序言。一个示例在图 x86.10.3 中显示，其中 func 调用 func2，后者有一个局部变量 var。有时保存必要的寄存器也被视为函数序言的一部分。

```
func(){ func2(); } func2(){ int var; }
```

![](img/05e7aa1d2978b09bed405ae37ede5062_140_0.png)

Picture x86.10.3

## 函数尾声

在函数代码返回给调用者之前，必须恢复 EBP 寄存器的先前值，以允许调用者正确地继续寻址其自己的堆栈帧。这个指令序列称为函数尾声，如图 x86.10.10.4 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_141_0.png)

Picture x86.10.10.4

## "局部变量"项目

本章的项目可以从以下网址下载：
http://patterndiagnostics.com/Training/PFWDD/R/x86/Chapter10/LocalVariables.zip

可执行文件位于 LocalVariables\Debug 子文件夹中。我们将其加载到 WinDbg 并反汇编其 main 函数。

首先，我们使用 WinDbg 中的 File\Open Executable... 菜单选项加载 LocalVariables.exe，并得到以下输出：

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

我们注意到符号搜索路径无效，并通过指定一个位置来存放从 Microsoft 互联网符号服务器获取的所需符号文件来纠正此问题：

```
0:000> .symfix c:\mss

0:000> .reload
```

然后我们在 `main` 函数上设置断点，并运行程序直到 WinDbg 中断：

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

接下来我们反汇编我们的 `main` 函数：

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

其源代码如下：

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

以下是相同的汇编语言代码，但带有显示伪代码中操作的注释，并突出显示函数序言和尾声：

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

以下汇编语言片段在图 x86.10.5 中以可视方式解释。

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

## 优化可执行文件的反汇编（发布配置）

如果我们从发布项目文件夹加载 LocalVariables.exe，将看到仅返回 0 的非常简单的代码：

```
0:000> uf main
LocalVariables!main [c:\wdf\localvariables\localvariables.cpp @ 2]:
  2 00401000 xor     eax,eax
  13 00401002 ret
```

调试版本中我们看到的所有代码都去哪里了？它们被 Visual C++ 编译器优化掉了，因为我们的计算结果从未被使用。变量 a 和 b 是 main 函数的局部变量，当我们从函数返回时，它们的值在外部不可访问。

## 高级主题：FPO

FPO 代表帧指针省略；这是一种 32 位代码优化，其中仅使用 ESP 寄存器来寻址局部变量和参数，而 EBP 被用作像 EAX 这样的通用寄存器。

以下是启用 FPO 优化编译后的相同项目汇编语言代码，带有显示伪代码中操作的注释：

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

