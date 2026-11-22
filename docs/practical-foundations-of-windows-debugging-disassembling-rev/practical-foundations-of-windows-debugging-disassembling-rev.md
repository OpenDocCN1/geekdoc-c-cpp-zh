# Windows 调试、反汇编与逆向实用基础培训课程


























## 在 WinDbg 中探索栈 132

## Chapter x86.10: 帧指针和局部变量 136
### 栈用法 136
### 寄存器回顾 137
### 数组元素寻址 138
### 栈结构（无函数参数）139
### 原始栈（无局部变量和函数参数）140
### 函数序言 141
### 函数尾声 142
### "局部变量" 项目 143
### 优化可执行文件的反汇编（发布配置）148
### 高级主题：FPO 149

## Chapter x86.11: 函数参数 151
### "FunctionParameters" 项目 151
### 栈结构 152
### 带 FPO 的栈结构 154
### 函数序言和尾声 156
### 带注释的项目反汇编代码 157
### 启用 FPO 的发布版本 162
### Cdecl 调用约定 163
### 参数不匹配问题 164

## Chapter x86.12: 更多指令 165
### CPU 标志寄存器 165
### 填充内存的最快方式 166
### 测试 0 168
### TEST - 逻辑比较 169

### CMP – 比较两个操作数 170
### TEST 或 CMP？ 171
### 条件跳转 172
### 寄存器结构 173
### 函数返回值 174
### 使用字节寄存器 175

## Chapter x86.13: 函数指针参数 176
### "FunctionPointerParameters" 项目 176
### 带注释的反汇编 177
### 局部变量的动态寻址 180

## Chapter x86.14: 代码反汇编模式总结 182
### 函数序言 / 尾声 182
### 参数传递 183
### LEA（加载有效地址） 184
### 访问参数和局部变量 185

## Chapter x64.1: 内存、寄存器和简单算术 187
### 理想化计算机中的内存和寄存器 187
### Intel 64 位 PC 中的内存和寄存器 188
### "算术" 项目：内存布局和寄存器 189
### "算术" 项目：计算机程序 190
### "算术" 项目：将数字分配给内存位置 191
### 将数字分配给寄存器 193
### "算术" 项目：将数字添加到内存单元 194
### 内存和寄存器中数字的递增/递减 197
### 数字乘法 200

## Chapter x64.2: 调试和发布二进制文件 202
### "算术" 项目：C/C++ 程序 202
### 下载和配置 WinDbg 调试器 203
### WinDbg 反汇编输出 – 调试可执行文件 205
### WinDbg 反汇编输出 – 发布可执行文件 216

## Chapter x64.3: 数字表示法 217
### 数字及其表示 217
### 十进制表示（基十）218
### 三进制表示（基三）219
### 二进制表示（基二）220
### 十六进制表示（基十六）221
### 为什么使用十六进制？ 222

## Chapter x64.4: 指针 224
### 定义 224
### "指针" 项目：内存布局和寄存器 225
### "指针" 项目：计算 226
### 使用指针将数字分配给内存单元 227
### 使用指针添加数字 234
### 使用指针乘以数字 238

## Chapter x64.5: 字节、字和双字 242
### 使用十六进制数 242
### 字节粒度 243
### 位粒度 244
### 内存布局 246

## Chapter x64.6: 指向内存的指针 248
### 指针回顾 248
### 寻址类型 249
### 寄存器回顾 255
### NULL 指针 256
### 无效指针 257
### 作为指针的变量 258
### 指针初始化 259
### 注意：已初始化和未初始化数据 260
### 更多伪记法 261
### "MemoryPointers" 项目：内存布局 262

## Chapter x64.7: 逻辑指令和 EIP 271
### 指令格式 271
### 逻辑移位指令 272
### 逻辑运算 273
### 清零内存或寄存器 274
### 指令指针 275
### 注意：代码节 277

## Chapter x64.8: 使用指针重建程序 279
### 反汇编输出示例：无优化 279
### 重建 C/C++ 代码：第 1 部分 282
### 重建 C/C++ 代码：第 2 部分 284
### 重建 C/C++ 代码：第 3 部分 285
### 重建 C/C++ 代码：C/C++ 程序 286
### 反汇编输出示例：优化后的程序 287

## Chapter x64.9: 内存和栈 288
### 栈：定义 288
### 内存中的栈实现 289
### 需要记住的事项 291





- PUSH 指令 ....................................................................292
- POP 指令 ......................................................................293
- 寄存器回顾 ........................................................................294
- 应用程序内存简化....................................................295
- 栈溢出..........................................................................296
- 跳转......................................................................................298
- 调用........................................................................................300
- 调用栈..................................................................................302
- 在 WinDbg 中探索栈..........................................................304
- 第 x64.10 章：局部变量....................................................308
- 栈用法 ................................................................................308
- 数组元素寻址 ...........................................................309
- 栈结构（无函数参数）....................................................310
- 函数序言............................................................................311
- 函数尾声............................................................................312
- "局部变量"项目...............................................................313
- 优化可执行文件的反汇编（发布配置）.......................................319
- 第 x64.11 章：函数参数..............................................320
- "FunctionParameters" 项目.........................................................320
- 栈结构............................................................................321
- 函数序言和尾声...........................................................323
- 带注释的项目反汇编代码....................................325
- 参数不匹配问题.........................................................329
- 第 x64.12 章：更多指令 .................................................330
- CPU 标志寄存器 ........................................................................330
- 填充内存的最快方法.....................................................331
- 测试 0....................................................................333
- TEST - 逻辑比较............................................................334
- CMP - 比较两个操作数........................................................335
- TEST 还是 CMP？..........................................................................336
- 条件跳转.....................................................................337
- 寄存器结构..........................................................338
- 函数返回值 ..................................................................339
- 使用字节寄存器....................................................................340
- 第 x64.13 章：函数指针参数...........................................341
- "FunctionPointerParameters" 项目.....................................................341
- 带注释的反汇编.....................................................................342
- 第 x64.14 章：代码反汇编模式总结 ...............................345
- 函数序言 / 尾声..................................................................345
- 参数和局部变量..........................................................347
- LEA（加载有效地址）...........................................................349
- 访问参数和局部变量 ...............................................350

## Preface to the New Edition

本培训课程是两本之前图书“Windows 调试：实用基础”（ISBN：978-1906717100 和 978-1906717674）以及“x64 Windows 调试：实用基础”（ISBN：978-1906717568 和 978-1906717926）的合并与重新排版版本。新格式使在 x86 和 x64 版本之间切换和比较变得容易。本书还采用了与 Software Diagnostics Services 其他培训课程类似的更大版式，改进了标点和代码高亮，包含最新 WinDbg 10 的输出和屏幕截图，并始终对 32 位示例使用 WinDbg (X86)，对 64 位示例使用 WinDbg (X64)。

本书包含两套独立的章节及相应插图，分别命名为第 x86.NN 章和第 x64.NN 章。由于 x64 和 x86 平台具有共同特性，内容存在一定重复。两套章节均可独立阅读。我们包含 x86 章节是因为许多 Windows 应用程序仍为 32 位，并在 x64 Windows 系统中以 32 位兼容模式运行。

本入门培训课程可作为 Software Diagnostics Services 提供的更高级课程“加速反汇编、重构与逆向”（ISBN：978-1908043672）的补充。

如果您遇到任何错误，请使用此表格与我们联系：

http://www.patterndiagnostics.com/contact

Facebook 页面：

http://www.facebook.com/SoftwareDiagnosticsServices

## Combined Preface from Previous Editions

本书部分源自我近 12 年前开发的原始讲座，用于培训支持和升级工程师进行 Windows 应用程序、服务和系统内存转储的调试和崩溃转储分析。当时，在思考要提供什么材料时，我意识到，要在 !analyze -v 和 lmv WinDbg 命令之外分析堆栈跟踪，需要扎实掌握指针等基础知识。因此，本书不是关于错误或调试技术，而是关于每个人开始使用 WinDbg 进行实验、从实践经验中学习并阅读其他高级调试书籍所需的背景知识。这套知识体系是本书作者在 12 年前开始使用 WinDbg 进行内存转储分析时所拥有的知识，这促成了排名第一的调试畅销书：多卷本《内存转储分析文选》。现在回顾起来，我认为这些实用基础知识对初学者来说，和 12 年前一样相关且有必要掌握，因为在这些年里，操作系统内部机制、汇编语言和编译器架构并未发生变化。

在编写本书 x86 版本时，我意识到需要更多实用示例，因此使用 Visual C++ Express Edition 重新编译了每个示例，并提供了 WinDbg 使用的详细步骤。我还重新制作了几乎每幅插图，以使其更适合图书格式并呈现更佳效果。

AMD64 和 Intel EM64T 架构以及 x64 Windows 的出现要求工程师学习 x64 架构和汇编语言的新特性。更重要的是，他们还需要忘记逆向工程文献中流传了数十年的旧编译代码模式，并适应新模式。几乎每幅插图都重新制作以反映 x64 架构，几乎每个示例都提供了 x64 WinDbg 使用的详细步骤。

本书适用于：

- 软件技术支持和升级工程师
- 来自托管代码或 Java 背景的软件工程师
- 软件测试人员
- 来自非 Wintel 环境的工程师
- 没有汇编语言背景的 Windows C/C++ 软件工程师
- 没有汇编语言背景的安全研究人员
- 学习 Windows 软件逆向工程技术的初学者

本书还可作为相关本科层次课程的 Intel 汇编语言和 Windows 调试补充教材。





## 关于作者

![](img/05e7aa1d2978b09bed405ae37ede5062_18_0.png)

Dmitry Vostokov 是一位国际公认的专家、演讲者、教育家、科学家和作家。他是面向模式的软件诊断、取证和预测学科以及软件诊断研究所（DA+TA：DumpAnalysis.org + TraceAnalysis.org）的创始人。Vostokov 还撰写了 30 多本关于软件诊断、取证和问题解决、内存转储分析、调试、软件跟踪和日志分析、逆向工程以及恶意软件分析的书籍。他在软件架构、设计、开发和维护方面拥有 20 多年的经验，涉及多个行业，包括领导、技术和人员管理职务。Dmitry 还创立了 DiaThings、Logtellect、OpenTask (OpenTask.com)、软件诊断服务（原内存转储分析服务）PatternDiagnostics.com 和软件预测。

迭代和增量出版 (OpenTask.com)、软件诊断服务（原内存转储分析服务）PatternDiagnostics.com 和软件预测。在业余时间，他在 Debugging.TV 上介绍各种主题，并探索他开创的软件叙事学（Software Narratology，一种应用软件故事的科学），及其作为事物叙事学（Narratology of Things）和事物诊断（Diagnostics of Things，DoT）的进一步发展。他目前的研究兴趣是理论软件诊断及其数学基础。

## Chapter x86.1：内存、寄存器和简单算术

### 理想化计算机中的内存和寄存器

计算机内存由一系列内存单元组成，每个单元都有一个唯一的地址（位置）。每个单元包含一个“数字”。我们将这些“数字”称为地址（位置）处的内容。内存访问比算术指令慢，为了改善这一点，有所谓的寄存器来加速需要内存存储临时结果的复杂操作。我们也可以将它们视为独立的内存单元。寄存器的名称就是其地址。

| 地址（位置） | 值 | 寄存器 | 值 |
| :--- | :--- | :--- | :--- |
| 100 | 0 | 寄存器 1 | 0 |
| 101 | 0 | | |
| 102 | 1 | 寄存器 2 | 10 |
| 104 | 1 | | |
| 105 | 2 | | |
| 106 | 0 | | |

图 x86.1.1

### Intel 32 位 PC 中的内存和寄存器

此处，包含整数值的内存位置的地址通常相差 4，我们还显示了名为 EAX 和 EDX 的 2 个寄存器。

| 地址（位置） | 值 | 寄存器 |
|---|---|---|
| 100 | 0 | EAX: 0 |
| 104 | 0 | |
| 108 | 1 | EDX: 10 |
| 112 | 1 | |
| 116 | 2 | |
| 120 | 0 | |

图 x86.1.2

由于内存单元包含“数字”，我们从简单的算术开始，要求 PC 计算两个数字的和，以查看内存和寄存器如何更改其值。我们将我们的项目称为“算术”。

### “算术”项目：内存布局和寄存器

对于我们的项目，我们有两个名为“a”和“b”的内存地址（位置）。我们可以将“a”和“b”视为各自地址（位置）的名称。现在我们引入一种特殊的表示法，其中 [a] 表示内存地址（位置）“a”处的内容。如果我们使用 C 或 C++ 语言编写项目，则将内存位置“a”和“b”声明和定义为：

```
static int a, b;
```

默认情况下，加载程序时，静态内存位置会填充为零，我们可以在加载程序后描绘初始内存布局，如图 x86.1.3 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_22_0.png)

### “算术”项目：计算机程序

我们可以将计算机程序视为操作内存单元和寄存器内容的一系列指令。例如，加法操作：将内存单元 №12 的内容加到内存单元 №14 的内容。在我们的伪代码中，我们可以写：

```
[14] := [14] + [12]
```

我们的第一个伪代码程序显示在表格左侧：

| [a] := 1 | 此处放置与伪代码对应的汇编指令。 |
|---|---|
| [b] := 1 | |
| [b] := [b] + [a] ; [b] = 2 | |
| [b] := [b] * 2 ; [b] = 4 | |

':=' 表示赋值，即用新值替换内存位置（地址）的内容。',' 是注释符号，行的其余部分是注释。'=' 显示内存位置（地址）处的当前值。

提醒一下，用高级编程语言编写的代码由编译器翻译为机器语言。但是，如果其数字代码以称为汇编语言的助记符系统表示，机器语言也可以是可读的。例如，INC [a]，将内存位置 a 中存储的内容加一。

### “算术”项目：将数字分配给内存位置

提醒一下，“a”表示内存单元的位置（地址），也是位置（地址）00428504 的名称（参见图 x86.1.3）。[a] 表示存储在地址“a”处的内容（数字）。

如果我们使用 C 或 C++ 语言，“a”称为“变量 a”，我们将赋值写为：

```
a = 1;
```

在 Intel 汇编语言中，我们写：

```
mov [a], 1
```

在 WinDbg 反汇编输出中，我们看到以下代码，其中变量“a”前面加有“!”，以及可执行文件（模块）的名称，即 ArithmeticProject.exe：

```
mov dword ptr [ArithmeticProject!a (00428504)], 1
```

我们在右列显示了伪代码到汇编语言的翻译：

| | |
|---|---|
| `[a] := 1` | `mov [a], 1` |
| `[b] := 1` | `mov [b], 1` |
| `[b] := [b] + [a] ; [b] = 2` | |
| `[b] := [b] * 2 ; [b] = 4` | |

执行前两条汇编语言指令后，我们得到如图 x86.1.4 所示的内存布局。

| | 值 |
|---|---|
| | 0 |
| 位置: b (地址 00428500) | 1 |
| 位置: a (地址 00428504) | 1 |
| 地址（位置）: 00428508 | 0 |
| | 0 |
| | 0 |

| 寄存器 | 值 |
|---|---|
| EAX | 0 |
| EDX | 0 |

图 x86.1.4

### 将数字分配给寄存器

这与内存赋值类似。我们可以用伪代码写：

```
register := 1 or register := [a]
```

请注意，引用寄存器内容时不使用括号。后一条指令意味着将位置（地址）“a”处的数字分配（复制）到寄存器。

在汇编语言中，我们写：

```
mov eax, 1
mov eax, [a]
```

在 WinDbg 反汇编输出中，我们看到以下代码：

```
mov eax, [ArithmeticProject!a (00428504)]
```

### “算术”项目：将数字添加到内存单元

现在让我们更详细地查看以下伪代码语句：

```
[b] := [b] + [a]
```

提醒一下，“a”和“b”分别表示位置（地址）00428504 和 00428500 的名称（参见图 x86.1.4）。[a] 和 [b] 分别表示地址“a”和“b”处的内容，即存储在那里的一些数字。

在 C 或 C++ 语言中，我们写以下语句：

```
b = b + a; // or
b += a;
```

在汇编语言中，我们使用 ADD 指令。由于 Intel x86 架构的限制，我们不能在一步（一条指令）中同时使用两个内存地址，例如 **add [b], [a]**。我们只能使用 **add [b], register** 来将存储在 **register** 中的值添加到内存单元 **b** 的内容。请回顾，这里寄存器本身就像一个临时内存单元：

```
register := [a]
[b] := [b] + register
```

在汇编语言中，我们写：

```
mov eax, [a]
add [b], eax
```

在 WinDbg 反汇编输出中，我们看到以下代码：

```
mov eax,[ArithmeticProject!a (00428504)]
add [ArithmeticProject!b (00428500)],eax
```

现在我们可以将伪代码翻译成汇编语言：

| [a] := 1 | mov [a], 1 |
| --- | --- |
| [b] := 1 | mov [b], 1 |
| [b] := [b] + [a] ; [b] = 2 | mov eax, [a] |
| ; eax = 1 | add [b], eax |
| [b] := [b] * 2 ; [b] = 4 | |

执行 ADD 指令后，我们得到如图 x86.1.5 所示的内存布局。

![](img/05e7aa1d2978b09bed405ae37ede5062_28_0.png)

图 x86.1.5





### 内存和寄存器中数字的递增/递减

在伪代码中，这看起来很简单，意思是递增（递减）存储在位置（地址）"a"处的数字：

```
[a] := [a] + 1
[a] := [a] - 1
```

在 C 或 C++ 语言中，我们可以用三种可能的方式写出这一点：

```
a = a + 1; // or
++a; // or
a++;
b = b - 1; // or
--b; // or
b--;
```

在汇编语言中，我们使用 INC 和 DEC 指令并写出：

```
inc [a]
inc eax
dec [a]
dec eax
```

在 WinDbg 反汇编输出中，我们看到相同的指令：

```
inc eax
```

现在我们将这个额外的递增添加到我们的伪代码及其汇编语言翻译中（这对于后面解释的后续乘法是必需的）：

| [a] := 1 | mov [a], 1 |
| --- | --- |
| [b] := 1 | mov [b], 1 |
| [b] := [b] + [a] ; [b] = 2 | mov eax, [a] |
| ; eax = 1 | add [b], eax |
| eax := eax + 1 ; eax = 2 | inc eax |
| [b] := [b] * 2 ; [b] = 4 | |

在执行 INC 指令后，我们得到如图 x86.1.6 所示的内存布局。

| | | |
|---|---|---|
| | 0 | 寄存器 EAX |
| 位置: b (地址 00428500) | 2 | 2 |
| 位置: a (地址 00428504) | 1 | 寄存器 EDX |
| 地址 (位置): 00428508 | 0 | 0 |
| | 0 | |
| | 0 | |

图 x86.1.6

### 数字乘法

在伪代码中，我们写：

```
[b] := [b] * 2
```

这意味着我们将位置（地址）"b" 处的数字乘以 2。

在 C 或 C++ 语言中，我们可以用两种方式写出这一点：

```
b = b * 2; // or
b *= 2;
```

在汇编语言中，我们使用 IMUL（整数乘法）指令并写出：

```
imul [b]
mov [b], eax
```

整个序列意味着 [b] := [b] * eax，因此我们必须将 2 放入 eax（参见上一节）。幸运的是，我们已经在 eax 寄存器中有了 2。乘法结果放入寄存器 eax 和 edx（关于为什么需要第二个寄存器，参见下一节）。

在 WinDbg 反汇编输出中，我们看到以下代码：

```
imul dword ptr [ArithmeticProject!b (00428500)]
mov [ArithmeticProject!b (00428500)],eax
```

现在我们将两条额外的汇编指令添加到我们的伪代码汇编语言翻译中：

| [a] := 1 | mov [a], 1 |
|---|---|
| [b] := 1 | mov [b], 1 |
| [b] := [b] + [a] ; [b] = 2 | mov eax, [a] |
| ; eax = 1 | add [b], eax |
| eax := eax + 1 ; eax = 2 | inc eax |
| [b] := [b] * 2 ; eax = 4 | imul [b] |
| ; [b] = 4 | mov [b], eax |

在执行 imul 和 mov 指令后，我们得到如图 x86.1.7 所示的内存布局。

![](img/05e7aa1d2978b09bed405ae37ede5062_32_0.png)

图 x86.1.7

### 乘法与寄存器

为什么我们需要两个寄存器来存储乘法结果？这是因为 x86 PC 上的每个寄存器或整数内存单元可以容纳 -2147483648 到 2147483647 之间的数字。如果我们将 2 乘以 2，结果可以放入一个寄存器 eax。但是，如果我们将 2147483647 乘以 2147483647，我们得到 4611686014132420609。结果太大，无法放入一个寄存器或内存单元。

我们可以将 EDX:EAX 对视为两个连接在一起的内存单元，用于保存大的乘法结果。

## 第 x86.2 章：调试和发布二进制文件

### "Arithmetic" 项目：C/C++ 程序

让我们用 C++ 重写我们的 "Arithmetic" 程序。相应的汇编语言指令放在注释中：

```
int a, b;
int main(int argc, char* argv[])
{
    a = 1;        // mov [a], 1
    b = 1;        // mov [b], 1
    b = b + a;    // mov eax, [a]
                  // add [b], eax
    ++a;          // inc eax
                  // mov [a], eax
    b = a * b;    // imul [b]
                  // mov [b], eax
    // results: [a] = 2 and [b] = 4
    return 0;
}
```

如果我们以调试模式编译和链接程序，我们将得到一个可以在 WinDbg 中加载并检查汇编代码的二进制可执行模块。

### 下载和配置 WinDbg 调试器

来自 Windows 调试工具的 WinDbg 可以从 Microsoft 网站下载，或者我们可以使用 windbg.org 指向 Microsoft 下载链接，如图 x86.2.1 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_35_0.png)

图 x86.2.1

对于 x86 章节，我们需要使用 WinDbg (X86) 来调试 32 位应用程序。下载并安装 Windows 调试工具后，我们启动 WinDbg (X86)，如图 x86.2.2 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_36_0.png)

图 x86.2.2

### WinDbg 反汇编输出 – 调试可执行文件

调试可执行文件可以从以下位置下载：http://patterndiagnostics.com/Training/PFWDD/x86/Chapter2/ArithmeticProjectC.zip

它位于 ArithmeticProjectC\Debug 子文件夹下。首先我们以管理员身份运行 WinDbg，然后加载 ArithmeticProjectC.exe（菜单 文件\打开可执行文件...），如图 x86.2.3 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_37_0.png)

图 x86.2.3

我们在底部看到一个命令行窗口，可以在其中输入 WinDbg 命令。我们输入的第一个命令是指定下载文件夹，用于存放解释操作系统二进制数据所需的符号文件，如图 x86.2.4 所示。这些文件将在需要时按需从 Microsoft 互联网符号服务器下载。该命令也在 windbg.org 页面上显示，如图 x86.2.1 所示。之后，如果需要，我们还需要执行命令 .reload 从符号服务器重新加载符号。

![](img/05e7aa1d2978b09bed405ae37ede5062_38_0.png)

图 x86.2.4

我们还需要项目的符号文件来解释我们自己的可执行文件中的二进制数据。幸运的是，带有 .PDB 文件扩展名的符号文件位于 .EXE 所在的同一文件夹中，我们不需要在这里指定其路径。

接下来，我们在 main C++ 函数处设置断点，如图 x86.2.5 所示，以允许程序执行在该点停止，并给我们检查内存和寄存器的机会。当符号文件加载到 WinDbg 中时，可以使用像“main”这样的符号名称/函数名称来代替代码的内存位置。这是符号文件的一个有用方面：我们可以引用函数名称，而不是识别函数代码在内存中的位置。由于 ArithmeticProjectC 可执行模块尚未加载，我们以模块/函数格式指定完全限定名称 (ArithmeticProjectC!main)：

![](img/05e7aa1d2978b09bed405ae37ede5062_39_0.png)

图 x86.2.5

然后我们启动程序执行（让它运行），如图 x86.2.6 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_40_0.png)

图 x86.2.6

程序随后在先前设置的断点处停止，如图 x86.2.7 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_41_0.png)

图 x86.2.7

现在我们反汇编 main 函数，如图 x86.2.8 和 2.9 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_42_0.png)

图 x86.2.8

![](img/05e7aa1d2978b09bed405ae37ede5062_43_0.png)

图 x86.2.9

中间列显示我们不感兴趣的二进制代码，我们选择将来不包含它，如图 x86.2.10 所示。

```
Command
0:000> bp ArithmeticProjectC!main
*** WARNING: Unable to verify checksum for ArithmeticProjectC.exe
*** ERROR: Module load completed but symbols could not be loaded for ArithmeticProjectC.exe
Breakpoint 0 hit
eax=00000000 ebx=00000000 ecx=00251e78 edx=00000000 esi=00000000 edi=00000000
eip=0042d660 esp=0018f220 ebp=0018f180 iopl=0 nv up ei pl zr na pe nc
cs=0023 ss=002b ds=002b es=002b fs=0053 gs=002b efl=00000246
ArithmeticProjectC!main:
0:000> uf main
ArithmeticProjectC!main:
c:\laptop\work\programming\training\arithmeticproject\arithme
  4 0042d660 55             push    ebp
  4 0042d661 8bec           mov     ebp,esp
  4 0042d663 83e4f8         and     esp,0FFFFFFF8
  4 0042d666 83ec04         sub     esp,4
  4 0042d669 53             push    ebx
  4 0042d66a 56             push    esi
  4 0042d66b 57             push    edi
  4 0042d66c 8bd40fffffff   lea     edi,[ebp-0C0h]
  4 0042d672 b9d0000000     mov     ecx,30h
  4 0042d677 8bcceccccc     mov     eax,0CCCCCCCCh
  4 0042d67c f3ab           rep stos dword ptr es:[edi]
  5 0042d67e c705444640001000 mov     dword ptr [ArithmeticProjectC!_a (00494604)],1
  7 0042d688 c705044540001000 mov     dword ptr [ArithmeticProjectC!_b (00494600)],1
  9 0042d692 a100464000     mov     eax,dword ptr [ArithmeticProjectC!_a (00494600)]
  9 0042d697 890424         mov     dword ptr [esp],eax
 11 0042d69a e804464900     call    ArithmeticProjectC!_main (00494604)
 11 0042d69f a300464000     mov     dword ptr [ArithmeticProjectC!_a (00494604)],eax
 11 0042d6a4 a100464000     mov     eax,dword ptr [ArithmeticProjectC!_a (00494604)]
 12 0042d6a9 83c404         add     esp,4
 13 0042d6ac a344464000     mov     dword ptr [ArithmeticProjectC!_b (00494604)],eax
 13 0042d6b1 8b0504464000   mov     eax,dword ptr [ArithmeticProjectC!_b (00494600)]
 13 0042d6b7 3004464900     imul    dword ptr [ArithmeticProjectC!_b (00494600)]
 13 0042d6bd a344464000     mov     dword ptr [ArithmeticProjectC!_b (00494604)],eax
 15 0042d6c2 5f             pop     edi
 16 0042d6c3 5e             pop     esi
 16 0042d6c4 5b             pop     ebx
 16 0042d6c5 8be5           mov     esp,ebp
 16 0042d6c7 5d             pop     ebp
 16 0042d6c8 c3             ret
0:000> .asm no_code_bytes
```

图 x86.2.10





我们重复反汇编命令，如图 x86.2.11 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_45_0.png)

图 x86.2.11

此处重复格式化的反汇编输出部分，该部分对应我们的 C++ 代码，其中已删除源代码行号且仅保留内存地址的前 8 位数字，例如，0042d67e 与 00000000`0042d67e 相同：

```
0042d67e mov dword ptr [ArithmeticProject!Cla (00494604)],1
0042d688 mov dword ptr [ArithmeticProject!Cla (00494600)],1
0042d692 mov eax,dword ptr [ArithmeticProject!Clb (00494600)]
0042d697 add eax,dword ptr [ArithmeticProject!Cla (00494604)]
0042d69d mov dword ptr [ArithmeticProject!Clb (00494600)],eax
0042d6a2 mov eax,dword ptr [ArithmeticProject!Cla (00494604)]
0042d6a7 add eax,1
0042d6aa mov dword ptr [ArithmeticProject!Cla (00494604)],eax
0042d6af mov eax,dword ptr [ArithmeticProject!Cla (00494604)]
0042d6b4 imul eax,dword ptr [ArithmeticProject!Clb (00494600)]
0042d6bb mov dword ptr [ArithmeticProject!Clb (00494600)],eax
```

我们可以直接将其转换为上一章使用的汇编代码，并在注释中放入相应的伪代码：

```
mov [a], 1 ; [a] := 1
mov [b], 1 ; [b] := 1
mov eax, [b] ; [b] := [b] + [a]
add eax, [a] ;
mov [b], eax ;
add eax, 1 ; [a] := [a] + 1
mov [a], eax ;
mov eax, [a] ; [b] := [b] * [a]
imul eax, [b] ;
mov [b], eax ;
```

### WinDbg 反汇编输出 – 发布版可执行文件

如果我们对位于 ArithmeticProjectC\Release 子文件夹下的可执行文件重复相同的过程，将得到以下输出：

```
ArithmeticProjectC!main:
00401000 mov     dword ptr [ArithmeticProjectC!a (0040acc4)],2
0040100a mov     dword ptr [ArithmeticProjectC!b (0040acc0)],4
```

这对应以下伪代码：

```
mov [a], 2 ; [a] := 2
mov [b], 4 ; [b] := 4
```

此 Release 可执行文件中的所有汇编代码都去哪了？如果我们观察，这段代码似乎直接将最终结果放入 [b]。为什么会这样？答案在于编译器优化。当代码以 Release 模式编译时，Visual C++ 编译器能够直接从简单的 C 源代码计算出最终结果，并仅生成更新相应内存位置所必需的代码。

## 第 x86.3 章：数字表示

### 数字及其表示

想象一位古代牧羊人试图数他的羊。他有一定数量的石头（十二块）：

![](img/05e7aa1d2978b09bed405ae37ede5062_49_0.png)

然而他只能数到三，并将总数分成每组三块的组：

![](img/05e7aa1d2978b09bed405ae37ede5062_49_1.png)

最后一张图是石头数量的一种表示（一种记数法）。我们有一组三组三块石头，外加一组单独的三块石头。如果他能数到十，我们就会看到相同数量石头的不同表示。我们会有一组十块石头和另一组两块石头。

### 十进制表示（基十）

现在让我们看看，如果能数到十，十二块石头在算术记数法中如何表示。我们有一组十个数字加上两个：

```
12_dec = 1 * 10 + 2 or 1 * 10^1 + 2 * 10^0
```

下面是另一个关于一百二十三块石头的练习。我们有 1 组十乘十的石头，另一组 2 组十块石头，以及最后一组 3 块石头：

```
123_dec = 1 * 10*10 + 2 * 10 + 3 or 1 * 10^2 + 2 * 10^1 + 3 * 10^0
```

我们可以用以下求和记号将其形式化：

```
N_dec = a_n * 10^n + a_{n-1} * 10^{n-1} + ... + a_2 * 10^2 + a_1 * 10^1 + a_0 * 10^0  0 <= a_i <= 9
```

使用求和符号，我们有这个公式：

```
N_dec = \sum_{i=0}^{n} a_i * 10^i
```

### 三进制表示（基三）

现在我们回到牧羊人关于十二块石头的例子。我们有 1 组三乘三的石头，1 组三块石头，以及一个空（0）组（如果只有一块石头或有十三块石头而不是十二块，则该组不为空）。我们可以按顺序写下组的数量：110。因此，110 是十二块石头的三进制表示（记数法），它等同于十进制记数的 12：

```
12_dec = 1*3^2 + 1*3^1 + 0*3^0

