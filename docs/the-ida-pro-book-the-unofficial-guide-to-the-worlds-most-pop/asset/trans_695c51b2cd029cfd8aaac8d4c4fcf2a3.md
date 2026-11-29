
返回时，以及可选的、当函数在反汇编中被引用时显示在旁边的注释。实际上，*.ids* 文件是压缩过的 *.idt* 文件，而 *.idt* 文件包含了对每个库函数的文本描述。

当可执行文件首次被加载到数据库时，IDA 会确定该可执行文件依赖于哪些共享库文件。对于每个共享库，IDA 会在 *<IDADIR>/ids* 目录结构中搜索对应的 *.ids* 文件，以获取可执行文件可能引用的任何库函数的描述。理解 *.ids* 文件并不一定包含函数签名信息这一点非常重要。因此，仅基于 *.ids* 文件中的信息，IDA 可能无法提供函数参数分析。然而，如果 *.ids* 文件包含有关函数所使用的调用约定以及函数在返回时从栈中清理的字节数的正确信息，IDA 仍能准确执行栈指针的记账。在 DLL 导出经过修饰的名称（mangled names）的情况下，IDA 可能能够根据修饰后的名称推断出函数的参数签名，在这种情况下，当加载 *.ids* 文件时，这些信息将变得可用。我们在下一节中描述 *.idt* 文件的语法。在这方面，*.til* 文件包含的信息对于反汇编函数调用更有用，但生成 *.til* 文件需要源代码。

## 创建 IDS 文件

使用 IDA 的 *idasutils* 实用工具来创建 *.ids* 文件。这些实用工具包括两个库解析器：用于从 Windows DLL 中提取信息的 *dll2idt* 和用于从 ar 风格库中提取信息的 *ar2idt*。在这两种情况下，输出都是一个文本 *.idt* 文件，其中每行对应一个导出的函数，将导出函数的序数号映射到函数名称。*.idt* 文件的语法非常直观，在随 *idasutils* 提供的 *readme.txt* 文件中有描述。*.idt* 文件中的大多数行根据以下方案用于描述导出函数：

- 一个导出条目以一个正数开头。该数字代表导出函数的序数号。
- 序数号后跟一个空格，然后是一个形式为 *Name=function* 的 *Name* 指令，例如，*Name=RegOpenKeyA*。如果使用特殊的序数值零，则 *Name* 指令用于指定当前 *.idt* 文件中描述的库的名称，如下例所示：

```
0 Name=advapi32.dll
```

- 可选的 *Pascal* 指令可用于指定函数使用 *stdcall* 调用约定，并指示函数在返回时从栈中移除多少字节。这里是一个例子：

```
483 Name=RegOpenKeyA Pascal=12
```

- 可以在导出条目后附加可选的 *Comment* 指令，以指定在反汇编中对函数的每个引用处显示的注释。一个完整的导出条目可能看起来像这样：

```
483 Name=RegOpenKeyA Pascal=12 Comment=Open a registry key
```

其他可选指令在 idsutils 的 readme.txt 文件中有描述。idsutils 解析工具的目的是尽可能自动化 .idt 文件的创建。创建 .idt 文件的第一步是获取要解析的库的副本；下一步是使用适当的解析工具对其进行解析。如果我们要为与 OpenSSL 相关的库 ssleay32.dll 创建 .idt 文件，我们将使用以下命令：

```
$ ./dll2idt.exe ssleay32.dll
Convert DLL to IDT file. Copyright 1997 by Yury Haron. Version 1.5
File: ssleay32.dll  ... ok
```

在这种情况下，成功解析会产生一个名为 SSLEAY32.idt 的文件。输入文件名和输出文件名之间的大小写差异是由于 dll2idt 基于 DLL 本身包含的信息来推导输出文件的名称。生成的 .idt 文件的前几行如下所示：

```
ALIGNMENT 4
;DECLARATION
;
0 Name=SSLEAY32.dll
;
121 Name=BIO_f_ssl
173 Name=BIO_new_buffer_ssl_connect
122 Name=BIO_new_ssl
174 Name=BIO_new_ssl_connect
124 Name=BIO_ssl_copy_session_id
```

请注意，解析器无法确定函数是否使用 stdcall，如果是，有多少字节从栈中清除。任何 Pascal 或 Comment 指令的添加必须在创建最终的 .ids 文件之前使用文本编辑器手动完成。创建 .ids 的最后步骤是使用 zipids 实用工具压缩 .idt 文件，然后将生成的 .ids 文件复制到 <IDADIR>/ids。

```
$ ./zipids.exe SSLEAY32.idt
File: SSLEAY32.idt  ... {219 entries [0/0/0]}       packed
$ cp SSLEAY32.ids ../ida/ids
```

