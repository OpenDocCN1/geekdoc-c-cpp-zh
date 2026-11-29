

## 5.1 识别函数参数
## 5.2 自动化参数识别

识别参数的过程通常依赖于查找 `push` 指令，以确定在函数调用中推送实参的位置。以下列表展示了当参数被推入栈时，IDA 的反汇编输出：

```asm
.text:08048894          push    0               ; protocol
.text:08048896          push    1               ; type
.text:08048898          push    2               ; domain
.text:0804889A          call    _socket
```

请注意 IDA 在右侧边距添加的注释。只有当 IDA 识别出参数正在被推送，并且 IDA 知道被调用函数的签名时，才能进行这样的注释。当使用 `mov` 指令将参数放入栈中时，生成的反汇编信息较少，如下所示：

```asm
.text:080487AD          mov     [esp+8], 0
.text:080487B5          mov     [esp+4], 1
.text:080487BD          mov     [esp], 2
.text:080487C4          call    _socket
```

在这种情况下，IDA 未能识别出调用前的三条 `mov` 指令用于设置函数调用的参数。因此，在反汇编中我们得到的 IDA 自动注释辅助信息较少。

在这里，脚本可能能够恢复我们在反汇编中习惯看到的某些信息。列表 15-6 是自动识别设置函数调用参数的指令的初步尝试：

```c
#include <idc.idc>

static main() {
    auto addr, op, end, idx;
    auto func_flags, type, val, search;
    search = SEARCH_DOWN | SEARCH_NEXT;
    addr = GetFunctionAttr(ScreenEA(), FUNCATTR_START);
    func_flags = GetFunctionFlags(addr);
    if (func_flags & FUNC_FRAME) { // Is this an ebp-based frame?
        end = GetFunctionAttr(addr, FUNCATTR_END);
        for ( ; addr < end && addr != BADADDR; addr = FindCode(addr, search) ) {
            type = GetOpType(addr, 0);
            if (type == 3) { // Is this a register indirect operand?
                if (GetOperandValue(addr, 0) == 4) { // Is the register esp?
                    MakeComm(addr, "arg_0"); //[esp] equates to arg_0
                }
            } else if (type == 4) { // Is this a register + displacement operand?
                idx = strstr(GetQoddr(Addr, 0), "[esp"); // Is the register esp?
                if (idx != -1) {
                    val = GetOperandValue(Addr, 0); // get the displacement
                    MakeComm(Addr, form("arg_%d", val)); // add a comment
                }
            }
        }
    }
}
```

> **列表 15-6：自动化参数识别**

该脚本仅适用于基于 EBP 的栈帧，并依赖于这样一个事实：当在函数调用之前将参数移动到栈中时，GCC 生成的内存引用是相对于 esp 的。该脚本遍历函数中的所有指令；对于每条使用 esp 作为基址寄存器写入内存位置的指令，脚本确定其在栈中的深度，并添加注释以指示正在移动哪个参数。`GetFunctionFlags` 函数提供了访问与函数相关的各种标志的方法，例如函数是否使用基于 EBP 的栈帧。运行列表 15-6 中的脚本将产生如下的注释反汇编：

```asm
.text:080487AD          mov     [esp+8], 0      ; arg_8
.text:080487B5          mov     [esp+4], 1      ; arg_4
.text:080487BD          mov     [esp], 2        ; arg_0
.text:080487C4          call    _socket
```

这些注释的信息量并不大。然而，我们现在可以一目了然地看出三条 `mov` 指令用于将参数放入栈中，这是朝着正确方向迈出的一步。通过进一步扩展脚本并探索 IDC 的一些功能，我们可以编写出一个脚本，提供几乎与 IDA 在正确识别参数时相同的信息量。最终产品的输出如下所示：

```asm
.text:080487AD          mov     [esp+8], 0      ; int protocol
.text:080487B5          mov     [esp+4], 1      ; int type
.text:080487BD          mov     [esp], 2        ; int domain
.text:080487C4          call    _socket
```

列表 15-6 中脚本的扩展版本，能够将函数签名中的数据整合到注释中，可在本书的网站上获取。[^8]

## 模拟汇编语言行为

