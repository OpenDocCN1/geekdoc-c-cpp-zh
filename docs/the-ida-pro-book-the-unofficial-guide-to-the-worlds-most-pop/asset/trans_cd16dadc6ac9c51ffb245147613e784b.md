

# save_file

此成员可选地指向一个函数，该函数能够响应“文件 ▸ 生成文件 ▸ 创建 EXE 文件”命令生成可执行文件。严格来说，这里使用 EXE 有点名不副实，因为你的 save_file 实现可以选择生成你想要的任何类型的文件。由于加载器负责将文件映射到数据库，它也可能具备将数据库反向映射回文件的能力。在实践中，加载器可能没有从原始输入文件中加载足够的信息，无法仅基于数据库内容生成有效的输出文件。例如，IDA 提供的 PE 文件加载器无法从数据库文件重新生成 EXE 文件。如果你的加载器无法生成输出文件，那么你应该将 save_file 成员设置为 NULL。

# move_segm

此成员是指向一个函数的指针，当用户尝试移动使用此加载器加载的数据库中的段时，会调用该函数。由于加载器可能知道原始二进制文件中包含的重定位信息，因此在移动段时，此函数可能能够考虑重定位信息。此函数是可选的，如果不需要该函数，应将指针设置为 NULL（例如，当此文件格式中没有重定位或修正过的地址时）。

# init_loader_options

此成员是指向一个函数的指针，其用途是通过“文件 ▸ 新建”可用的向导式基本加载过程设置用户指定的选项。此函数仅在 IDA 的 Windows 原生 GUI 版本（idag）中有用，因为这是唯一提供这些向导的 IDA 版本。一旦用户选择了加载器，在调用 load_file 之前，会调用此函数。如果加载器在调用 load_file 之前不需要任何配置，则此成员指针可以安全地设置为 NULL。

init_loader_options 函数值得进一步解释。重要的是要理解，如果使用“文件 ▸ 打开”打开文件，则永远不会调用此函数。在更复杂的加载器中，例如 IDA 的 PE 加载器，此函数用于初始化基于 XML 的向导，引导用户完成加载过程。几个向导的 XML 模板存储在 <IDADIR>\cfg 中；然而，除了现有模板外，没有关于创建自己的向导模板的文档。

在本章其余部分，我们将开发两个示例加载器，以回顾一些常用的加载器操作。

## Simpleton 加载器

为了演示 IDA 加载器的基本操作，我们引入完全虚构的 *simpleton* 文件格式，其定义如下 C 结构体（所有值均为小端序）：

```c
struct simpleton {
    uint32_t magic;    //simpleton magic number: 0x1DAB00C
    uint32_t size;     //size of the code array
    uint32_t base;     //base virtual address and entry point
    uint8_t code[size]; //the actual program code
};
```

该文件格式非常直观：一个魔数文件标识符和两个描述文件结构的整数，后面跟着文件中包含的所有代码。文件的执行从代码块中的第一个字节开始。

一个小型 simpleton 文件的十六进制转储可能如下所示：

```
0000000: 0cb0 da01 4900 0000 0040 0000 31c0 5050  ....I....@..1.PP
0000010: 8967 6a10 5457 50b0 f350 c091 5859 4151  .gj.TWP..P..XYAQ
0000020: 50cd 9166 81f7 0213 8875 f36a 36ea 025b  P..f.....u.j6..[
0000030: 5853 6a09 516a 3ecd 91d4 79f4 5068 62ef  XSj.Qj>...y.Phb.
0000040: 7368 682f 2f62 6989 e350 5389 e150 5153  shh//bi..PS..PQS
0000050: b03b 50cd 91                             .;P..
```

SDK 中包含了几个示例加载器，可以在 <SDKDIR>/ldr 目录中找到。我们选择在示例加载器旁边的独立子目录中构建我们的加载器。在本例中，我们在 <SDKDIR>/ldr/simpleton 中工作。我们的加载器从以下设置开始：

```c
#include "../idalldr.h"
#define SIMPLETON_MAGIC 0x1DAB00C

struct simpleton {
    uint32_t magic;    //simpleton magic number: 0x1DAB00C
    uint32_t size;     //size of the code array
    uint32_t base;     //base virtual address and entry point
};
```

idalldr.h 头文件是一个便捷文件，随 SDK 一起提供（<SDKDIR>/ldr/idalldr.h），它包含了其他几个头文件并定义了几个宏，所有这些都在加载器模块中常用。

下一步是声明所需的 LDSC 对象，它指向实现我们加载器行为的各个函数：

