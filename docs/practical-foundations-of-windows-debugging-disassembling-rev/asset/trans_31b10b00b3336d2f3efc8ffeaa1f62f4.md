

![](img/05e7aa1d2978b09bed405ae37ede5062_130_0.png)

图 x86.9.8

调试器检查 EIP 的值和栈顶的值，并重建此调用堆栈：

```
func3
func2
func
```

调试器从所谓的符号文件（扩展名为 .PDB）中获取 func、func2 和 func3 对应的地址范围。这就是我们之前使用 .symfix 命令为测试程序下载必要符号文件的原因。下载的项目还包含与 .EXE 文件对应的 .PDB 文件，以便 WinDbg 调试器能够理解 main 函数等的内存位置。

## 在 WinDbg 中探索堆栈

为了在实际操作中查看调用堆栈，我们有一个名为“SimpleStack”的项目，可以从以下网址下载：

http://patterndiagnostics.com/Training/PFWDDR/x86/Chapter9/SimpleStack.zip

可执行文件位于 SimpleStack\Release 子文件夹中。我们在 WinDbg 中使用 文件\打开可执行文件... 菜单选项加载 SimpleStack.exe，并得到以下输出：

```
Microsoft (R) Windows Debugger Version 10.0.10240.9 X86
Copyright (c) Microsoft Corporation. All rights reserved.

CommandLine: C:\PfWDR\x86\Chapter9\SimpleStack\Release\SimpleStack.exe
Symbol search path is: *** Invalid ***
********************************************************************************
* Symbol loading may be unreliable without a symbol search path. *
* Use .symfix to have the debugger choose a symbol path. *
* After setting your symbol path, use .reload to refresh symbol locations. *
********************************************************************************
Executable search path is:
ModLoad: 00400000 0040d000 SimpleStack.exe
ModLoad: 77320000 774a0000 ntdll.dll
ModLoad: 76e10000 76f20000 C:\windows\syswow64\kernel32.dll
ModLoad: 76650000 76697000 C:\windows\syswow64\KERNELBASE.dll
(f60.1960): Break instruction exception - code 80000003 (first chance)
*** ERROR: Symbol file could not be found. Defaulted to export symbols for ntdll.dll -
eax=00000000 ebx=00000000 ecx=27500000 edx=0008e3c8 esi=ffffffff edi=00000000
eip=773c103b esp=0018fb08 ebp=0018fb34 iopl=0 nv up ei pl zr na pe nc
cs=0023 ss=002b ds=002b es=002b fs=0053 gs=002b efl=00000246
ntdll!LdrVerifyImageMatchesChecksum+0x96c:
773c103b cc int 3
```

我们注意到符号搜索路径无效，并通过指定一个位置来纠正此问题，以便从 Microsoft 互联网符号服务器放置所需的符号文件：

```
0:000> .symfix c:\mss
0:000> .reload
```

然后我们在 main 函数处设置断点，并运行程序直到 WinDbg 中断：

```
0:000> bp SimpleStack!main

0:000> g
Breakpoint 0 hit
eax=00333058 ebx=7ffde000 ecx=00000001 edx=0040b170 esi=7c9118f1 edi=00011970
eip=00401030 esp=0012ff7c ebp=0012ffc0 iopl=0 nv up ei pl zr na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000246
SimpleStack!main:
00401030 55 push ebp
```

函数 func3 内部有一个断点指令，允许调试器中断并停止程序执行以检查其状态。我们从 main 函数中的断点处恢复程序执行，以允许 main 函数调用 func，func 调用 func2，func2 调用 func3，并在 func3 内部执行显式断点：

```
0:000> g
(2e0.430): Break instruction exception - code 80000003 (first chance)
eax=00333058 ebx=7ffde000 ecx=00000001 edx=0040b170 esi=7c9118f1 edi=00011970
eip=00401023 esp=0012ff60 ebp=0012ff60 iopl=0 nv up ei pl zr na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000246
SimpleStack!func3+0x3:
00401023 cc int 3
```

现在我们可以检查栈顶：

```
0:000> dd esp
0012ff60 0012ff68 00401018 0012ff70 00401008
0012ff70 0012ff78 00401038 0012ffc0 00401160
0012ff80 00000001 00333008 00333058 3146d38a
0012ff90 00011970 7c9118f1 7ffde000 0012ffac
0012ffa0 7c9118f1 00000000 0012ff8c 4b111360
0012ffb0 0012ffe0 004025d0 3114bf7a 00000000
0012ffc0 0012fff0 7c816d4f 00011970 7c9118f1
0012ffd0 7ffde000 80543dfd 0012ffc8 82249c38
```

这些数据对我们来说没有意义，我们使用另一个名为 **dds** 的命令，从 PDB 文件中转储带有相应符号的内存：

