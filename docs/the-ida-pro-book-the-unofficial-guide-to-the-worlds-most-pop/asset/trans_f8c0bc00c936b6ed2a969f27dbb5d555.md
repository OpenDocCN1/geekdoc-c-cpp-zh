
- **lnames**：一个由空终止的字符指针数组，指向与处理器相关的长名称（例如 *Python 2.4 字节码*）。该数组应包含与 `shnames` 数组相同数量的元素。
- **asms**：指向目标汇编器（`asm_t`）结构体的指针数组，由空终止。

`shnames` 和 `lnames` 数组指定了当前处理器模块能够处理的所有处理器类型的名称。用户可以在选项 ▶ 常规对话框的分析选项卡中选择备用处理器，如图 19-1 所示。

支持多种处理器的处理器模块应处理 `processor_t.newprc` 通知，以接收处理器更改的信息。

![](img/a98e6704ce72da5cb46ef4ee9cbdae9a_427_0.png)

图 19.1：选择备用处理器和汇编器

`asm_t` 结构体用于描述汇编语言的一些语法元素，例如十六进制数、字符串和字符定界符的格式，以及汇编语言中常用的一些关键字。`asms` 字段的目的是允许单个处理器模块生成几种不同风格的汇编语言。支持多种汇编器的处理器模块应处理 `processor_t.newasm` 通知，以接收处理器更改的通知。

最终，我们简单的 Python 处理器完成版能够生成如下代码：

```
ROM:00156        LOAD_CONST 12
ROM:00159        COMPARE_OP ==
ROM:00162        JUMP_IF_FALSE loc_182
ROM:00165        POP_TOP
ROM:00166        LOAD_NAME 4
ROM:00169        LOAD_ATTR 10
ROM:00172        LOAD_NAME 5
ROM:00175        CALL_FUNCTION 1
ROM:00178        POP_TOP
ROM:00179        JUMP_FORWARD loc_183
ROM:00182 # ------------------------------------------------------------
ROM:00182 loc_182:                          # CODE XREF: ROM:00162j
ROM:00182        POP_TOP
ROM:00183
ROM:00183 loc_183:                          # CODE XREF: ROM:00179j
ROM:00183        LOAD_CONST 0
ROM:00186        RETURN_VALUE
```

虽然可以生成揭示比这更多信息的 Python 反汇编结果，但这需要比本示例所假设的对 .pyc 文件格式有更深入的了解。书中网站上提供了一个功能更完善的 Python 处理器模块。

## 构建处理器模块

构建和安装 IDA 处理器模块的过程与构建插件和加载器的过程非常相似，但有一个主要区别，如果不遵循该区别，可能会导致 IDA 无法使用你的处理器。构建过程中的一些细微差异包括以下几点：

1. 处理器文件扩展名在 Windows 上是 .w32/.w64，在 Linux 上是 .ilx/.ilx64，在 OS X 平台上是 .inc/.inc64。
2. SDK 示例处理器（以及我们自己的处理器）的构建脚本将新创建的处理器二进制文件存储到 <SDKDIR>/bin/procs 中。
3. 处理器模块通过复制编译后的处理器二进制文件到 <IDADIR>/procs 来安装。
4. Windows 处理器模块要求使用 SDK 提供的定制 MS-DOS 存根¹。
5. 基于 Windows 的处理器模块需要一个插件和加载器不需要的外部自定义后处理步骤。该步骤的目的是将处理器描述字符串插入编译后的处理器二进制文件中的特定位置。该描述字符串显示在 IDA 加载文件对话框的处理器下拉列表部分。

当你构建基于 Windows 的处理器模块时，预期使用 SDK 提供的定制 MS-DOS 存根（<SDKDIR>/module/stub）。为了使用定制的 MS-DOS 存根，你必须指示链接器使用你的存根，而不是它默认包含的存根。在使用 Windows 特定的编译器时，有时可以通过使用模块定义（.def）文件来指定备用存根。Borland 工具（由 Hex-Rays 使用）支持使用 *.def* 文件指定备用存根。SDK 包含 `<SDKDIR>\module\def.def` 供你使用，如果你恰好在使用 Borland 工具。GNU 和 Microsoft 链接器都支持 *.def* 文件（尽管语法略有不同）；但是，它们都不支持指定替代 MS-DOS 存根，这显然会在使用这些编译器时造成问题。

