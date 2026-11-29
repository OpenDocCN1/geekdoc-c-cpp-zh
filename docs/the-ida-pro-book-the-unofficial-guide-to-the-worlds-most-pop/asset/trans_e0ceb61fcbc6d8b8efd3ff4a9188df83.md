
对于二进制文件，这些技术让普通用户也能接触到二进制分析，从而获得对其所用软件是否存在漏洞的一定程度确信。

无论是在源代码层面还是二进制层面进行审计，基本的静态分析技术包括审计对 `strcpy` 和 `sprintf` 等存在风险函数的使用、审计对 `malloc` 和 `VirtualAlloc` 等动态内存分配例程返回缓冲区的审计，以及对通过 `recv`、`read`、`fgets` 及许多其他类似函数接收的用户输入的处理方式进行审计。在数据库中找到这些调用并不困难。例如，为了追踪所有对 `strcpy` 的调用，我们可以执行以下步骤：

- 1. 找到 `strcpy` 函数。
- 2. 将光标定位在 `strcpy` 标签上，然后选择 View ▸ Open Subviews ▸ Cross References，显示对 `strcpy` 函数的所有交叉引用。
- 3. 访问每个交叉引用，并分析传递给 `strcpy` 的参数，以确定是否可能发生缓冲区溢出。

步骤 3 可能需要大量的代码和数据流分析，才能理解函数调用的所有潜在输入。这种任务的复杂性应该是显而易见的。步骤 1 虽然看似简单，但可能需要你付出一些努力。定位 `strcpy` 可能只需使用 Jump ▸ Jump to Address 命令 (G) 并输入 `strcpy` 作为跳转地址即可。在 Windows PE 二进制文件或静态链接的 ELF 二进制文件中，通常这就足够了。然而，对于其他二进制文件，可能需要额外的步骤。在动态链接的 ELF 二进制文件中，使用跳转命令可能无法直接带你到达目标函数。相反，它很可能会带你进入 extern 段（该段参与动态链接过程）。这里展示了一个 IDA 对 extern 段中 `strcpy` 条目的表示：

```text
❶ extern:804DECC        extrn strcpy:near      ; CODE XREF: _strcpy↑j
  extern:804DECC                               ; DATA XREF: .got:off_804D5E4↑o
```

为了混淆情况，该位置似乎完全没有命名为 `strcpy`（它确实被命名为 `strcpy`，但名称被缩进了），并且对该位置唯一的代码交叉引用 ❶ 是一个来自名为 `_strcpy` 的函数的跳转交叉引用，同时 .got 段也对该位置进行了数据交叉引用。实际引用该位置的函数名为 `_strcpy`，这在显示中并不明显。在这种情况下，IDA 用下划线替换了点字符，因为 IDA 默认认为点不是有效的标识符字符。双击代码交叉引用会将我们带到程序中 `strcpy` 的过程链接表（.plt）条目，如下所示：

```c
.plt:08049E90 _strcpy      proc near           ; CODE XREF: decoded5Fup
.plt:08049E90                        ; extract_int_argument+24up...
.plt:08049E90            jmp     ds:off_804D5E4
.plt:08049E90 _strcpy      endp
```

如果我们改为遵循数据交叉引用，最终会到达对应的 `strcpy` 的 .got 条目，如下所示：

```assembly
.got:0804D5E4 off_804D5E4 dd offset strcpy  ; DATA XREF: _strcpy+T
```

在 .got 条目中，我们会遇到指向 .plt 段中 .strcpy 函数的另一个数据交叉引用。实际上，遵循数据交叉引用是从 extern 段导航到 .plt 段的最可靠方法。在动态链接的 ELF 二进制文件中，函数是通过过程链接表间接调用的。现在我们已经到达 .plt，我们可以打开对 `_strcpy`（实际上是 `.strcpy`）的交叉引用，并开始审计每个调用（在此示例中至少有两个调用）。当我们有一个包含多个常见函数列表，并希望定位和审计其调用时，这个过程可能会变得繁琐。此时，开发一个脚本以自动定位并注释所有有趣的函数调用可能会很有用。在注释就位后，我们可以执行简单的搜索，从一个审计位置移动到另一个位置。此类脚本的基础是一个能够可靠定位另一个函数的函数，以便我们可以找到对该函数的所有交叉引用。基于前文讨论中获得的对 ELF 二进制文件的理解，列表 22-1 中的 IDC 函数将函数名作为输入参数，并返回适合交叉引用迭代的地址。