此时，只要加载链接到 ssleay32.dll 的二进制文件，IDA 就会加载 SSLEAY32.idt。如果您选择不将新创建的 .ids 文件复制到 <IDADIR>/ids，您可以随时通过 文件 ▶ 加载文件 ▶ IDS 文件 来加载它们。

使用 .ids 文件的另一个额外步骤允许您将 .ids 文件链接到特定的 .sig 或 .til 文件。当您选择 .ids 文件时，IDA 会利用一个名为 `<IDADIR>/Ida/idsnames` 的 IDS 配置文件。该文本文件包含用于以下内容的行：

- 将共享库名称映射到其对应的 .ids 文件名。这允许 IDA 在共享库名称无法直接转换为 MS-DOS 风格的 8.3 文件名时找到正确的 .ids 文件，如下例所示：

```
libc.so.6    libc.ids
```

- 将 .ids 文件映射到 .til 文件。在这种情况下，每当 IDA 加载指定的 .ids 文件时，它都会自动加载指定的 .til 文件。以下示例会导致在加载 `SSLEAY32.ids` 的任何时候都加载 `openssl.til`（有关语法详情，请参阅 idsnames）：

```
SSLEAY32.ids    SSLEAY32.ids    openssl.til
```

- 将 .sig 文件映射到对应的 .ids 文件。在这种情况下，每当对反汇编应用命名的 .sig 文件时，IDA 都会加载指示的 .ids 文件。以下行指示 IDA 每当用户应用 `libssl.sig` FLIRT 签名时加载 `SSLEAY32.ids`：

```
libssl.sig    SSLEAY32.ids
```

在第 15 章中，我们将查看库解析器的基于脚本的替代方案，由 idstools 提供，并将利用 IDA 的函数分析功能来生成更具描述性的 .idb 文件。

## 使用 loadint 增强预定义注释

在第 7 章中，我们介绍了 IDA 的自动注释概念，启用后，IDA 会显示描述每条汇编语言指令的注释。以下列表中给出了此类注释的两个示例：

```text
.text:08048654    lea    ecx, [esp+arg_0] ; Load Effective Address
.text:08048658    and    esp, 0FFFFFFF0h ; Logical AND
```

这些预定义注释的来源是文件 `<IDADIR>/ida.int`，其中包含按 CPU 类型排序，其次按指令类型排序的注释。当自动注释打开时，IDA 在反汇编中搜索与每条指令关联的注释，如果这些注释存在于 `ida.int` 中，则将其显示在右边缘。loadint 实用程序为您提供修改现有注释或向 `ida.int` 添加新注释的能力。与我们讨论过的其他附加实用程序一样，loadint 在随 loadint 分发提供的 `readme.txt` 文件中有文档说明。loadint 分发还包含 IDA 所有处理器模块的预定义注释，形式为大量的 .cmt 文件。

修改现有注释是一个简单的事情：定位与您关注的处理器相关的注释文件（例如，x86 的 pc.cmt），修改您希望修改文本的任何注释，运行 loadint 重新创建 ida.int 注释文件，最后将生成的 ida.int 文件复制到您的主要 IDA 目录中，下次启动 IDA 时它将在那里被加载。重建注释数据库的简单运行示例如下：

```
$ ./loadint comment.cmt ida.int
Comment base loader. Version 2.04. Copyright (c) 1991-2011 Hex-Rays

17566 cases, 17033 strings, total length: 580575
```

您可能希望进行的更改示例包括修改现有注释或为没有分配注释的指令启用注释。例如，在 pc.cmt 文件中，几个更常见的指令被注释掉，以便在启用自动注释时不生成过多的注释。从 pc.cmt 中提取的以下行表明，x86 mov 指令默认不生成注释：

```
NN_ltr:                 "Load Task Register"
//NN_mov:              "Move Data"
NN_movsp:               "Move to/from Special Registers"
```

如果您希望为 mov 指令启用注释，请取消中间行的注释并按前面所述的步骤重建注释数据库。

loadint 文档中隐藏的一个说明指出，loadint 必须能够定位文件 ida.hlp，该文件随您的 IDA 发行版提供。如果您收到以下错误消息，您应该将 ida.hlp 复制到 loadint 目录中，然后重新运行 loadint。

```
$ ./loadint comment.cmt ida.int
Comment base loader. Version 2.04. Copyright (c) 1991-2011 Hex-Rays
Can't initialize help system.
File name: 'ida.hlp', Reason: can't find file (take it from IDA distribution).
```

或者，您可以使用 loadint 的 -n 开关来指定 <IDADIR> 的位置，如下面的命令行所示：

```
$ ./loadint -n <IDADIR> comment.cmt ida.int
```

文件 comment.cmt 充当 loadint 过程的主输入文件。该文件的语法在 loadint 文档中有描述。简而言之，comment.cmt 创建从处理器类型到相关注释文件的映射。各个处理器特定的注释文件反过来指定从特定指令到每个指令相关注释文本的映射。