假设你设法使用 SDK 提供的定制 MS-DOS 存根构建了处理器模块，你仍然需要将处理器描述注释插入处理器二进制文件中。这是 `<SDKDIR>\bin\mkidp.exe` 实用程序的用途。你可以使用以下语法调用 *mkidp* 来为处理器添加描述：

```
$ mkidp module description
```

这里，*module* 是你的处理器模块的路径，而 *description* 是你的模块的文本描述，格式如下：

```
Long module name:short module name
```

为了为我们的 Python 处理器模块添加描述，我们可能会使用以下命令行：

```
$ ../mkidp procs/python.w32 "Python Bytecode:python"
```

*mkidp* 实用程序试图将提供的描述插入到指定模块中文件偏移 128 字节处的位置，在 MS-DOS 存根和 PE 头之间的空间内，假设存在这样的空间。如果由于 PE 头离 MS-DOS 存根末尾太近而没有足够的空间，你将收到以下错误消息：

```
mkidp: too long processor description
```

此时事情变得更加依赖于你的工具，因为使用 Microsoft 链接器构建的处理器将有足够的空间插入描述，而使用 GNU 链接器构建的处理器则没有。

为了澄清我们的困惑并让我们能够使用 Microsoft 或 GNU 工具，我们开发了一个称为 *fix_proc* 的实用程序，它可以在书的网站第 19 章部分找到。*fix_proc* 实用程序使用与 *mkidp* 相同的命令行语法，但它提供了额外的行为，允许它将处理器描述插入由大多数编译器构建的处理器模块中。当 *fix_proc* 运行时，它用 SDK 提供的存根替换处理器现有的 MS-DOS 存根（从而消除了构建过程中使用 *.def* 文件的需求）。同时，*fix_proc* 执行必要的操作来重新定位处理器的 PE 头，以创建足够的空间来容纳处理器描述字符串，最终将描述字符串插入处理器二进制文件中的正确位置。我们在执行处理器模块所需的后处理步骤时，使用 *fix_proc* 作为 *mkidp* 的替代。

> **注意**
>
> *严格来说，处理器模块不需要使用 SDK 的 MS-DOS 存根。只要 IDA 在处理器模块中 128 字节处找到描述字符串，它就能正常工作。在 fix_proc 中，我们用 SDK 存根替换现有的 MS-DOS 存根，仅仅是为了避免在专门用于描述字符串的空间上可能出现的任何冲突。*

表 19-1 描述了基于用于构建它们的工具的处理器特性。

只有具有有效描述的处理器才会列在文件加载对话框中。换句话说，如果没有有效的描述字段，就无法选择处理器模块。

表 19-1：IDA 处理器模块的后处理（按编译器）

| 工具 | 初始构建<br>使用 def？ | 初始构建<br>有存根？ | mkidp 之后<br>有存根？ | mkidp 之后<br>有描述？ | fix_proc 之后<br>有存根？ | fix_proc 之后<br>有描述？ |
|---|---|---|---|---|---|---|
| Borland | 是 | 是 | 是 | 是 | 是 | 是 |
| Microsoft | 否 | 否 | 否 | 是 | 是 | 是 |
| GNU | 否 | 否 | 否 | 否 | 是 | 是 |

构建过程中的所有这些差异都需要对清单 17-1 中介绍的 makefile 进行更多修改，这比构建加载器模块所需的更多。清单 19-1 展示了一个修改后的 makefile，用于构建我们的示例 Python 处理器。

```makefile
#Set this variable to point to your SDK directory
IDA_SDK=../../

PLATFORM=$(shell uname | cut -f 1 -d _)

ifneq "$(PLATFORM)" "MINGW32"
IDA=$(HOME)/ida
endif

#Set this variable to the desired name of your compiled processor
PROC=python

#Specify a description string for your processor, this is required
#The syntax is <long name>:<short name>
DESCRIPTION=Python Bytecode:python

ifeq "$(PLATFORM)" "MINGW32"
PLATFORM_CFLAGS=-D_NT -D_IDP__ -DWIN32 -Os -fno-rtti
PLATFORM_LDFLAGS=-Shared -s
LIBDIR=$(shell find ../../ -type d | grep -E "(lib|lib)/gcc.w32")
ifeq ($(strip $(LIBDIR)),)
LIBDIR=../../lib/x86_win_gcc_32
endif
IDALIB=$(LIBDIR)/ida.a
PROC_EXT=.w32
```