```
0:000> dds esp
0012ff60 0012ff68
0012ff64 00401018 SimpleStack!func2+0x8 [c:\wdfp\simplestack\func2.c @ 6]
0012ff68 0012ff70
0012ff6c 00401008 SimpleStack!func+0x8 [c:\wdfp\simplestack\func.c @ 6]
0012ff70 0012ff78
0012ff74 00401038 SimpleStack!main+0x8 [c:\wdfp\simplestack\simplestack.c @ 6]
0012ff78 0012ffc0
0012ff7c 00401160 SimpleStack!_tmainCRTStartup+0xfb
[f:\dd\vctools\crt_bld\self_x86\crt\src\crt0.c @ 266]
0012ff80 00000001
0012ff84 00333008
0012ff88 00333058
0012ff8c 3146d38a
0012ff90 00011970
0012ff94 7c911bf1 ntdll!RtlDeleteCriticalSection+0x67
0012ff98 7ffde000
0012ff9c 0012ffac
0012ffa0 7c9118f1 ntdll!RtlDeleteCriticalSection+0x67
0012ffa4 00000000
0012ffa8 0012ff8c
0012ffac 4b111360
0012ffb0 0012ffe0
0012ffb4 004025d0 SimpleStack!_except_handler4
0012ffb8 311b4f7a
0012ffbc 00000000
0012ffc0 0012fff0
0012ffc4 7c816d4f kernel32!BaseProcessStart+0x23
0012ffc8 00011970
0012ffcc 7c9118f1 ntdll!RtlDeleteCriticalSection+0x67
0012ffd0 7fde0000
0012ffd4 80543dfd
0012ffd8 0012ffc8
0012ffdc 82249c38
```

EIP 的当前值指向 _func3_，栈上的返回地址以粗体显示。WinDbg 能够重建以下调用堆栈或堆栈跟踪：

```
0:000> k
ChildEBP RetAddr
0012ff60 00401018 SimpleStack!func3+0x3 [c:\wdpf\simplestack\func3.c @ 3]
0012ff68 00401008 SimpleStack!func2+0x8 [c:\wdpf\simplestack\func2.c @ 6]
0012ff78 00401038 SimpleStack!func+0x8 [c:\wdpf\simplestack\func.c @ 6]
0012ff78 00401160 SimpleStack!main+0x8 [c:\wdpf\simplestack\simplestack.c @ 6]
0012ffc0 7c816d4f SimpleStack!_tmainCRTStartup+0xfb
[f:\dd\vctools\crt_bld\self_x86\crt\src\crt0.c @ 266]
0012fff0 00000000 kernel32!BaseProcessStart+0x23
```

## 第 x86.10 章：帧指针和局部变量

### 堆栈用法

除了存储 CALL 指令的返回地址外，堆栈还用于向函数传递参数和存储局部变量。当我们希望在某些计算或跨函数调用期间保留寄存器中的值时，堆栈也用于保存和恢复寄存器中保存的值。例如，假设我们想要进行乘法运算，但同时寄存器 EAX 和 EDX 中还有其他有价值的数据。乘法结果将覆盖 EAX 和 EDX 的值，为了避免这种情况，我们暂时将它们的值放入堆栈：

```
mov eax, 10
mov edx, 20
...
...
... ; now we want to preserve EAX and EDX
push eax
push edx
imul edx
mov dword ptr [result], eax
pop edx ; pop in reverse order
pop eax ; stack is LIFO
```

### 寄存器回顾

到目前为止，我们已遇到以下通用寄存器：

- EAX（其特定用途包括包含函数返回值和乘法结果的低位部分）
- EBX
- ECX（其特定用途之一是循环计数器）
- EDX（其特定用途之一是包含乘法结果的高位部分，如果结果超过最大 32 位值）
- EIP（指令指针，指向下一条要执行的指令）
- ESP（堆栈指针，指向栈顶）

现在我们来看 32 位平台上的下一个重要寄存器，称为基址指针寄存器，有时也称为堆栈帧指针寄存器：

### EBP

### 寻址数组元素

我们也可以将堆栈内存视为内存单元数组，并且 EBP 寄存器通常用以如图 x86.10.1 所示的方式寻址堆栈内存元素，其中它滑入称为堆栈帧的堆栈内存帧中。

| | | 元素地址 | 元素值 |
|---|---|---|---|
| 0 | 0x10001000 | EBP-10 | [EBP-10] |
| 0 | 0x10001004 | EBP-C | [EBP-C] |
| 0 | 0x10001008 | EBP-8 | [EBP-8] |
| 0 | 0x1000100C | EBP-4 | [EBP-4] |
| 0 | 0x10001010 | EBP | [EBP] |
| 0 | 0x10001014 | EBP+4 | [EBP+4] |
| 0 | 0x10001018 | EBP+8 | [EBP+8] |
| 0 | 0x1000101C | EBP+C | [EBP+C] |

图 x86.10.1

### 堆栈结构（无函数参数）

假设调用以下函数：

```
void func()
{
    int var1, var2;
    // Body Code
    // ...
}
```

在执行函数体代码之前，将设置以下指针：

- [EBP] 包含之前的 EBP
- [EBP-4] 包含局部变量 var1（DWORD）
- [EBP-8] 包含局部变量 var2（DWORD）

如图 x86.10.2 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_138_0.png)

图 x86.10.2

