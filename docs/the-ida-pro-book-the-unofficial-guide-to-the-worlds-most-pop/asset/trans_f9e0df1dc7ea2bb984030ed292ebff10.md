

filebase 函数是加载器的核心函数。其原型如下：

```c
int ida_export filebase(linput_t *li, long pos, ea_t ea1, ea_t ea2, int patchable);
```

该函数从提供的 `linput_t` 对象开始读取字节，起始位置由 `pos` 指定的文件位置决定。这些字节将被加载到数据库中，从地址 `ea1` 开始，直到但不包括 `ea2`。读取的总字节数计算为 `ea2 – ea1`。`patchable` 参数指示 IDA 是否应维护文件偏移量及其在数据库中对应位置之间的内部映射关系。为了维护这样的映射关系，该参数应设置为 `FILEREG_PATCHABLE`，这将允许生成 IDA DIF 文件，如第 14 章中所述。

`add_entry` 函数是加载过程中的另一个重要函数。反汇编过程只能从已知包含指令的地址开始。对于递归下降反汇编器而言，这些地址通常通过解析文件以获取入口点（例如导出函数）来获得。`add_entry` 的原型如下：

```c
bool ida_export add_entry(uval_t ord, ea_t ea, const char *name, bool makecode);
```

`ord` 参数对于通过序数号（ordinal number）导出（除了函数名之外）的导出函数很有用。如果入口点没有关联的序数号，则 `ord` 应设置为与 `ea` 参数相同的值。`ea` 参数指定入口点的有效地址，而 `name` 参数指定与入口点相关联的名称。符号名称 `_start` 通常用于程序的初始执行地址。布尔型 `makecode` 参数指定是否将指定地址视为代码（true）或非代码（false）。导出的数据项，例如加载器模块内的 LDS，是非代码入口点的例子。

我们在 simpleton 加载器中实现的最后一个函数 `save_simpleton_file`，用于从数据库内容创建 simpleton 文件。我们的实现如下所示：

```c
int idaapi save_simpleton_file(FILE *fp, const char *filename) {
    uint32 magic = SIMPLETON_MAGIC;
    if (fp == NULL) return 1;    //特殊情况，成功表示我们可以保存文件
    segment_t *s = getseg(0);    //获取段0，唯一的段
    if (s) {
        uint32 sz = s->endEA - s->startEA;    //计算段大小
        qfwrite(fp, &magic, sizeof(uint32));    //写入魔术值
        qfwrite(fp, &sz, sizeof(uint32));    //写入段大小
        qfwrite(fp, &s->startEA, sizeof(uint32));    //写入基地址
        base2file(fp, sizeof(Simpleton), s->startEA, s->endEA);    //转储段
        return 1;    //返回成功
    } else {
        return 0; //返回失败
    }
}
```

`loader_t` 的 `save_file` 函数接收一个 `FILE` 流指针 `fp`，函数应将输出写入该指针。`filename` 参数是加载器的 `accept_file` 函数填充的相同名称。如前所述，`save_file` 函数是在响应 IDA 的 **文件 ▶ 生成文件 ▶ 创建 EXE 文件** 命令时调用的。响应此命令时，IDA 最初调用 `save_file` 并将 `fp` 设置为 NULL。在这种调用方式下，`save_file` 正在查询是否能生成由 `filename` 指定的类型的输出文件，在这种情况下，如果 `save_file` 无法创建指定的文件类型，则应返回 0；如果可以创建指定文件，则返回 1。例如，只有当数据库中存在特定信息时，加载器才能创建有效的输出文件。

当使用有效的（非 NULL）`FILE` 指针调用时，`save_file` 应将有效的输出文件表示写入提供的 `FILE` 流。在这种情况下，IDA 在向用户显示文件保存对话框后创建 `FILE` 流。

## IDA 与文件指针