N_dec = a_n*3^n + a_{n-1}*3^{n-1} + ... + a_2*3^2 + a_1*3^1 + a_0*3^0   a_i = 0 or 1 or 2

N_dec = \sum_{i=0}^{n} a_i * 3^i
```

### 二进制表示（基二）

在只能数到 2 的情况下，十二块石头有更多的组：**1100**。因此，1100 是十进制数 12 的二进制表示（记数法）：

```
12_dec = 1*2^3 + 1*2^2 + 0*2^1 + 0*2^0
```

```
123_dec = 1*2^6 + 1*2^5 + 1*2^4 + 1*2^3 + 0*2^2 + 1*2^1 + 1*2^0 or 1111011_2
```

```
N_dec = a_n*2^n + a_{n-1}*2^{n-1} + ... + a_2*2^2 + a_1*2^1 + a_0*2^0   a_i = 0 or 1
```

```
N_dec = \sum_{i=0}^{n} a_i * 2^i
```

### 十六进制表示（基十六）

如果能数到十六，十二块石头可以放在一组中，但我们需要更多符号：A、B、C、D、E 和 F 分别代表十、十一、十二、十三、十四和十五：

```
12_dec = C in hexadecimal representation (notation)
123_dec = 7B_hex
123_dec = 7*16^1 + 11*16^0

N_dec = \sum_{i=0}^{n} a_i * 16^i
```

### 为什么使用十六进制？

考虑用二进制记数法写的这个数：110001010011_2。它在十进制记数法中的等效值是 3155：

```
3155_dec = 1*2^11 + 1*2^10 + 0*2^9 + 0*2^8 + 0*2^7 + 1*2^6 + 0*2^5 + 1*2^4 + 0*2^3 + 0*2^2 + 1*2^1 + 1*2^0
```

现在我们将二进制数字分成每组四位，并用十进制和十六进制记数法写下来：

```
1100|0101|0011
12_dec 5_dec 3_dec
C_hex 5_hex 3_hex
```

我们看到十六进制记数法更紧凑，因为每四位二进制数字组对应一个十六进制数字。表 x86.3.1 列出了每种四位二进制组合的十六进制等效值。

在 WinDbg 和其他调试器中，内存地址以十六进制记数法显示。

| 二进制 | 十进制 | 十六进制 |
|---|---|---|
| 0000 | 0 | 0 |
| 0001 | 1 | 1 |
| 0010 | 2 | 2 |
| 0011 | 3 | 3 |
| 0100 | 4 | 4 |
| 0101 | 5 | 5 |
| 0110 | 6 | 6 |
| 0111 | 7 | 7 |
| 1000 | 8 | 8 |
| 1001 | 9 | 9 |
| 1010 | 10 | A |
| 1011 | 11 | B |
| 1100 | 12 | C |
| 1101 | 13 | D |
| 1110 | 14 | E |
| 1111 | 15 | F |

表 x86.3.1

## 第 x86.4 章：指针

### 定义

指针的概念是彻底掌握 Windows 调试所必须理解的最重要概念之一。按定义，指针是一个内存单元或处理器寄存器，它包含另一个内存单元的地址，如图 x86.4.1 所示。它和任何内存单元一样，有自己的地址。有时指针被称为间接地址（与直接地址，即内存单元的地址相对）。通过迭代，我们可以定义另一层间接，并引入指向指针的指针，即一个内存单元或处理器寄存器，它包含另一个内存单元的地址，而该内存单元又包含另一个内存单元的地址，以此类推。

![](img/05e7aa1d2978b09bed405ae37ede5062_56_0.png)

图 x86.4.1

### “指针”项目：内存布局和寄存器

在我们的调试项目中，有两个内存地址（位置），“a”和“b”。我们可以将“a”和“b”视为地址（位置）的名称。请记住，记法 [a] 表示内存地址（位置）“a”处的内容。

我们还有寄存器 EAX 和 EBX 作为指向“a”和“b”的指针。这些寄存器分别包含“a”和“b”的地址。记法 [EAX] 表示地址存储在寄存器 EAX 中的内存单元的内容。

在 C 和 C++ 语言中，我们声明并定义指向“a”和“b”的指针如下：

```
int *a, *b;
```

程序执行前我们的项目内存布局如图 x86.4.2 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_57_0.png)

图 x86.4.2。

### “指针”项目：计算

为了从低级汇编语言角度更好地理解指针，我们使用指向内存的指针而不是直接内存地址，执行第 x86.1 章中的旧算术计算：

```
eax := address a
[eax] := 1 ; [a] = 1
ebx := address b
[ebx] := 1 ; [b] = 1
[ebx] := [ebx] + [eax] ; [b] = 2
[ebx] := [ebx] * 2 ; [b] = 4
```





### 使用指针将数字分配给内存单元

首先，以下伪代码指令序列的意思是，我们将 EAX 寄存器的内容解释为内存单元的地址，然后向该内存单元赋值：

```
eax := address a
[eax] := 1
```

在 C 语言中，这被称为“解引用指针”，我们写：

```
int *a; // declaration and definition of a pointer
*a = 1; // get a memory cell (dereference
// a pointer) and assign a value to it
```

在汇编语言中，我们写：

```
lea eax, a ; load the address a into eax
mov [eax], 1 ; use eax as a pointer
```

在 WinDbg 反汇编输出中，我们会看到类似这样的内容：

```
0040101e 8d05434040500 lea eax, [PointersProject!a (00453044)]
00401024 c60001 mov byte ptr [eax],1
```

本章的项目可以从以下网址下载：

http://patterndiagnostics.com/Training/PFWWDR/x86/Chapter4/PointersProject.zip

可执行文件位于 PointersProject\Debug 子文件夹中。我们可以将其加载到 WinDbg 中，并按第 x86.2 章所述反汇编其 main 函数。从现在起，我们将不再看到 WinDbg 窗口的截图，而是看到命令窗口的输出。

首先，我们在 WinDbg 中使用 File\Open Executable... 菜单选项加载 PointersProject.exe，并得到以下输出：

```
Commandline: C:\PF\WDD\x86\Chapter4\PointersProject\Debug\PointersProject.exe
Symbol search path is: *** Invalid ***
**********************************************************************
* Symbol loading may be unreliable without a symbol search path. *
* Use .symfix to have the debugger choose a symbol path. *
* After setting your symbol path, use .reload to refresh symbol locations. *
**********************************************************************
Executable search path is:
ModLoad: 00400000 00456000 PointersProject.exe
ModLoad: 77320000 774a0000 ntdll.dll
ModLoad: 76e10000 76f20000 C:\windows\syswow64\kernel32.dll
ModLoad: 76650000 76697000 C:\windows\syswow64\KERNELBASE.dll
(4d8.cac): Break instruction exception - code 80000003 (first chance)
*** ERROR: Symbol file could not be found. Defaulted to export symbols for ntdll.dll -
eax=00000000 ebx=00000000 ecx=72480000 edx=0008e3c8 esi=ffffffff edi=00000000
eip=773c103b esp=0018fb08 ebp=0018fb34 iopl=0 nv up ei pl zr na pe nc
cs=0023 ss=002b ds=002b es=002b fs=0053 gs=0000 efl=00000246
ntdll!LdrVerifyImageMatchesChecksum+0x96c:
773c103b cc int 3
```

我们注意到符号搜索路径无效，并通过指定一个位置来纠正此问题，用于从 Microsoft 互联网符号服务器放置所需的符号文件：

```
0:000> .symfix c:\ms
```

```
0:000> .reload
```

然后，我们在 main 函数处设置断点，并运行程序，直到 WinDbg 中断：

```
0:000> bp PointersProject!main
```

```
0:000> g
Breakpoint 0 hit
eax=00330668 ebx=7ffd6000 ecx=00000001 edx=00333108 esi=01b841d0 edi=01c8f558
eip=00401000 esp=0012ff70 ebp=0012ffb8 iopl=0 nv up ei pl zr na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000246
PointersProject!main:
00401000 55 push ebp
```

为了可视化清晰度，在反汇编 main 函数之前，我们禁用二进制代码的输出：

```
0:000> .asm no_code_bytes
Assembly options: no_code_bytes

0:000> uf main
PointersProject!main [c:\pointersproject\pointersproject.cpp @ 4]:
 4 00401000 push ebp
 4 00401001 mov ebp,esp
 4 00401003 sub esp,0C0h
 4 00401009 push ebx
 4 0040100a push esi
 4 0040100b push edi
 4 0040100c lea edi,[ebp-0C0h]
 4 00401012 mov ecx,30h
 4 00401017 mov eax,0CCCCCCCCh
 4 0040101c rep stos dword ptr es:[edi]
 7 0040101e lea eax,[PointersProject!a (00453044)]
 8 00401024 mov byte ptr [eax],1
10 00401027 lea ebx,[PointersProject!b (00453040)]
11 0040102d mov byte ptr [ebx],1
13 00401030 mov eax,dword ptr [eax]
14 00401032 add dword ptr [ebx],eax
16 00401034 inc eax
18 00401035 imul byte ptr [ebx]
19 00401037 mov dword ptr [ebx],eax
22 00401039 xor eax,eax
23 0040103b pop edi
23 0040103c pop esi
23 0040103d pop ebx
23 0040103e add esp,0C0h
23 00401044 cmp ebp,esp
23 00401046 call PointersProject!_RTC_CheckEsp (00401050)
23 0040104b mov esp,ebp
23 0040104d pop ebp
23 0040104e ret
```

因为我们记得，将地址分配给寄存器最可能是通过 LEA（加载有效地址）指令完成的，因此我们在 main 函数代码中第一条此类指令的地址处设置断点，然后恢复程序：

```
0:000> bp 0040101e
0:000> g
Breakpoint 1 hit
eax=cccccccc ebx=7ffd6000 ecx=00000000 edx=00333108 esi=01b841d0 edi=0012ff6c
eip=0040101e esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
PointersProject!main+0x1e:
0040101e lea eax,[PointersProject!a (00453044)]
```

现在，我们使用 dc WinDbg 命令检查变量 a 和 b，以验证先前在图 x86.4.2 中显示的内存布局：

```
0:000> dc PointersProject!a 11
00453044 00000000 ....
0:000> dc PointersProject!b 11
00453040 00000000 ....
```

我们还根据图 x86.4.2 清除 EAX、EBX 和 EDX 寄存器的值：

```
0:000> r eax = 0
0:000> r ebx = 0
0:000> r edx = 0
```

我们可以使用 r WinDbg 命令验证寄存器：

```
0:000> r
eax=00000000 ebx=00000000 ecx=00000000 edx=00000000 esi=01b841d0 edi=0012ff6c
eip=0040101e esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
PointersProject!main+0x1e:
0040101e lea eax,[PointersProject!a (00453044)]
```

现在，我们使用 t WinDbg 命令执行与伪代码对应的前四条指令（t 命令的输出还显示下一条要执行的指令）：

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
00401027 lea ebx,[PointersProject!b (00453040)]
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

我们还看到 a 和 b 的值已按预期发生变化：

```
0:000> dc PointersProject!a 11
00453044  00000001 ....
0:000> dc PointersProject!b 11
00453040  00000001 ....
```

所有这些都对应于图 x86.4.3 所示的内存布局。

![](img/05e7aa1d2978b09bed405ae37ede5062_64_0.png)

图 x86.4.3

### 使用指针相加数字

现在我们来看下一个伪代码语句：

```
[ebx] := [ebx] + [eax]
```

请回顾，[eax] 和 [ebx] 分别表示 EAX 和 EBX CPU 寄存器中存储的地址（位置）所对应的内存单元的内容。上述语句等效于以下 C 或 C++ 语言表达式，其中“*”运算符表示获取 pa 或 pb 指针所指向的内存内容（也称为指针解引用）：

```
*pb = *pb + *pa;
```

在汇编语言中，我们使用 ADD 指令来表示‘+’运算符，但不能在一条指令中同时使用两个内存地址：

```
add [ebx], [eax]
```

我们只能使用一个内存引用，因此，需要使用另一个寄存器作为临时变量：

```
register := [eax]
[ebx] := [ebx] + register
```

在汇编语言中，我们写这组指令：

```
mov eax, [eax]
add [ebx], eax
```

在 WinDbg 反汇编输出中，我们确实看到了这些指令：

```
00401030 mov eax,dword ptr [eax]
00401032 add dword ptr [ebx],eax
```



我们将它们添加到伪代码表中：

| eax := 地址 a | lea eax, a |
| --- | --- |
| [eax] := 1 ; [a] = 1 | mov [eax], 1 |
| ebx := 地址 b | lea ebx, b |
| [ebx] := 1 ; [b] = 1 | mov [ebx], 1 |
| [ebx] := [ebx] + [eax] ; [b] = 2 | mov eax, [eax] |
| | add [ebx],eax |
| [ebx] := [ebx] * 2 ; [b] = 4 | |

现在我们执行这两条指令（我们提醒，`t` 命令的输出显示在再次使用 `t` 命令时将要执行的下一条指令）：

```
[From the previous output]
eax=00453044 ebx=00453040 ecx=00000000 edx=00000000 esi=01b841d0 edi=0012ff6c
eip=00401030 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
PointersProject!main+0x30:
00401030 mov eax,dword ptr [eax] ds:0023:00453044=00000001
0:000> t
eax=00000001 ebx=00453040 ecx=00000000 edx=00000000 esi=01b841d0 edi=0012ff6c
eip=00401032 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
PointersProject!main+0x32:
00401032 add dword ptr [ebx],eax ds:0023:00453040=00000001
0:000> t
eax=00000001 ebx=00453040 ecx=00000000 edx=00000000 esi=01b841d0 edi=0012ff6c
eip=00401034 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na po nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000202
PointersProject!main+0x34:
00401034 inc eax
```

我们还检查 b 变量的内存位置，以查看它的值是否真的发生了变化：

```
0:000> dc PointersProject!b 11
00453040 00000002 ....
```

这一切都对应于图 x86.4.4 所示的内存布局。

![](img/05e7aa1d2978b09bed405ae37ede5062_67_0.png)

图 x86.4.4

### 使用指针乘数字

我们的下一个伪代码语句执行乘法：

```
[ebx] := [ebx] * 2
```

此语句的意思是将 EBX 寄存器中存储的地址所指内存的内容乘以 2。在 C 或 C++ 语言中，我们写出的类似表达式与我们在上一节中看到的加法语句类似（请注意，“*”运算符有两种不同的含义：指针解引用和乘法）：

```
*pb = *pb * 2; // or
*pb *= 2;
```

后者是一种简写表示法。在汇编语言中，我们使用 IMUL（整数乘法）指令：

```
imul [ebx]
```

此指令等效于以下伪代码：

```
eax := [ebx] * eax
```

因此，我们必须将 2 放入 EAX 寄存器，但 EAX 中已经有 1 了，所以在 IMUL 之前使用 INC EAX 指令将 EAX 加 1。

在 WinDbg 反汇编输出中我们将看到：

```
00401034        inc       eax
00401035        imul      byte ptr [ebx]
00401037        mov       dword ptr [ebx],eax
```

我们将指令添加到伪代码表中：

| 伪代码 | 汇编 |
| :--- | :--- |
| eax := 地址 a | lea eax, a |
| [eax] := 1 ; [a] = 1 | mov [eax], 1 |
| ebx := 地址 b | lea ebx, b |
| [ebx] := 1 ; [b] = 1 | mov [ebx], 1 |
| [ebx] := [ebx] + [eax] ; [b] = 2 | mov eax, [eax] |
| | add [ebx],eax |
| [ebx] := [ebx] * 2 ; [b] = 4 | inc eax |
| | imul [ebx] |
| | mov [ebx],eax |

现在我们执行这三条指令（我们提醒，`t` 命令的输出显示在再次使用 `t` 命令时将要执行的下一条指令）：

```
[From the previous output]
eax=00000001 ebx=00453040 ecx=00000000 edx=00000000 esi=01b841d0 edi=0012ff6c
eip=00401034 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na po nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000202
PointersProject!main+0x34:
00401034 inc eax
0:000> t
eax=00000002 ebx=00453040 ecx=00000000 edx=00000000 esi=01b841d0 edi=0012ff6c
eip=00401035 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na po nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000202
PointersProject!main+0x35:
00401035 imul byte ptr [ebx] ds:0023:00453040=02
```

```
0:000> t
eax=00000004 ebx=00453040 ecx=00000000 edx=00000000 esi=01b841d0 edi=0012ff6c
eip=00401037 esp=0012fea0 ebp=0012ff6c iopl=0         nv up ei pl nz na po nc
cs=001b ss=0023 ds=0022 es=0023 fs=003b gs=0000             efl=00000202
PointersProject!main+0x37:
00401037 mov     dword ptr [ebx],eax   ds:0023:00453040=00000002
```

```
0:000> t
eax=00000004 ebx=00453040 ecx=00000000 edx=00000000 esi=01b841d0 edi=0012ff6c
eip=00401039 esp=0012fea0 ebp=0012ff6c iopl=0         nv up ei pl nz na po nc
cs=001b ss=0023 ds=0022 es=0023 fs=003b gs=0000             efl=00000202
PointersProject!main+0x39:
00401039 xor     eax,eax
```

我们再次检查 b 变量的内存位置，以查看它的值是否真的发生了变化：

```
0:000> dc PointersProject!b 11
00453040  00000004               ....
```

这一切都对应于图 x86.4.5 所示的内存布局。

| 内存位置 | 值 | 寄存器 | 值 |
|---|---|---|---|
| | 0 | EBX | 453040 |
| 位置：b（地址 00453040） | 4 | | |
| | | EAX | 4 |
| 位置：a（地址 00453044） | 1 | | |
| | 0 | EDX | 0 |
| | 0 | | |

图 x86.4.5

## 第 x86.5 章：字节、字和双字

### 使用十六进制数

如果我们想在 C 语言中使用十六进制数，我们要给它们加上 **0x** 前缀，例如：

```
a = 12; // 12dec
a = 0xC; // C hex
```

在 WinDbg 反汇编、输出以及输入命令时，数字默认被解释为十六进制，尽管我们仍可以给它们加上 **0x** 前缀。如果我们希望数字被解释为十进制，我们要给它们加上 **0n** 前缀，例如：

```
mov [a], 0n12
mov [a], C
mov [a], 0xC
```

或者使用后缀 'h' 来区分十进制和十六进制，例如：

```
mov [a], 52h
```

### 字节粒度

图 x86.5.1 显示了字节、字和双字在字节粒度方面的区别。我们可以看到，每个连续的大小都是前一个的两倍。还有大小为 8 字节的四字。

| 字节 | 字节 |
| 字 | 字节 | 字节 |
| 双字 | 字节 | 字节 | 字节 | 字节 |

图 x86.5.1

### 位粒度

每个字节由 8 位组成。每位的值为 0 或 1。以下是以位字符串形式显示的字节、字和双字的一些示例（我们也可以清楚地看到 4 位序列与十六进制数之间的对应关系，表 x86.3.1）：

- 字节
  - C / C++: unsigned char
  - Windows 定义：BYTE, UCHAR
  - 8 位
  - 值：0dec - 255dec 或 0hex - FFhex
  - 示例：12dec 00001100bin 0Chex
- 字
  - C / C++: unsigned short
  - Windows 定义：USHORT, WORD
  - 16 位
  - 值：0dec - 65535dec 或 0hex - FFFFhex
  - 示例：0000000000001100bin 000Chex
- 双字
  - C / C++: unsigned int, unsigned, unsigned long
  - Windows 定义：DWORD, UINT, ULONG
  - 32 位
  - 值：0dec - 4294967295dec 或 0hex - FFFFFFFFhex
  - 示例：00000000000000000000000000001100bin 0000000Chex
  - 0000000Chex

### 内存布局

内存中最小可寻址元素是字节。在 32 位机器上，最大可寻址元素是双字（dword）；在 64 位机器上，则是四字（qword）。在 32 位处理器上，所有通用寄存器均为 32 位；在 64 位处理器上模拟 32 位模式时亦按此呈现，且可容纳双字值。图 x86.5.2 显示了典型的内存布局，图 x86.5.3 显示了某些通用 CPU 寄存器的字节布局。

![](img/05e7aa1d2978b09bed405ae37ede5062_75_0.png)

图 x86.5.2

EAX 字节 字节 字节 字节
EBX 字节 字节 字节 字节
ECX 字节 字节 字节 字节
EDX 字节 字节 字节 字节

## 第 x86.6 章：内存指针

### 再论指针

指针是包含另一个内存单元地址的内存单元或寄存器。内存指针本身也有地址，因为它们也是内存单元。在 32 位 Windows 上，指针始终为 32 位。在 64 位 Windows 上，指针为 64 位，但在执行 32 位应用程序和服务的模拟模式下除外。

### 寻址类型

如我们在第 x86.5 章中所见，内存单元可以是字节、字或双字大小。因此，我们可以有指向字节的指针（byte ptr）、指向字的指针（word ptr）和指向双字的指针（dword ptr）。第 x86.4 章的 WinDbg 反汇编输出中，涉及内存指针的指令带有 byte ptr 和 dword ptr 前缀。

以下是一些示例：

```
mov byte ptr [eax], 0xFF
```

指令执行前的内存布局如图 x86.6.1 所示，执行后的内存布局如图 x86.6.2 所示。

```
mov word ptr [eax], 0xFF
mov dword ptr [eax], 0xFF
```

指令执行前的内存布局如图 x86.6.3 所示，执行后的内存布局如图 x86.6.4 所示。我们可以看到，尽管我们只将一个字节 0xFF 指定为 MOV 指令的源操作数，但它会替换内存中双字的其他 3 个字节，因为我们将目标指定为指向 4 个字节的指针，而 0xFF 作为双字实际上是 0x000000FF。因此，我们需要指定 dword ptr 前缀来区分移动双字值和移动字节值。在以下等效指令中，我们不需要指定 dword ptr 前缀：

```
mov [eax], 0x000000FF
```





图 x86.6.5 展示了各种寻址方式的摘要。

| | | |
|---|---|---|
| | 字节 | |
| | 字节 | |
| 地址 00104460 | 0x00 | byte ptr [eax] 00104460 EAX |
| 地址 00104461 | 0x01 | |
| | 0x02 | |
| | 0x03 | |
| 地址 00104464 | 字节 | |
| | 字节 | |

图 x86.6.1

| 地址 | 值 | 描述 |
|---------|-------|-------------|
| 00104460 | 字节 | byte ptr [eax] |
| 00104461 | 字节 | 00104460 EAX |
| | 0xFF | |
| | 0x01 | |
| | 0x02 | |
| | 0x03 | |
| 00104464 | 字节 | |
| | 字节 | |

![](img/05e7aa1d2978b09bed405ae37ede5062_81_0.png)

![](img/05e7aa1d2978b09bed405ae37ede5062_82_0.png)

图 x86.6.4

![](img/05e7aa1d2978b09bed405ae37ede5062_83_0.png)

### 寄存器再探

EAX、EBX、ECX、EDX 寄存器可用作内存指针。执行 IMUL 指令后，EAX 和 EDX 寄存器包含乘法结果。ECX 寄存器常用作循环计数器，即 E(Counter)X，在汇编语言中对应 C 和 C++ 代码中的简单循环：

```
for (int i = 0; i < N ; ++i)
```

### 空指针

Windows 专门将地址 0x00000000 - 0x0000FFFF 设置为不可访问。如果在驱动程序中执行以下代码，将导致应用程序崩溃或蓝屏（BSOD）：

```
mov eax, 0xF
mov [eax], 1 ; Access violation
```

### 无效指针

当我们尝试解引用它们时，不同种类的无效指针会导致访问违例：

- 空指针
- 指向不可访问内存的指针
- 写入时指向只读内存的指针

其他指针可能导致也可能不导致访问违例，其中一些将在后续章节中讨论：

- 指向“随机”内存的指针
- 未初始化的指针，其值继承自过去的代码执行，为随机值
- 悬空指针

后者指针与指向“随机”内存位置的指针类似，当我们在释放它们指向的内存后忘记将指针变量设置为零（NULL）时就会产生。通过将指针置空，我们表明它们不再指向内存。

### 作为指针的变量

假设我们在 C 和 C++ 中声明并定义了两个内存地址（位置）"a" 和 "b"：

```
int a, b;
```

这些是普通变量 "a" 和 "b"。此外，我们还可以在 C 和 C++ 中声明并定义另外两个内存地址（位置）"pa" 和 "pb"：

```
int *pa, *pb;
```

这里 pa 是指向 int 的指针，换句话说，内存单元 pa 包含另一个内存单元的地址，该内存单元包含一个整数值。

### 指针初始化

为了让指针指向内存，我们需要用相应的内存地址对它们进行初始化。以下是典型的 C 或 C++ 代码，可实现我们需要的功能：

```
int a;            // uninitialized variable
int *pa;          // uninitialized pointer
pa = &a;          // [pa] now contains the address a
int b = 12;       // initialized variable
int *pb = &b;     // initialized pointer
```

可以看出，指针也是变量，在程序执行期间可以更改其值，从而有效地指向不同的内存位置。

### 注意：已初始化和未初始化的数据

关于已初始化和未初始化变量的一些补充信息值得了解：Windows 上的可执行程序被分为不同的节。其中一个称为 .data，所有全局和静态变量（包括指针）都放置在此处。

考虑以下 C 或 C++ 数据定义：

```
int array[1000000]; // size 4,000,000 bytes or 3.815Mb
```

我们预期 .EXE 文件的大小约为 4Mb。然而，磁盘上的程序大小仅为 32Kb。这是因为未初始化的数组仅包含其大小信息。当我们启动程序时，该数组会根据其大小信息重新创建并填充零。内存中的程序大小变为约 4Mb。

对于已初始化的数组，磁盘上的程序大小为 3.84Mb：

```
int array[1000000] = { 12 };
```

这是因为数组被放置到 .data 节中，并包含以下整数序列 { 12, 0, 0, 0, 0 ... }。

### 更多伪记法

我们提醒，[a] 表示地址 a 处的内存内容，[eax] 表示 EAX 寄存器中存储的地址处的内存内容（此处 EAX 是指针）。

我们还引入了一种在本章及后续章节中使用的附加记法：*[pa] 表示存储在地址 pa 处的地址所指向的内容，称为解引用地址为 pa 的指针。对应的 C 代码类似：

```
int *pa = &a;
int b = *pa;
```

### “MemoryPointers” 项目：内存布局

本项目与第 x86.4 章中的“Pointers”项目非常相似。我们在 C 或 C++ 语言中有以下数据声明和定义：

```
int a, b;
int *pa, *pb = &b;
```

项目代码对应以下伪代码和汇编语言：

| [pa] := 地址 a | lea eax, a |
| --- | --- |
| | mov [pa], eax |
| *[pa] := 1 ; [a] = 1 | mov eax, [pa] |
| | mov [eax], 1 |
| *[pb] := 1 ; [b] = 1 | mov ebx, [pb] |
| | mov [ebx], 1 |
| *[pb] := *[pb] + *[pa] ; [b] = 2 | mov ecx, [eax] |
| | add ecx, [ebx] |
| | mov [ebx], ecx |

本章项目可从以下网址下载：

http://patterndiagnostics.com/Training/PFWDDR/x86/Chapter6/MemoryPointers.zip

可执行文件位于 MemoryPointers\Debug 子文件夹中。我们可以将其加载到 WinDbg，并如第 x86.2 章或第 x86.4 章所述反汇编其 main 函数。

首先，我们使用 WinDbg 中的 File\Open Executable... 菜单选项加载 MemoryPointers.exe，并得到以下输出：

```
Microsoft (R) Windows Debugger Version 10.0.10240.9 X86
Copyright (c) Microsoft Corporation. All rights reserved.

CommandLine: C:\PFWDX\x86\Chapter6\MemoryPointers\Debug\MemoryPointers.exe
Symbol search path is: *** Invalid ***
**********************************************************************
***** Symbol loading may be unreliable without a symbol search path. *
***** Use .symfix to have the debugger choose a symbol path.       *
***** After setting your symbol path, use .reload to refresh symbol locations. *
**********************************************************************
Executable search path is:
ModLoad: 00400000 00499000   MemoryPointers.exe
ModLoad: 77320000 774a0000   ntdll.dll
ModLoad: 76e10000 76f20000   C:\windows\syswow64\kernel32.dll
ModLoad: 76650000 76697000   C:\windows\syswow64\KERNELBASE.dll
(11c.01f80): Break instruction exception - code 80000003 (first chance)
**
*** ERROR: Symbol file could not be found.  Defaulted to export symbols for ntdll.dll -
eax=00000000 ebx=00000000 ecx=1b310000 edx=0008e3c8 esi=ffffffff edi=00000000
eip=773c103b esp=0018fb08 ebp=0018fb34 iopl=0         nv up ei pl zr na pe nc
cs=0023 ss=002b ds=002b es=002b fs=0053 gs=002b             efl=00000246
ntdll!LdrInitializeImage+0x96c:
773c103b cc              int     3
```

我们注意到符号搜索路径无效，并通过指定一个位置来纠正此问题，用于从 Microsoft 互联网符号服务器放置所需的符号文件：

```
0:000> .symfix c:\mss
```

```
0:000> .reload
```

然后，我们在 main 函数处设置断点，并运行程序直到 WinDbg 中断：

```
0:000> bp MemoryPointers!main
```

```
0:000> g
Breakpoint 0 hit
eax=00333068 ebx=7ffdf000 ecx=00000001 edx=003330e0 esi=7c9118f1 edi=00011970
eip=0042d620 esp=0012ff70 ebp=0012ffb8 iopl=0         nv up ei pl zr na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000             efl=00000246
MemoryPointers!main:
0042d620 55              push    ebp
```

为了视觉清晰，在反汇编 main 函数之前我们禁用二进制代码的输出：

```
0:000> .asm no_code_bytes
Assembly options: no_code_bytes

0:000> uf main
MemoryPointers!main [c:\wdpf\memorypointers\memorypointers.cpp @ 5]:
 5 0042d620 push   ebp
 5 0042d621 mov    ebp,esp
 5 0042d623 sub    esp,0C0h
 5 0042d629 push   ebx
 5 0042d62a push   esi
 5 0042d62b push   edi
 5 0042d62c lea    edi,[ebp-0C0h]
 5 0042d632 mov    ecx,30h
 5 0042d637 mov    eax,0CCCCCCCCh
 5 0042d63c rep    stos dword ptr es:[edi]
 8 0042d63e lea    eax,[MemoryPointers!la (004944a8)]
 9 0042d644 mov    dword ptr [MemoryPointers!pa (004944a0)],eax
