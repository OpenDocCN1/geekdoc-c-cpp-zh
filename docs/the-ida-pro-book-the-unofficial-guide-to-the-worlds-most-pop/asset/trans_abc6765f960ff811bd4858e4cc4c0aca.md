

## NETNODE 与 IDC 全局数组

你或许还记得第 15 章中提到过，IDC 脚本语言提供了持久化的全局数组。Netnode 为 IDC 全局数组提供了底层存储支持。当你向 IDC 的 CreateArray 函数提供一个名称时，字符串 $ idc_array 会被添加到你提供的名称之前，从而构成一个 netnode 名称。新创建的 netnode 的编号会作为 IDC 数组标识符返回给你。IDC 的 SetArrayLong 函数把一个整数存入 altvals（`A'）数组，而 SetArrayString 函数则把一个字符串存入 supvals（'S'）数组。当你使用 GetArrayElement 函数从 IDC 数组中取值时，你提供的标签（AR_LONG 或 AR_STR）代表用于存储相应整数或字符串数据的 altval 和 supval 数组的标签。

附录 B 进一步深入介绍了在 IDC 函数的实现中如何使用 netnode，并揭示了 netnode 如何被用于在数据库中存储各种类型的信息（例如注释）。

## 删除 Netnode 与 Netnode 数据

netnode 类还提供了用于删除单个数组元素、整个数组的全部内容或整个 netnode 全部内容的函数。移除整个 netnode 相当简单直接。

```
netnode n("$ idabook", 0, true);
n.kill();                //entire contents of n are deleted
```

在删除单个数组元素或整个数组内容时，你必须注意选择正确的删除函数，因为这些函数的名称非常相似，选错形式可能会导致大量数据丢失。下面给出带注释的删除 altvals 的示例：

```
netnode n("$ idabook", 0, true);
n.altdel(100);            //delete item 100 from the default altval array (`A')
n.altdel(100, (char)3);   //delete item 100 from altval array 3
n.altdel();                //delete the entire contents of the default altval array
n.altdel_all('A');         //alternative to delete default altval array contents
n.altdel_all((char)3);     //delete the entire contents of altval array 3
```

请注意，删除默认 altval 数组 A 的全部内容的语法，与从默认 altval 数组 B 中删除单个元素的语法非常相似。如果出于某种原因，你在想删除单个元素时未指定索引，最终可能会删掉整个数组。类似的函数也存在于删除 supval、charval 和 hashval 数据的场景中。

## 有用的 SDK 数据类型

IDA 的 API 定义了许多 C++ 类，用于对可执行文件中常见的组件进行建模。SDK 中包含用于描述函数、程序节、数据结构、单条汇编语言指令以及每条指令中的各个操作数的类。此外还定义了其他类，用于实现 IDA 用来管理反汇编过程的工具。属于后一类的类定义了通用数据库特性、加载器模块特性、处理器模块特性和插件模块特性，并且它们定义了每条反汇编指令所使用的汇编语法。

这里介绍一些更常见的通用类。我们把更专门用于插件、加载器和处理器模块的类的讨论推迟到涵盖这些主题的相应章节。我们的目标是介绍这些类、它们的用途，以及每个类的一些重要数据成员。用于操作每个类的实用函数在“常用 SDK 函数”一节（第 304 页）中介绍。

### area_t (area.hpp)

该结构体描述了一段地址范围，并且是其他若干类的基类。该结构体包含两个数据成员：startEA（包含）和 endEA（不包含），它们定义了地址范围的边界。其中定义了用于计算地址范围大小的成员函数，以及用于在两个区域之间进行比较的成员函数。

### func_t (func.hpp)

该类继承自 area_t。类中添加了额外的数据字段，用于记录函数的二进制属性，例如函数是否使用帧指针，以及描述函数的局部变量和参数的那些属性。出于优化目的，某些编译器可能会把一个函数拆分成二进制中的若干不连续区域。IDA 把这些区域称为块（chunk）或尾块（tail）。func_t 类也用于描述尾块。

### segment_t (segment.hpp)

segment_t 类是 area_t 的另一个子类。额外的数据字段描述了段的名称、段中生效的权限（可读、可写、可执行）、段的类型（代码、数据等），以及段地址所使用的位数（16、32 或 64）。

### idc_value_t (expr.hpp)

该类描述一个 IDC 值的内容，该值在任一时刻可以包含字符串、整数或浮点值。在编译模块中与 IDC 函数交互时，会大量使用这个类型。

### idainfo (ida.hpp)

该结构体被填充为描述当前打开的数据库的特征信息。ida.hpp 中声明了一个名为 inf 的全局变量，其类型为 idainfo。该结构体中的字段描述了正在使用的处理器模块的名称、输入文件类型（例如通过 filetype_t 枚举表示的 f_PE 或 f_MACHO）、程序入口点（beginEA）、二进制中的最小地址（minEA）、二进制中的最大地址（maxEA）、当前处理器的字节序（mf），以及从 ida.cfg 中解析出的若干配置设置。

### struc_t (struct.hpp)

该类描述反汇编中结构化数据的布局。它既用于描述 Structures 窗口中的结构，也用于描述函数栈帧的构成。一个 struc_t 包含描述该结构属性的标志（例如它是结构还是联合，以及该结构在 IDA 显示窗口中是折叠还是展开），同时还包含一个结构成员数组。

### member_t (struct.hpp)

该类描述结构化数据类型中的单个成员。其中包含的数据字段描述了该成员在其父结构中开始和结束的字节偏移量。

### op_t (ua.hpp)

该类描述一条反汇编指令中的单个操作数。该类包含一个从零开始计数的字段，用于存储操作数的编号（n）；一个操作数类型字段（type）；以及若干其他字段，其含义随操作数类型而变化。type 字段被设置为 ua.hpp 中定义的 optype_t 常量之一，用于描述该操作数所使用的操作数类型或寻址方式。

### insn_t (ua.hpp)

该类包含描述单条反汇编指令的信息。类中的字段描述了该指令在反汇编中的地址（ea）、指令的类型（itype）、指令的字节长度（size），以及一个由六个可能的操作数值组成的数组（Operands），其类型为 op_t（IDA 限制每条指令最多只能有六个操作数）。itype 字段由处理器模块设置。对于标准的 IDA 处理器模块，itype 字段被设置为 allins.hpp 中定义的枚举常量之一。当使用第三方处理器模块时，可能的 itype 值列表必须从该模块的开发者那里获取。请注意，itype 字段通常与指令的二进制操作码没有任何关系。

前面的列表绝不是对 SDK 中使用的所有数据类型的权威指南。该列表仅旨在介绍一些较常用的类，以及这些类中一些较常访问的字段。

## 常用 SDK 函数

虽然 SDK 使用 C++ 编程并定义了许多 C++ 类，但在很多情况下，SDK 更倾向于使用传统的 C 风格非成员函数来操作数据库中的对象。对于大多数 API 数据类型，找到需要传入对象指针的非成员函数，比找到能以你期望的方式操作对象的成员函数更为常见。

在下面的概要中，我们介绍一些 API 函数，它们提供的功能与第 15 章中介绍的许多 IDC 函数类似。遗憾的是，执行相同任务的函数在 IDC 中叫一个名字，而在 API 中却叫另一个不同的名字。

### 基本数据库访问

下面这些函数声明于 `bytes.hpp` 中，用于访问数据库中的单个字节、字和双字。

- `uchar get_byte(ea_t addr)` 从虚拟地址 addr 读取当前字节值。
- `ushort get_word(ea_t addr)` 从虚拟地址 addr 读取当前字值。
- `ulong get_long(ea_t addr)` 从虚拟地址 addr 读取当前双字值。
- `get_many_bytes(ea_t addr, void *buffer, ssize_t len)` 从 addr 处复制 len 个字节到提供的缓冲区中。
- `patch_byte(ea_t addr, ulong val)` 在虚拟地址 addr 处设置一个字节值。
- `patch_word(long addr, ulonglong val)` 在虚拟地址 addr 处设置一个字值。
- `patch_long(long addr, ulonglong val)` 在虚拟地址 addr 处设置一个双字值。
- `patch_many_bytes(ea_t addr, const void *buffer, size_t len)` 用用户提供的缓冲区中的 len 个字节，从 addr 开始修补数据库。
- `ulong get_original_byte(ea_t addr)` 从虚拟地址 addr 读取原始字节值（修补之前的值）。
- `ulonglong get_original_word(ea_t addr)` 从虚拟地址 addr 读取原始字值。
- `ulonglong get_original_long(ea_t addr)` 从虚拟地址 addr 读取原始双字值。
- `bool isLoaded(ea_t addr)` 如果 addr 包含有效数据则返回 true，否则返回 false。

此外还存在用于访问其他数据大小的函数。请注意，`get_original_XXX` 系列函数获取的是最初的那个原始值，它不一定是某个地址在修补之前的值。设想一个字节值被修补了两次的情况；随着时间推移，这个字节先后持有过三个不同的值。

