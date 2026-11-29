

对底层汇编代码的理解。一旦我们花些时间研究示例算法的工作机制，就可能将前面的 IDC 脚本缩短为以下内容：

```text
auto var_4, addr;
for (var_4 = 0; var_4 < 0xc3c1; var_4++) {
    addr = 0x8048880 + var_4;
    PatchByte(addr, Byte(addr) ^ 0x4b);
}
```

作为一种替代方案，如果我们不希望以任何方式修改数据库，且处理的是 ASCII 数据时，我们可以将 `PatchByte` 函数替换为对 `Message` 的调用；或者，如果处理的是二进制数据，我们也可以选择将数据写入文件。

## IDAPython

IDAPython 是由 Gergely Erdelyi 开发的一个插件，它将 Python 解释器集成到了 IDA 中。结合提供的 Python 绑定库，该插件允许你编写能够完全访问 IDC 脚本语言所有功能的 Python 脚本。使用 IDAPython 的一个明显优势是能够访问 Python 的原生数据处理能力以及全套 Python 模块。此外，IDAPython 还暴露了 IDA SDK 功能的重要部分，使得比使用 IDC 更强大的脚本编写成为可能。IDAPython 在 IDA 社区中拥有相当多的追随者。Ilfak 的博客[11] 包含了许多使用 Python 脚本解决问题的有趣示例，而 OpenRCE.org 论坛中经常发布关于 IDAPython 的问题、答案以及许多其他有用的脚本。[12] 此外，诸如 Zynamics 公司的 BinNavi[13] 等第三方工具依赖 IDA 和 IDAPython 来执行工具所需的各项任务。

自 IDA 5.4 版本起，Hex-Rays 已将 IDAPython 作为标准插件提供。该插件的源代码可在 IDA-Python 项目页面上下载，[14] 而 API 文档可在 Hex-Rays 网站上获取。[15] IDA 仅在检测到运行 IDA 的计算机上安装了 Python 时才启用该插件。IDA 的 Windows 版本附带并安装了一个兼容版本的 Python，[16] 而 Linux 和 OS X 版本的 IDA 则将正确安装 Python 的任务留给用户。在 Linux 上，当前版本的 IDA（6.1）寻找 Python 2.6。IDAPython 与 Python 2.7 兼容，如果你创建从所需的 Python 2.6 库指向现有 Python 2.7 库的符号链接，IDA 也能正常工作。如果你拥有 Python 2.7，类似以下命令可以创建使 IDA 满意的符号链接：

- 11. 参见 `http://www.hexblog.com`。
- 12. 参见 `http://www.openrce.org/articles/`。
- 13. 参见 `http://www.zynamics.com/binnavi.html`。
- 14. 参见 `http://code.google.com/p/idapython/`。
- 15. 参见 `http://www.hex-rays.com/idapro/idapython_docs/index.html`。
- 16. 参见 `http://www.python.org`。

```bash
# ln -s /usr/lib/libpython2.7.so.1.0 /usr/lib/libpython2.6.so.1.0
```

OS X 用户可能会发现 OS X 自带的 Python 版本比 IDA 要求的版本旧。如果是这种情况，应从 www.python.org 下载合适的 Python 安装程序。[17]

- 17. 参见 `http://www.python.org/download/mac/`。

### 使用 IDAPython

IDAPython 通过使三个 Python 模块可用，将 Python 代码桥接到 IDA，每个模块都服务于特定目的。核心 IDA API（通过 SDK 暴露）可通过 `idaapi` 模块访问。IDC 中存在的所有函数都在 IDAPython 的 `idc` 模块中可用。IDAPython 随附的第三个模块是 `idautils`，它提供了许多实用函数，其中许多返回各种数据库相关对象的 Python 列表，例如函数或交叉引用。`idc` 和 `idautils` 模块会自动为所有 IDAPython 脚本导入。另一方面，如果你需要 `idaapi`，必须自行导入。

使用 IDAPython 时，请记住该插件将单个 Python 解释器实例嵌入到 IDA 中。该解释器在你关闭 IDA 之前不会被销毁。因此，你可以将所有脚本和语句视为在单个 Python shell 会话中运行。例如，一旦你在 IDA 会话中首次导入了 `idaapi` 模块，在重启 IDA 之前你永远不需要再次导入它。同样，已初始化的变量和函数定义会保留其值，直到被重新定义或你退出 IDA。