```c
static getFuncAddr(fname) {
    auto func = LocByName(fname);
    if (func != BADADDR) {
        auto seg = SegName(func);
        /*what segment did we find it in*/
        if (seg == "extern") { /*Likely an ELF if we are in "extern"
            */First (and only) data xref should be from got
            func = DfirstB(func);
            if (func != BADADDR) {
                seg = SegName(func);
                if (seg != ".got") return BADADDR;
                /*Now, first (and only) data xref should be from plt
                func = DfirstB(func);
                if (func != BADADDR) {
                    seg = SegName(func);
                    if (seg != ".plt") return BADADDR;
                }
            }
        }
    } else if (seg != ".text") {
        //otherwise, if the name was not in the .text section, then we
        // don't have an algorithm for finding it automatically
        func = BADADDR;
    }
    return func;
}
```

*列表 22-1：查找函数的可调用地址*

使用提供的返回地址，现在可以追踪到我们要审计其使用的任何函数的所有引用。列表 22-2 中的 IDC 函数利用前一个示例中的 `getFuncAddr` 函数来获取函数地址，并在该函数的所有调用处添加注释。

```c
static flagCalls(fname) {
    auto func, xref;
    //get the callable address of the named function
    func = getFuncAddr(fname);
    if (func != BADADDR) {
        //Iterate through calls to the named function, and add a comment
        //at each call
        for (xref = RfirstB(func); xref != BADADDR; xref = RnextB(func, xref)) {
            if (XrefType() == fl_CN || XrefType() == fl_CF) {
                MakeComm(xref, "*** AUDIT HERE ***");
            }
        }
        //Iterate through data references to the named function, and add a
        //comment at reference
        for (xref = DfirstB(func); xref != BADADDR; xref = DnextB(func, xref)) {
            if (XrefType() == dr_O) {
                MakeComm(xref, "*** AUDIT HERE ***");
            }
        }
    }
}
```

*列表 22-2：标记对指定函数的调用*

一旦定位到所需函数的地址 ❶，就会使用两个循环来迭代该函数的交叉引用。在第一个循环 ❷ 中，会在每个调用感兴趣函数的位置插入注释。在第二个循环 ❸ 中，会在每个获取函数地址的位置（使用偏移交叉引用类型）插入额外的注释。第二个循环是为了追踪以下样式的调用：

```text
.text:000194EA                 mov     esi, ds:strcpy
.text:000194F0                 push    offset loc_404006
.text:000194F5                 add     edi, 160h
```

```assembly
.text:000194FB          push    edi
❶ .text:000194FC call    esi
```

在这个示例中，编译器将 `strcpy` 函数的地址缓存在 ESI 寄存器中 ❶，以便稍后 ❷ 在程序中使用一种更快的方式来调用 `strcpy`。这里显示的 call 指令执行速度更快，因为它既更小（2 字节），又无需额外操作来解析调用目标，因为地址已经包含在 CPU 的 ESI 寄存器中。当一个函数对另一个函数进行多次调用时，编译器可能会选择生成这种类型的代码。

鉴于此示例中调用的间接性，我们示例中的 `flagCalls` 函数可能只能看到对 `strcpy` 的数据交叉引用 ❶，而无法看到对 `strcpy` 的调用 ❷，因为 call 指令没有直接引用 `strcpy`。然而，在实践中，IDA 具有一些有限的数据流分析能力，在这种情况下可能会生成这里所示的反汇编结果：

```assembly
.text:000194EA          mov     esi, ds:strcpy
.text:000194F0          push    offset loc_404006
.text:000194F5          add     edi, 160h
.text:000194FB          push    edi
❶ .text:000194FC call    esi ; strcpy
```

请注意，call 指令 ❶ 已被添加注释，表明 IDA 认为正在调用哪个函数。除了插入注释外，IDA 还会添加从调用点到被调用函数的代码交叉引用。这有益于 `flagCalls` 函数，因为在这种情况下，call 指令将通过代码交叉引用被发现并添加注释。

为了完成我们的示例脚本，我们需要一个主函数，用于对所有我们要审计的函数调用 `flagCalls`。以下是一个简单的示例，用于注释本节前面提到的某些函数的调用：

```c
static main() {
    flagCalls("strcpy");
    flagCalls("strcat");
    flagCalls("sprintf");
    flagCalls("gets");
}
```

运行此脚本后，我们可以通过搜索插入的注释文本 *** AUDIT *** 从一个有趣的调用移动到下一个。当然，从分析角度来看，这仍然留下了大量的工作要做，因为程序调用 `strcpy` 这一事实本身并不意味着该程序存在可利用漏洞。这就是数据流分析发挥作用的地方。为了理解特定的 `strcpy` 调用是否可利用，你必须确定传递给 `strcpy` 的参数，并评估这些参数是否可以被操纵以利于你。