您可能需要编写一个脚本来模拟正在分析的程序的行为，原因有很多。例如，您研究的程序可能是自修改的（许多恶意软件程序就是这样），或者程序可能包含一些编码数据，这些数据在运行时被需要时会被解码。如果不运行程序并从运行进程的内存中提取修改后的数据，您如何理解程序的行为？答案可能在于 IDC 脚本。如果解码过程不是特别复杂，您可能能够快速编写一个执行与程序运行时相同操作的 IDC 脚本。通过这种方式使用脚本解码数据，消除了在您不知道程序做什么或没有访问可以运行该程序的平台的平台时运行程序的必要性。后一种情况的一个例子可能是您正在使用 Windows 版本的 IDA 检查一个 MIPS 二进制文件。如果没有 MIPS 硬件，您将无法执行 MIPS 二进制文件并观察其可能执行的任何数据解码。但是，您可以编写一个 IDC 脚本，模拟二进制文件的行为，并在 IDA 数据库中进行必要的更改，而无需 MIPS 执行环境。

以下 x86 代码是从 DEFCON[^9] 夺旗赛二进制文件中提取的。[^10]

```assembly
.text:08049EDE                 mov     [ebp+var_4], 0
.text:08049EE5 loc_8049EE5:
.text:08049EE5                 cmp     [ebp+var_4], 3Ch
.text:08049EEC                 ja      short locret_8049F00
.text:08049EEE                 mov     edx, [ebp+var_4]
.text:08049EF1                 add     edx, 804B880h
.text:08049EF7                 mov     eax, [ebp+var_4]
.text:08049EFA                 add     eax, 804B880h
.text:08049EFF                 mov     al, [eax]
.text:08049F01                 xor     eax, 4Bh
.text:08049F04                 mov     [edx], al
.text:08049F06                 lea     eax, [ebp+var_4]
.text:08049F09                 inc     dword ptr [eax]
.text:08049F0B                 jmp     short loc_8049EE5
```

这段代码解码嵌入在程序二进制文件中的私钥。使用列表 15-7 中显示的 IDC 脚本，我们可以在不运行程序的情况下提取私钥：

```c
auto var_4, edx, eax, al;
var_4 = 0;
while (var_4 <= 0x3C) {
    edx = var_4;
    edx = ebx + 0x804B880;
    eax = var_4;
    eax = eax + 0x804B880;
    al = Byte(eax);
    al = al ^ 0x4B;
    PatchByte(eax, al);
    var_4++;
}
```

> **列表 15-7：使用 IDC 模拟汇编语言**

列表 15-7 是前面根据以下相当机械的规则生成的汇编语言序列的非常直译的版本：

-   对于汇编代码中使用的每个栈变量和寄存器，声明一个 IDC 变量。
-   对于每条汇编语句，编写一个模仿其行为（mimic its behavior）的 IDC 语句。
-   通过读取和写入 IDC 脚本中声明的对应变量，来模拟对栈变量的读取和写入。
-   从非栈位置读取数据使用 `Byte`、`Word` 或 `Dword` 函数完成，具体取决于读取的数据量（1、2 或 4 字节）。
-   向非栈位置写入数据使用 `PatchByte`、`PatchWord` 或 `PatchDword` 函数完成，具体取决于写入的数据量。
-   通常，如果代码似乎包含一个终止条件不那么直观的循环，最好从无限循环（如 `while (1) {}`）开始，然后在遇到导致循环终止的语句时插入 `break` 语句。
-   当汇编代码调用函数时，事情变得复杂起来。为了正确模拟汇编代码的行为，您必须找到一种方法来模仿被调用函数的行为，包括提供一个在模拟代码上下文中合理的返回值。仅凭这一事实，可能就阻止了使用 IDC 作为模拟汇编语言序列行为的工具。

开发像前面那样的脚本时，需要理解的重要一点是，完全理解您正在模拟的代码在全局范围内的行为并不是绝对必要的。通常，一次理解一两条指令并为这些指令生成正确的 IDC 翻译就足够了。如果每条指令都被正确翻译成 IDC，那么整个脚本就应该能够正确模拟原始汇编代码的完整功能。我们可以将对该汇编语言算法的进一步研究推迟到 IDC 脚本完成之后，那时我们可以使用 IDC 脚本来增强我们的理解。

[^8]: 请参考本书的网站获取扩展脚本。
[^9]: 参见 http://www.defcon.org/.
[^10]: 由 Kenshoto（DEFCON 15 CTF 的组织者）提供。夺旗赛（Capture the Flag）是在 DEFCON 上举办的年度黑客竞赛。