11 0042d649 mov    eax,dword ptr [MemoryPointers!pa (004944a0)]
12 0042d64e mov    byte ptr [eax],1
14 0042d651 mov    ebx,dword ptr [MemoryPointers!pb (00493000)]
15 0042d657 mov    byte ptr [ebx],1
17 0042d65a mov    ecx,dword ptr [eax]
18 0042d65c add    ecx,dword ptr [ebx]
20 0042d65e mov    dword ptr [ebx],ecx
23 0042d660 xor    eax,eax
24 0042d662 pop    edi
24 0042d663 pop    esi
24 0042d664 pop    ebx
24 0042d665 add    esp,0C0h
24 0042d66c cmp    ebp,esp
24 0042d66e call   MemoryPointers!ILT+3395(__RTC_CheckEsp) (0042bd48)
24 0042d672 mov    esp,ebp
24 0042d674 pop    ebp
24 0042d675 ret
```

因为我们的实际项目代码以 LEA 指令开头，我们在上面的清单中找到其代码地址，在其上设置断点，并恢复程序执行：



0:000> bp 0042d63e

0:000> g
命中断点 1
eax=cccccccc ebx=7ffdf000 ecx=00000000 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d63e esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
MemoryPointers!main+0x1e:
0042d63e lea eax,[MemoryPointers!a (004944a8)]

然后我们清空 EAX、EBX 和 ECX 寄存器，以设置易于跟踪的内存布局：

0:000> r eax = 0

0:000> r ebx = 0

0:000> r ecx = 0

0:000> r
eax=00000000 ebx=00000000 ecx=00000000 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d63e esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
MemoryPointers!main+0x1e:
0042d63e lea eax,[MemoryPointers!a (004944a8)]

我们检查 a、b、pa 和 pb 变量的值和地址：

0:000> dc MemoryPointers!a l1
004944a8 00000000 ....

0:000> dc MemoryPointers!b l1
004944a4 00000000 ....

0:000> dc MemoryPointers!pa l1
004944a0 00000000 ....

0:000> dc MemoryPointers!pb l1
00493000 004944a4 .DI.

这对应于执行第一条 LEA 指令之前的内存布局，如图 x86.6.6 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_95_0.png)

图 x86.6.6

我们随后逐步执行代码。寄存器和内存的更改以粗体突出显示。

[来自之前的输出]
eax=004944a8 ebx=00000000 ecx=00000000 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d63e esp=0012fea0 ebp=0012ff6c iopl=0         nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000             efl=00000296
MemoryPointers!main+0x1e:
0042d63e lea      eax,[MemoryPointers!a (004944a8)]

0:000> t
eax=004944a8 ebx=00000000 ecx=00000000 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d644 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
MemoryPointers!main+0x24:
0042d644 mov dword ptr [MemoryPointers!pa (004944a0)],eax
ds:0023:004944a0=00000000

0:000> dc MemoryPointers!pa l1
004944a0 004944a8 .DI.

0:000> t
eax=004944a8 ebx=00000000 ecx=00000000 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d649 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
MemoryPointers!main+0x29:
0042d649 mov eax,dword ptr [MemoryPointers!pa (004944a0)]
ds:0023:004944a0={MemoryPointers!a (004944a8)}

0:000> t
eax=004944a8 ebx=00000000 ecx=00000000 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d64e esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
MemoryPointers!main+0x2e:
0042d64e mov byte ptr [eax],1

0:000> t
eax=004944a8 ebx=00000000 ecx=00000000 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d651 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
MemoryPointers!main+0x31:
0042d651 mov ebx,dword ptr [MemoryPointers!pb (00493000)]
ds:0023:00493000={MemoryPointers!b (004944a4)}

0:000> dc @eax l1
004944a8 00000001 ....

0:000> dc MemoryPointers!a l1
004944a8 00000001 ....

0:000> t
eax=004944a8 ebx=00000000 ecx=00000000 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d657 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
MemoryPointers!main+0x37:
0042d657 mov byte ptr [ebx],1 ds:0023:004944a4=00

0:000> t
eax=004944a8 ebx=004944a4 ecx=00000000 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d65a esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
MemoryPointers!main+0x3a:
0042d65a mov ecx,dword ptr [eax] ds:0023:004944a8=00000001

0:000> dc MemoryPointers!b l1
004944a4 00000001
....

0:000> dc @ebx l1
004944a4 00000001
....

0:000> t
eax=004944a8 ebx=004944a4 ecx=00000001 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d65c esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
MemoryPointers!main+0x3c:
0042d65c add ecx,dword ptr [ebx] ds:0023:004944a4=00000001

0:000> t
eax=004944a8 ebx=004944a4 ecx=00000002 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d65e esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na po nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000202
MemoryPointers!main+0x3e:
0042d65e mov dword ptr [ebx],ecx ds:0023:004944a4=00000001

0:000> t
eax=004944a4 ebx=004944a4 ecx=00000002 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d660 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na po nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000202
MemoryPointers!main+0x40:
0042d660 xor eax,eax

0:000> dc MemoryPointers!b l1
004944a4 00000002 ...

0:000> dc @ebx l1
004944a4 00000002

最终内存布局和寄存器如图 x86.6.7 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_98_0.png)

## 第 x86.7 章：逻辑指令和 EIP

### 指令格式

我们已看到汇编语言指令具有统一格式：

```
Opcode operand
Opcode destination_operand, source_operand
```

操作数可以是寄存器 (reg)、内存引用 (mem) 或某个数字，称为立即数 (imm)。典型的表示法示例：

```
inc mem/reg
dec mem/reg
add mem/reg, reg/imm
add reg, mem/imm
```

以及一些具体的汇编语言示例：

```
inc dword ptr [eax]
dec byte ptr [a]
add byte ptr [eax], 10
add eax, dword ptr [a]
```

### 逻辑移位指令

除了算术指令外，还有所谓的逻辑移位指令，它们只是将位字符串向左或向右移位。

### 向左移位：

```
11111111 -> 11111110 ; shift by 1
11111110 -> 11110000 ; shift by 3
shl mem/reg, imm/reg
shl eax, 1
shl byte ptr [eax], 2
```

### 向右移位：

```
11111111 -> 01111111 ; shift by 1
01111111 -> 00001111 ; shift by 3
shr mem/reg, imm/reg
shr eax, 1
shr byte ptr [eax], 2
```

### 逻辑运算

这里我们回顾您可能早前学过的逻辑运算及相应的真值表。这里将 True 缩写为 T，False 缩写为 F。

### 与（AND）

```
1 and 1 = 1   T and T = T
1 and 0 = 0   T and F = F
0 and 1 = 0   F and T = F
0 and 0 = 0   F and F = F
```

### 或（OR）

```
1 or 1 = 1   T or T = T
1 or 0 = 1   T or F = T
0 or 1 = 1   F or T = T
0 or 0 = 0   F or F = F
```

### 清零内存或寄存器

将零值放入寄存器或内存位置有几种方法：

- 1. 移动一个值：

```
mov dword ptr [a], 0
mov eax, 0
```

- 2. 使用 XOR（异或）逻辑运算：

```
xor eax, eax
```

### 异或（XOR）

```
1 xor 1 = 0   T xor T = F
1 xor 0 = 1   T xor F = T
0 xor 1 = 1   F xor T = T
0 xor 0 = 0   F xor F = F
```

此操作会清除其目标操作数，因为源操作数相同，相同的位会被清除。

### 指令指针

考虑上一章项目中的这两个执行步骤：

```
0:000> t
eax=004944a8 ebx=004944a4 ecx=00000002 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d65e esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na po nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000202
MemoryPointers!main+0x3e:
0042d65e mov dword ptr [ebx],ecx ds:0023:004944a4=00000001
0:000> t
eax=004944a8 ebx=004944a4 ecx=00000002 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d660 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na po nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000202
MemoryPointers!main+0x40:
0042d660 xor eax,eax
```

当在地址 0042d65e 处执行 MOV 指令时，另一个 CPU 寄存器 EIP 指向要执行的下一条指令，地址为 0042d660。如图 x86.7.1 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_103_0.png)

图 x86.7.1

### 注意：代码节

回顾在第 x86.6 章中我们讨论了存放程序数据的 .data 节。程序代码存放在 .text 节中。

!dh WinDbg 命令列出各种程序节及其信息：

```
0:000> !dh MemoryPointers

File Type: EXECUTABLE IMAGE
FILE HEADER VALUES
  14C machine (i386)
    6 number of sections

496F2C7D time date stamp Thu Jan 15 12:30:53 2009

    0 file pointer to symbol table
    0 number of symbols
  E0 size of optional header
  103 characteristics
        Relocations stripped
        Executable
        32 bit word machine

OPTIONAL HEADER VALUES
  10B magic #
    9.0 linker version
  56400 size of code
 16200 size of initialized data
    0 size of uninitialized data
 2BB72 address of entry point
  1000 base of code
---- new ----
00400000 image base
  1000 section alignment
  200 file alignment
    3 subsystem (Windows CUI)
  5.00 operating system version
  0.00 image version
  5.00 subsystem version
 99000 size of image
```




400 头部大小
0 校验和
00010000 栈预留大小
00001000 栈提交大小
00100000 堆预留大小
00001000 堆提交大小

0 [ 0] 导出目录地址 [大小]
97000 [ 28] 导入目录地址 [大小]
98000 [0C09] 资源目录地址 [大小]
0 [ 0] 异常目录地址 [大小]
0 [ 0] 安全目录地址 [大小]
0 [ 0] 基址重定位目录地址 [大小]
82C50 [ 1C] 调试目录地址 [大小]
0 [ 0] 描述目录地址 [大小]
0 [ 0] 特殊目录地址 [大小]
0 [ 0] 线程本地存储目录地址 [大小]
0 [ 0] 加载配置目录地址 [大小]
0 [ 0] 绑定导入目录地址 [大小]
97214 [ 1EC] 导入地址表目录地址 [大小]
0 [ 0] 延迟导入目录地址 [大小]
0 [ 0] COR20 标头目录地址 [大小]
0 [ 0] 保留目录地址 [大小]

[已跳过]

### 第 2 节标头

.text 名称
56391 虚拟大小
28000 虚拟地址
56400 原始数据大小
400 原始数据文件指针
0 重定位表文件指针
0 行号文件指针
0 重定位数
0 行号数

60000020 标志
代码
(未指定对齐)
执行 读取

[已跳过]

### 调试目录(1)

| 类型 | 大小 | 地址 | 指针 |
| :--- | :--- | :--- | :--- |
| cv | 48 | 912d4 | 65ad4 格式: RSDS, guid, 2, c:\WDPF\MemoryPointers\Debug\MemoryPointers.pdb |

### 第 4 节标头

- .data 名称
- 37F0 虚拟大小
- 93000 虚拟地址
- 1600 原始数据大小
- 67600 原始数据文件指针
- 0 重定位表文件指针
- 0 行号文件指针
- 0 重定位数
- 0 行号数

### C0000040 标志

- 已初始化数据
- (未指定对齐)
- 读取 写入

[已跳过]

## 第 x86.8 章：使用指针重建程序

### 反汇编输出示例：无优化

从代码反汇编中重建近似 C 或 C++ 代码的能力在内存转储分析和调试中非常重要。

本章的项目可从以下网址下载：

http://patterndiagnostics.com/Training/PFWDDX/x86/Chapter8/PointersAsVariables.zip

可执行文件位于 PointersAsVariables\Debug 子文件夹中。我们将其加载到 WinDbg 并反汇编其主函数。

首先，我们在 WinDbg 中使用 File\Open Executable... 菜单选项加载 PointersAsVariables.exe，并得到以下输出：

```
Microsoft (R) Windows Debugger Version 10.0.10240.9 X86
Copyright (c) Microsoft Corporation. All rights reserved.

Commandline: C:\PFWDX\x86\Chapter8\PointersAsVariables\Debug\PointersAsVariables.exe
Symbol search path is: *** Invalid **********************************************************************************
* Symbol loading may be unreliable without a symbol search path. *
* Use .symfix to have the debugger choose a symbol path. *
* After setting your symbol path, use .reload to refresh symbol locations. **********************************************************************************
Executable search path is:
ModLoad: 00400000 00499000 PointersAsVariables.exe
ModLoad: 77320000 774a0000 ntdll.dll
ModLoad: 76e10000 76f20000 C:\windows\syswow64\kernel32.dll
ModLoad: 76650000 76697000 C:\windows\syswow64\KERNELBASE.dll
(15ec.1960): Break instruction exception - code 80000003 (first chance)
*** ERROR: Symbol file could not be found. Defaulted to export symbols for ntdll.dll -
eax=00000000 ebx=00000000 ecx=b7010000 edx=0008e3c8 esi=ffffffff edi=00000000
eip=773c1c3b esp=0018fb08 ebp=0018fb34 iopl=0 nv up ei pl zr na pe nc
cs=0023 ss=002b ds=002b es=002b fs=0053 gs=002b efl=00000246
ntdll!LdrVerifyImageMatchesChecksum+0x96c:
773c103b cc int 3
```

我们注意到符号搜索路径无效，并通过指定一个位置来纠正此问题，以便从 Microsoft 互联网符号服务器放置所需的符号文件：

```
0:000> .symfix c:\mss
0:000> .reload
```

然后，我们在主函数上设置断点并运行程序，直到 WinDbg 中断：

```
0:000> bp PointersAsVariables!main
```

```
0:000> g
Breakpoint 0 hit
eax=00333078 ebx=7ffdd000 ecx=00000001 edx=003330f8 esi=7c9118f1 edi=00011970
eip=0042d600 esp=0012ff70 ebp=0012fff8 iopl=0         nv up ei pl zr na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000             efl=00000246
PointersAsVariables!main:
0042d600 55              push    ebp
```

接下来，我们反汇编主函数：

```
0:000> .asm no_code_bytes
Assembly options: no_code_bytes
```

```
0:000> uf main
PointersAsVariables!main [c:\wdfp\pointersasvariables\pointersasvariables.cpp @ 5]:
 5 0042d600 55              push    ebp
 5 0042d601 8bec            mov     ebp,esp
 5 0042d603 83ec00h         sub     esp,0C0h
 5 0042d609 53              push    ebx
 5 0042d60a 56              push    esi
 5 0042d60b 57              push    edi
 5 0042d60c 8d45e0          lea     edi,[ebp-0C0h]
 5 0042d612 b93000h         mov     ecx,30h
 5 0042d617 b8cccccccc      mov     eax,0CCCCCCCCh
 5 0042d61c rep stos dword ptr es:[edi]
 6 0042d61e mov     dword ptr [PointersAsVariables!pa (004944a0)], offset PointersAsVariables!a (004944a8)
 7 0042d628 mov     dword ptr [PointersAsVariables!pb (004944ac)], offset PointersAsVariables!b (004944a4)
 9 0042d632 mov     eax,dword ptr [PointersAsVariables!pa (004944a0)]
 9 0042d637 mov     word ptr [eax],1
10 0042d63d mov     eax,dword ptr [PointersAsVariables!pb (004944ac)]
10 0042d642 mov dword ptr [eax],1
12 0042d648 mov eax,dword ptr [PointersAsVariables!pb (004944ac)]
12 0042d64d mov ecx,dword ptr [eax]
12 0042d64f mov edx,dword ptr [PointersAsVariables!pa (004944a0)]
12 0042d655 add ecx,dword ptr [edx]
12 0042d657 mov eax,dword ptr [PointersAsVariables!pb (004944ac)]
12 0042d65c mov dword ptr [eax],ecx
14 0042d65e mov eax,dword ptr [PointersAsVariables!pb (004944ac)]
14 0042d663 mov ecx,dword ptr [eax]
14 0042d665 shl ecx,1
14 0042d667 mov edx,dword ptr [PointersAsVariables!pb (004944ac)]
14 0042d66d mov dword ptr [edx],ecx
16 0042d66f xor eax,eax
17 0042d671 pop edi
17 0042d672 pop esi
17 0042d673 pop ebx
17 0042d674 mov esp,ebp
17 0042d676 pop ebp
17 0042d677 ret
```

### 重建 C/C++ 代码：第 1 部分

现在，我们逐条指令进行分析，并尝试重建伪代码，这些伪代码显示为汇编语言代码的注释。

```
mov     dword ptr [PointersAsVariables!pa (004944a0)],offset PointersAsVariables!a (004944a8)
; [pa] := address of a
mov     dword ptr [PointersAsVariables!pb (004944ac)],offset PointersAsVariables!b (004944a4)
; [pb] := address of b
mov     eax,dword ptr [PointersAsVariables!pa (004944a0)]
; eax := [pa]
mov     dword ptr [eax],1
; [eax] := 1
mov     eax,dword ptr [PointersAsVariables!pb (004944ac)]
; eax := [pb]
mov     dword ptr [eax],1
; [eax] := 1
mov     eax,dword ptr [PointersAsVariables!pb (004944ac)]
; eax := [pb]
mov     ecx,dword ptr [eax]
; ecx := [eax]
mov     edx,dword ptr [PointersAsVariables!pa (004944a0)]
; edx := [pa]
add     ecx,dword ptr [edx]
; ecx = ecx + [edx]
mov     eax,dword ptr [PointersAsVariables!pb (004944ac)]
; eax := [pb]
mov     dword ptr [eax],ecx
; [eax] := ecx
mov     eax,dword ptr [PointersAsVariables!pb (004944ac)]
; eax := [pb]
mov     ecx,dword ptr [eax]
; ecx := [eax]
shl     ecx,1
; ecx = ecx * 2
mov     edx,dword ptr [PointersAsVariables!pb (004944ac)]
; edx := [pb]
mov     dword ptr [edx],ecx
; [edx] := ecx
```

### 重建 C/C++ 代码：第 2 部分

现在，我们将伪代码与可能的混合 C/C++ 和汇编语言等效项归类在一起：

```
[pa] := address of a ; int a, b; int *pa, *pb;
[pb] := address of b ; pa = &a; pb = &b;
eax := [pa] ; *pa = 1;
[eax] := 1
eax := [pb] ; *pb = 1;
[eax] := 1
eax := [pb] ; ecx = *pb;
ecx := [eax]
edx := [pa] ; ecx = ecx + *pa;
ecx := ecx + [edx]
eax := [pb] ; *pb = ecx;
[eax] := ecx
eax := [pb] ; ecx = *pb;
ecx := [eax]
ecx := ecx * 2 ; ecx = ecx * 2;
edx := [pb] ; *pb = ecx;
[edx] := ecx
```

### 重建 C/C++ 代码：第 3 部分

接下来，我们将更多混合语句组合为 C/C++ 语言代码：

```
int a, b;
int *pa, *pb;

pa = &a;
pb = &b;

*pa = 1;
*pb = 1;

ecx = *pb;
ecx = ecx + *pa;
*pb = ecx;    ; *pb = *pb + *pa;

ecx = *pb;
ecx = ecx * 2;    ; *pb = *pb * 2;
*pb = ecx;
```




### 重建 C/C++ 代码：C/C++ 程序

Finally we have something that looks like complete C/C++ code:

```
int a, b;
int *pa, *pb;

pa = &a;
pb = &b;

*pa = 1;
*pb = 1;

*pb = *pb + *pa;
*pb = *pb * 2;
```

If we look at the project source code PointersAsVariables.cpp, we would see exactly the same code that was compiled into our executable file that we were disassembling.

### 反汇编输出示例：优化后的程序

Fully optimized program from Release project folder contains less CPU instructions:

```
0:000> uf main
PointersAsVariables!main [c:\wpf\pointersasvariables\pointersasvariables.cpp @ 5]:
 5 00401000 mov     dword ptr [PointersAsVariables!pa (0040ac69)], offset  PointersAsVariables!a (0040ac68)
 7 0040100a mov     dword ptr [PointersAsVariables!pb (0040ac6c)], offset  PointersAsVariables!b (0040ac64)
 9 00401014 mov     dword ptr [PointersAsVariables!a (0040ac68)],1
14 0040101e mov     dword ptr [PointersAsVariables!b (0040ac64)],4
16 00401028 xor     eax,eax
17 0040102a ret
```

We see that Visual C++ compiler was able to figure out the result of computation: a = 1; b = 4; However one question remains, why did the compiler not optimize away the first two instructions initializing pa and pb variables? The answer lies in the nature of separate compilation model in C and C++. We can compile several compilation units (.c or .cpp) files separately and independently. Therefore there is no guarantee that another compilation unit would not reference our globally declared and defined pa and pb variables.

## 第 x86.9 章：内存与栈

### 栈：定义

A stack is a simple computational device with two operations, push and pop, that allows us to pile up data to remember it in LIFO (Last In First Out) manner and help in easy retrieval of the last piled data item as shown in Picture x86.9.1.

### Push 操作

![](img/05e7aa1d2978b09bed405ae37ede5062_115_0.png)

### Pop 操作

![](img/05e7aa1d2978b09bed405ae37ede5062_115_1.png)

图 x86.9.1

### 内存中的栈实现

CPU ESP register (Stack Pointer) points to the top of a stack. As shown in Picture x86.9.2 a stack grows towards lower memory addresses with every push instruction, and this is implemented as ESP register decrement by 4. We can read the top stack value using the following instruction: mov eax, [esp].

![](img/05e7aa1d2978b09bed405ae37ede5062_116_0.png)

图 x86.9.2

The opposite POP instruction increments the value of ESP register as shown in Picture x86.9.3.

### POP

3
2
1

3
2
1

2
1

ESP 0x10001004
ESP 0x10001008
ESP 0x1000100C

| 值 | 地址 |
|---|---|
| 0 | 0x10001000 |
| 3 | 0x10001004 |
| 2 | 0x10001008 |
| 1 | 0x1000100C |
| 0 | 0x10001010 |

### 要点总结

Here is the summary of what we have learned about stacks with the last 3 points covered in the subsequent chapters of this book:

- 栈操作是 LIFO（后进先出）
- 栈在内存中向下增长
- ESP 寄存器指向栈顶
- 栈用于存储 CALL 指令的返回地址
- 栈用于向函数传递参数
- 栈用于存储局部变量和临时变量

### PUSH 指令

We can push a value stored in a register, a value stored at a memory address or a constant (immediate operand):

### PUSH r/mem/imm

Here is PUSH simplified pseudo-code adopted from Intel manual:

```
IF OperandSize = 32
    THEN
        ESP := ESP - 4
        [ESP] := OperandValue ; double word
    ELSE
        ESP := ESP - 2
        [ESP] := OperandValue ; word
FI
```

Examples:

```
push    eax
push    dword ptr [ebx]
push    byte ptr [ecx]
push    0
```

### POP 指令

We can pop a value stored on the top of a stack to a register or to a memory address:

`POP r/mem`

Here is POP simplified pseudo-code adopted from Intel manual:

```
IF OperandSize = 32
    THEN
        OperandValue := [ESP] ; double word
        ESP := ESP + 4
    ELSE
        OperandValue := [ESP] ; word
        ESP := ESP + 2
FI
```

Examples:

```
pop eax
pop dword ptr [ebx]
pop byte ptr [ecx]
```

### 寄存器回顾

So far we have seen and used general purpose CPU registers:

- EAX（其特定用途包括存储函数返回值和乘法结果的低位部分）
- EBX
- ECX（其特定用途之一是循环计数器）
- EDX（其特定用途包括在乘法结果超过最大 32 位值时存储高位部分）

We also have special registers:

- EIP（指令指针）
- ESP（栈指针）

### 应用程序内存简化

When an executable file is loaded into memory, its header and sections are mapped to memory pages. Some data and code are copied unmodified, but some data is initialized and expanded. The first stack is also created at this stage. EIP register is set to point to the first program instruction and ESP points to the top of the stack. This simplified process is shown in Picture x86.9.4.

![](img/05e7aa1d2978b09bed405ae37ede5062_122_0.png)

图 x86.9.4

### 栈溢出

By default stack size is 1Mb (compiler dependent). This limit can be changed by linker /STACK option or done via Visual C++ project Linker \ System options as shown in Picture x86.9.5.

![](img/05e7aa1d2978b09bed405ae37ede5062_123_0.png)

图 x86.9.5

If a stack grows beyond the reserve limit, then stack overflow exception occurs (exception code C00000FD). This might be caused by an unlimited recursion or very deep recursion:

```
int func()
{
    func();
    return 0;
}
```

Or by very large local variables:

```
int func()
{
    int array[1000000] = { 1 };
    printf("%d", array[1000000-1]);
    // use array to prevent the compiler to optimize it away
}
```

### 跳转

Another instruction we need to know and understand before we look deeper into C and C++ functions is called JMP (Jump). Picture x86.9.6 shows instructions in memory and corresponding values of EIP register.

![](img/05e7aa1d2978b09bed405ae37ede5062_125_0.png)

图 x86.9.6

We see that JMP instruction changes EIP to point to another memory address, and the program execution continues from that location. The code shown in Picture x86.9.6 loops indefinitely: this can be considered as a hang and CPU spike.

Here is a pseudo-code for absolute JMP instructions adopted from Intel manuals and some examples:

```
; Format and arguments:
JMP r/mem32
; Pseudo-code:
EIP := DEST ; new destination address for execution
; Examples:
JMP EAX
JMP [EAX]
```

The jump is called absolute because we specify full memory addresses and not a relative +/- number to the current EIP value. The latter jump is called relative.

### 调用

Now we discuss two very important instructions that make the implementation of C and C++ function calls much easier. They are called CALL and RET. Picture x86.9.7 shows instructions in memory and corresponding values of EIP and ESP registers.

![](img/05e7aa1d2978b09bed405ae37ede5062_127_0.png)

图 x86.9.7

We see that CALL instruction pushes the current value of EIP to the stack and changes EIP to point to another memory address. Then the program execution continues from the new location. RET instruction pops the saved EIP value from the stack to EIP register. Then the program execution resumes at the memory location after CALL instruction.

Here is a pseudo-code for CALL instructions and some examples adopted from Intel manuals:

```
; Format and arguments:
CALL r/mem32
; Pseudo-code:
PUSH (EIP)
EIP := DEST
; Examples:
CALL EAX
CALL [EAX]
```

Here is a pseudo-code for RET instruction adopted from Intel manuals:

```
; Format:
RET
; Pseudo-code:
EIP := POP()
```

### 调用栈

If one function (the caller) calls another function (the callee) in C and C++, the resulting code is implemented using CALL instruction and during its execution the return address is saved on the stack. If the callee calls another function the return address is also saved on the stack, and so on. Therefore, we have the so-called call stack of return addresses. Let's see this with a simple but a trimmed down example.

Suppose we have 3 functions with their code occupying the following addresses:

```
func0 0x100001000 - 0x100001100
func2 0x100001101 - 0x100001200
func3 0x100001201 - 0x100001300
```

We also have the following code where func calls func2, and func2 calls func3:

```
void func()
{
    func2();
}
void func2()
{
    func3();
}
```

When func calls func2, the caller return address is pushed to the stack, and ESP points to some value in 0x100001000 - 0x100001100 range, say 0x100001020. When func2 calls func3, the caller return address is also pushed to the stack, and ESP points to some value in 0x100001101 - 0x100001200 range, say 0x100001180. If we interrupt func3 with a debugger and inspect EIP we would find its value in the range of 0x100001201 - 0x100001300, say 0x100001250. Therefore, we have the following memory and register layout shown in Picture x86.9.8 (usual function prolog is not shown: we will learn about it in the next chapter).





![](img/05e7aa1d2978b09bed405ae37ede5062_130_0.png)

图 x86.9.8

调试器检查 EIP 的值和栈顶的值，并重建此调用堆栈：

```
func3
func2
func
```

调试器从所谓的符号文件（扩展名为 .PDB）中获取 func、func2 和 func3 对应的地址范围。这就是我们之前使用 .symfix 命令为测试程序下载必要符号文件的原因。下载的项目还包含与 .EXE 文件对应的 .PDB 文件，以便 WinDbg 调试器能够理解 main 函数等的内存位置。

### 在 WinDbg 中探索堆栈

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





### 原始堆栈（无局部变量和函数参数）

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

### 函数序言

初始化 EBP 寄存器并为局部变量腾出空间的指令序列称为函数序言。一个示例在图 x86.10.3 中显示，其中 func 调用 func2，后者有一个局部变量 var。有时保存必要的寄存器也被视为函数序言的一部分。

```
func(){ func2(); } func2(){ int var; }
```

![](img/05e7aa1d2978b09bed405ae37ede5062_140_0.png)

Picture x86.10.3

### 函数尾声

在函数代码返回给调用者之前，必须恢复 EBP 寄存器的先前值，以允许调用者正确地继续寻址其自己的堆栈帧。这个指令序列称为函数尾声，如图 x86.10.10.4 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_141_0.png)

Picture x86.10.10.4

### "局部变量"项目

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

### 优化可执行文件的反汇编（发布配置）

如果我们从发布项目文件夹加载 LocalVariables.exe，将看到仅返回 0 的非常简单的代码：

```
0:000> uf main
LocalVariables!main [c:\wdf\localvariables\localvariables.cpp @ 2]:
  2 00401000 xor     eax,eax
  13 00401002 ret
```

调试版本中我们看到的所有代码都去哪里了？它们被 Visual C++ 编译器优化掉了，因为我们的计算结果从未被使用。变量 a 和 b 是 main 函数的局部变量，当我们从函数返回时，它们的值在外部不可访问。

### 高级主题：FPO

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




## Chapter x86.11: 函数参数

### "FunctionParameters" 项目

在本章中，我们学习调用函数如何通过栈内存传递其参数，以及被调用函数（callee）如何访问它们。我们将使用以下项目，可从此链接下载：

http://patterndiagnostics.com/Training/PFWDD/R/x86/Chapter11/FunctionParameters.zip

以下是项目源代码：

```
// FunctionParameters.cpp
int arithmetic (int a, int b);
int main(int argc, char* argv[])
{
    int result = arithmetic (1, 1);
    return 0;
}