如果您为 Windows 版本的 IDA 开发模块，IDA `FILE` 流行为的一个非常重要方面记录在 `fpro.h` 中，这是由于 IDA 的核心 DLL `ida.wll.dll` 是使用 Borland 工具构建的。简而言之，Borland 文件指针可能无法在程序模块之间共享，任何试图这样做都可能导致访问违规，甚至使 IDA 崩溃。为了解决这个问题，IDA 提供了一组完整的包装函数，以 `qfxxx` 的形式（例如 `qfprintf`），在 `fpro.h` 中声明，作为标准 C 风格 `FILE` 操作例程（例如 `fprintf`）的替代方案。然而，在使用这些函数时需要谨慎，因为 `qfxxx` 函数并不总是使用与其 C 风格对应函数相同的参数（例如 `qfwrite` 和 `fwrite`）。如果您希望使用 C 风格 `FILE` 操作函数，必须记住以下规则：

- 您必须在模块中包含 `fpro.h` 之前定义 `USE_STANDARD_FILE_FUNCTIONS` 宏。
- 您不能将 IDA 提供的 `FILE` 指针与 C 库的 `FILE` 函数混用。
- 您不能将从 C 库函数获得的 `FILE` 指针与 IDA 的 `qfxxx` 函数混用。

回到 `save_simpleton_file` 函数，在我们实现 `save_file` 功能时使用的唯一真正有趣的函数是 `base2file`，它是 `load_simpleton_file` 中使用的 `file2base` 函数的输出对应物。`base2file` 函数只是将数据库值的范围写入提供的 `FILE` 流中的指定位置。

尽管 simpleton 文件格式几乎无用，但它确实起到了一个作用，即让我们能够演示 IDA 加载器模块的核心功能。simpleton 加载器的源代码可以在该书的网站上找到。

### 构建 IDA 加载器模块

构建和安装 IDA 加载器模块的过程与第 17 章中讨论的构建 IDA 插件模块的过程几乎相同，只有几个细微差别。首先，在 Windows 上，加载器使用的文件扩展名是 `.ldw`/`.ldw64`，在 Linux 平台上是 `.llx`/`.llx64`，在 OS X 上是 `.lmc`/`.lmc64`。其次，这是个人偏好问题，但在构建加载器时，我们将新创建的加载器二进制文件存储到 `<SDKDIR>/bin/loaders`。第三，加载器模块通过将编译后的加载器二进制文件复制到 `<IDADIR>/loaders` 来安装。列于清单 17-1 中的插件 Makefile 可以很容易地通过以下方式进行改编以构建 simpleton 加载器：将 `PLUGIN_EXT` 变量更改为反映每个 IDA 平台正确加载器文件扩展名的 `LOADER_EXT` 变量，将所有对 `idabook_plugin` 的引用更改为 `simpleton`，并将 `OUTDIR` 变量更改为指向 `$(IDA)/bin/loaders`。

### 用于 IDA 的 pcap 加载器

承认大多数网络数据包不包含可以反汇编的代码。但是，如果这些数据包恰好包含漏洞利用的证据，那么这些数据包可能包含可能需要反汇编才能进行正确分析的代码。为了说明 IDA 加载器可以用于许多用途，我们现在描述如何构建一个能够将 pcap⁵ 格式的包捕获文件加载到 IDA 数据库中的加载器。虽然这可能有点过火，但在此过程中，我们将展示 IDA SDK 的更多功能。这里并没有试图以任何方式匹配 Wireshark⁶ 等工具的功能。

开发这样的加载器需要对 pcap 文件格式进行一些研究，研究表明 pcap 文件具有以下大致语法结构：

```
pcap_file: pcap_file_header (pcap_packet)*
pcap_packet: pcap_packet_header pcap_content
pcap_content: (byte)+
```

`pcap_file_header` 包含一个 32 位魔术数字字段，以及其他描述文件内容的字段，包括文件中包含的数据包类型。为了简化起见，我们这里假设我们只处理 DLT_EN10MB（10Mb 以太网数据包）。在开发 pcap 加载器时，我们的目标之一是识别尽可能多的头部数据，以帮助用户关注数据包内容，特别是应用程序层面的内容。

5. 参见 http://www.tcpdump.org/.

6. 参见 http://www.wireshark.org/.