```c
int idaapi accept_simpleton_file(linput_t *, char[MAX_FILE_FORMAT_NAME], int);
void idaapi load_simpleton_file(linput_t *, ushort, const char *);
int idaapi save_simpleton_file(FILE *, const char *);

loader_t LDSC = {
  IDP_INTERFACE_VERSION,
  0, // loader flags
  accept_simpleton_file, // test simpleton format.
  load_simpleton_file, // load file into the database.
  save_simpleton_file, // simpleton is an easy format to save
  NULL, // no special handling for moved segments
  NULL, // no special handling for File->New
};
```

本加载器中使用的函数按照它们可能被调用的顺序进行说明，首先是从此处所示的 accept_simpleton_loader 函数开始：

```c
int idaapi accept_simpleton_file(linput_t *li,
                                 char fileformatname[MAX_FILE_FORMAT_NAME], int n) {
  uint32 magic;
  if (n || !read4bytes(li, &magic, false)) return 0;
  if (magic != SIMPLETON_MAGIC) return 0; // bad magic number found
  qsnprintf(fileformatname, MAX_FILE_FORMAT_NAME, "Simpleton Executable");
  return 1; // simpleton format recognized
}
```

此函数的整个目的是确定正在打开的文件是否看起来像 simpleton 文件。n 参数是一个计数器，表示在当前加载过程中我们的 accept_file 函数被调用的次数。此参数的意图是允许加载器识别多个相关的文件格式。IDA 会以递增的 n 值调用你的 accept_file 函数，直到你的函数返回 0。对于你的加载器识别的每个唯一格式，你应该填写 fileformatname 数组并返回非零值。在本例中，我们选择通过立即返回 0 来忽略第一次调用（n 为零）以外的任何情况。read4bytes 函数定义在 diskio.hpp 中，用于读取 4 字节魔数，如果读取成功完成，则返回 0。read4bytes 的一个有用特性是，它可以根据其布尔型第三个参数的值，以大端序或小端序格式读取字节（false 读取小端序；true 读取大端序）。此特性有助于减少加载过程中所需的字节交换函数调用次数。如果找到了所需的魔数，accept_simpleton_file 的最后一步是在返回 1 以指示已识别文件格式之前，将文件格式的名称复制到 fileformatname 输出参数中。

对于 simpleton 加载器，如果用户选择使用“文件 ▸ 新建”而不是“文件 ▸ 打开”来加载 simpleton 文件，则不需要特殊处理，因此不需要 `init_loader_options` 函数。因此，加载序列中下一个被调用的函数将是 `load_simpleton_file`，如下所示：

```c
void idaapi load_simpleton_file(linput_t *li, ushort neflags, const char *) {
    simpleton hdr;
    //read the program header from the input file
    lread(li, &hdr, sizeof(simpleton));
    //load file content into the database
    file2base(li, sizeof(simpleton), hdr.base, hdr.base + hdr.size,
              FILEREG_PATCHABLE);
    //create a segment around the file's code section
    if (!add_segm(0, hdr.base, hdr.base + hdr.size, NAME_CODE, CLASS_CODE)) {
        loader_failure();
    }
    //retrieve a handle to the new segment
    segment_t *s = getseg(hdr.base);
    //so that we can set 32 bit addressing mode on (x86 has 16 or 32 bit modes)
    set_segm_addressing(s, 1); //set 32 bit addressing
    //tell IDA to create the file header comment for us. Do this
    //only once. This comment contains license, MD5,
    // and original input file name information.
    create_filename_cmt();
    //Add an entry point so that the processor module knows at least one
    //address that contains code. This is the root of the recursive descent
    //disassembly process
    add_entry(hdr.base, hdr.base, "start", true);
}
```

加载过程的大部分工作发生在加载器的 `load_file` 函数中。我们的简单加载器执行以下任务：

1. 使用 `diskio.hpp` 中的 `lread` 从文件中读取 simpleton 头。`lread` 函数与 POSIX `read` 函数非常相似。
2. 使用 `loader.hpp` 中的 `file2base` 将文件中的代码段加载到数据库中的正确地址空间。
3. 使用 `segment.hpp` 中的 `add_segm` 创建一个包含新加载字节的新数据库段。
4. 通过调用 `segment.hpp` 中的 `getseg` 和 `set_segm_addressing`，为我们的新代码段指定 32 位寻址。
5. 使用 `loader.hpp` 中的 `create_filename_cmt` 生成数据库头注释。
6. 使用 `entry.hpp` 中的 `add_entry` 添加程序入口点，为处理器模块提供反汇编过程的起点。