// Arithmetic.cpp
int arithmetic (int a, int b)
{
    b = b + a;
    ++a;
    b = a * b;
    return b;
}
```

### 栈结构

回顾上一章，EBP 寄存器用于寻址栈内存位置。这由图 x86.10.1 说明。这里我们为以下函数提供栈内存布局示例：

```c
void func(int Param1, int Param2)
{
    int var1, var2;
    // stack memory layout at this point
    // ...
    // [EBP-8] = var2 (DWORD)
    // [EBP-4] = var1 (DWORD)
    // [EBP] = previous EBP (DWORD)
    // [EBP+4] = return address (DWORD)
    // [EBP+8] = Param1 (DWORD)
    // [EBP+C] = Param2 (DWORD)
    // ...
}
```

带有 2 个参数和 2 个局部变量的函数的栈帧内存布局由图 x86.11.1 说明。

```
ESP ->
Saved register
Local variable 2
Local variable 1
EBP ->
Previous EBP
Return address
Parameter 1
Parameter 2
Local variable
Previous EBP
Return address
...
```

### 图 x86.11.1

### 带 FPO 的栈结构

引入上一章的 FPO 后，我们拥有相同的栈内存布局，但现在使用 ESP 寄存器来寻址栈内存双字：

```c
void func(int Param1, int Param2)
{
    int var1, var2;
    // stack memory layout at this point
    // ...
    // [ESP]       = var2 (DWORD)
    // [ESP+4]     = var1 (DWORD)
    // [ESP+8]     = return address (DWORD)
    // [ESP+C]     = Param1 (DWORD)
    // [ESP+10]    = Param2 (DWORD)
    // ...
}
```

启用 FPO 优化的带有 2 个参数和 2 个局部变量的函数的栈帧内存布局在图 x86.11.2 中说明。

![](img/05e7aa1d2978b09bed405ae37ede5062_154_0.png)

### 图 x86.11.2

### 函数序言和尾声

在尝试理解 FunctionParameters 项目反汇编之前，我们先看一个只有一个函数参数和一个局部变量的简单案例，以说明标准函数序言和尾声指令序列及相应的栈内存变化。

函数序言由图 x86.11.3 说明，函数尾声由图 x86.11.4 说明。

```
func() { func2(1); }      func2(int i) { int var; }
```

![](img/05e7aa1d2978b09bed405ae37ede5062_155_0.png)

### 图 x86.11.3

![](img/05e7aa1d2978b09bed405ae37ede5062_155_1.png)

### 图 x86.11.4

### 带注释的项目反汇编代码

以下是使用 uf WinDbg 命令对 FunctionParameters.exe 调试版本的 main 和 arithmetic 函数进行的带注释反汇编代码，已移除内存地址和代码以提高可视清晰度。

```
FunctionParameters!main:
push ebp ; establishing stack frame
mov ebp,esp ;
sub esp,0xcc ; creating stack frame for local variables
push ebx ; saving registers that might be used
push esi ; outside
push edi ;
lea edi,[ebp-0xcc] ; getting the lowest address of stack frame
mov ecx,0x33 ; filling stack frame with 0xCC
mov eax,0xcccccccc ;
rep stosd ;
push 0x1 ; push the rightmost parameter
push 0x1 ; push next to the right parameter
call FunctionParameters!ILT+845(?arithmeticYAHHHZ) (00411352)
add esp,0x8 ; adjusting stack (2 int parameters)
mov [ebp-0x8],eax ; save result to local variable
xor eax,eax ; return value (0)
pop edi ; restoring registers
pop esi ; (in reverse order)
pop ebx ;
add esp,0xcc ; clearing stack
cmp ebp,esp ; ESP == EBP ?
call FunctionParameters!ILT+935(__RTC_CheckEsp) (004113ac)
mov esp,ebp ; restoring previous stack pointer
pop ebp ; restoring previous stack frame
ret ; return 0
```

### FunctionParameters!arithmetic:

```
push ebp	; establishing stack frame
mov ebp, esp	;
sub esp, 0xC0	; creating stack frame for locals
push ebx	; saving registers that might be used
push esi	; outside
push edi	;
lea edi, [ebp-0xC0]	; getting the lowest address of stack frame
mov ecx, 0x30	; filling stack frame with 0xCC
mov eax, 0xCCCCCCCC	;
rep stosd	;
mov eax, [ebp+0xC]	; eax := [b]
add eax, [ebp+0x8]	; eax += [a]
mov [ebp+0xC], eax	; [b] := eax (b = b + a)
mov eax, [ebp+0x8]	; eax := [a]
add eax, 0x1	; eax := eax + 1
mov [ebp+0x8], eax	; [a] := eax (++a)
mov eax, [ebp+0x8]	; eax := [a]
imul eax, [ebp+0xC]	; eax := eax * [b]
mov [ebp+0xC], eax	; [b] := eax (b = a * b)
mov eax, [ebp+0xC]	; eax := [b] (return value, b)
pop edi	; restoring registers
pop esi	; (in reverse order)
pop ebx	;
mov esp, ebp	; restoring previous stack pointer
pop ebp	; restoring previous stack frame
ret	; return (return value, b)
```

我们可以在第一个算术计算地址设置断点，并检查 ESP 寄存器指向的原始栈数据：

```
0:000> .asm no_code_bytes
Assembly options: no_code_bytes
0:000> uf arithmetic
FunctionParameters!arithmetic [c:\wdpf\functionparameters\arithmetic.cpp @ 3]:
 3 0042d630 push ebp
 3 0042d631 mov ebp,esp
 3 0042d633 sub esp,0C0h
 3 0042d639 push ebx
 3 0042d63a push esi
 3 0042d63b push edi
 3 0042d63c lea edi,[ebp-0C0h]
 3 0042d642 mov ecx,30h
 3 0042d647 mov eax,0CCCCCCCCh
 3 0042d64c rep stos dword ptr es:[edi]
 4 0042d64e mov eax,dword ptr [ebp+0Ch]
 4 0042d651 add eax,dword ptr [ebp+8]
 4 0042d654 mov dword ptr [ebp+0Ch],eax
 5 0042d657 mov eax,dword ptr [ebp+8]
 5 0042d65a add eax,1
 5 0042d65d mov dword ptr [ebp+8],eax
 6 0042d660 mov eax,dword ptr [ebp+8]
 6 0042d663 imul eax,dword ptr [ebp+0Ch]
 6 0042d667 mov dword ptr [ebp+0Ch],eax
 8 0042d66a mov eax,dword ptr [ebp+0Ch]
 9 0042d66d pop edi
 9 0042d66e pop esi
 9 0042d66f pop ebx
 9 0042d670 mov esp,ebp
 9 0042d672 pop ebp
 9 0042d673 ret

0:000> bp 0042d64e

0:000> g
Breakpoint 1 hit
eax=cccccccc ebx=7ffda000 ecx=00000000 edx=00333140 esi=00cef77c edi=0012fe84
eip=0042d64e esp=0012fdb8 ebp=0012fe84 iopl=0 nv up ei pl nz na po nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000202
FunctionParameters!arithmetic+0x1e:
0042d64e mov eax,dword ptr [ebp+0Ch] ss:0023:0012fe90=00000001
0:000> dds esp 140
0012fdb8 0012ff6c ; saved EDI
0012fdbc 00cef77c ; ESI
0012fdc0 7ffda000 ; EBX
0012fdc4 cccccccc
0012fdc8 cccccccc
0012fdcc cccccccc
0012fdd0 cccccccc
0012fdd4 cccccccc
0012fdd8 cccccccc
0012fddc cccccccc
0012fde0 cccccccc
0012fde4 cccccccc
0012fde8 cccccccc
0012fdec cccccccc
0012fdf0 cccccccc
0012fdf4 cccccccc
0012fdf8 cccccccc
0012fdfc cccccccc
0012fe00 cccccccc
0012fe04 cccccccc
0012fe08 cccccccc
0012fe0c cccccccc
0012fe10 cccccccc
0012fe14 cccccccc
0012fe18 cccccccc
0012fe1c cccccccc
0012fe20 cccccccc
0012fe24 cccccccc
0012fe28 cccccccc
0012fe2c cccccccc
0012fe30 cccccccc
0012fe34 cccccccc
0012fe38 cccccccc
0012fe3c cccccccc
0012fe40 cccccccc
0012fe44 cccccccc
0012fe48 cccccccc
0012fe4c cccccccc
0012fe50 cccccccc
0012fe54 cccccccc
0012fe58 cccccccc
0012fe5c cccccccc
0012fe60 cccccccc
0012fe64 cccccccc
0012fe68 cccccccc
0012fe6c cccccccc
0012fe70 cccccccc
0012fe74 cccccccc
0012fe78 cccccccc
0012fe7c cccccccc
0012fe80 cccccccc
0012fe84 0012ff6c ; previous EBP
0012fe88 0042d6b7 FunctionParameters!main+0x27
[c:\wdf\Functionparameters\functionparameters.cpp @ 5] ; return address
0012fe8c 00000001 ; parameter 1
0012fe90 00000001 ; parameter 2
0012fe94 08cef6f2
0012fe98 08cef77c
0012fe9c 7ffda000
0012fea0 cccccccc
0012fea4 cccccccc
0012fea8 cccccccc
0012feac cccccccc
0012feb0 cccccccc
0012feb4 cccccccc
```

### 启用 FPO 的发布版本

FunctionParameters.exe 的发布版本已启用 FPO 进行编译，以下是带注释的相应代码反汇编：

```
FunctionParameters!main:
push 0x1        ; parameter 2
push 0x1        ; parameter 1
call FunctionParameters!arithmetic (00401010)
add esp,0x8     ; adjusting stack
xor eax,eax     ; return result 0
ret

FunctionParameters!arithmetic:
mov eax,[esp+0x4]   ; eax := [b]
mov ecx,[esp+0x8]   ; ecx := [a]
add ecx,eax         ; ecx := ecx + eax
inc eax             ; eax := eax + 1
imul eax,ecx        ; eax := eax * ecx
ret                 ; return result in eax
```




### Cdecl 调用约定

查看图片和带注释的汇编语言代码时，我们看到函数参数是从右到左传递的，且调用者负责在调用被调函数后调整栈。这便是 C 和 C++ 中所谓的 **cdecl** 调用约定。它允许调用带有可变数量参数的函数，例如 printf 和 scanf：

```
printf("result = %d", nVal);
```

下面是对应的栈内存布局：

```
EBP -> Previous EBP
        Return address
        The address of "" string
        The value of nVal variable
```

另一个 C 代码示例及其对应的栈内存布局如下：

```
printf("left: %d right: %d top: %d bottom: %d", nLeft, nRight, nTop,
        nBottom);
```

```
EBP -> Previous EBP
        Return address
        The address of "" string
        The value of nLeft variable
        The value of nRight variable
        The value of nTop variable
        The value of nBottom variable
```

### 参数不匹配问题

为了说明理解栈内存布局的重要性，请考虑这个典型的接口不匹配问题。函数 main 带有两个参数调用 func：

```
// main.c
int main ()
{
    int locVar;
    func (1, 2);
    return 0;
}
```

调用者期望被调函数 func 看到如下栈内存布局：

```
EBP -> Previous EBP
    Return address
    1
    2
    locVar
```

然而，被调函数期望有 3 个参数而不是 2 个：

```
// func.c
int func (int a, int b, int c)
{
    // code to use parameters
    return 0;
}
```

Func 代码看到如下栈内存布局：

```
EBP -> Previous EBP
    Return address
    a
    b
    c
```

我们可以看到参数 c 与 main 函数的局部变量 locVar 重合，这显然是一个软件缺陷（bug）。

## 第 x86.12 章：更多指令

### CPU 标志寄存器

除了寄存器外，CPU 还包含一个特殊的 32 位 EFLAGS 寄存器，其中某些位会响应算术和其他操作而被设置或清除。某些位值可以由独立的机器指令操作，它们的值会影响代码执行。

例如，DF 位（方向标志）决定内存复制操作的方向，可由 STD 指令设置，由 CLD 指令清除。其默认值为 0，位置如图 x86.12.1 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_164_0.png)

图 x86.12.1

### 填充内存的最快方式

这是通过 STOSD 指令完成的，该指令将 EAX 中的双字值存储到地址位于 EDI 寄存器中的内存位置（“D”表示目标）。将 EAX 中的值传输到内存后，指令将 EDI 加 4，如果 DF 标志为 0，则 EDI 寄存器现在指向内存中的下一个双字。如果 DF 标志为 1，则 EDI 值减 4，EDI 现在指向内存中的前一个双字。

如果在任何指令前加上 REP 前缀，会导致该指令重复执行，直到 ECX 寄存器中的值递减到 0。例如，我们可以编写非常简单的代码，理论上应该将“所有内存”清零（实际上会因访问违规而陷入困境）：

```
xor eax, eax        ; fill with 0
mov edi, 0          ; starting address or xor edi, edi
mov ecx, 0xffffffff / 4 ; 0x3fffffff dwords
rep stosd
```

以下是 REP STOSD 的伪代码：

```
WHILE (ECX != 0)
{
    [EDI] := EAX

    IF DF = 0 THEN
        EDI := EDI + 4
    ELSE
        EDI := EDI - 4

    ECX := ECX - 1
}
```

擦除 16 字节（4x4）的简单示例如图 x86.12.2 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_166_0.png)

图 x86.12.2

### 测试是否为 0

如果指令结果为 0，EFLAGS 寄存器中的 ZF 位将被设置为 1，否则将被清除。该位受以下指令影响：

- 算术指令（例如，ADD、SUB、MUL）
- 逻辑比较指令（TEST）
- “算术”比较指令（CMP）

ZF 位的位置如图 x86.12.3 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_167_0.png)

图 x86.12.3

### TEST - 逻辑比较

该指令计算两个操作数之间的按位逻辑 AND，并根据计算结果（结果被丢弃）设置标志（包括 ZF）：

```
TEST reg/mem, reg/imm
```

示例：

```
TEST EDX, EDX
```

假设 EDX 寄存器包含 4（100<sub>bin</sub>）

```
100<sub>bin</sub> AND 100<sub>bin</sub> = 100<sub>bin</sub> != 0 (ZF is cleared)
```

```
TEST EDX, 1
```

假设 EDX 包含 0（0<sub>bin</sub>）

```
0<sub>bin</sub> AND 1<sub>bin</sub> = 0<sub>bin</sub> == 0 (ZF is set)
```

以下是 TEST 指令的伪代码（与 ZF 位无关的细节已省略）：

```
TEMP := OPERAND1 AND OPERAND2
IF TEMP = 0 THEN
    ZF := 1
ELSE
    ZF := 0
```

### CMP – 比较两个操作数

该指令将第一个操作数与第二个操作数进行比较，并根据计算结果（结果被丢弃）设置标志（包括 ZF）。比较是通过用第一个操作数减去第二个操作数来执行的（类似于 SUB 指令：SUB EAX, 4）。

```
CMP reg/mem, reg/imm
```

```
CMP reg, reg/mem/imm
```

示例：

```
CMP EDI, 0
```

假设 EDI 包含 0

```
0 - 0 == 0 (ZF is set)
```

```
CMP EAX, 16
```

假设 EAX 包含 4hex

```
4hex - 16hex = FFFFFFFEhex != 0 (ZF is cleared)
```

```
4dec - 22dec = -18dec
```

以下是 CMP 指令的伪代码（与 ZF 位无关的细节已省略）：

```
TEMP := OPERAND1 - OPERAND2
IF TEMP = 0 THEN
    ZF := 1
ELSE
    ZF := 0
```

CMP 指令等效于以下伪代码序列：

```
TEMP := OPERAND1
SUB TEMP, OPERAND2
```

### TEST 还是 CMP？

如果我们想测试是否为零，它们是等效的，但 CMP 指令会影响更多标志：

```
TEST EAX, EAX
```

```
CMP EAX, 0
```

CMP 指令用于比较不等式（TEST 指令不能在此处使用）：

```
CMP EAX, 0 ; > 0 or < 0 ?
```

TEST 指令用于查看单个位是否被设置：

```
TEST EAX, 2 ; 2 == 0010bin or in C language: if (var & 0x2)
```

当 EAX 的值为 2 时的示例：

```
TEST EAX, 4 ; 0010bin AND 0100bin = 0000bin (ZF is set)
```

```
TEST EAX, 6 ; 0010bin AND 0110bin = 0010bin (ZF is cleared)
```

### 条件跳转

请考虑以下两个 C 或 C++ 代码片段：

```
if (a == 0)             if (a != 0)
{                       {
    ++a;                    ++a;
}                       }
else                    else
{                       {
    --a;                    --a;
}                       }
```

CPU 按顺序获取指令，因此我们必须告诉 CPU，如果满足某个条件（或不满足），我们希望跳过某些指令，例如，如果 a != 0。

JNZ（不为零时跳转）和 JZ（为零时跳转）测试 ZF 标志，如果 JNZ 的 ZF 位被清除或 JZ 的 ZF 位被置位，则更改 EIP。以下汇编语言代码与上述 C/C++ 代码等效：

```
CMP [A], 0              MOV EAX, [A]
JNZ label1              TEST EAX, EAX
INC [A]                 JZ label1
JMP label2              INC EAX
label1:                 JMP label2
label1:                 label1:
DEC [A]                 DEC EAX
label2:                 label2:
```

### 寄存器结构

32 位寄存器具有 16 位传统结构，允许我们寻址其低 16 位和两个 8 位部分，如图 x86.12.4 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_172_0.png)

图 x86.12.4

### 函数返回值

许多函数通过 EAX 寄存器返回值。例如：

```
int func();
```

返回值在 EAX 中

```
bool func();
```

返回值在 AL 中

注意：bool 值在内存中占用一个字节。

### 使用字节寄存器

假设 AL 寄存器中有一个字节值，我们想将此值加到 ECX 寄存器。但是，我们不知道完整 EAX 寄存器的其他部分包含什么值。我们不能使用以下指令：

```
MOV EBX, AL ; operand size conflict
```

建议的伪代码解决方案：

```
EBX := AL
ECX := ECX + EBX
```

或

```
EAX := AL
ECX := ECX + EAX
```

我们只能对源和目标使用操作数大小相同的 MOV 指令，例如：

```
MOV BL, AL
MOV byte ptr [b], AL ; in C: static bool b = func()
```

对于此任务，有一个特殊的 MOVZX（带零扩展移动）指令，它用第二个操作数的内容替换第一个操作数的内容，同时用零填充其余位：

```
MOVZX reg, reg/mem
```

因此，我们的任务解决方案变得非常简单：

```
MOVZX EBX, AL
ADD ECX, EBX
```

我们也可以重用 EAX 寄存器：

```
MOVZX EAX, AL
ADD ECX, EAX
```





## 第 x86.13 章：函数指针参数

### "FunctionPointerParameters" 项目

这是我们的最终项目，可以从以下网址下载：

http://patterndiagnostics.com/Training/PFWDD/R/x86/Chapter13/FunctionPointerParameters.zip

项目源代码摘要：

```
// FunctionParameters.cpp
int main(int argc, char* argv[])
{
    int a, b;

    printf("Enter a and b: ");
    scanf("%d %d", &a, &b);

    if (arithmetic (a, &b))
    {
        printf("Result = %d", b);
    }

    return 0;
}

// Arithmetic.cpp
bool arithmetic (int a, int *b)
{
    if (!b)
    {
        return false;
    }

    *b = *b + a;
    ++a;
    *b = a * *b;

    return true;
}
```

### 带注释的反汇编

以下是来自 Debug 可执行文件的带注释反汇编。FPO 优化已禁用。

```
FunctionParameters!main:
push ebp ; establishing stack frame
mov ebp,esp ;
sub esp,0xd8 ; creating stack frame for locals
push ebx ; saving registers that might be used
push esi ; outside
push edi ;
lea edi,[ebp-0xd8] ; getting the lowest address of stack frame
mov ecx,0x36 ; filling stack frame with 0xCC
mov eax,0xcccccccc ;
rep stosd ;
push 0x427034 ; address of "Enter a and b: " string
call FunctionParameters!ILT+1285(_printf) (0041150a)
add esp,0x4 ; adjust stack pointer (1 parameter)
lea eax,[ebp-0x14] ; address of b
push eax ;
lea ecx,[ebp-0x8] ; address of a
push ecx ;
push 0x42702c ; address of "%d %d" string
call FunctionParameters!ILT+990(_scanf) (004113e3)
add esp,0xc ; adjust stack pointer (3 parameters,
; 3*4 = 12 bytes, 0xc in hexadecimal)
lea eax,[ebp-0x14] ; address of b
push eax ;
mov ecx,[ebp-0x8] ; value of a
push ecx ;
call FunctionParameters!ILT+535(?arithmeticYA_NHPAHZ) (0041121c)
add esp,0x8 ; adjust stack pointer (2 parameters)
movzx edx,al ; bool result from arithmetic
test edx,edx ; testing for zero
jz FunctionParameters!main+0x68 (00411bf8)
mov eax,[ebp-0x14] ; value of b
push eax ;
push 0x42701c ; address of "Result = %d" string
call FunctionParameters!ILT+1285(_printf) (0041150a)
add             esp,0x8             ; adjust stack pointer (2 variables)
00411bf8:
xor             eax,eax             ; return result 0
push            edx                 ; saving register ?
mov             ecx,ebp             ; passing parameter via ecx
push            eax                 ; saving register ?
lea             edx,[FunctionParameters!main+0x8f (00411c1f)] ; probably address
                                          ; of information about stack frame
call            FunctionParameters!ILT+455(_RTC_CheckStackVars) (004111cc)
pop             eax                 ; restoring registers
pop             edx                 ;
pop             edi                 ;
pop             esi                 ;
pop             ebx                 ;
add             esp,0xd8            ; adjusting stack pointer
cmp             ebp,esp             ; ESP == EBP ?
call            FunctionParameters!ILT+1035(_RTC_CheckEsp) (00411410)
mov             esp,ebp             ; restoring previous stack pointer
pop             ebp                 ; restoring previous stack frame
ret                                   ; return

FunctionParameters!arithmetic:
push            ebp
mov             ebp,esp
sub             esp,0xc0
push            ebx
push            esi
push            edi
lea             edi,[ebp-0xc0]
mov             ecx,0x30
mov             eax,0xcccccccc
rep             stosd
cmp             dword ptr [ebp+0xc],0x0 ; &b == 0 ?
jnz             FunctionParameters!arithmetic+0x28 (00411b48)
xor             al,al               ; return bool value false (0)
jmp             FunctionParameters!arithmetic+0x4e (00411b6e)
00411b48:
mov             eax,[ebp+0xc]       ; eax := address of b
mov             ecx,[eax]
add     ecx, [ebp+0x8]        ; ecx := ecx + [a]  (in C: t = *b + a)
mov     edx, [ebp+0xc]        ; edx := address of b
mov     [edx], ecx            ; (in C: *b := t)
mov     eax, [ebp+0x8]        ; eax := [a]  (in C: t = *a)
add     eax, 0x1              ; [a] := eax
mov     [ebp+0x8], eax        ; eax := address of b
mov     eax, [ebp+0xc]        ; eax := address of b
mov     ecx, [ebp+0x8]        ; ecx := [a]
imul    ecx, [eax]            ; ecx := ecx * [b]  (in C: t = a * *b)
mov     edx, [ebp+0xc]        ; edx := address of b
mov     [edx], ecx            ; (in C: *b = t)
mov     al, 0x1               ; return bool value true (1)
00411b6e:
pop     edi
pop     esi
pop     ebx
mov     esp, ebp
pop     ebp
ret
```

### 局部变量的动态寻址

以下是来自 Release 可执行文件的带注释反汇编。已启用 FPO 优化，这提供了通过 ESP 寄存器进行动态变量寻址的绝佳示例。

```
FunctionParameters!main:
sub     esp,0x8             ; allocating room for local variables
push    0x408110            ; address of "Enter a and b: "
call    FunctionParameters!printf (00401085)
lea     eax,[esp+0x4]       ; address of b ([ESP + 0 + 4])
push    eax
lea     ecx,[esp+0xc]       ; address of a ([ESP + 4 + 8])
push    ecx
push    0x408108            ; address of "%d %d"
call    FunctionParameters!scanf (0040106e)
mov     eax,[esp+0x14]      ; value of a ([ESP + 4 + 10])
lea     edx,[esp+0x10]      ; address of b ([ESP + 0 + 10])
push    edx
push    eax
call    FunctionParameters!arithmetic (00401000)
add     esp,0x18            ; adjusting stack after all pushes
test    al,al               ; al == 0 ?
jz      FunctionParameters!main+0x48 (00401068)
mov     ecx,[esp]           ; address of b ([ESP + 0])
push    ecx
push    0x4080fc            ; address of "Result = %d"
call    FunctionParameters!printf (00401085)
add     esp,0x8             ; adjust stack pointer (2 parameters)
00401068:
xor     eax,eax             ; return value 0
add     esp,0x8             ; adjust stack pointer (local variables)
ret

FunctionParameters!arithmetic:
mov     eax,[esp+0x8]     ; address of b
test    eax,eax           ; b == 0 ?
jnz     FunctionParameters!arithmetic+0xb (0040100b)
xor     al,al             ; return value false (0)
ret

0040100b:
mov     edx,[eax]         ; edx := [b] (in C: *b)
mov     ecx,[esp+0x4]     ; ecx := [a]
add     edx,ecx
inc     ecx
imul    edx,ecx
mov     [eax],edx         ; [b] := edx
mov     al,0x1            ; return value true (1)
ret
```

## 第 x86.14 章：代码反汇编模式总结

本章总结了在阅读本书过程中遇到的各种模式。

### 函数序言 / 尾声

#### 函数序言

```
push ebp
mov ebp,esp
```

#### 函数尾声

```
mov esp,ebp
pop ebp
ret [number]
```

在一些旧的遗留代码中，这等同于：

```
leave
ret [number]
```

了解序言可以帮助识别符号文件或函数起始地址不正确的情况。例如，假设你有以下堆栈跟踪：

```
func3+0x5F
func2+0x8F
func+0x20
```

如果我们反汇编 func2 函数并发现它不是以序言开头，则可能假设堆栈跟踪需要更多关注：

```
0:000> u func2 func2+0x8F
add ecx, 10
mov eax, [ebx+10]
push ebp
mov ebp, esp
...
```

### 参数传递

#### 局部变量地址

```
[ebp - XXX]
```

#### 函数参数地址

```
[ebp + XXX]
```

有用的记忆法：先压入参数（+，向上）再使用局部变量（-，向下）。

#### 静态/全局变量地址（或字符串常量）

```
push 0x427034
```

#### 局部变量与局部变量地址

```
mov reg,[ebp-XXX]
push reg ; 局部变量
...
call func
```

```
lea reg,[ebp-XXX]
push reg ; 局部变量地址
...
call func
```

### LEA（加载有效地址）

以下指令

```
lea eax,[ebp-0x8]
```

等效于以下算术序列：

```
mov eax,ebp
sub eax,0x8
```

### 访问参数和局部变量

#### 访问 DWORD 参数

```
mov eax, [ebp+0x8]
add eax, 0x1
```

#### 访问指向 DWORD 值的指针

```
lea eax, [ebp+0x8]
mov eax, [eax]
add eax, 0x1
```

#### 访问局部 DWORD 值

```
mov eax, [ebp-0x8]
add eax, 0x1
```

#### 访问指向 DWORD 局部变量的指针

```
lea eax, [ebp-0x8]
mov eax, [eax]
add eax, 0x1
```





## Chapter x64.1: 内存、寄存器和简单算术

### 理想化计算机中的内存和寄存器

计算机内存由一系列内存单元组成，每个单元都有一个唯一的地址（位置）。每个单元包含一个"数字"。我们将这些"数字"称为地址（位置）处的内容。内存访问比算术指令慢，为了改进这一点，需要所谓的寄存器来加速需要内存存储临时结果的复杂操作。我们也可以将它们视为独立的内存单元。寄存器的名称就是其地址。

| 地址（位置） | 值 |
| :--- | :--- |
| 100 | 0 |
| 101 | 0 |
| 102 | 1 |
| 104 | 1 |
| 105 | 2 |
| 106 | 0 |

- 寄存器 1: 0
- 寄存器 2: 10

图 x64.1.1

### Intel 64位PC中的内存和寄存器

这里，包含整数值的内存位置的地址通常相差4或8，我们还展示了名为RAX和RCX的2个寄存器。它们的前半部分分别称为EAX和ECX。

| 地址（位置） | 值 |
|---|---|
| 100 | 0 |
| 104 | 0 |
| 108 | 1 |
| 112 | 1 |
| 116 | 2 |
| 120 | 0 |

寄存器 RAX: 0 (EAX)
寄存器 RCX: 10 (ECX)

图 x64.1.2

由于内存单元包含“数字”，我们从简单算术开始，要求PC计算两个数字的和，以查看内存和寄存器如何改变它们的值。我们将我们的项目称为“算术”。

### “算术”项目：内存布局和寄存器

对于我们的项目，我们有两个我们称之为“a”和“b”的内存地址（位置）。我们可以将“a”和“b”视为各自地址（位置）的名称。现在我们引入一种特殊的表示法，其中[a]表示内存地址（位置）“a”处的内容。如果我们使用C或C++语言编写我们的项目，我们将内存位置“a”和“b”声明和定义为：

```
static int a, b;
```

默认情况下，当我们加载程序时，静态内存位置会被填充为零，我们可以在加载程序后描绘我们的初始内存布局，如图x64.1.3所示。在x64 Windows中地址长度是两倍，为了可读性，它们以“~”字符分为两半显示。

![](img/05e7aa1d2978b09bed405ae37ede5062_188_0.png)

图 x64.1.3

### “算术”项目：一个计算机程序

我们可以将计算机程序视为操作内存单元和寄存器内容的一系列指令。例如，加法操作：将内存单元№12的内容加到内存单元№14的内容。在我们的伪代码中，我们可以写：

```
[14] := [14] + [12]
```

我们第一个伪代码程序显示在表格的左侧：

| [a] := 1<br>[b] := 1<br>[b] := [b] + [a] ; [b] = 2<br>[b] := [b] * 2 ; [b] = 4 | 这里我们放置与伪代码对应的汇编指令。 |
|---|---|

':=' 表示赋值，即用新值替换内存位置（地址）的内容。',' 是注释符号，行的其余部分是注释。'=' 显示内存位置（地址）处的当前值。

提醒一下，用高级编程语言编写的代码由编译器翻译成机器语言。但是，如果其数字代码以称为汇编语言的助记符系统表示，机器语言是可读的。例如，INC [a]，将内存位置a中存储的内容加一。

### "算术"项目：将数字分配给内存位置

提醒一下，“a”表示内存单元的位置（地址），它也是位置（地址）00000001`40081d24的名称（见图x64.1.3）。[a]表示存储在地址“a”处的内容（数字）。

如果我们使用C或C++语言，“a”被称为“变量a”，我们将赋值写为：

```
a = 1;
```

在Intel汇编语言中，我们写：

```
mov [a], 1
```

在WinDbg反汇编输出中，我们看到以下代码，其中变量"a"在其所属的可执行文件（模块）名称后加前缀"!"（在我们的例子中是ArithmeticProject.exe）：

```
mov dword ptr [ArithmeticProject!a (00000001`40081d24)], 1
```

我们在右列显示了我们的伪代码到汇编语言的翻译：

| [a] := 1 | mov dword ptr [a], 1 |
| --- | --- |
| [b] := 1 | mov dword ptr [b], 1 |
| [b] := [b] + [a] ; [b] = 2 | |
| [b] := [b] * 2 ; [b] = 4 | |

注意内存引用[a]和[b]前面的"dword ptr"。这是因为"a"和"b"可以同时指向32位（如EAX或ECX寄存器）和64位内存单元（如RAX和RCX寄存器）。对于寄存器，从它们的名称可以清楚地知道我们使用64位RAX还是32位EAX。但是对于内存地址"a"和"b"，不清楚它们是指64位还是32位单元。我们使用"dword ptr"来消除歧义，并表明我们使用的32位内存单元足以容纳0到4294967295的整数。

执行前两条汇编语言指令后，我们得到如图x64.1.4所示的内存布局。

| 0 |
|---|
| 1 |
| 1 |
| 0 |
| 0 |
| 0 |

寄存器 RAX
0
EAX

位置: b
(地址 00000001'40081d20)

位置: a
(地址 00000001'40081d24)

寄存器 RCX
0
ECX

地址（位置）:
00000001'40081d28

图 x64.1.4

### 将数字分配给寄存器

这与内存赋值类似。我们可以在伪代码中写：

```
register := 1 or register := [a]
```

请注意，当我们引用寄存器内容时，不使用方括号。后一条指令意味着将位置（地址）“a”处的数字分配（复制）到寄存器。

在汇编语言中，我们写：

```
mov eax, 1 ; 1 is copied to the first half of RAX register
mov rax, 1 ; full contents of RAX register are replaced with 1
mov eax, dword ptr [a]
mov rax, [a]
```

在WinDbg反汇编输出中，我们看到以下代码：

```
mov eax, dword ptr [ArithmeticProject!a (00000001`40081d24)]
```

### “算术”项目：将数字添加到内存单元

现在让我们更详细地看一下以下伪代码语句：

```
[b] := [b] + [a]
```

回顾一下，“a”和“b”分别表示位置（地址）00000001'40081d24和00000001'40081d20的名称（见图x64.1.4）。[a]和[b]分别表示地址“a”和“b”处的内容，即存储在那里的一些数字。

在C或C++语言中，我们写以下语句：

```
b = b + a; // or
b += a;
```

在汇编语言中，我们使用ADD指令。由于AMD64和Intel EM64T架构的限制，我们不能在一步（指令）中同时使用两个内存地址，例如 **add [b], [a]**。我们只能使用 **add [b], register** 来将存储在 **register** 中的值添加到内存单元 **b** 的内容。请回顾，这里寄存器本身就像一个临时内存单元：

```
register := [a]
[b] := [b] + register
```

在汇编语言中，我们写：

```
mov eax, dword ptr [a]
add dword ptr [b], eax
```

在WinDbg反汇编输出中，我们看到以下代码：

```
mov eax,dword ptr [ArithmeticProject!a (00000001`40081d24)]
add dword ptr [ArithmeticProject!b (00000001`40081d20)],eax
```

或者我们可以使用两个寄存器：

```
register1 := [a]
register2 := [b]
register2 := register2 + register1
[b] := register2
```

在WinDbg反汇编输出中，我们看到以下代码：

```
mov eax,dword ptr [ArithmeticProject!a (00000001`40081d24)]
mov ecx,dword ptr [ArithmeticProject!b (00000001`40081d20)]
add ecx,eax
mov dword ptr [ArithmeticProject!b (00000001`40081d20)],ecx
```

现在我们可以将我们的伪代码翻译成汇编语言：

| [a] := 1 | mov dword ptr [a], 1 |
|---|---|
| [b] := 1 | mov dword ptr [b], 1 |
| [b] := [b] + [a] ; [b] = 2 | mov eax, dword ptr [a] |
| ; eax = 1 | mov ecx, dword ptr [b] |
| ; ecx = 2 | add ecx, eax |
| | mov dword ptr [b], ecx |
| [b] := [b] * 2 ; [b] = 4 | |

执行ADD和MOV指令后，我们得到如图x64.1.5所示的内存布局。

位置: b
(地址 00000001'40081d20)

位置: a
(地址 00000001'40081d24)

地址（位置）:
00000001'40081d28

| 0 |
|---|
| 2 |
| 1 |
| 0 |
| 0 |
| 0 |

寄存器 RAX

1
EAX

寄存器 RCX

2
ECX

图 x64.1.5





### 在内存和寄存器中递增/递减数字

在伪代码中，这看起来很简单，意思是递增（递减）存储在位置（地址）"a" 处的数字：

```
[a] := [a] + 1
[a] := [a] - 1
```

在 C 或 C++ 语言中，我们可以用三种可能的方式来写这个：

```
a = a + 1; // or
++a; // or
a++;