学习 IDA 的 Python API 有多种策略。如果你已经有使用 IDC 或使用 IDA SDK 编程的一些经验，那么使用 `idaapi` 和 `idc` 模块时会感觉如鱼得水。快速回顾 `idautils` 模块中的附加功能，应该就足以让你开始充分利用 IDAPython。如果你有 IDC 或 SDK 的先验经验，那么你可以深入研究 Hex-Rays 提供的 Python API 文档，以熟悉其提供的功能。请记住，`idc` 模块基本上镜像了 IDC API，你可能会发现 IDA 内置帮助中的 IDC 函数列表非常有用。同样，本章前面介绍的 IDC 函数描述同样适用于 `idc` 模块中对应的函数。

## IDAPython 脚本示例

为了在 IDC 和 IDAPython 之间提供比较和对比，以下部分呈现了在 IDC 讨论中之前看到的相同示例用例。尽可能利用 Python 特有的功能来展示通过 Python 脚本编写可以获得的某些效率。

### 枚举函数

IDAPython 的优点之一是其利用 Python 强大的数据类型来简化对数据库对象集合的访问。在清单 15-8 中，我们用 Python 重新实现了清单 15-1 中的函数枚举脚本。回忆一下，该脚本的目的是遍历数据库中的每个函数，并打印每个函数的基本信息，包括函数的起始和结束地址、函数参数的大小以及函数局部变量空间的大小。所有输出都发送到输出窗口。

```python
funcs = Functions()❶
for f in funcs:❷
    name = Name(f)
    end = GetFunctionAttr(f, FUNCATTR_END)
    locals = GetFunctionAttr(f, FUNCATTR_FRSIZE)
    frame = GetFrame(f)        # retrieve a handle to the function's stack frame
    if frame is None: continue
    ret = GetMemberOffset(frame, " r")  # " r" is the name of the return address
    if ret == -1: continue
    firstArg = ret + 4
    args = GetStructSize(frame) - firstArg
    Message("Function: %s, starts at %x, ends at %x\n" % (name, f, end))
    Message("  Local variable area is %d bytes\n" % locals)
    Message("  Arguments occupy %d bytes (%d args)\n" % (args, args / 4))
```

*清单 15-8：使用 Python 枚举函数*

对于这个特定的脚本，使用 Python 在效率方面带来的提升很小，除了使用 `Functions` ❶ 列表生成器，它便于执行 ❷ 处的 `for` 循环。

### 枚举指令

清单 15-9 展示了如何使用 Python 编写清单 15-2 中的指令计数脚本，利用 `idautils` 模块中可用的列表生成器。

```python
from idaapi import *
func = get_func(here())❶  # here() is synonymous with ScreenEA()
if not func is None:
    fname = Name(func.startEA)
    count = 0
    for i in FuncItems(func.startEA)❷: count = count + 1
    Warning("%s contains %d instructions\n" % (fname,count))
else:
    Warning("No function found at location %x" % here())
```

清单 15-9：Python 中的指令枚举

与 IDC 版本的差异包括使用 SDK 函数 ❶（通过 `idaapi` 访问）来获取函数对象（具体来说是 `func_t`）的引用，以及使用 `FuncItems` 生成器 ❷（来自 `idautils`）以便于遍历函数内的所有指令。由于我们不能对生成器使用 Python 的 `len` 函数，因此我们仍然必须遍历生成器列表，以一次一条地计算每条指令。

### 枚举交叉引用

`idautils` 模块包含几个生成器函数，它们以比我们在 IDC 中看到的更直观的方式构建交叉引用列表。清单 15-10 重写了我们在清单 15-3 中看到的函数调用枚举脚本。

```python
from idaapi import *
func = get_func(here())
if not func is None:
    fname = Name(func.startEA)
    items = FuncItems(func.startEA)
    for i in items:
        for xref in XrefsFrom(i, 0):❶
            if xref.type != fl_CN or xref.type == fl_CF:
                Message("%s calls %s from 0x%x\n" % (fname, Name(xref.to), i))
else:
    Warning("No function found at location %x" % here())
```

清单 15-10：使用 Python 枚举函数调用

该脚本中新引入的是 `XrefsFrom` 生成器 ❶（来自 `idautils`）的使用，用于遍历当前指令的所有交叉引用。`XrefsFrom` 返回对 `xrefblk_t` 对象的引用，该对象包含关于当前交叉引用的详细信息。

### 枚举导出函数

清单 15-11 是清单 15-5 中 `.idt` 生成脚本的 Python 版本。

```python
file = AskFile(1, "*.idt", "Select IDT save file")
with open(file, 'w') as fd:
    fd.write("ALIGNMENT 4\n")
    fd.write("0 Name=%s\n" % GetInputFile())
    for i in range(GetEntryPointQty()):
        ord = GetEntryOrdinal(i)
        if ord == 0: continue
        addr = GetEntryPoint(ord)
```