b = b - 1; // or
--b; // or
b--;
```

在汇编语言中，我们使用 INC 和 DEC 指令并写：

```
inc [a]
inc eax
dec [a]
dec eax
```

在 WinDbg 反汇编输出中，我们看到相同的指令：

```
inc eax
```

或

```
add eax, 1 // a compiler might decide to use ADD instead of INC
```

现在我们将这个额外的递增添加到我们的伪代码及其汇编语言翻译中（这对于后面解释的乘法是必需的）：

| | |
| :--- | :--- |
| `[a] := 1`<br>`[b] := 1`<br>`[b] := [b] + [a] ; [b] = 2`<br>`; eax = 1`<br>`; ecx = 2`<br><br>`eax := eax + 1 ; eax = 2`<br>`[b] := [b] * 2 ; [b] = 4` | `mov dword ptr [a], 1`<br>`mov dword ptr [b], 1`<br>`mov eax, dword ptr [a]`<br>`mov ecx, dword ptr [b]`<br>`add ecx, eax`<br>`mov dword ptr [b], ecx`<br>`add eax, 1` |

在执行 INC 或 ADD 指令后，我们得到如图 x64.1.6 所示的内存布局。

| 地址/位置 | 值 |
|---|---|
| | 0 |
| 位置: b (地址 00000001`40081d20) | 2 |
| 位置: a (地址 00000001`40081d24) | 1 |
| 地址 (位置): 00000001`40081d28 | 0 |
| | 0 |
| | 0 |

| 寄存器 RAX |
|---|
| 2 |
| EAX |

| 寄存器 RCX |
|---|
| 2 |
| ECX |

图 x64.1.6

### 乘数字

在伪代码中我们写：

```
[b] := [b] * 2
```

这意味着我们将位置（地址）"b" 处的数字乘以 2。

在 C 或 C++ 语言中，我们可以用两种方式写这个：

```
b = b * 2; // or
b *= 2;
```

在汇编语言中，我们使用 IMUL（整数乘法）指令并写：

```
imul eax, dword ptr [b]
mov dword ptr [b], eax
```

整个序列意味着 [b] := eax * [b]，并且我们必须将 2 放入 EAX（参见前一节）。幸运的是，EAX 寄存器中已经有 2 了。乘法结果放入寄存器 EAX。

在 WinDbg 反汇编输出中，我们看到以下代码：

```
imul eax,dword ptr [ArithmeticProject!b (00000001`40081d20)]
mov dword ptr [ArithmeticProject!b (00000001`40081d20)],eax
```

现在我们将两个额外的汇编指令添加到我们的伪代码汇编语言翻译中：

| [a] := 1 | mov dword ptr [a], 1 |
| :--- | :--- |
| [b] := 1 | mov dword ptr [b], 1 |
| [b] := [b] + [a] ; [b] = 2 | mov eax, dword ptr [a] |
| ; eax = 1 | mov ecx, dword ptr [b] |
| ; ecx = 2 | add ecx, eax |
| | mov dword ptr [b], ecx |
| eax := eax + 1 ; eax = 2 | add eax, 1 |
| [b] := [b] * 2 ; eax = 4 | imul eax, dword ptr [b] |
| ; [b] = 4 | mov dword ptr [b], eax |

在执行 IMUL 和 MOV 指令后，我们得到如图 x64.1.7 所示的内存布局。

| 地址/位置 | 值 |
|---|---|
| | 0 |
| 位置: b (地址 00000001`40081d20) | 4 |
| 位置: a (地址 00000001`40081d24) | 1 |
| 地址 (位置): 00000001`40081d28 | 0 |
| | 0 |
| | 0 |

| 寄存器 RAX |
|---|
| 4 |
| EAX |

| 寄存器 RCX |
|---|
| 2 |
| ECX |

图 x64.1.7

## 第 x64.2 章：调试和发布二进制文件

### "Arithmetic" 项目：C/C++ 程序

让我们用 C++ 重写我们的 "Arithmetic" 程序。相应的汇编语言指令放在注释中：

```
int a, b;
int main(int argc, char* argv[])
{
    a = 1;       // mov dword ptr [a], 1
    b = 1;       // mov dword ptr [b], 1
    b = b + a;   // mov eax, dword ptr [a]
                 // mov ecx, dword ptr [b]
                 // add ecx, eax
                 // mov dword ptr [b], ecx
    ++a;         // add eax, 1
                 // mov dword ptr [a], eax
    b = a * b;   // imul eax, dword ptr [b]
                 // mov dword ptr [b], eax
                 // results: [a] = 2 and [b] = 4
    return 0;
}
```

如果我们以调试模式编译和链接程序，我们将得到一个可以在 WinDbg 中加载和检查汇编代码的二进制可执行模块。

### 下载和配置 WinDbg 调试器

来自 Windows 调试工具的 WinDbg 可以从 Microsoft 网站下载，或者我们可以使用 windbg.org 指向 Microsoft 下载链接，如图 x64.2.1 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_202_0.png)

对于 x64 章节，我们需要使用 x64 Windows 和 WinDbg (X64) 来调试 64 位应用程序。下载并安装调试工具后，我们启动 WinDbg (X64)，如图 x64.2.2 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_203_0.png)

图 x64.2.2

### WinDbg 反汇编输出 – 调试可执行文件

调试可执行文件可以从以下位置下载：

http://patterndiagnostics.com/Training/PFWDD/x64/Chapter2/ArithmeticProjectC.zip

它位于 ArithmeticProjectC\Debug 子文件夹下。首先我们以管理员身份运行 WinDbg，然后加载 ArithmeticProjectC.exe（菜单 File\Open Executable...），如图 x64.2.3 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_204_0.png)

图 x64.2.3

我们在底部看到一个命令行窗口，可以在其中输入 WinDbg 命令。我们输入的第一个命令是指定下载文件夹，用于存放解释操作系统二进制数据所需的符号文件，如图 x64.2.4 所示。这些文件将在需要时从 Microsoft 互联网符号服务器按需下载。该命令也在 windbg.org 页面上显示，如图 x64.2.1 所示。之后，如果需要，我们还需要执行命令 .reload 从符号服务器重新加载符号。

![](img/05e7aa1d2978b09bed405ae37ede5062_205_0.png)

图 x64.2.4

我们还需要项目的符号文件来解释我们自己的可执行文件中的二进制数据。幸运的是，这个带有 .PDB 文件扩展名的符号文件位于 .EXE 所在的同一文件夹中，我们不需要在这里指定其路径的命令。

接下来，我们在 *main* C++ 函数处设置一个 **断点**，如图 x64.2.5 所示，以允许程序执行在该点停止，并给我们机会检查内存和寄存器。符号文件加载到 WinDbg 后，可以使用像“main”这样的符号名称/函数名称来代替代码内存位置。这是符号文件的一个有用方面：我们可以引用函数名称，而不是指定函数代码驻留的内存地址。由于 ArithmeticProjectC 可执行模块尚未加载，我们以模块/函数格式指定完全限定名称 (ArithmeticProjectC!main)：

![](img/05e7aa1d2978b09bed405ae37ede5062_206_0.png)

图 x64.2.5

然后我们启动程序执行（让它运行），如图 x64.2.6 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_207_0.png)

图 x64.2.6

程序随后在先前设置的断点处停止，如图 x64.2.7 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_208_0.png)

图 x64.2.7

现在我们反汇编 main 函数，如图 x64.2.8 和 x64.2.9 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_209_0.png)

图 x64.2.8

![](img/05e7aa1d2978b09bed405ae37ede5062_210_0.png)

图 x64.2.9

中间列显示我们不感兴趣的二进制代码，我们选择将来不包含它，如图 x64.2.10 所示。

```
Command:
ModLoad: 00000000`77140000 00000000`772e9000   ntdll.dll
ModLoad: 00000000`76f20000 00000000`770f3000   C:\windows\system32\kernel32.dll
ModLoad: 00000000`fd040000 00000000`fd04c000   C:\windows\system32\KERNELBASE.dll
(22e0.2390): Break instruction exception - code 80000003 (first chance)
*** ERROR: Symbol file could not be found.  Defaulted to export symbols for ntdll.dll -
ntdll!LdrpDoDebuggerBreak+0x30:
000007fe`fd77ec70 cc              int     3
0:000> .symfix c:\syms
0:000> .reload
0:000> uf main
Reloading current modules
...
No *.pdb files found at C:\Program Files (x86)\Windows Kits\10\Debuggers\x64\Visuali:
ntdll!LdrpDoDebuggerBreak+0x30:
*** WARNING: Unable to verify checksum for ArithmeticProjectC.exe
0:000> g
Breakpoint 0 hit
ArithmeticProjectC!main:
00000001`40001010 4889542410        mov     qword ptr [rsp+10h],rdx ss:00000000`0012fec8=00000000`40001010
00000001`40001015 4889542418        mov     qword ptr [rsp+18h],rdx
4 00000001`40001015 894c2408        mov     dword ptr [rsp+8],ecx
5 00000001`40001019 57              push    rdi
4 00000001`4000101a 4883ec20        sub     rsp,20h
5 00000001`4000101e 488b0500000000  mov     rax,qword ptr [ArithmeticProjectC!__imp_printf (00000001`40005020)]
7 00000001`40001025 488b0500000000  mov     rax,qword ptr [ArithmeticProjectC!__imp_printf (00000001`40005020)]
8 00000001`4000102c ff1500000000    call    qword ptr [ArithmeticProjectC!__imp_printf (00000001`40005000)]
9 00000001`40001032 8b05d0c08000    mov     eax,dword ptr [ArithmeticProjectC!g (00000001`400080d0)]
9 00000001`40001038 8b0d00000000    mov     ecx,dword ptr [ArithmeticProjectC!g (00000001`40008040)]
9 00000001`4000103e 8b05d0c08000    mov     eax,dword ptr [ArithmeticProjectC!g (00000001`400080d0)]
11 00000001`40001044 8b05dac08000    mov     eax,dword ptr [ArithmeticProjectC!g (00000001`400080d0)]
11 00000001`4000104a 8b0d00000000    mov     ecx,dword ptr [ArithmeticProjectC!g (00000001`40008040)]
11 00000001`40001050 8b05dac08000    mov     eax,dword ptr [ArithmeticProjectC!g (00000001`400080d0)]
13 00000001`40001053 0fb65c0c0800    movzx   edx,byte ptr [ArithmeticProjectC!g (00000001`400080c0)]
13 00000001`4000105a 0fb65c0c0800    movzx   edx,byte ptr [ArithmeticProjectC!g (00000001`400080c0)]
14 00000001`40001061 33db            xor     ebx,ebx
15 00000001`40001063 8b05dac08000    mov     eax,dword ptr [ArithmeticProjectC!g (00000001`400080d0)]
15 00000001`40001069 c3              ret
16 00000001`40001069 c3              ret
asm_no_code_byte
```




我们再次执行反汇编命令，如图 x64.2.11 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_212_0.png)

图 x64.2.11

此处重复格式化的反汇编输出中与我们的 C++ 代码对应的部分（已删除源代码行号）：

```
00000001`4000101a mov dword ptr [ArithmeticProject!Cla (40081d24)],1
00000001`40001024 mov dword ptr [ArithmeticProject!Clb (40081d20)],1
00000001`4000102e mov eax,dword ptr [ArithmeticProject!Cla (40081d24)]
00000001`40001034 mov ecx,dword ptr [ArithmeticProject!Clb (40081d20)]
00000001`4000103a add ecx,eax
00000001`4000103c mov eax,ecx
00000001`4000103e mov dword ptr [ArithmeticProject!Clb (40081d20)],eax
00000001`40001044 mov eax,dword ptr [ArithmeticProject!Cla (40081d24)]
00000001`4000104a add eax,1
00000001`4000104d mov dword ptr [ArithmeticProject!Cla (40081d24)],eax
00000001`40001053 mov eax,dword ptr [ArithmeticProject!Cla (40081d24)]
00000001`40001059 imul eax,dword ptr [ArithmeticProject!Clb (40081d20)]
00000001`40001060 mov dword ptr [ArithmeticProject!Clb (40081d20)],eax
```

我们可以直接将其翻译为上一章中使用的汇编代码，并在注释中放入相应的伪代码：

```
mov dword ptr [a], 1           ; [a] := 1
mov dword ptr [b], 1           ; [b] := 1
mov eax, dword ptr [a]         ; [b] := [b] + [a]
mov ecx, dword ptr [b]         ;
add ecx, eax                   ;
mov eax, ecx                   ;
mov dword ptr [b], eax         ;
mov eax, dword ptr [a]         ; [a] := [a] + 1
add eax, 1                     ;
mov dword ptr [a], eax         ;
mov eax, dword ptr [a]         ; [b] := [b] * [a]
imul eax, dword ptr [b]        ;
mov dword ptr [b], eax         ;
```

### WinDbg 反汇编输出 – Release 可执行文件

如果对位于 ArithmeticProjectC\Release 子文件夹中的可执行文件重复相同的过程，我们将得到以下输出：

```
ArithmeticProjectC!main:
40001000 mov dword ptr [ArithmeticProjectC!a (4000c0c4)],2
4000100a mov dword ptr [ArithmeticProjectC!b (4000c0c0)],4
```

这对应于以下伪代码：

```
mov dword ptr [a], 2 ; [a] := 2
mov dword ptr [b], 4 ; [b] := 4
```

此 Release 可执行文件中我们所有的最终代码都去哪了？如果我们观察，这段代码似乎直接将最终结果放入 [b]。这是为什么呢？答案在于编译器优化。当代码以 Release 模式编译时，Visual C++ 编译器能够直接从简单的 C 源代码中计算出最终结果，并仅生成更新相应内存位置所必需的代码。

## 第 x64.3 章：数字表示

### 数字及其表示

想象一下古代的牧羊人正在尝试数他的羊。他有一定数量的石头（十二块）：

![](img/05e7aa1d2978b09bed405ae37ede5062_216_0.png)

然而他只能数到三，于是将总数分成每组三块的组：

![](img/05e7aa1d2978b09bed405ae37ede5062_216_1.png)

最后一张图是石头数量的一种表示（一种记数法）。我们有一组三组三块石头，外加一组单独的三块石头。如果他能数到十，我们就会看到同一数量石头的不同表示。我们将有一组十块石头和另一组两块石头。

### 十进制表示（基数十）

现在让我们看看，如果能数到十，十二块石头在算术记数法中如何表示。我们有一组十个数加上两个：

```
12_dec = 1 * 10 + 2 or 1 * 10^1 + 2 * 10^0
```

这里是另一个关于一百二十三块石头的练习。我们有一组十乘十块石头，另一组 2 组十块石头，最后一组 3 块石头：

```
123_dec = 1 * 10*10 + 2 * 10 + 3 or 1 * 10^2 + 2 * 10^1 + 3 * 10^0
```

我们可以用以下求和记号将其形式化：

```
N_dec = a_n * 10^n + a_{n-1} * 10^{n-1} + ... + a_2 * 10^2 + a_1 * 10^1 + a_0 * 10^0 0 <= a_i <= 9
```

使用求和符号，我们有这个公式：

```
N_dec = \sum_{i=0}^{n} a_i * 10^i
```

### 三进制表示（基数三）

现在我们回到牧羊人关于十二块石头的例子。我们有一组三乘三块石头，一组三块石头，以及一个空（0）组（如果只有一块石头或有十三块石头而不是十二块，则该组不为空）。我们可以按顺序写下组的数量：110。因此，110 是十二块石头的三进制表示（记数法），它等同于十进制记数法中的 12：

```
12_dec = 1*3^2 + 1*3^1 + 0*3^0

N_dec = a_n*3^n + a_n-1*3^(n-1) + ... + a_2*3^2 + a_1*3^1 + a_0*3^0 ai = 0 or 1 or 2

n
N_dec = \sum_{i=0}^n a_i * 3^i
i=0
```

### 二进制表示（基数二）

在只能数到 2 的情况下，十二块石头会有更多的组：**1100**。因此，1100 是十进制数 12 的二进制表示（记数法）：

```
12_dec = 1*2^3 + 1*2^2 + 0*2^1 + 0*2^0

123_dec = 1*2^6 + 1*2^5 + 1*2^4 + 1*2^3 + 0*2^2 + 1*2^1 + 1*2^0 or 1111011_2

N_dec = a_n*2^n + a_n-1*2^(n-1) + ... + a_2*2^2 + a_1*2^1 + a_0*2^0   a_i = 0 or 1

n

N_dec = \sum_{i=0}^{n} a_i * 2^i
```

### 十六进制表示（基数十六）

如果能数到十六，十二块石头可以装在一组中，但我们需要更多符号：A、B、C、D、E 和 F，分别代表十、十一、十二、十三、十四和十五：

```
12_dec = C in hexadecimal representation (notation)
123_dec = 7B_hex
123_dec = 7*16^1 + 11*16^0

n
N_dec = \sum_{i=0}^{n} a_i * 16^i
```

### 为什么使用十六进制？

考虑用二进制记数法写的这个数：110001010011₂。它在十进制记数法中的等效值是 3155：

```
3155₁₀ = 1*2¹¹ + 1*2¹⁰ + 0*2⁹ + 0*2⁸ + 0*2⁷ + 0*2⁶ + 1*2⁵ + 0*2⁴ + 1*2³ + 0*2² + 1*2¹ + 1*2⁰
```

现在我们将二进制数字分成每组四位，并用十进制和十六进制记数法写下来：

| 1100 | 0101 | 0011 |
| --- | --- | --- |
| 12_dec | 5_dec | 3_dec |
| C_hex | 5_hex | 3_hex |

我们可以看到，十六进制记数法更紧凑，因为每四位二进制数字组对应一个十六进制数。表 x64.3.1 列出了每四位二进制数字组合的十六进制等效值。

在 WinDbg 和其他调试器中，内存地址以十六进制记数法显示。

| 二进制 | 十进制 | 十六进制 |
| :--- | :--- | :--- |
| 0000 | 0 | 0 |
| 0001 | 1 | 1 |
| 0010 | 2 | 2 |
| 0011 | 3 | 3 |
| 0100 | 4 | 4 |
| 0101 | 5 | 5 |
| 0110 | 6 | 6 |
| 0111 | 7 | 7 |
| 1000 | 8 | 8 |
| 1001 | 9 | 9 |
| 1010 | 10 | A |
| 1011 | 11 | B |
| 1100 | 12 | C |
| 1101 | 13 | D |
| 1110 | 14 | E |
| 1111 | 15 | F |

表 x64.3.1

## 第 x64.4 章：指针

### 定义

指针的概念是彻底掌握 Windows 调试所必须深入理解的最重要概念之一。按定义，指针是一个内存单元或处理器寄存器，其中包含另一个内存单元的地址，如图 x64.4.1 所示。它和任何内存单元一样，有自己的地址。有时指针被称为间接地址（与直接地址，即内存单元的地址相对）。通过迭代，我们可以定义另一层间接性，并引入指向指针的指针，即一个内存单元或处理器寄存器，其中包含另一个内存单元的地址，而该内存单元又包含另一个内存单元的地址，以此类推。

![](img/05e7aa1d2978b09bed405ae37ede5062_223_0.png)

图 x64.4.1

### “指针”项目：内存布局与寄存器

在我们的调试项目中，有两个内存地址（位置），"a" 和 "b"。我们可以将 "a" 和 "b" 视为地址（位置）的名称。我们提醒，记法 [a] 表示内存地址（位置）"a" 处的内容。

我们还有用作指向 "a" 和 "b" 的指针的寄存器 RAX 和 RBX。这些寄存器分别包含 "a" 和 "b" 的地址。记法 [RAX] 表示地址存储在寄存器 RAX 中的内存单元的内容。

在 C 和 C++ 语言中，我们声明并定义指向 "a" 和 "b" 的指针：

```
int *a, *b;
```

程序执行前我们的项目内存布局如图 x64.4.2 所示。地址始终占用 64 位内存单元或完整的 64 位寄存器，如 RAX 或 RBX（它们无法放入 EAX、EBX 或 32 位内存单元中）。

![](img/05e7aa1d2978b09bed405ae37ede5062_224_0.png)

图 x64.4.2




### “指针”项目：计算

为了更好地从低级汇编语言角度理解指针，我们使用指向内存的指针而不是直接内存地址，执行第 x64.1 章中的旧算术计算：

```
rax := address a
[rax] := 1       ; [a] = 1
rbx := address b
[rbx] := 1       ; [b] = 1
[rbx] := [rbx] + [rax]
                 ; [b] = 2
[rbx] := [rbx] * 2
                 ; [b] = 4
```

### 使用指针向内存单元赋数

首先，以下伪代码指令序列意味着我们将 RAX 寄存器的内容解释为内存单元的地址，然后向该内存单元赋值：

```
rax := address a
[rax] := 1
```

在 C 语言中，这称为“解引用指针”，我们写：

```
int *a; // declaration and definition of a pointer
*a = 1; // get a memory cell (dereference
// a pointer) and assign a value to it
```

在汇编语言中，我们写：

```
lea rax, a ; load the address a into eax
mov dword ptr [rax], 1 ; use eax as a pointer
```

我们再次看到“dword ptr”前缀，因为整数占用 32 位内存单元。在 x64 Windows 上情况如此：存储整数的内存单元大小是存储地址的内存单元的一半（32 位 vs. 64 位）。

在 WinDbg 反汇编输出中，我们会看到类似这样的内容：

```
00000001`40001010 lea rax,[PointersProject!a (00000001`40004004)]
00000001`40001017 mov dword ptr [rax],1
```

本章的项目可从以下网址下载：

http://patterndiagnostics.com/Training/PFWDD/x64/Chapter4/PointersProject.zip

可执行文件位于 PointersProject 子文件夹中。我们可以将其加载到 WinDbg，并如第 x64.2 章所述反汇编其 main 函数。从现在起，我们将不再看到 WinDbg 窗口的截图，而是命令窗口的输出。

首先，我们在 WinDbg 中使用“文件”\“打开可执行文件...”菜单选项加载 PointersProject.exe，并得到以下输出：

```
Commandline: C:\PF\WXDR\x64\Chapter4\PointersProject\PointersProject.exe
Symbol search path is: *** Invalid ***
********************************************************************************
* Symbol loading may be unreliable without a symbol search path. *
* Use .symfix to have the debugger choose a symbol path. *
* After setting your symbol path, use .reload to refresh symbol locations. *
********************************************************************************
Executable search path is:
ModLoad: 00000001`40000000 00000001`40005000 PointersProject.exe
ModLoad: 00000000`77140000 00000000`772e9000 ntdll.dll
ModLoad: 00000000`76f20000 00000000`7703f000 C:\windows\system32\kernel32.dll
ModLoad: 000007fe`fd400000 000007fe`fdac0000 C:\windows\system32\KERNELBASE.dll
(154.1884): Break instruction exception - code 80000003 (first chance)
*** ERROR: Symbol file could not be found. Defaulted to export symbols for ntdll.dll -
ntdll!CsrSetPriorityClass+0x40:
00000000`771ecb70 cc int 3
```

我们注意到符号搜索路径无效，并通过指定一个位置来纠正此问题，用于从 Microsoft 互联网符号服务器放置所需的符号文件：

```
0:000> .symfix c:\mss
0:000> .reload
```

我们还允许输出寄存器：

```
0:000> .prompt_allow +reg
```

允许在提示符处显示以下信息：
（其他设置可能会影响信息是否实际显示）

- sym - 当前指令的符号
- dis - 当前指令的反汇编
- ea - 当前指令的有效地址
- reg - 寄存器状态
- src - 当前指令的源信息

不允许在提示符处显示以下信息：
- 无

然后我们在 main 函数处设置断点，并运行程序，直到 WinDbg 中断：

```
0:000> bp PointersProject!main

0:000> g
Breakpoint 0 hit
rax=000000007723be30 rbx=0000000000000000 rcx=00000007fffffff000
rdx=0000000140001005 rsi=0000000000000000 rdi=0000000000000000
rip=0000000140001010 rsp=000000000012ff58 rbp=0000000000000000
r8=0000007fffffffd000 r9=0000000140001085 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl zr na po nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000246
PointersProject!main:
00000001`40001010 488d05ed2f0000 lea     rax,[PointersProject!a (00000001`40004004)]
```

为提高可视化清晰度，在反汇编 main 函数之前我们禁用二进制代码的输出：

```
0:000> .asm no_code_bytes
Assembly options: no_code_bytes
```

```
0:000> uf main
PointersProject!main [C:\Dumps\WDPF-X64\PointersProject\PointersProject.asm @ 10]:
 10 00000001`40001010 lea       rax,[PointersProject!a (00000001`40004004)]
 13 00000001`40001017 mov       dword ptr [rax],1
 15 00000001`4000101d lea       rbx,[PointersProject!b (00000001`40004000)]
 16 00000001`40001024 mov       dword ptr [rbx],1
 18 00000001`4000102a mov       eax,dword ptr [rax]
 19 00000001`4000102c add       dword ptr [rbx],eax
 21 00000001`4000102e inc       eax
 23 00000001`40001030 imul      eax,dword ptr [rbx]
 24 00000001`40001033 mov       dword ptr [rbx],eax
 26 00000001`40001035 ret
```

现在我们检查变量“a”和“b”，以使用 **dd**（转储双字）WinDbg 命令验证先前在图 x64.4.2 中显示的内存布局：

```
0:000> dd PointersProject!a 11
00000001`40004004  00000000
```

```
0:000> dd PointersProject!b 11
00000001`40004000  00000000
```

我们还根据图 x64.4.2 清除 RAX 和 RBX 寄存器的值：

```
0:000> r rax = 0
```

```
0:000> r rbx = 0
```

我们可以使用 r WinDbg 命令验证寄存器：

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
00000001`40001010 lea     rax,[PointersProject!a (00000001`40004004)]
```

现在我们使用 t WinDbg 命令执行前四条与我们的伪代码对应的指令（t 命令的输出还显示下一条要执行的指令）：

| rax := 地址 a | lea rax, a |
|---|---|
| [rax] := 1      ; [a] = 1 | mov dword ptr [rax], 1 |
| rbx := 地址 b | lea rbx, b |
| [rbx] := 1      ; [b] = 1 | mov dword ptr [rbx], 1 |
| [rbx] := [rbx] + [rax] | |
|                 ; [b] = 2 | |
| [rbx] := [rbx] * 2 | |
|                 ; [b] = 4 | |

```
0:000> t
rax=0000000140004004 rbx=0000000000000000 rcx=0000007fffffdff000
rdx=0000000140001095 rsi=0000000000000000 rdi=0000000000000000
rip=0000000140001017 rsp=000000000012ff58 rbp=0000000000000000
r8=0000007fffffdff000 r9=0000000140001005 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl zr na po nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000246
PointersProject!main+0x7:
00000001`40001017 mov     dword ptr [rax],1 ds:00000001`40004004=00000000
```

```
0:000> t
rax=0000000140004004 rbx=0000000000000000 rcx=0000007fffffdff000
rdx=0000000140001005 rsi=0000000000000000 rdi=0000000000000000
rip=000000014000101d rsp=000000000012ff58 rbp=0000000000000000
r8=0000007fffffdff000 r9=0000000140001005 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl zr na po nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000246
PointersProject!main+0xd:
00000001`4000101d lea     rbx,[PointersProject!b (00000001`40004000)]
```

```
0:000> t
rax=0000000140004004 rbx=0000000140004000 rcx=0000007fffffdff000
rdx=0000000140001005 rsi=0000000000000000 rdi=0000000000000000
rip=0000000140001024 rsp=000000000012ff58 rbp=0000000000000000
r8=0000007fffffdff000 r9=0000000140001005 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl zr na po nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000246
PointersProject!main+0x14:
00000001`40001024 mov     dword ptr [rbx],1 ds:00000001`40004000=00000000
```





```
0:000> t
rax=0000000140004004 rbx=0000000140004000 rcx=0000007fffffff000
rdx=0000000140001095 rsi=0000000000000000 rdi=0000000000000000
rip=000000014000102a rsp=000000000012ff58 rbp=0000000000000000
r8=0000007fffffff000 r9=0000000140001095 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl zr na po nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000246
PointersProject!main+0x1a:
00000001`4000102a mov eax,dword ptr [rax] ds:00000001`40004004=00000001
```

我们还看到，“a”和“b”的值已按预期发生变化：

```
0:000> dd PointersProject!a 11
00000001`40004004  00000001

0:000> dd PointersProject!b 11
00000001`40004000  00000001
```

这一切都对应于图 x64.4.3 所示的内存布局。

位置: b
(地址 00000001'40004000)

位置: a
(地址 00000001'40004004)

0
1
1
0
0

寄存器 RBX
00000001'40004000

寄存器 RAX
00000001'40004004

### 使用指针相加数字

现在我们来看下一条伪代码语句：

```
[rbx] := [rbx] + [rax]
```

请记住，[rax] 和 [rbx] 表示存储在 RAX 和 RBX CPU 寄存器中的地址（位置）所对应的内存单元的内容。上述语句等效于以下 C 或 C++ 语言表达式，其中“*”运算符表示获取 pa 或 pb 指针所指向的内存内容（也称为指针解引用）：

```
*pb = *pb + *pa;
```

在汇编语言中，我们使用 ADD 指令来表示‘+’运算符，但不能在一条指令中同时使用两个内存地址：

```
add [rbx], [rax]
```

我们只能使用一个内存引用，因此，需要使用另一个寄存器作为临时变量：

```
register := [rax]
[rbx] := [rbx] + register
```

在汇编语言中，我们写下这条指令序列：

```
mov eax, dword ptr [rax]
add dword ptr [rbx], eax
```

在 WinDbg 反汇编输出中，我们确实看到了这些指令：

```
00000001`4000102a mov eax, dword ptr [rax]
00000001`4000102c add dword ptr [rbx], eax
```

我们将它们添加到伪代码表中：

| rax := 地址 a | lea rax, a |
| --- | --- |
| [rax] := 1 ; [a] = 1 | mov dword ptr [rax], 1 |
| rbx := 地址 b | lea rbx, b |
| [rbx] := 1 ; [b] = 1 | mov dword ptr [rbx], 1 |
| [rbx] := [rbx] + [rax] | mov eax, dword ptr [rax] |
| ; [b] = 2 | add dword ptr [rbx], eax |
| [rbx] := [rbx] * 2 | |
| ; [b] = 4 | |

现在我们执行这两条指令（我们提醒，`t` 命令的输出显示在再次使用 `t` 命令时将要执行的下一条指令）：

```
[From the previous output]
rax=0000000140004004 rbx=0000000140004000 rcx=0000007fffffdff000
rdx=0000000140001005 rsi=0000000000000000 rdi=0000000000000000
rip=000000014000102a rsp=000000000012ff58 rbp=0000000000000000
r8=0000007fffffdff000 r9=0000000140001005 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl zr na po nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000246
PointersProject!main+0x1a:
00000001`4000102a mov eax,dword ptr [rax] ds:00000001`40004004=00000001
```

```
0:000> t
rax=0000000000000001 rbx=0000000140004000 rcx=0000007fffffd000
rdx=0000000140001095 rsi=0000000000000000 rdi=0000000000000000
rip=000000014000102c rsp=000000000012ff58 rbp=0000000000000000
r8=0000007fffffd000 r9=0000000140001095 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl zr na po nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000246
PointersProject!main+0x1c:
00000001`4000102c add     dword ptr [rbx],eax   ds:00000001`40004000=00000001
```

```
0:000> t
rax=0000000000000001 rbx=0000000140004000 rcx=0000007fffffd000
rdx=0000000140001095 rsi=0000000000000000 rdi=0000000000000000
rip=000000014000102e rsp=000000000012ff58 rbp=0000000000000000
r8=0000007fffffd000 r9=0000000140001095 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl nz na pe nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000202
PointersProject!main+0x1e:
00000001`4000102e eax
```

我们还检查 b 变量的内存位置，以查看它的值是否真的发生了变化：

```
0:000> dd PointersProject!b 11
00000001`40004000  00000002
```

这一切都对应于图 x64.4.4 所示的内存布局。

位置: b
(地址 00000001'40004000)

位置: a
(地址 00000001'40004004)

0
2
1
0
0

寄存器 RBX
00000001'40004000

寄存器 RAX
1

图 x64.4.4

### 使用指针相乘数字

我们的下一条伪代码语句执行乘法：

```
[rbx] := [rbx] * 2
```

该语句表示将存储在 RBX 寄存器中的地址所对应的内存内容乘以 2。在 C 或 C++ 语言中，我们写出与前一节中看到的加法语句类似的表达式（请注意，“*”运算符有两种不同的含义，指针解引用和乘法）：

```
*pb = *pb * 2; // or
*pb *= 2;
```

后者是一种简写表示法。在汇编语言中，我们使用 IMUL（整数乘法）指令：

```
imul eax, dword ptr [rbx]
```

该指令等效于以下伪代码：

```
eax := eax * [rbx]
```

因此，我们必须将 2 放入 EAX 寄存器，但 EAX 中已经有 1 了，所以在 IMUL 之前使用 INC EAX 指令将 EAX 加 1。

在 WinDbg 反汇编输出中，我们会看到：

```
00000001`4000102e inc eax
00000001`40001030 imul eax,dword ptr [rbx]
00000001`40001033 mov dword ptr [rbx],eax
```

我们将指令添加到伪代码表中：

| rax := 地址 a | lea rax, a |
| :--- | :--- |
| [rax] := 1 ; [a] = 1 | mov dword ptr [rax], 1 |
| rbx := 地址 b | lea rbx, b |
| [rbx] := 1 ; [b] = 1 | mov dword ptr [rbx], 1 |
| [rbx] := [rbx] + [rax] | mov eax, dword ptr [rax] |
| ; [b] = 2 | add dword ptr [rbx], eax |
| [rbx] := [rbx] * 2 | inc eax |
| ; [b] = 4 | imul eax, dword ptr [rbx] |
| | mov dword ptr [rbx], eax |

现在我们执行这些指令（我们提醒，`t` 命令的输出显示在再次使用 `t` 命令时将要执行的下一条指令）：

```
[From the previous output]
0:000> t
rax=0000000000000001 rbx=0000000140004000 rcx=000007fffdfffd00
rdx=0000000140001005 rsi=0000000000000000 rdi=0000000000000000
rip=000000014000102e rsp=000000000012ff58 rbp=0000000000000000
r8=000007fffdfffd00 r9=0000000140001005 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0 nv up ei pl nz na pe nc
cs=0033 ss=002b ds=002b es=002b fs=0053 gs=002b efl=00000202
PointersProject!main+0x1e:
00000001`4000102e inc eax
```

```
0:000> t
rax=0000000000000002 rbx=0000000140004000 rcx=000007fffffffdf000
rdx=0000000140001005 rsi=0000000000000000 rdi=0000000000000000
rip=0000000140001030 rsp=000000000012ff58 rbp=0000000000000000
r8=000007fffffffdf000 r9=0000000140001005 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl nz na pe nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000202
PointersProject!main+0x20:
00000001`40001030 imul eax,dword ptr [rbx] ds:00000001`40004000=00000002
```

```
0:000> t
rax=0000000000000004 rbx=0000000140004000 rcx=000007fffffffdf000
rdx=0000000140001005 rsi=0000000000000000 rdi=0000000000000000
rip=0000000140001033 rsp=000000000012ff58 rbp=0000000000000000
r8=000007fffffffdf000 r9=0000000140001005 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl nz na pe nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000202
PointersProject!main+0x23:
00000001`40001033 mov dword ptr [rbx],eax ds:00000001`40004000=00000002
```

```
0:000> t
rax=0000000000000004 rbx=0000000140004000 rcx=000007fffffffdf000
rdx=0000000140001005 rsi=0000000000000000 rdi=0000000000000000
rip=0000000140001035 rsp=000000000012ff58 rbp=0000000000000000
r8=000007fffffffdf000 r9=0000000140001005 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl nz na pe nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000202
PointersProject!main+0x25:
00000001`40001035 ret
```

我们再次检查 b 变量的内存位置，以查看它的值是否真的发生了变化：

```
0:000> dd PointersProject!b 11
00000001`40004000  00000004
```



这一切都对应于图 x64.4.5 所示的内存布局。

![](img/05e7aa1d2978b09bed405ae37ede5062_240_0.png)

图 x64.4.5。

## 第 x64.5 章：字节、字和双字

### 使用十六进制数

如果我们想在 C 语言中使用十六进制数，我们在其前加上 0x 前缀，例如：

```
a = 12;    // 12dec
a = 0xC;   // Chex
```

在 WinDbg 反汇编输出中，以及输入命令时，数字默认被解释为十六进制，尽管我们仍可以为其加上 0x 前缀。如果我们希望数字被解释为十进制，我们在其前加上 0n 前缀，例如：

```
mov [a], 0n12
mov [a], C
mov [a], 0xC
```

或者使用后缀 'h' 来区分十进制和十六进制，例如：

```
mov [a], 52h
```

### 字节粒度

图 x64.5.1 显示了字节、字、双字和四字在字节粒度方面的区别。我们可以看到，每个连续的大小都是前一个的两倍。

| | 字节 |
|---|---|
| 字节 | 字节 |
| 字 | 字节 | 字节 |
| 双字 | 字节 | 字节 | 字节 | 字节 |
| 四字 | 字节 | 字节 | 字节 | 字节 | 字节 | 字节 | 字节 | 字节 |

图 x64.5.1

### 位粒度

每个字节由 8 位组成。每一位的值为 0 或 1。以下是字节、字、双字和四字的一些示例，显示为位字符串（我们也可以清楚地看到 4 位序列与十六进制数之间的对应关系，表 x64.3.1）：

- 字节
  - C / C++: unsigned char
  - Windows 定义: BYTE, UCHAR, unsigned _int8
  - 8 位
  - 值 0dec - 255dec 或 0hex - FFhex
  - 示例: 12dec 00001100bin 0Chex

- 字
  - C / C++: unsigned short
  - Windows 定义: USHORT, WORD, unsigned _int16
  - 16 位
  - 值 0dec - 65535dec 或 0hex - FFFFhex
  - 示例: 0000000000001100bin 000Chex

- 双字
  - C / C++: unsigned int, unsigned
  - Windows 定义: DWORD, UINT, ULONG, unsigned _int32
  - 32 位
  - 值 0dec - 4294967295dec 或 0hex - FFFFFFFFhex
  - 示例: 00000000000000000000000000001100bin 0000000Chex

- 四字
  - C / C++: unsigned long long
  - Windows 定义: unsigned __int64, QWORD, ULONG_PTR
  - 64 位
  - 值 0dec - 18446744073709551615dec 或 0hex - FFFFFFFFFFFFFFFFhex
  - 示例: 00000000000000000000000000000000000000000000000000000000000000001100bin 00000000000000000000Chex

### 内存布局

内存的最小可寻址元素是字节。在 32 位机器上，最大可寻址元素是双字或 dword；在 64 位机器上，是四字或 qword。在 32 位处理器上，所有通用寄存器都是 32 位的；在 64 位处理器上模拟 32 位模式时，也表现为 32 位，并可容纳双字值。图 x64.5.2 显示了典型的内存布局，图 x64.5.3 显示了一些通用 CPU 寄存器的字节布局。

![](img/05e7aa1d2978b09bed405ae37ede5062_245_0.png)

图 x64.5.2

![](img/05e7aa1d2978b09bed405ae37ede5062_246_0.png)

图 x64.5.3

请记住，内存地址始终是 64 位的，指向 32 位内存单元（如整数）的内存地址也是 64 位的。

## 第 x64.6 章：指向内存的指针

### 再论指针

指针是一个包含另一个内存单元地址的内存单元或寄存器。内存指针本身也有地址，因为它们也是内存单元。在 32 位 Windows 上，指针始终是 32 位的。在 64 位 Windows 上，指针是 64 位的，但在执行 32 位应用程序和服务的模拟模式下除外。

### 寻址类型

如我们在章节 x64.5 中所见，内存单元可以是一个字节、一个字、双字或四字的大小。因此，我们可以有指向字节的指针（byte ptr）、指向字的指针（word ptr）、指向双字的指针（dword ptr）和指向四字的指针（qword ptr）。章节 x64.4 中的 WinDbg 反汇编输出在涉及指向内存的指针且保存 32 位（dword 大小）值的指令中带有 dword ptr 前缀。

以下是一些示例说明：

```
mov byte ptr [rax], 0xFF
```

指令执行前的内存布局如图 x64.6.1 所示，执行后的内存布局如图 x64.6.2 所示。

```
mov word ptr [rax], 0xFF
```

```
mov dword ptr [rax], 0xFF
```

指令执行前的内存布局如图 x64.6.3 所示，执行后的内存布局如图 x64.6.4 所示。我们可以看到，尽管我们只将一个字节 0xFF 指定为 MOV 指令的源操作数，但它会替换内存中双字的其他 3 个字节，因为我们将目标指定为指向 4 个字节的指针，而 0xFF 作为双字实际上是 0x000000FF。因此，我们需要指定 dword ptr 前缀来区分移动双字值和移动字节值。由于我们有 64 位（四字）寄存器，我们需要指定 qword ptr 前缀来区分移动四字值和移动字节值。在以下等效指令中，我们不需要指定 qword ptr 前缀：

```
mov [rax], 0x00000000000000FF
```

但是，如果我们只想移动双字值，我们需要指定 dword ptr 前缀：

```
mov dword ptr [rax], 0xFF
```

这等同于：

```
mov dword ptr [rax], 0x000000FF
```

图 x64.6.5 显示了各种寻址模式的摘要。

### 再论寄存器

RAX、RBX、RCX、RDX 64 位寄存器可用作指向内存的指针。它们包含 x86 32 位寄存器 EAX、EBX、ECX 和 EDX。这些 32 位部分包含旧的 16 位寄存器 AX、BX、CX 和 DX（每个可容纳一个字）。CX 寄存器在汇编语言中常用作循环计数器（Counter）X，对应于 C 和 C++ 代码中的简单循环

```
for (int i = 0; i < N ; ++i)
```

但现代 C 和 C++ 编译器可能会选择使用任何其他寄存器甚至内存位置来实现此目的。

### NULL 指针

地址 0x00000000'00000000 – 0x00000000'0000FFFF 在 Windows 上被专门设为不可访问。如果在驱动程序中执行以下代码，将导致应用程序崩溃或蓝屏（BSOD）：

```
mov rax, 0xF

mov [rax], 1 ; Access violation
```

### 无效指针

存在不同种类的无效指针，当我们尝试解引用它们时会导致访问违例：

- NULL 指针
- 指向不可访问内存的指针
- 写入时指向只读内存的指针

其他指针可能会导致访问违例，也可能不会，其中一些将在后续章节中讨论：

- 指向“随机”内存的指针
- 未初始化的指针，带有从过去代码执行继承的随机值
- 悬空指针

后者指针类似于指向“随机”内存位置的指针，当我们在释放它们指向的内存后忘记将指针变量设置为零（NULL）时就会出现。通过将指针置零，我们指示它们不再指向内存。





### 变量作为指针

假设我们在 C 和 C++ 中声明并定义了两个内存地址（位置）"a" 和 "b"，如下所示：

```
int a, b;
```

这些是普通变量 "a" 和 "b"。此外，我们还可以在 C 和 C++ 中声明并定义另外两个内存地址（位置）"pa" 和 "pb"，如下所示：

```
int *pa, *pb;
```

这里 pa 是指向 int 的指针，换句话说，内存单元 pa 包含另一个存储整数值的内存单元的地址。

### 指针初始化

为了让指针指向内存，我们需要用相应的内存地址对它们进行初始化。以下是典型的 C 或 C++ 代码，可以完成我们需要的操作：

```
int a;       // uninitialized variable
int *pa;     // uninitialized pointer
pa = &a;     // [pa] now contains the address a
int b = 12;  // initialized variable
int *pb = &b;// initialized pointer
```

我们可以看到，指针也是变量，并且在程序执行期间可以改变其值，从而有效地指向不同的内存位置。

### 注意：已初始化和未初始化的数据

关于已初始化和未初始化变量的一些补充信息，值得了解：Windows 上的可执行程序被分为不同的节。其中一个称为 .data，所有全局和静态变量（包括指针）都放在这里。

考虑以下 C 或 C++ 数据定义：

```
int array[1000000]; // size 4,000,000 bytes or 3.8Mb
```

我们预计 .EXE 文件的大小约为 4Mb。然而，磁盘上的程序大小仅为 32Kb。这是因为未初始化的数组仅包含其大小的信息。当我们启动程序时，该数组会根据其大小信息重新创建并填充零。程序在内存中的大小变为约 4Mb。

对于已初始化的数组，磁盘上的程序大小为 4.7Mb：

```
int array[1000000] = { 12 };
```

这是因为该数组被放入了 .data 节，并包含以下整数序列 { 12, 0, 0, 0 ... }。

### 更多伪记法

我们提醒，[a] 表示地址 a 处的内存内容，dword ptr [rax] 表示 RAX 寄存器中存储的地址处的 32 位内存单元内容（此处 RAX 是一个指针）。

我们还引入了一种用于本章及后续章节的附加记法：*[pa] 表示存储在地址 pa 处的地址所指向的内容，称为解引用地址为 pa 的指针。相应的 C 代码类似：

```
int *pa = &a;
int b = *pa;
```

### "MemoryPointers" 项目：内存布局

此项目与第 x64.4 章中的 "Pointers" 项目非常相似。我们在 C 或 C++ 语言中有以下数据声明和定义：

```
int a, b;
int *pa, *pb = &b;
```

项目代码对应以下伪代码和汇编语言：

| 伪代码 | 汇编 |
| :--- | :--- |
| `[pa] := 地址 a` | `lea rax, a` |
| | `mov [pa],rax` |
| `*[pa] := 1 ; [a] = 1` | `mov rax, [pa]` |
| | `mov dword ptr [rax], 1` |
| `*[pb] := 1 ; [b] = 1` | `mov rbx, [pb]` |
| | `mov dword ptr [rbx], 1` |
| `*[pb] := * [pb] + * [pa] ; [b]=2` | `mov ecx, dword ptr [rax]` |
| | `add ecx, dword ptr [rbx]` |
| | `mov dword ptr [rbx], ecx` |

本章的项目可以从以下网址下载：

http://patterndiagnostics.com/Training/PFWDDDR/x64/Chapter6/MemoryPointers.zip

可执行文件位于 MemoryPointers 子文件夹中。我们可以将其加载到 WinDbg 中，并如第 x64.2 章或第 x64.4 章中所述反汇编其 `main` 函数。

首先，我们在 WinDbg 中使用 File\Open Executable... 菜单选项加载 MemoryPointers.exe，并得到以下输出：

```
Microsoft (R) Windows Debugger Version 10.0.10240.9 AMD64
Copyright (c) Microsoft Corporation. All rights reserved.

CommandLine: C:\PFWDX\x64\Chapter6\MemoryPointers\MemoryPointers.exe
Symbol search path is: *** Invalid ***
**********************************************************************
* Symbol loading may be unreliable without a symbol search path. *
* Use .symfix to have the debugger choose a symbol path. *
* After setting your symbol path, use .reload to refresh symbol locations. *
**********************************************************************
Executable search path is:
ModLoad: 00000001`40000000 00000001`4005e000 MemoryPointers.exe
ModLoad: 00000000`77140000 00000000`772e9000 ntdll.dll
ModLoad: 00000000`76f20000 00000000`7703f000 C:\windows\system32\kernel32.dll
ModLoad: 0000007f`fd400000 0000007f`fdbae000 C:\windows\system32\KERNELBASE.dll
(220c.ccc): Break instruction exception - code 80000003 (first chance)
*** ERROR: Symbol file could not be found. Defaulted to export symbols for ntdll.dll -
ntdll!CsrSetPriorityClass+0x40:
00000000`771ecb70 cc int 3
```

我们注意到符号文件搜索路径无效，并通过指定一个位置来纠正此问题，用于从 Microsoft 互联网符号服务器放置所需的符号文件：

```
0:000> .symfix c:\ms
0:000> .reload
```

我们还允许输出寄存器：

```
0:000> .prompt_allow +reg
Allow the following information to be displayed at the prompt:
(Other settings can affect whether the information is actually displayed)
sym - Symbol for current instruction
dis - Disassembly of current instruction
ea - Effective address for current instruction
reg - Register state
src - Source info for current instruction

Do not allow the following information to be displayed at the prompt:
None
```

然后我们在 `main` 函数上设置断点，并运行程序直到 WinDbg 中断：

```
0:000> bp MemoryPointers!main
```

为了可视化清晰度，我们禁用二进制代码的输出：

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

我们反汇编 main 函数：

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

然后我们清除 RAX、RBX 和 RCX 寄存器，以设置易于跟踪的内存布局：

```
0:000> r rax = 0
```

```
0:000> r rbx = 0
```

```
0:000> r rcx = 0
```

```
0:000> r
rax=0000000000000000 rbx=0000000000000000 rcx=0000000000000000
rdx=0000000140001005 rsi=0000000000000000 rdi=0000000000000000
rip=0000000140010100 rsp=000000000012ff58 rbp=0000000000000000
 r8=000007fffffd8000  r9=0000000140001005 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl zr na po nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000246
MemoryPointers!main:
00000001`40001010 lea     rax,[MemoryPointers!a (00000001`40004004)]
```

我们检查 a、b、pa 和 pb 变量的值和地址：

```
0:000> dd MemoryPointers!a 11
00000001`40004004  00000000
```

```
0:000> dd MemoryPointers!b 11
00000001`40004000  00000000
```

对于指针，我们使用 dq (dump quad word) WinDbg 命令：

```
0:000> dq MemoryPointers!pa 11
00000001`40004010  00000000`00000000
```

```
0:000> dq MemoryPointers!pb 11
00000001`40004008  00000001`40004000
```

这对应于执行第一条 LEA 指令之前的内存布局，如图 x64.6.6 所示。




位置 : b
(地址 00000001`40004000)

位置 : a
(地址 00000001`40004004)

位置 : pb
(地址 00000001`40004008)

位置 : pa
(地址 00000001`40004010)

0

0

00000001`40004000

0

0

寄存器 RBX
0

寄存器 RAX
0

寄存器 RCX
0

图 x64.6.6

我们然后逐步执行我们的代码（更改以粗体显示）：

```
0:000> t; t
rax=00000000140004004 rbx=0000000000000000 rcx=0000000000000000
rdx=00000000140001005 rsi=0000000000000000 rdi=0000000000000000
rip=0000000014000101e rsp=000000000012ff58 rbp=0000000000000000
r8=000007fffffd8000 r9=00000000140001005 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl zr na po nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000246
MemoryPointers!main+0xe:
00000001`4000101e mov rax,qword ptr [MemoryPointers!pa (00000001`40004010)]
ds:00000001`40004010={MemoryPointers!la (00000001`40004004)}
```

```
0:000> dq MemoryPointers!pa l1
00000001`40004010  00000001`40004004
```

```
0:000> t; t
rax=00000000140004004 rbx=0000000000000000 rcx=0000000000000000
rdx=00000000140001005 rsi=0000000000000000 rdi=0000000000000000
rip=0000000014000102b rsp=000000000012ff58 rbp=0000000000000000
r8=000007fffffd8000 r9=00000000140001005 r10=0000000000000000
r11=000007fffffd8000 r12=00000000140001005 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl zr na po nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000246
MemoryPointers!main+0x1b:
00000001`4000102b mov rbx,qword ptr [MemoryPointers!pb (00000001`40004008)]
ds:00000001`40004008={MemoryPointers!lb (00000001`40004000)}
```

```
0:000> dd MemoryPointers!la l1
00000001`40004004  00000001
```

我们还可以在寄存器前使用@前缀，将其值解释为指针并解引用它：

```
0:000> dd @rax l1
00000001`40004004  00000001
```

```
0:000> t; t
rax=0000000140040404 rbx=00000000140040400 rcx=0000000000000000
rdx=00000000140001095 rsi=0000000000000000 rdi=0000000000000000
rip=0000000140001038 rsp=000000000012ff58 rbp=0000000000000000
r8=0000007fffffd8000 r9=0000000140001095 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl zr na po nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000246
MemoryPointers!main+0x28:
00000001`40001038 mov ecx,dword ptr [rax]    ds:00000001`40004004=00000001

0:000> dd MemoryPointers!l1 l1
00000001`40004000  00000001

0:000> dd @rbx l1
00000001`40004000  00000001

0:000> t
rax=0000000140040404 rbx=0000000140040400 rcx=0000000000000001
rdx=00000000140001095 rsi=0000000000000000 rdi=0000000000000000
rip=000000014000103a rsp=000000000012ff58 rbp=0000000000000000
r8=0000007fffffd8000 r9=0000000140001095 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl zr na po nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000246
MemoryPointers!main+0x2a:
00000001`4000103a add ecx,dword ptr [rbx]    ds:00000001`40004000=00000001
```

```
0:000> t
rax=0000000140004004 rbx=0000000140004000 rcx=0000000000000002
rdx=0000000140001005 rsi=0000000000000000 rdi=0000000000000000
rip=000000014000103c rsp=000000000012ff58 rbp=0000000000000000
r8=000007fffffd8000 r9=0000000140001005 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl nz na pe nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000202
MemoryPointers!main+0x2c:
00000001`4000103c mov dword ptr [rbx],ecx ds:00000001`40004000=00000001

0:000> t
rax=0000000140004004 rbx=0000000140004000 rcx=0000000000000002
rdx=0000000140001005 rsi=0000000000000000 rdi=0000000000000000
rip=000000014000103e rsp=000000000012ff58 rbp=0000000000000000
r8=000007fffffd8000 r9=0000000140001005 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl nz na pe nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000202
MemoryPointers!main+0x2e:
00000001`4000103e ret

0:000> dd MemoryPointers!b l1
00000001`40004000 00000002

0:000> d @rbx l1
00000001`40004000 00000002
```

最终内存布局和寄存器如图 x64.6.7 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_269_0.png)

图 x64.6.7

## 第 x64.7 章：逻辑指令和 EIP

### 指令格式

我们已经看到汇编语言指令具有统一格式：

```
Opcode operand
```

```
Opcode destination_operand, source_operand
```

操作数可以是寄存器(reg)、内存引用(mem)或某个数字，称为立即数(imm)。典型的表示示例：

```
inc mem/reg
dec mem/reg
add mem/reg, reg/imm
add reg, mem/imm
```

以及一些具体的汇编语言示例：

```
inc dword ptr [rax]
dec byte ptr [a]
add byte ptr [rax], 10
add rax, qword ptr [a]
```

### 逻辑移位指令

除了算术指令外，还有所谓的逻辑移位指令，它们只是将位字符串向左或向右移动。

向左移动：

```
11111111 -> 11111110 ; shift by 1
11111110 -> 11110000 ; shift by 3
shl mem/reg, imm/reg
shl rax, 1
shl byte ptr [rax], 2
```

向右移动：

```
11111111 -> 01111111 ; shift by 1
01111111 -> 00001111 ; shift by 3
shr mem/reg, imm/reg
shr rax, 1
shr byte ptr [rax], 2
```

### 逻辑运算

这里我们回顾您可能早前学过的逻辑运算及相应的真值表。这里我们将True缩写为T，False缩写为F。

### AND

| 1 和 1 = 1 | T 和 T = T |
| 1 和 0 = 0 | T 和 F = F |
| 0 和 1 = 0 | F 和 T = F |
| 0 和 0 = 0 | F 和 F = F |

### OR

| 1 或 1 = 1 | T 或 T = T |
| 1 或 0 = 1 | T 或 F = T |
| 0 或 1 = 1 | F 或 T = T |
| 0 或 0 = 0 | F 或 F = F |

### 清零内存或寄存器

有几种方法可以将零值放入寄存器或内存位置中：

- 1. 移动一个值：
  ```
  mov dword ptr [a], 0
  mov rax, 0
  mov eax, 0
  ```

- 2. 使用异或（XOR）逻辑运算：
  ```
  xor rax, rax
  xor eax, eax
  ```

### XOR

| 1 异或 1 = 0 | T 异或 T = F |
|---|---|
| 1 异或 0 = 1 | T 异或 F = T |
| 0 异或 1 = 1 | F 异或 T = T |
| 0 异或 0 = 0 | F 异或 F = F |

此操作会清除其目标操作数，因为源操作数相同，相同的位会被清除。

### 指令指针

考虑上一章项目中的这两个执行步骤：

```
0:000> t
rax=0000000140004004 rbx=0000000140004000 rcx=0000000000000002
rdx=0000000140001005 rsi=0000000000000000 rdi=0000000000000000
rip=000000014000103c rsp=000000000012ff58 rbp=0000000000000000
r8=000007fffffd8000 r9=00000000140001005 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0
nv up ei pl nz na pe nc
cs=0033 ss=002b ds=002b es=002b fs=0053 gs=002b efl=00000202
MemoryPointers!main+0x2c:
00000001`4000103c mov dword ptr [rbx],ecx ds:00000001`40004000=00000001

0:000> t
rax=0000000140004004 rbx=0000000140004000 rcx=0000000000000002
rdx=0000000140001005 rsi=0000000000000000 rdi=0000000000000000
rip=000000014000103e rsp=000000000012ff58 rbp=0000000000000000
r8=000007fffffd8000 r9=00000000140001005 r10=0000000000000000
r11=0000000000000000 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0
nv up ei pl nz na pe nc
cs=0033 ss=002b ds=002b es=002b fs=0053 gs=002b efl=00000202
MemoryPointers!main+0x2e:
00000001`4000103e ret
```

当在地址00000001`4000103c处执行MOV指令时，另一个CPU寄存器RIP指向要执行的下一条指令，地址为00000001`4000103e。如图 x64.7.1 所示。




```
00000001`40001034   01
00000001`40001035   00
00000001`40001036   00
00000001`40001037   00
00000001`40001038   8b
00000001`40001039   08
00000001`4000103a   03
00000001`4000103b   0b
00000001`4000103c   89
00000001`4000103d   0b
00000001`4000103e   c3
00000001`4000103f   cc
00000001`40001040   cc
```

RIP
00000001`4000103e

当前执行指令：mov dword ptr [rbx], ecx
下一条指令：ret

图 x64.7.1

### 注意：代码节

回顾在 x64.6 章中我们讨论过 .data 节，程序数据存放于此。程序代码存放于 .text 节。

ldh WinDbg 命令列出各个程序节及其信息：

```
0:000> ldh MemoryPointers

File Type: EXECUTABLE IMAGE
FILE HEADER VALUES
  8664 machine (X64)
  3 number of sections

4A6B1D5A time date stamp Sat Jul 25 15:57:30 2009

  0 file pointer to symbol table
  0 number of symbols
F0 size of optional header
23 characteristics
    Relocations stripped
    Executable
    App can handle >2gb addresses

OPTIONAL HEADER VALUES
  20B magic #
  8.00 linker version
1200 size of code
  600 size of initialized data
  0 size of uninitialized data
1005 address of entry point
1000 base of code
---- new ----

0000000140000000 image base
1000 section alignment
200 file alignment
  3 subsystem (Windows CUI)
4.00 operating system version
0.00 image version
5.02 subsystem version
5000 size of image
400 size of headers
0 checksum
0000000010000000 size of stack reserve
0000000000001000 size of stack commit
0000000000100000 size of heap reserve
0000000000001000 size of heap commit
[Skipped]
```

### 节标题 #1

```
.text name
1048 virtual size
1000 virtual address
1200 size of raw data
400 file pointer to raw data
0 file pointer to relocation table
0 file pointer to line numbers
0 number of relocations
0 number of line numbers
60000020 flags
Code
(no align specified)
Execute Read
[Skipped]
```

### 节标题 #3

```
.data name
11C virtual size
4000 virtual address
200 size of raw data
1A00 file pointer to raw data
0 file pointer to relocation table
0 file pointer to line numbers
0 number of relocations
0 number of line numbers
C0000040 flags
Initialized Data
(no align specified)
Read Write
[Skipped]
```

## 第 x64.8 章：使用指针重建程序

### 反汇编输出示例：无优化

从代码反汇编中重建近似 C 或 C++ 代码的能力在内存转储分析和调试中非常重要。

本章的项目可从以下网址下载：

http://patterndiagnostics.com/Training/PFWDDR/x64/Chapter8/PointersAsVariables.zip

可执行文件位于 PointersAsVariables\Debug 子文件夹中。我们将其加载到 WinDbg 并反汇编其 `main` 函数。

首先，我们使用 WinDbg 中的 File\Open Executable... 菜单选项加载 PointersAsVariables.exe，并得到以下输出：

```
Microsoft (R) Windows Debugger Version 10.0.10240.9 AMD64
Copyright (c) Microsoft Corporation. All rights reserved.

CommandLine: C:\PFWDDR\x64\Chapter8\PointersAsVariables\Debug\PointersAsVariables.exe
Symbol search path is: *** Invalid ***
********************************************************************************
* Symbol loading may be unreliable without a symbol search path. *
* Use .symfix to have the debugger choose a symbol path. *
* After setting your symbol path, use .reload to refresh symbol locations. *
********************************************************************************
Executable search path is:
ModLoad: 00000001`40000000 00000001`4008c000 PointersAsVariables.exe
ModLoad: 00000000`77140000 00000000`772e9000 ntdll.dll
ModLoad: 00000000`76f20000 00000000`7703f000 C:\windows\system32\kernel32.dll
ModLoad: 000007fe`fd400000 000007fe`fdac0000 C:\windows\system32\KERNELBASE.dll
(229c.6f8): Break instruction exception - code 80000003 (first chance)
*** ERROR: Symbol file could not be found. Defaulted to export symbols for ntdll.dll -
ntdll!CsrSetPriorityClass+0x40:
00000000`771ecb70 cc int 3
```

我们注意到符号搜索路径无效，并通过指定从 Microsoft 互联网符号服务器获取所需符号文件的位置来纠正此问题：

```
0:000> .symfix c:\mss

0:000> .reload
```

我们还允许输出寄存器：

```
0:000> .prompt_allow +reg
Allow the following information to be displayed at the prompt:
(Other settings can affect whether the information is actually displayed)
 sym - Symbol for current instruction
 dis - Disassembly of current instruction
 ea - Effective address for current instruction
 reg - Register state
 src - Source info for current instruction
Do not allow the following information to be displayed at the prompt:
None
```

然后我们在 main 函数处设置断点，并运行程序直到 WinDbg 中断：

```
0:000> bp PointersAsVariables!main

0:000> g
Breakpoint 0 hit
rax=0000000000672a10 rbx=0000000000000000 rcx=0000000000000001
rdx=000000000672960 rsi=0000000000000000 rdi=0000000000000000
rip=000000014001010 rsp=00000000012feb8 rbp=0000000000000000
r8=0000000000672a10 r9=0000000000000000 r10=0000000000000000
r11=0000000000000286 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl zr na po nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000246
PointersAsVariables!main:
00000001`40001010 4889542410        mov     qword ptr [rsp+10h],rdx
ss:00000000`0012fec8=0000000000000000
```

接下来我们反汇编 main 函数：

```
0:000> .asm no_code_bytes
Assembly options: no_code_bytes
```

```
0:000> uf main

PointersAsVariables!main [c:\dumps\wpdf-
x64\pointersasvariables\pointersasvariables.cpp @ 5]:
00000001`40001010 mov     qword ptr [rsp+10h],rdx
00000001`40001015 mov     dword ptr [rsp+8],ecx
00000001`40001019 push    rdi
00000001`4000101a lea     rax,[PointersAsVariables!a (00000001`40081d2c)]
00000001`40001021 mov     qword ptr [PointersAsVariables!pa (00000001`40081d20)],rax
00000001`40001028 lea     rax,[PointersAsVariables!b (00000001`40081d28)]
00000001`4000102f mov     qword ptr [PointersAsVariables!pb (00000001`40081d30)],rax
00000001`40001036 mov     rax,qword ptr [PointersAsVariables!pa (00000001`40081d20)]
00000001`4000103d mov     dword ptr [rax],1
00000001`40001043 mov     rax,qword ptr [PointersAsVariables!pb (00000001`40081d30)]
00000001`4000104a mov     dword ptr [rax],1
00000001`40001050 mov     rax,qword ptr [PointersAsVariables!pb (00000001`40081d30)]
00000001`40001057 mov     eax,dword ptr [rax]
00000001`40001059 mov     rcx,qword ptr [PointersAsVariables!pa (00000001`40081d20)]
00000001`40001060 add     eax,dword ptr [rcx]
00000001`40001062 mov     rcx,qword ptr [PointersAsVariables!pb (00000001`40081d30)]
00000001`40001069 mov     dword ptr [rcx],eax
00000001`4000106b mov     rax,qword ptr [PointersAsVariables!pb (00000001`40081d30)]
00000001`40001072 mov     eax,dword ptr [rax]
00000001`40001074 shl     eax,1
00000001`40001076 mov     rcx,qword ptr [PointersAsVariables!pb (00000001`40081d30)]
00000001`4000107d mov     dword ptr [rcx],eax
00000001`4000107f xor     eax,eax
00000001`40001081 pop     rdi
00000001`40001082 ret
```

### 重建 C/C++ 代码：第 1 部分

现在我们逐条指令（前一页中以粗体显示）进行分析，并尝试重建伪代码，这些伪代码显示为汇编语言代码的注释。

```
lea rax,[PointersAsVariables!a (00000001`40081d2c)]
; rax := address of a
mov qword ptr [PointersAsVariables!pa (00000001`40081d20)],rax
; [pa] := rax
lea rax,[PointersAsVariables!b (00000001`40081d28)]
; rax := address of b
mov qword ptr [PointersAsVariables!pb (00000001`40081d30)],rax
; [pb] := rax
mov rax,qword ptr [PointersAsVariables!pa (00000001`40081d20)]
; rax := [pa]
mov dword ptr [rax],1
; [rax] := 1
mov rax,qword ptr [PointersAsVariables!pb (00000001`40081d30)]
; rax := [pb]
mov dword ptr [rax],1
; [rax] := 1
mov rax,qword ptr [PointersAsVariables!pb (00000001`40081d30)]
; rax := [pb]
mov eax,dword ptr [rax]
; eax := [rax]
mov rcx,qword ptr [PointersAsVariables!pa (00000001`40081d20)]
; rcx := [pa]
add eax,dword ptr [rcx]
; eax := eax + [rcx]
mov rcx,qword ptr [PointersAsVariables!pb (00000001`40081d30)]
; rcx := [pb]
mov dword ptr [rcx],eax
; [rcx] := eax
mov rax,qword ptr [PointersAsVariables!pb (00000001`40081d30)]
; rax := [pb]
mov eax,dword ptr [rax]
; eax := [rax]
shl eax,1
; eax := eax * 2
```




### 重建 C/C++ 代码：第 2 部分

```
rax := address of a       ; int a; int *pa;
[pa] := rax               ; pa = &a;
rax := address of b       ; int b; int *pb;
[pb] := rax               ; pb = &b;
rax := [pa]               ; *pa = 1;
[rax] := 1
rax := [pb]               ; *pb = 1;
[rax] := 1
rax := [pb]               ; eax = *pb;
eax := [rax]
rcx := [pa]               ; eax = eax + *pa;
eax := eax + [rcx]
rcx := [pb]               ; *pb = eax;
[rcx] := eax
rax := [pb]               ; eax = *pb;
eax := [rax]
eax := eax * 2            ; eax = eax * 2;
rcx := [pb]               ; *pb = eax;
[rcx] := eax
```

### 重建 C/C++ 代码：第 3 部分

```
int a, b;
int *pa, *pb;

pa = &a;
pb = &b;

*pa = 1;
*pb = 1;

eax = *pb;
eax = eax + *pa;
*pb = eax;      ; *pb = *pb + *pa;

eax = *pb;
eax = eax * 2;
*pb = eax;      ; *pb = *pb * 2;
```

### 重建 C/C++ 代码：C/C++ 程序

```
int a, b;
int *pa, *pb;

pa = &a;
pb = &b;

*pa = 1;
*pb = 1;

*pb = *pb + *pa;
*pb = *pb * 2;
```

如果我们查看项目源代码 PointersAsVariables.cpp，将看到与我们正在反汇编的可执行文件中编译的代码完全相同的代码。

### 反汇编输出示例：优化后的程序

Release 项目文件夹中完全优化的程序包含更少的 CPU 指令：

```
0:000> uf main
PointersAsVariables!main [c:\dumps\wdfp-x64\pointersasvariables\pointersasvariables.cpp @ 5]:
00000001`40001000 lea rax,[PointersAsVariables!a (00000001`4000cedc)]
00000001`40001007 mov dword ptr [PointersAsVariables!a (00000001`4000cedc)],1
00000001`40001011 mov dword ptr [PointersAsVariables!b (00000001`4000ce80)],4
00000001`4000101b mov qword ptr [PointersAsVariables!pa (00000001`4000ced0)],rax
00000001`40001022 lea rax,[PointersAsVariables!b (00000001`4000ce80)]
00000001`40001029 mov qword ptr [PointersAsVariables!pb (00000001`4000cee0)],rax
00000001`40001030 xor eax,eax
00000001`40001032 ret
```

我们看到 Visual C++ 编译器能够算出计算结果：a = 1；b = 4；然而，仍有一个问题未解答：为什么编译器没有优化掉用于初始化 pa 和 pb 变量的前两条指令？答案在于 C 和 C++ 独立编译模型的本质。我们可以分别独立地编译多个编译单元（.c 或 .cpp）文件。因此，无法保证另一个编译单元不会引用我们全局声明并定义的 pa 和 pb 变量。

我们还可以看到编译器重新排序了指令。这可以在伪代码中看到：

```
rax := address of a
[a] := 1
[b] := 4
[pa] := rax
```

这是因为将变量 a 的地址用于初始化 pa 与给变量 a 指向的内存赋值 1 是独立的，且重新排序后的指令序列在现代处理器上执行速度更快。

## 第 x64.9 章：内存与栈

### 栈：定义

栈是一种具有 push 和 pop 两种操作的简单计算设备，它允许我们堆积数据并以 LIFO（后进先出）方式记住数据，并有助于轻松检索最后堆入的数据项，如图 x64.9.1 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_287_0.png)

图 x64.9.1

### 内存中的栈实现

CPU 的 RSP 寄存器（栈指针）指向栈顶。如图 x64.9.2 所示，每条 push 指令都会使栈向低内存地址方向增长，具体实现为 RSP 寄存器减 8。我们可以使用以下指令读取栈顶值：mov rax, [rsp]。

![](img/05e7aa1d2978b09bed405ae37ede5062_288_0.png)

图 x64.9.2

相反的 POP 指令会递增 RSP 寄存器的值，如图 x64.9.3 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_289_0.png)

| 值 | 地址 |
|---|---|
| 0 | 00000000'00130000 |
| 3 | 00000000'00130008 |
| 2 | 00000000'00130010 |
| 1 | 00000000'00130018 |
| 0 | 00000000'00130020 |

图 x64.9.3

### 要点总结

以下是我们关于栈所学内容的总结，最后 3 点将在本书后续章节中介绍：

- 栈操作遵循 LIFO（后进先出）原则
- 栈在内存中向下增长
- RSP 寄存器指向栈顶
- 栈用于存储 CALL 指令的返回地址
- 栈用于向函数传递附加参数
- 栈用于存储局部变量和临时变量

### PUSH 指令

我们可以压入寄存器中存储的值、内存地址中存储的值或常数（立即数）：

```
PUSH r/mem/imm
```

以下是根据 Intel 手册简化的 PUSH 伪代码：

```
IF OperandSize = 64
    THEN
        RSP := RSP - 8
        [RSP] := OperandValue ; quad word
    ELSE
        RSP := RSP - 2
        [RSP] := OperandValue ; word
FI
```

示例：

```
push rax
push word ptr [rbx]
push 0
```

### POP 指令

我们可以将栈顶的值弹出到寄存器或内存地址：

```
POP r/mem
```

以下是根据 Intel 手册简化的 POP 伪代码：

```
IF OperandSize = 64
    THEN
        OperandValue := [RSP] ; quad word
        RSP := RSP + 8
    ELSE
        OperandValue := [RSP] ; word
        RSP := RSP + 2
FI
```

示例：

```
pop rax
pop word ptr [rbx]
```

### 寄存器回顾

目前为止，我们已见过并使用过以下通用 CPU 寄存器：

- RAX（其特定用途之一是保存函数返回值）
- RBX
- RCX
- RDX

我们还具有特殊用途寄存器：

- RIP（指令指针）
- RSP（栈指针）

AMD64 和 Intel EM64T 架构引入了额外的通用寄存器：R8、R9、R10、R11、R12、R13、R14、R15

这些额外寄存器在 x64 代码中大量使用。更多的通用寄存器可加快代码执行速度，因为临时计算结果可以存储在那里，而不是内存位置。以下是 memmove 函数的反汇编片段：

```
0:000> uf memmove
ntdll!memmove:
00000000`77654690 mov     r11,rcx
00000000`77654693 sub     rdx,rcx
00000000`77654696 jb      ntdll!memmove+0x1aa (00000000`7765483a)
[...]
ntdll!memmove+0xb0:
00000000`77654740 mov     rax,qword ptr [rdx+rcx]
00000000`77654744 mov     r10,qword ptr [rdx+rcx+8]
00000000`77654749 add     rcx,20h
00000000`7765474d mov     qword ptr [rcx-20h],rax
00000000`77654751 mov     qword ptr [rcx-18h],r10
00000000`77654755 mov     rax,qword ptr [rdx+rcx-10h]
00000000`7765475a mov     r10,qword ptr [rdx+rcx-8]
00000000`7765475f mov     r9
00000000`77654762 mov     qword ptr [rcx-10h],rax
00000000`77654766 mov     qword ptr [rcx-8],r10
00000000`7765476a jne     ntdll!memmove+0xb0 (00000000`77654740)
[...]
```

### 应用程序内存简述

当可执行文件加载到内存中时，其头部和节会被映射到内存页。部分数据和代码会原样复制，但部分数据会被初始化和扩展。第一个栈也在此阶段创建。RIP 寄存器被设置为指向第一条程序指令，RSP 指向栈顶。此简化过程如图 x64.9.4 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_294_0.png)

图 x64.9.4

### 栈溢出

默认栈大小为 1MB（取决于编译器）。此限制可通过链接器 /STACK 选项更改，或通过 Visual C++ 项目的 Linker \\ System 选项进行设置，如图 x64.9.5 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_295_0.png)

图 x64.9.5

如果栈增长超过预留限制，则会发生栈溢出异常（异常代码 C00000FD）。这可能是由无限递归或非常深的递归引起的：

```
int func()
{
    func();
    return 0;
}
```





或者非常大的局部变量：

```
int func()
{
    int array[100000] = { 1 };
    printf("%d", array[100000-1]);
    // use array to prevent the compiler to optimize it away
}
```

### 跳转

在深入研究 C 和 C++ 函数之前，我们还需要知道并理解的另一条指令叫做 JMP（跳转）。图 x64.9.6 显示了内存中的指令以及 RIP 寄存器的相应值。

![](img/05e7aa1d2978b09bed405ae37ede5062_297_0.png)

图 x64.9.6

我们看到 JMP 指令改变 RIP 使其指向另一个内存地址，程序执行从该位置继续。图 x64.9.6 中显示的代码会无限循环：这可以被视为卡死和 CPU 飙升。

以下是来自 Intel 手册的绝对 JMP 指令伪代码及一些示例：

```
; Format and arguments:
JMP r/mem64
; Pseudo-code:
RIP := DEST ; new destination address for execution
; Examples:
JMP RAX
JMP [RAX]
```

这个跳转被称为绝对跳转，因为我们指定完整的内存地址，而不是相对于当前 RIP 值的相对 +/- 数值。后者被称为相对跳转。

### 调用

现在我们讨论两条非常重要的指令，它们使 C 和 C++ 函数调用的实现变得更加容易。它们被称为 CALL 和 RET。图 x64.9.7 显示了内存中的指令以及 RIP 和 RSP 寄存器的相应值。

![](img/05e7aa1d2978b09bed405ae37ede5062_299_0.png)

图 x64.9.7

我们看到 CALL 指令将当前 RIP 值压入栈，并将 RIP 改为指向另一个内存地址。然后程序执行从新位置继续。RET 指令从栈中弹出保存的 RIP 值到 RIP 寄存器。然后程序执行在 CALL 指令之后的内存位置恢复。

以下是来自 Intel 手册的 CALL 指令伪代码及一些示例：

```
; Format and arguments:
CALL r/mem64
; Pseudo-code:
PUSH (RIP)
RIP := DEST
; Examples:
CALL RAX
CALL [RAX]
```

以下是来自 Intel 手册的 RET 指令伪代码：

```
; Format:
RET
; Pseudo-code:
RIP := POP()
```

### 调用栈

如果在 C 和 C++ 中一个函数（调用者）调用另一个函数（被调用者），生成的代码使用 CALL 指令实现，并在执行期间将返回地址保存在栈上。如果被调用者调用另一个函数，返回地址也会保存在栈上，以此类推。因此，我们有所谓的返回地址调用栈。让我们通过一个简单但精简的示例来看看这一点。

假设我们有 3 个函数，其代码占据以下地址：

```
func1 00000001'40001000 - 00000001'40001100
func2 00000001'40001101 - 00000001'40001200
func3 00000001'40001201 - 00000001'40001300
```

我们还有以下代码，其中 func 调用 func2，func2 调用 func3：

```
void func()
{
    func2();
}
void func2()
{
    func3();
}
```

当 func 调用 func2 时，调用者返回地址被压入栈，RSP 指向 00000001'40001000 – 00000001'40001100 范围内的某个值，例如 00000001'40001020。当 func2 调用 func3 时，调用者返回地址也被压入栈，RSP 指向 00000001'40001101 – 00000001'40001200 范围内的某个值，例如 00000001'40001180。如果我们用调试器中断 func3 并检查 RIP，我们会发现其值在 00000001'40001201 – 00000001'40001300 范围内，例如 00000001'40001250。因此，我们有图 x64.9.8 所示的内存和寄存器布局（通常的函数序言未显示：我们将在下一章中学习它）。

![](img/05e7aa1d2978b09bed405ae37ede5062_301_0.png)

图 x64.9.8

调试器检查 RIP 的值和栈顶的值，并重建此调用栈：

```
func3
func2
func
```

调试器从所谓的符号文件中获取 func、func2 和 func3 对应的地址范围，这些文件具有 .PDB 扩展名。这就是为什么我们之前使用 .symfix 命令为测试程序下载所需的符号文件。下载的项目还包含与 .EXE 文件对应的 .PDB 文件，以允许 WinDbg 调试器理解 main 函数等的内存位置。

### 在 WinDbg 中探索栈

为了在实际操作中查看调用栈，我们有一个名为“SimpleStack”的项目，可以从以下网址下载：

http://patterndiagnostics.com/Training/PFWDDR/x64/Chapter9/SimpleStack.zip

可执行文件位于 SimpleStack\Release 子文件夹中。我们在 WinDbg 中使用 File\Open Executable... 菜单选项加载 SimpleStack.exe，并得到以下输出：

```
Microsoft (R) Windows Debugger Version 10.0.10240.9 AMD64
Copyright (c) Microsoft Corporation. All rights reserved.

Commandline: C:\PFWDDR\x64\Chapter9\SimpleStack\Release\SimpleStack.exe
Symbol search path is: *** Invalid ***
**********************************************************************
* Symbol loading may be unreliable without a symbol search path. *
* Use .symfix to have the debugger choose a symbol path. *
* After setting your symbol path, use .reload to refresh symbol locations. *
**********************************************************************
Executable search path is:
ModLoad: 00000001`40000000 00000001`40010000   SimpleStack.exe
ModLoad: 00000000`77140000 00000000`772e9000   ntdll.dll
ModLoad: 00000000`76f20000 00000000`7703f000   C:\windows\system32\kernel32.dll
ModLoad: 0000007f`fd400000 0000007f`fdac0000   C:\windows\system32\KERNELBASE.dll
(2350.1f80): Break instruction exception - code 80000003 (first chance)
*** ERROR: Symbol file could not be found.  Defaulted to export symbols for ntdll.dll -

ntdll!CsrSetPriorityClass+0x40:
00000000`771ecb70 cc                   int     3
```

我们注意到符号搜索路径无效，并通过指定一个位置来放置从 Microsoft 互联网符号服务器获取的所需符号文件，然后重新加载符号来纠正此问题：

```
0:000> .symfix c:\mss

0:000> .reload
Reloading current modules
...
```

我们还允许输出寄存器：

```
0:000> .prompt_allow +reg
Allow the following information to be displayed at the prompt:
(Other settings can affect whether the information is actually displayed)
    sym - Symbol for current instruction
    dis - Disassembly of current instruction
    ea - Effective address for current instruction
    reg - Register state
    src - Source info for current instruction
Do not allow the following information to be displayed at the prompt:
    None
```

然后我们在 main 函数处设置断点，并运行程序直到 WinDbg 中断：

```
0:000> bp SimpleStack!main

0:000> g
Breakpoint 0 hit
rax=0000000000000000 rbx=0000000000000000 rcx=0000000000000001
rdx=000000000972840 rsi=0000000000000006 rdi=0000000000001772
rip=0000000140007850 rsp=00000000012ff8 rbp=0000000000000000
r8=0000000009728b0 r9=000000000972858 r10=0000000000000000
r11=0000000000000286 r12=0000000000000000 r13=0000000000000002
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl zr na po nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000246
SimpleStack!main:
00000001`40007850 4889542410        mov     qword ptr [rsp+10h],rdx
ss:00000000`0012ff18=0000000000000000
```

函数 func3 内部有一个断点指令，允许调试器中断并停止程序执行以检查其状态。我们从 main 函数中的断点处恢复程序执行，以允许 main 函数调用 func，func 调用 func2，func2 调用 func3，并在 func3 内部执行显式断点：

```
0:000> g
(1374.f50): Break instruction exception - code 80000003 (first chance)
rax=0000000000000000 rbx=0000000000000000 rcx=0000000000000001
rdx=0000000000972840 rsi=0000000000000006 rdi=0000000000001772
rip=0000000140007822 rsp=000000000012fe78 rbp=0000000000000000
r8=00000000009728b0 r9=0000000000972858 r10=0000000000000000
r11=0000000000000286 r12=0000000000000000 r13=0000000000000002
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl nz na pe nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000202
SimpleStack!func3+0x2:
00000001`40007822 cc              int     3
```

现在我们可以检查栈顶：

```
0:000> dq rsp
00000000`0012fe78 00000001`40007839 00000000`00000000
00000000`0012fe88 00000001`400021ea 00000000`00000000
00000000`0012fe98 00000000`00000002 00000000`00000000
00000000`0012fea8 00000001`40007849 00000001`40008218
00000000`0012feb8 00000000`00000006 00000001`40008218
00000000`0012fec8 00000001`40008218 00000001`40008200
00000000`0012fed8 00000001`40007862 00000000`00000001
00000000`0012fee8 00000000`00000012 00000000`0012ff18
```

这些数据对我们来说没有意义，我们使用另一个名为 dqs 的命令来转储带有 PDB 文件中相应符号的内存：

```
0:000> dqs rsp
00000000`0012fe78 00000001`40007839 SimpleStack!func2+0x9
00000000`0012fe80 00000000`00000000
00000000`0012fe88 00000001`400021ea SimpleStack!parse_cmdline+0x8a
00000000`0012fe90 00000000`00000000
00000000`0012fe98 00000000`00000002
00000000`0012fea0 00000000`00000000
00000000`0012fea8 00000001`40007849 SimpleStack!func+0x9
00000000`0012feb0 00000001`40008218 SimpleStack!_xi_z
00000000`0012feb8 00000000`00000006
00000000`0012fec0 00000001`40008218 SimpleStack!_xi_z
00000000`0012fec8 00000001`40008218 SimpleStack!_xi_z
00000000`0012fed0 00000001`40008200 SimpleStack!pinit
```




00000000`0012fed8 00000001`40007862 SimpleStack!main+0x12
00000000`0012fee0 00000000 00000001
00000000`0012fee8 00000000 00000001
00000000`0012fef0 00000000`0012ff18

RIP 的当前值指向 func3，栈上的返回地址以粗体显示。WinDbg 能够重建以下调用堆栈或堆栈跟踪：

```
0:000> k
Child-SP          RetAddr           Call Site
00000000`0012fe78 00000001`40007839 SimpleStack!func3+0x2 [c:\dumps\wdfp-x64\simplestack\func3.c @ 5]
00000000`0012fe80 00000001`40007849 SimpleStack!func2+0x9 [c:\dumps\wdfp-x64\simplestack\func2.c @ 6]
00000000`0012fe88 00000001`40007862 SimpleStack!func1+0x9 [c:\dumps\wdfp-x64\simplestack\func1.c @ 6]
00000000`0012fee0 00000001`40007862 SimpleStack!main+0x12 [c:\dumps\wdfp-x64\simplestack\simplestack.c @ 6]
00000000`0012ff10 00000000`7742be3d SimpleStack!__tmainCRTStartup+0x235 [f:\sp\vctools\crt_bld\self_64_amd64\crt\src\crt0.c @ 327]
00000000`0012ff60 00000000`77636a51 kernel32!BaseThreadInitThunk+0xd
00000000`0012ff90 00000000`00000000 ntdll!RtlUserThreadStart+0x1d
```

我们可以使用 kl 命令从堆栈跟踪中删除源代码行输出：

```
0:000> kl
Child-SP          RetAddr           Call Site
00000000`0012fe78 00000001`40007839 SimpleStack!func3+0x2
00000000`0012fe80 00000001`40007849 SimpleStack!func2+0x9
00000000`0012fe88 00000001`40007862 SimpleStack!func1+0x9
00000000`0012fee0 00000001`40007862 SimpleStack!main+0x12
00000000`0012ff10 00000000`7742be3d SimpleStack!__tmainCRTStartup+0x235
00000000`0012ff60 00000000`77636a51 kernel32!BaseThreadInitThunk+0xd
00000000`0012ff90 00000000`00000000 ntdll!RtlUserThreadStart+0x1d
```

## 第 x64.10 章：局部变量

### 堆栈用法

除了存储 CALL 指令的返回地址外，堆栈还用于向函数传递参数和存储局部变量。当我们希望在某些计算或跨函数调用期间保留寄存器中的值时，堆栈也用于保存和恢复这些值。例如，假设我们要进行乘法运算，但同时寄存器 RAX 和 RDX 中还有其他重要数据。乘法结果将覆盖 RAX 和 RDX 的值，因此我们暂时将它们的值放在堆栈上：

```
mov rax, 10
mov rdx, 20
...
...
... ; now we want to preserve RAX and RDX
push rax
push rdx
imul rdx ; RDX and RAX contain the result of RAX*RDX
mov qword ptr [result], rax
pop rdx ; pop in reverse order
pop rax ; stack is LIFO
```

### 寻址数组元素

我们也可以将堆栈内存视为内存单元数组，并且通常使用 RSP 寄存器以如图 x64.10.1 所示的方式寻址堆栈内存元素，其中它滑入称为堆栈帧的堆栈内存帧中。第一个图描绘 64 位（qword）内存单元，第二个图描绘 32 位（dword）内存单元。

| | 元素地址 | 元素值 | |
|---|---|---|---|
| 0 | 00'10001000 | RSP-20 | [RSP-20] |
| 0 | 00'10001008 | RSP-18 | [RSP-18] |
| 0 | 00'10001010 | RSP-10 | [RSP-10] |
| 0 | 00'10001018 | RSP-8 | [RSP-8] |
| 0 | 00'10001020 | RSP | [RSP] |
| 0 | 00'10001028 | RSP+8 | [RSP+8] |
| 0 | 00'10001030 | RSP+10 | [RSP+10] |
| 0 | 00'10001038 | RSP+18 | [RSP+18] |

| | 元素地址 | 元素值 | |
|---|---|---|---|
| 0 | 00'10001018 | RSP-8 | [RSP-8] |
| 0 | 00'1000101C | RSP-4 | [RSP-4] |
| 0 | 00'10001020 | RSP | [RSP] |
| 0 | 00'10001024 | RSP+4 | [RSP+4] |
| 0 | 00'10001028 | RSP+8 | [RSP+8] |
| 0 | 00'1000102C | RSP+C | [RSP+C] |

图 x64.10.1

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

- [RSP] 包含局部变量 var1 (DWORD)
- [RSP+4] 包含局部变量 var2 (DWORD)

这在图 x64.10.2 中有所说明。

![](img/05e7aa1d2978b09bed405ae37ede5062_309_0.png)

图 x64.10.2

### 函数序言

为局部变量腾出空间的指令序列称为函数序言。图 x64.10.3 中展示了一个示例，其中 func 调用具有一个局部变量 var 的 func2。有时保存必要的寄存器也被视为函数序言的一部分。

```
func() { func2(); } func2() { int var; }
```

![](img/05e7aa1d2978b09bed405ae37ede5062_310_0.png)

图 x64.10.3

### 函数尾声

在函数代码返回给调用者之前，必须恢复 RSP 寄存器的先前值，以允许调用者从堆栈中先前保存的正确地址恢复执行。此指令序列称为函数尾声，如图 x64.10.4 所示。有时恢复必要的寄存器也被视为函数尾声的一部分。

![](img/05e7aa1d2978b09bed405ae37ede5062_311_0.png)

图 x64.10.4

### “局部变量”项目

本章的项目可从以下网址下载：

http://patterndiagnostics.com/Training/PFWDD/x64/Chapter10/LocalVariables.zip

可执行文件位于 LocalVariables\Debug 子文件夹中。我们将其加载到 WinDbg 并反汇编其 main 函数。

首先，我们在 WinDbg 中使用“文件”\“打开可执行文件...”菜单选项加载 LocalVariables.exe，并得到以下输出：

```
Microsoft (R) Windows Debugger Version 10.0.10240.9 AMD64
Copyright (c) Microsoft Corporation. All rights reserved.

CommandLine: C:\PFWDDR\x64\Chapter10\LocalVariables\Debug\LocalVariables.exe
Symbol search path is: *** Invalid ***
**********************************************************************
* Symbol loading may be unreliable without a symbol search path. *
* Use .symfix to have the debugger choose a symbol path. *
* After setting your symbol path, use .reload to refresh symbol locations. *
**********************************************************************
Executable search path is:
ModLoad: 00000001`40000000 00000001`4008c000 LocalVariables.exe
ModLoad: 00000000`77140000 00000000`772e9000 ntdll.dll
ModLoad: 00000000`76f20000 00000000`7793f000 C:\windows\system32\kernel32.dll
ModLoad: 0000007f`fd040000 0000007f`fd0ac000 C:\windows\system32\KERNELBASE.dll
(204d.23bc): Break instruction exception - code 80000003 (first chance)
*** ERROR: Symbol file could not be found. Defaulted to export symbols for ntdll.dll -
ntdll!CsrSetPriorityClass+0x40:
00000000`771ecb70 cc int 3
```

我们注意到符号搜索路径无效，并通过指定一个位置来存放从 Microsoft 互联网符号服务器获取的所需符号文件，然后重新加载符号来纠正此问题：

```
0:000> .symfix c:\mss
0:000> .reload
Reloading current modules
...
```

我们还允许输出寄存器：

```
0:000> .prompt_allow +reg
Allow the following information to be displayed at the prompt:
(Other settings can affect whether the information is actually displayed)
  sym - Symbol for current instruction
  dis - Disassembly of current instruction
  ea - Effective address for current instruction
  reg - Register state
  src - Source info for current instruction
Do not allow the following information to be displayed at the prompt:
None
```

然后我们在 main 函数处设置断点，并运行程序直到 WinDbg 中断：

```
0:000> bp LocalVariables!main

0:000> g
Breakpoint 0 hit
rax=0000000000972a10 rbx=0000000000000000 rcx=0000000000000001
rdx=0000000000972960 rsi=0000000000000000 rdi=0000000000000000
rip=0000000140001010 rsp=000000000012feb8 rbp=0000000000000000
 r8=0000000000972a10  r9=0000000000000000 r10=0000000000000000
r11=0000000000000286 r12=0000000000000000 r13=0000000000000000
r14=0000000000000000 r15=0000000000000000
iopl=0         nv up ei pl zr na po nc
cs=0033  ss=002b  ds=002b  es=002b  fs=0053  gs=002b             efl=00000246
LocalVariables!main:
00000001`40001010 4889542410 mov     qword ptr [rsp+10h],rdx
ss:00000000`0012fec8=0000000000000000
```

接下来我们反汇编 main 函数：

```
0:000> .asm no_code_bytes
Assembly options: no_code_bytes
```



0:000> uf main
Local Variables!main [c:\dumps\wpf-x64\localvariables\localvariables.cpp @ 2]:
2 00000001`40001010 mov qword ptr [rsp+10h],rdx
2 00000001`40001015 mov dword ptr [rsp+8],ecx
2 00000001`40001019 push rdi
2 00000001`4000101a sub rsp,10h
2 00000001`4000101e mov rdi,rsp
2 00000001`40001021 mov rcx,4
2 00000001`4000102b mov eax,0CCCCCCCCh
2 00000001`40001030 rep stos dword ptr [rdi]
2 00000001`40001032 mov ecx,dword ptr [rsp+20h]
5 00000001`40001036 mov dword ptr [rsp],1
6 00000001`4000103d mov dword ptr [rsp+4],1
8 00000001`40001045 mov eax,dword ptr [rsp]
8 00000001`40001048 mov ecx,dword ptr [rsp+4]
8 00000001`4000104c add ecx,eax
8 00000001`4000104e mov eax,ecx
8 00000001`40001050 mov dword ptr [rsp+4],eax
9 00000001`40001054 mov eax,dword ptr [rsp]
9 00000001`40001057 add eax,1
9 00000001`4000105a mov dword ptr [rsp],eax
10 00000001`4000105d mov eax,dword ptr [rsp]
10 00000001`40001060 imul eax,dword ptr [rsp+4]
10 00000001`40001065 mov dword ptr [rsp+4],eax
12 00000001`40001069 xor eax,eax
13 00000001`4000106b add rsp,10h
13 00000001`4000106f pop rdi
13 00000001`40001070 ret

其源代码如下：

```cpp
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

以下是相同的汇编语言代码，但带有显示伪代码操作的注释，并突出显示函数序言和尾声：

```asm
LocalVariables!main:
00000001`40001010 mov     qword ptr [rsp+10h],rdx ; saving main parameters
00000001`40001015 mov     dword ptr [rsp+8],ecx  ; on the stack
00000001`40001019 push    rdi ; saving registers that might be used outside
00000001`4000101a sub     rsp,10h ; creating stack frame for local variables
00000001`4000101e mov     rdi,rsp ; getting the lowest address of stack frame
00000001`40001021 mov     rcx,4 ; filling stack frame with 0xCC byte
00000001`4000102b mov     eax,0CCCCCCCCh
00000001`40001030 rep     stos dword ptr [rdi]
00000001`40001032 mov     ecx,dword ptr [rsp+20h] ; redundant (not used)
00000001`40001036 mov     dword ptr [rsp],1 ; [a] := 1
00000001`4000103d mov     dword ptr [rsp+4],1 ; [b] := 1
00000001`40001045 mov     eax,dword ptr [rsp] ; eax := [a]
00000001`40001048 add     ecx,dword ptr [rsp+4] ; ecx := [b]
00000001`4000104c add     ecx,eax ; ecx := ecx + eax
00000001`4000104e mov     eax,ecx ; eax := ecx
00000001`40001050 mov     dword ptr [rsp+4],eax ; [b] := eax (b = b + a)
00000001`40001054 mov     eax,dword ptr [rsp] ; eax := [a]
00000001`40001057 add     eax,1 ; eax := eax + 1
00000001`4000105a mov     dword ptr [rsp],eax ; [a] = eax (++a)
00000001`4000105d mov eax,dword ptr [rsp] ; eax := [a]
00000001`40001060 imul eax,dword ptr [rsp+4] ; eax := eax * [b]
00000001`40001065 mov dword ptr [rsp+4],eax ; [b] := eax (b = a * b)
00000001`40001069 xor eax,eax ; eax := 0 (return value)
00000001`4000106b add rsp,10h ; restoring previous stack frame
00000001`4000106f pop rdi ; restoring registers
00000001`40001070 ret ; return 0
```

以下汇编语言片段在图 x64.10.5 中以可视方式解释：

```asm
00000001`40001019 push rdi
00000001`4000101a sub rsp,10h
00000001`4000101e mov rdi,rsp
00000001`40001021 mov rcx,4
00000001`4000102b mov eax,0CCCCCCCCh
00000001`40001030 rep stos dword ptr [rdi]
00000001`40001036 mov dword ptr [rsp],1
00000001`4000103d mov dword ptr [rsp+4],1
```

```asm
mov rdi, rsp
mov rcx,4
mov eax,0CCCCCCCCh
rep stos dword ptr [rdi]
mov dword ptr [rsp],1
mov dword ptr [rsp+4],1
```

```asm
push rdi
```

```asm
sub rsp, 10h
```

10h =
- 16 字节
- 4 个双字
- 2 个四字

![](img/05e7aa1d2978b09bed405ae37ede5062_317_0.png)

### 图 x64.10.5

### 优化可执行文件的反汇编（发布配置）

如果我们从 Release 项目文件夹加载 LocalVariables.exe，将看到仅返回 0 的非常简单的代码：

```asm
0:000> uf main
LocalVariables!main [c:\dumps\wdfp-x64\localvariables\localvariables.cpp @ 2]:
 2 00000001`4001000 33c0 xor eax,eax
 13 00000001`4001002 c3 ret
```

Debug 版本中我们看到的所有代码都去哪里了？它们已被 Visual C++ 编译器优化掉，因为我们的计算结果从未被使用。变量 a 和 b 是 main 函数的局部变量，当我们从函数返回时，它们的值在外部不可访问。

## 第 x64.11 章：函数参数

### “FunctionParameters” 项目

在本章中，我们将学习调用函数如何通过寄存器传递其参数，以及被调用函数（callee）如何访问这些参数。我们将使用以下项目，可从此链接下载：

http://patterndiagnostics.com/Training/PFWDD/x64/Chapter11/FunctionParameters.zip

以下是项目源代码：

```cpp
// FunctionParameters.cpp
int arithmetic (int a, int b);

int main(int argc, char* argv[])
{
    int result = arithmetic (1, 1);

    return 0;
}

// Arithmetic.cpp
int arithmetic (int a, int b)
{
    b = b + a;
    ++a;
    b = a * b;

    return b;
}
```

### 堆栈结构

回顾上一章，RSP 寄存器用于寻址堆栈内存位置。这已由图 x64.10.1 说明。以下是针对下列函数的典型堆栈内存布局示例：

```cpp
void func(int Param1, int Param2)
{
    int var1, var2;
    // stack memory layout at this point
    // [RSP]     = var1 (DWORD)
    // [RSP+0x4] = var2 (DWORD)
    // [RSP+0x8] = return address (QWORD)
    // [RSP+0x10]     = Param1 (DWORD stored in QWORD cell)
    // [RSP+0x18]     = Param2 (DWORD stored in QWORD cell)
    // ...
}
```

带有 2 个参数和 2 个局部变量的函数的典型堆栈帧内存布局由图 x64.11.1 说明。

![](img/05e7aa1d2978b09bed405ae37ede5062_321_0.png)

### 图 x64.11.1

### 函数序言和尾声

现在，在尝试理解 FunctionParameters 项目的反汇编之前，我们先来看一个非常简单的情况：一个函数参数和一个局部变量，以说明标准的函数序言和尾声指令序列以及相应的堆栈内存变化。

函数序言由图 x64.11.3 说明，函数尾声由图 x64.11.4 说明。

![](img/05e7aa1d2978b09bed405ae37ede5062_322_0.png)

### 图 x64.11.3

此处函数参数通过 ECX 寄存器（RCX 寄存器的低双字部分）传递。尽管如此，它仍被保存到堆栈上，因为 RCX 稍后将用于计算。通常，当参数为整数等双字时，前两个函数参数通过 ECX 和 EDX 寄存器传递；当参数为指针等四字时，通过 RCX 和 RDX 寄存器传递。如果函数有 3 或 4 个参数，则通过 R8 和 R9 寄存器传递。更多参数通过 PUSH 指令使用堆栈位置传递。

![](img/05e7aa1d2978b09bed405ae37ede5062_323_0.png)

### 图 x64.11.4

### 带注释的项目反汇编代码

以下是通过 uf WinDbg 命令对 FunctionParameters.exe 调试版本中 main 和 arithmetic 函数进行的带注释反汇编代码，已移除内存地址和代码以提高可视清晰度。

```asm
FunctionParameters!main:

mov qword ptr [rsp+10h],rdx ; saving main function parameters on stack
mov dword ptr [rsp+8],ecx ;
push rdi ; saving RDI that might be used outside
sub rsp,30h ; stack frame for variables and parameters
mov rdi,rsp ; the lowest address of stack frame
mov rcx,0Ch ; filling stack frame with 0xCC
mov eax,0CCCCCCCCh ;
rep stos dword ptr [rdi] ;
mov ecx,dword ptr [rsp+40h] ; redundant (not used)
mov edx,1 ; second parameter
mov ecx,1 ; first parameter
call FunctionParameters!ILT+5(?arithmeticY@@YAHZZ) (00000001`4000100a)
mov dword ptr [rsp+20h],eax ; save result to local variable
xor eax,eax ; return value (0)
add rsp,30h ; restoring previous stack frame
pop rdi ; restoring RDI register
ret ; return 0
```

```asm
FunctionParameters!arithmetic:

mov	dword ptr [rsp+10h],edx	; saving the second function parameter [b]
mov	dword ptr [rsp+8],ecx	; saving the first function parameter [a]
push	rdi			; saving RDI that might be used outside
mov	eax,dword ptr [rsp+10h]	eax := [a] (rsp+8h+8h) shift due to rdi
mov	ecx,dword ptr [rsp+18h]	ecx := [b] (rsp+10h+8h) shift due to rdi
add	ecx,eax			; ecx := ecx + eax
mov	eax,ecx			; eax := ecx
mov	dword ptr [rsp+18h],eax	; [b] := eax (b = b + a)
mov	eax,dword ptr [rsp+10h]	eax := [a]
add	eax,1			; eax := eax + 1
mov	dword ptr [rsp+10h],eax	; [a] := eax (++a)
mov	eax,dword ptr [rsp+10h]	eax := [a]
imul	eax,dword ptr [rsp+18h]	eax := eax * [b]
mov	dword ptr [rsp+18h],eax	; [b] := eax
mov	eax,dword ptr [rsp+18h]	eax := [b] (return result)
pop	rdi			; restoring saved RDI
ret				; return (return value is in eax)
```

在 arithmetic 代码中，我们看到对局部变量和参数的动态寻址，其中 rsp+8h 最初指向第一个函数参数，但随后我们保存了 RDI 寄存器，堆栈指针向低地址方向移动了 8 字节（-8），因此下次我们使用 rsp+8h+8h 或 rsp+10h 来补偿此偏移。

我们可以在第一个 arithmetic 计算地址设置断点，并检查 ESP 寄存器指向的原始堆栈数据：

```
0:000> .asm no_code_bytes
Assembly options: no_code_bytes
0:000> .prompt_allow +reg
Allow the following information to be displayed at the prompt:
(Other settings can affect whether the information is actually displayed)
sym - Symbol for current instruction
dis - Disassembly of current instruction
ea - Effective address for current instruction
reg - Register state
src - Source info for current instruction
Do not allow the following information to be displayed at the prompt:
None
```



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

```
0:000> dqs rsp 120

00000000`0012fe70  00000000`0012feb0 ; saved RDI
00000000`0012fe78  00000001`400010a5 FunctionParameters!main+0x35 ; return address
00000000`0012fe80  cccccccc`00000001 ; parameter 1 (dword)
00000000`0012fe88  cccccccc`00000001 ; parameter 2 (dword)
00000000`0012fe90  cccccccc`cccccccc
00000000`0012fe98  cccccccc`cccccccc
00000000`0012fea0  cccccccc`cccccccc
00000000`0012fea8  cccccccc`cccccccc
00000000`0012feb0  00000000`00000000
00000000`0012feb8  00000001`4000137c FunctionParameters!__tmainCRTStartup+0x21c
00000000`0012fec0  00000000`00000001
00000000`0012fec8  00000000`00962960
00000000`0012fed0  00000000`00000000
00000000`0012fed8  00000000`00000000
00000000`0012fee0  00000000`00000006
00000000`0012fee8  00000002`00000000
00000000`0012fef0  00000000`00303b70
00000000`0012fef8  00001772`00000000
00000000`0012ff00  00000600`00000000
00000000`0012ff08  0000178d`fbae3b2c
00000000`0012ff10  0000041a`01f71a2e
00000000`0012ff18  00000000`00000000
00000000`0012ff20  00000000`00000000
00000000`0012ff28  00000001`4000114e FunctionParameters!mainCRTStartup+0xe
00000000`0012ff30  00000000`00000000
00000000`0012ff38  00000000`00000000
00000000`0012ff40  00000000`00000000
00000000`0012ff48  00000000`00000000
00000000`0012ff50  00000000`00000000
00000000`0012ff58  00000000`76cdbe3d kernel32!BaseThreadInitThunk+0xd
00000000`0012ff60  00000000`00000000
00000000`0012ff68  00000000`00000000
```

### 参数不匹配问题

为了说明理解堆栈内存布局的重要性，请考虑这个典型的接口不匹配问题。函数 main 使用两个参数调用 func：

```
// main.c
int main ()
{
    int locVar;
    func (1, 2);
    return 0;
}
```

调用者期望被调函数 func 看到此堆栈内存布局：

```
RSP -> Return address
1
2
locVar
```

然而被调函数期望 3 个参数，而不是 2 个：

```
// func.c
int func (int a, int b, int c)
{
    // code to use parameters
    return 0;
}
```

Func 代码看到此堆栈内存布局：

```
RSP -> Return address
a
b
c
```

我们可以看到参数 c 与 main 函数的局部变量 locVar 重合，这显然是一个软件缺陷（bug）。

## 第 x64.12 章：更多指令

### CPU 标志寄存器

除了寄存器外，CPU 还包含一个特殊的 64 位 RFLAGS 寄存器，其中某些位会根据算术和其他操作被设置或清除。某些位值可以由独立的机器指令操作，它们的值会影响代码执行。

例如，DF 位（方向标志）决定内存复制操作的方向，可由 STD 指令设置，由 CLD 指令清除。其默认值为 0，其位置如图 x64.12.1 所示，其中仅显示了 64 位 RFLAGS 的前 32 位。

![](img/05e7aa1d2978b09bed405ae37ede5062_329_0.png)

### 填充内存的最快方式

这是通过 STOSQ 指令完成的，该指令将 RAX 中的四字值存储到 RDI 寄存器中地址所指向的内存位置（“D”表示目标）。将 RAX 中的值传输到内存后，该指令将 RDI 增加 8，如果 DF 标志为 0，则 RDI 寄存器现在指向内存中的下一个 QWORD。如果 DF 标志为 1，则 RDI 值减少 8，RDI 现在指向内存中的前一个 QWORD。有一个等效的 STOSD 指令，用于存储双字，并将 RDI 增加或减少 4。

如果在任何指令前加上 REP 前缀，则该指令会重复执行，直到 RCX 寄存器中的值递减到 0。例如，我们可以编写非常简单的代码，理论上应该将“所有内存”清零（实际上会因访问违规而陷入困境）：

```
xor rax, rax        ; fill with 0
mov rdi, 0          ; starting address or xor rdi, rdi
mov rcx, 0xffffffff / 4   ; 0x1fffffff quad words
rep stosq
```

以下是 REP STOSQ 的伪代码：

```
WHILE (RCX != 0)
{
    [RDI] := RAX

    IF DF = 0 THEN
        RDI := RDI + 8
    ELSE
        RDI := RDI - 8

    RCX := RCX - 1
}
```

擦除 32 字节（4x8）的简单示例如图 x64.12.2 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_331_0.png)

图 x64.12.2

### 测试是否为 0

如果指令结果为 0，RFLAGS 寄存器中的 ZF 位将设置为 1，否则将其清除。该位受以下指令影响：

- 算术指令（例如 ADD、SUB、MUL）
- 逻辑比较指令（TEST）
- “算术”比较指令（CMP）

ZF 位的位置如图 x64.12.3 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_332_0.png)

图 x64.12.3

### TEST - 逻辑比较

该指令计算两个操作数之间的按位逻辑 AND，并根据计算结果（结果被丢弃）设置标志（包括 ZF）：

```
TEST reg/mem, reg/imm
```

示例：

```
TEST EDX, EDX
```

假设 EDX 寄存器包含 4（100bin）

```
100bin AND 100bin = 100bin ! = 0（ZF 被清除）
```

```
TEST EDX, 1
```

假设 EDX 包含 0（0bin）

```
0bin AND 1bin = 0bin == 0（ZF 被设置）
```

以下是 TEST 指令的伪代码（省略了与 ZF 位无关的细节）：

```
TEMP := OPERAND1 AND OPERAND2
IF TEMP = 0 THEN
    ZF := 1
ELSE
    ZF := 0
```

### CMP – 比较两个操作数

该指令将第一个操作数与第二个操作数进行比较，并根据计算结果（结果被丢弃）设置标志（包括 ZF）。比较是通过从第一个操作数中减去第二个操作数来执行的（类似于 SUB 指令：SUB EAX, 4）。

```
CMP reg/mem, reg/imm
CMP reg, reg/mem/imm
```

示例：

```
CMP EDI, 0
```

假设 EDI 包含 0

```
0 - 0 == 0（ZF 被设置）
```

```
CMP EAX, 16
```

假设 EAX 包含 4hex

```
4hex - 16hex = FFFFFFFEhex ! = 0（ZF 被清除）
4dec - 22dec = -18dec
```

以下是 CMP 指令的伪代码（省略了与 ZF 位无关的细节）：

```
TEMP := OPERAND1 – OPERAND2
IF TEMP = 0 THEN
    ZF := 1
ELSE
    ZF := 0
```

CMP 指令等效于以下伪代码序列：

```
TEMP := OPERAND1
SUB TEMP, OPERAND2
```

### TEST 还是 CMP？

如果我们想测试是否为零，它们是等效的，但 CMP 指令会影响更多标志：

```
TEST EAX, EAX
CMP EAX, 0
```

CMP 指令用于比较不等式（TEST 指令不能在此处使用）：

```
CMP EAX, 0 ; > 0 or < 0 ?
```

TEST 指令用于查看单个位是否被设置

```
TEST EAX, 2 ; 2 == 0010_bin or in C language: if (var & 0x2)
```

EAX 值为 2 的示例：

```
TEST EAX, 4 ; 0010_bin AND 0100_bin = 0000_bin（ZF 被设置）
```

```
TEST EAX, 6 ; 0010_bin AND 0110_bin = 0010_bin（ZF 被清除）
```



### 条件跳转

请考虑以下两个 C 或 C++ 代码片段：

```
if (a == 0)       if (a != 0)
{                 {
    ++a;            ++a;
}                 }
else              else
{                 {
    --a;            --a;
}                 }
```

CPU 按顺序获取指令，因此我们必须告诉 CPU，如果满足（或不满足）某些条件，我们希望跳过某些指令，例如，如果 a != 0。

JNZ（不为零时跳转）和 JZ（为零时跳转）测试 ZF 标志，并在 JNZ 时 ZF 位被清零或 JZ 时 ZF 位被置位时更改 RIP。以下汇编语言代码与上述 C/C++ 代码等效：

```
CMP [A], 0        MOV EAX, [A]
JNZ label1        TEST EAX, EAX
INC [A]           JZ label1
JMP label2        INC EAX
                  JMP label2
label1: DEC [A]   label1: DEC EAX
label2:           label2:
```

### 寄存器结构

某些 64 位寄存器具有传统结构，允许我们寻址其低 32 位、16 位和两个 8 位部分，如图 x64.12.4 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_337_0.png)

图 x64.12.4

### 函数返回值

许多函数通过 EAX 寄存器返回值。例如：

```
int func();
```

返回值在 EAX

```
bool func();
```

返回值在 AL

注意：bool 值在内存中占用一个字节。

### 使用字节寄存器

假设 AL 寄存器中有一个字节值，我们想将此值添加到 ECX 寄存器。但是，我们不知道完整 EAX 寄存器的其他部分包含什么值。例如，我们不能使用此指令：

```
MOV EBX, AL ; operand size conflict
```

伪代码中的建议解决方案：

```
EBX := AL       or       EAX := AL
ECX := ECX + EBX   ECX := ECX + EAX
```

我们只能使用源和目标操作数大小相同的 MOV 指令，例如：

```
MOV BL, AL
```

```
MOV byte ptr [b], AL ; in C: static bool b = func()
```

对于此任务，有一个特殊的 MOVZX（带零扩展移动）指令，它用第二个操作数的内容替换第一个操作数的内容，同时用零填充其余位：

```
MOVZX reg, reg/mem
```

因此，我们针对该任务的解决方案变得非常简单：

```
MOVZX EBX, AL
ADD ECX, EBX
```

我们也可以重用 EAX 寄存器：

```
MOVZX EAX, AL
ADD ECX, EAX
```

## 第 x64.13 章：函数指针参数

### "FunctionPointerParameters" 项目

这是我们的最终项目，可以从以下网址下载：

http://patterndiagnostics.com/Training/PFWDD/x64/Chapter13/FunctionParameters.zip

项目源代码摘要：

```
// FunctionParameters.cpp
int main(int argc, char* argv[])
{
    int a, b;

    printf("Enter a and b: ");
    scanf("%d %d", &a, &b);

    if (arithmetic (a, &b))
    {
        printf("Result = %d", b);
    }

    return 0;
}
```

```
// Arithmetic.cpp
bool arithmetic (int a, int *b)
{
    if (!b)
    {
        return false;
    }

    *b = *b + a;
    ++a;
    *b = a * *b;

    return true;
}
```

### 带注释的反汇编

以下是 \Debug 可执行文件的带注释反汇编。

```
FunctionParameters!main:
    mov     qword ptr [rsp+10h],rdx ; saving main function parameters on stack
    mov     dword ptr [rsp+8],ecx ;
    push    rdi                     ; saving RDI that might be used outside
    sub     rsp,60h                 ; stack frame for variables and parameters
    mov     rdi,rsp                 ; the lowest address of stack frame
    mov     rcx,18h                 ; filling stack frame with 0xCC
    mov     eax,0CCCCCCCCh          ;
    rep     stos dword ptr [rdi]    ;
    mov     ecx,dword ptr [rsp+70h] ;

    ; rcx := address of "Enter a and b: " string (00000001`40076d00)
    ; 0:000> da 00000001`40076d00
    ; 00000001`40076d00  "Enter a and b: "
    ;
    lea     rcx,[FunctionParameters!_xt_z+0x138 (00000001`40076d00)]
    call    FunctionParameters!printf (00000001`400013e0)
    lea     r8,[rsp+44h]            ; r8 := address of b (3rd scanf parameter)
    lea     rdx,[rsp+24h]           ; rdx := address of a (2nd scanf parameter)
    ;
    ; rcx := address of "%d %d" (00000001`40076d10) (1st scanf parameter)
    ; 0:000> da 00000001`40076d10
    ; 00000001`40076d10  "%d %d"
    ;
    lea     rcx,[FunctionParameters!__xt_z+0x148 (00000001`40076d10)]
    call    FunctionParameters!scanf (00000001`40002cc0)
    lea     rdx,[rsp+44h]           ; rdx := address of b (2nd arithmetic parameter)
    mov     ecx,dword ptr [rsp+24h] ; ecx := [a] (1st arithmetic parameter)
    call    FunctionParameters!ILT+0(?arithmeticVA_NHPEAHZ) (00000001`40001005)
    movzx   eax,al                  ; bool result from arithmetic
    test    eax,eax                 ; testing for zero
    je      FunctionParameters!main+0x6d (00000001`400010ed)
    mov     edx,dword ptr [rsp+44h] ; edx := [b] (2nd printf parameter)
;
; rcx := address of "Result = %d" (00000001`40076d18)
; (1st printf parameter)
; 0:000> da 00000001`40076d18
; 00000001`40076d18  "Result = %d"
;
lea rcx,[FunctionParameters!_xt_z+0x150 (00000001`40076d18)]
call FunctionParameters!printf (00000001`400013e0)
00000001`400010ed:
xor eax,eax             ; return result 0
mov rdi,rax             ; saving return result in rdi
mov rcx,rsp             ; the lowest stack address
;
; rdx := possible address of information about stack frame
;
lea rdx,[FunctionParameters!_xt_z+0x1e8 (00000001`40076db0)]
;
; Debug mode compilation usually includes health checks
;
call FunctionParameters!_RTC_CheckStackVars (00000001`40001740)
mov rax,rdi             ; restoring return result
add rsp,60h             ; restoring previous stack frame
pop rdi                 ; restoring RDI register
ret                     ; return 0
```

```
FunctionParameters!arithmetic:
mov     qword ptr [rsp+10h],rdx ; saving the second function parameter &b
mov     dword ptr [rsp+8],ecx  ; saving the first function parameter  [a]
push    rdi                    ; saving RDI that might be used outside
cmp     qword ptr [rsp+18h],0  ; if (&b==0) rsp+10h&b shift due to rdi
jne     FunctionParameters!arithmetic+0x16 (00000001`40001036) ; non-zero
xor     al,al                  ; false return result (0)
jmp     FunctionParameters!arithmetic+0x94a (00000001`4000106a) ; return
00000001`40001036:
mov     rax,qword ptr [rsp+18h] ; rax := address of b (in C: &b)
mov     eax,dword ptr [rax]    ; eax := [b] (in C: t = *b)
add     eax,dword ptr [rsp+10h] ; eax := [a] [rsp+8h&h] shift due to rdi
                        ; (in C: t = t + a)
mov     rcx,qword ptr [rsp+18h] ; rcx := address of b (in C: &b)
mov     dword ptr [rcx],eax    ; [b] := eax (in C: *b = t)
mov     eax,dword ptr [rsp+10h] ; eax := [a]
add     eax,1                  ; eax := eax + 1
mov     dword ptr [rsp+10h],eax ; [a] := eax (++a)
mov     rax,qword ptr [rsp+18h] ; rax := address of b (in C: &b)
mov     ecx,dword ptr [rsp+10h] ; ecx := [a] (in C: t = a)
imul    ecx,dword ptr [rax]    ; ecx := ecx * [b] (in C: t = t * *b)
mov     eax,ecx                ; saving ecx in eax
mov     rcx,qword ptr [rsp+18h] ; rcx := address of b (in C: &b)
mov     dword ptr [rcx],eax    ; [b] := eax (in C: *b = t)
mov     al,1                   ; return result (true, 1)
00000001`4000106a:
pop     rdi                    ; restoring saved RDI
ret                            ; return
```

## 第 x64.14 章：代码反汇编模式总结

本最终章总结了在阅读本书过程中遇到的各种模式。

### 函数序言 / 尾声

### 函数序言

```
mov qword ptr [rsp+XXX], rcx
; can also be dword mov if the function parameter is 32-bit
; mov dword ptr [rsp+XXX], ecx
;
; save more parameters if necessary from
; RDX, R8 and R9 registers
sub rsp, YYY
```

### 函数尾声

```
add rsp, YYY
ret
```

了解序言可以帮助识别符号文件或函数起始地址不正确的情况。例如，假设我们有以下堆栈跟踪：

```
func3+0x5F
func2+0x8F
func+0x20
```

如果我们反汇编 func2 函数并发现它不是以序言开头，我们可以假设堆栈跟踪需要更多关注：

```
0:000> u func2 func2+0x8F
add rsp, 10
ret
mov qword [rsp+XXX], rcx
```


这里是来自 printf 函数的另一个序言和尾声示例：

```
0:000> uf printf
FunctionParameters!printf:
49 00000001`400013e0 mov     qword ptr [rsp+8],rcx
49 00000001`400013e5 mov     qword ptr [rsp+10h],rdx
49 00000001`400013ea mov     qword ptr [rsp+18h],r8
49 00000001`400013ef mov     qword ptr [rsp+20h],r9
49 00000001`400013f4 sub     rsp,58h

FunctionParameters!printf+0x13c:
73 00000001`4000151c add     rsp,58h
73 00000001`40001520 ret
```

### 参数和局部变量

### 局部变量值

```
mov reg, [rsp+XXX]
```

### 局部变量地址

```
lea reg, [rsp+XXX]
```

### 从右到左传递前 4 个函数参数

```
RCX, RDX, R8, and R9
```

注意：虽然我们尚未看到超过 4 个函数参数的示例，但它们是通过栈传递的，例如，通过 PUSH 指令或通过 SUB RSP, XXX 分配更多栈空间，然后使用 MOV 指令。这里有一个示例：

```
0:000> uf CreateProcessW
kernel32!CreateProcessW:
00000000`76cea30 sub     rsp,68h
00000000`76cea34 mov     rax,qword ptr [rsp+0B8h]
00000000`76cea3c mov     qword ptr [rsp+58h],0
00000000`76cea45 mov     qword ptr [rsp+50h],rax
00000000`76cea4a mov     rax,qword ptr [rsp+0B0h]
00000000`76cea52 mov     qword ptr [rsp+48h],rax
00000000`76cea57 mov     qword ptr [rsp+0A8h]
00000000`76cea5f mov     qword ptr [rsp+40h],rax
00000000`76cea64 mov     rax,qword ptr [rsp+0A0h]
00000000`76cea6c mov     qword ptr [rsp+38h],rax
00000000`76cea71 mov     eax,dword ptr [rsp+98h]
00000000`76cea78 mov     dword ptr [rsp+30h],eax
00000000`76cea7c mov     eax,dword ptr [rsp+90h]
00000000`76cea83 mov     dword ptr [rsp+28h],eax
00000000`76cea87 mov     qword ptr [rsp+20h],r9
00000000`76cea8c mov     r9,r8
00000000`76cea8f mov     r8,rdx
00000000`76cea92 mov     rdx,rcx
```

```
00000000`76ceac95 xor ecx,ecx
00000000`76ceac97 call kernel32!CreateProcessInternalW (00000000`76ce8770)
00000000`76ceac9c add rsp,68h
00000000`76ceaca0 ret
```

### 静态/全局变量地址（或字符串常量）

```
mov reg, 0x00000001`0076d10
```

### 局部变量与局部变量地址

```
mov reg, [rsp+XXX] ; local variable
call func
```

```
lea reg, [rsp+XXX] ; local variable address
call func
```

### LEA（加载有效地址）

以下指令

```
lea rax, [rsp+0x8]
```

等效于以下算术序列：

```
mov rax, rsp
add rsp, 0x8
```

### 访问参数和局部变量

### 访问 DWORD 值

```
mov eax, dword ptr [rsp+0x8]
add eax, 0x1
```

### 访问 QWORD 值

```
mov rax, qword ptr [rsp+0x8]
add rax, 0x1
```

### 访问并解引用指向 DWORD 值的指针

```
lea rax, [rsp+0x8]
mov eax, dword ptr [rax]
add eax, 0x1
```

### 访问并解引用指向 QWORD 值的指针

```
lea rax, [rsp+0x8]
mov rax, qword ptr [rax]
add rax, 0x1
```
