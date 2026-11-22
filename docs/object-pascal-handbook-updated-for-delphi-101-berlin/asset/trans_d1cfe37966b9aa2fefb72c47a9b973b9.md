

TTextLineBreakStyle 是一个枚举，指示给定操作系统上文本文件的换行符样式。此类型的 DefaultTextLineBreakStyle 全局变量保存当前信息，被许多系统库使用。同样，sLineBreak 常量以字符串值表达相同信息。

## System 单元中的接口

System 单元中包含几种接口类型（以及少数在核心级别实现接口的类），值得深入了解。第 11 章已介绍过接口。以下是 System 单元中最相关的接口相关类型：

- IInterface 是所有其他接口继承的基本接口类型，对类而言其基本角色与 TObject 相同。
- IInvokable 和 IDispatch 是支持动态调用形式的接口（部分与 Windows COM 实现相关）。
- 枚举器支持和比较操作由以下接口定义：IEnumerator、IEnumerable、IEnumerator<T>、IEnumerable<T>、IComparable、IComparable<T> 和 IEquatable<T>。

还有一些核心类提供了接口的基本实现。在实现接口时，您通常会从这些类继承（第 11 章也有介绍）：

- TInterfacedObject，一个具有引用计数和接口 ID 检查基本实现的类。
- TAggregatedObject 和 TContainedObject，两个为聚合对象和 implements 语法提供特殊实现的类。

## 精选系统例程

System 单元中内置和标准过程与函数的数量相当庞大，但其中大部分并不常用。以下是每个 Object Pascal 开发者都应该了解的核心函数和过程的有限选集：

- CheckForCyclesProc 用于验证 ARC 下对象之间是否存在循环引用。它只能在 ARC 编译器中使用。
- Move 是系统中的核心内存复制操作，仅将给定字节数从一个内存位置复制到另一个位置（非常强大，非常快速，但略有危险）。
- ParamCount 和 ParamStr 函数可用于处理应用程序的命令行参数（实际上在 Windows 和 Mac 等 GUI 系统上也可用）。
- Random 和 Randomize 是两个经典函数（可能源自 BASIC），为您提供随机值（但只有在您记得调用 Randomize 时才是真正的随机）。
- 大量核心数学函数，此处完全省略。
- 许多字符串处理和字符串转换函数（在 UTF-16 Unicode、UTF-8、ANSI 和其他字符串格式之间），其中一些是平台特定的。

> **注意** 这些函数中的一些具有间接定义。换句话说，该函数实际上是指向真实函数的指针，以便原始系统行为可以在运行时代码中动态替换。（当然，前提是您知道自己在做什么，因为这可能是搞乱整个系统的好方法。）

## 预定义 RTTI 特性

本章要提到的最后一组数据类型与特性有关，即您可以附加到语言中任何符号上的额外 RTTI 信息。第 16 章已介绍过此主题，但在那里我没有提到系统中的预定义特性。

以下是系统单元中定义的特性类：

- TCustomAttribute 是为所有自定义特性定义的基类。这是您必须从中继承特性的基类（这也是编译器将类识别为特性的唯一方式，因为没有特殊的声明语法）。
- WeakAttribute 用于指示 ARC 下的弱引用（参见第 13 章）。
- UnsafeAttribute 也用于 ARC 下的特殊处理（第 13 章也有介绍）。
- RefAttribute 显然用于引用值。
- VolatileAttribute 指示易变变量，这些变量可能被外部修改，不应由编译器优化。
- StoredAttribute 是表达属性 stored 标志的替代方式。
- HPPGenAttribute 控制 C++ 接口文件（HPP）生成。
- HFAAttribute 目前未记录（但与 ARM 64 位架构相关）。

System 单元还有更多内容，但那是专家开发者的范畴。我更希望进入最后一章，在那里我将涉及 Classes 单元和一些 RTL 功能。

## 18：其他核心 RTL 类

如果可以说 TObject 类和 System 单元在所有意义上都是语言的结构部分，是编译器本身构建任何应用程序所需的内容，那么运行时库中的其他所有内容都可以被视为核心系统的可选扩展。

RTL 拥有非常庞大的系统函数集合，涵盖最常见的标准操作，部分可追溯到 Turbo Pascal 时代，早于 Object Pascal 语言。RTL 的许多单元是函数和例程的集合，包括核心单元（sysutils）、数学函数（math）、字符串操作（stringutils）以及日期和时间处理（DateUtils）等。

在本书中，我并不真正想深入探讨 RTL 的这一更传统部分，而是希望专注于核心类，这些类是 Object Pascal 中使用的可视化组件库（VCL 和 FireMonkey）以及其他子系统的基础。例如，TComponent 类定义了“基于组件”的架构概念。它也是内存管理和其他基础功能的基础。TPersistent 类对于流式传输组件表示至关重要。

还有许多其他类我们可以查看，因为 RTL 极其庞大，涵盖文件系统、核心线程支持、并行编程库、字符串构建、多种不同类型的集合和容器类、核心几何结构（如点和矩形）、核心数学结构（如向量和矩阵），以及更多更多内容。

鉴于本书的重点确实是 Object Pascal 语言，而不是库指南，此处我将只关注少数精选类，这些类要么因其关键角色被选中，要么因为它们是在近年来引入的，并且在很大程度上被开发者忽略。

### Classes 单元

Object Pascal RTL 类库（以及可视化库）的基础单元恰当地名为 System.Classes。此单元包含大部分杂项类的大型集合，没有特定侧重点。值得简要查看重要的类，然后对最重要的类进行深入分析。

### Classes 单元中的类

以下是简短列表（大约是该单元中实际定义的一半类）：

- `TList` 是指针的核心列表，通常被调整为无类型列表。一般来说，建议改用 `TList<T>`（第 14 章有介绍）。
- `TInterfaceList` 是实现 `IInterfaceList` 的线程安全接口列表，值得再看一眼（但此处不介绍）。
- `TBits` 是一个非常简单的类，用于操作数字或其他值中的单个位。它比使用移位和二进制 `or` 和 `and` 运算符进行位操作要高级得多。
- `TPersistent` 是一个基础类（`TComponent` 的基类），下一节将详细介绍。
- `TCollectionItem` 和 `TCollection` 是用于定义集合属性（即带有值数组的属性）的类。这些是组件开发者的重要类（间接地，在使用组件时也是），对通用最终用户代码则不那么重要。
- TStrings 是字符串的抽象列表，而 TStringList 是基础 TStrings 类的实际实现，用于存储实际字符串。每个项还附加了一个对象，这些是使用字符串列表作为名称/值字符串对的标准方式。关于此类的更多信息，请参见本章末尾的“使用字符串列表”部分。
- TStream 是表示任何带有顺序访问的字节序列的抽象类，可以涵盖许多不同的存储选项（内存、文件、字符串、套接字、BLOB 字段和许多其他）。Classes 单元定义了许多特定的流类，包括 THandleStream、TFileStream、TCustomMemoryStream、TMemoryStream、TBytesStream、TStringStream 和 TResourceStream。其他特定流在不同的 RTL 单元中声明。您可以在本章的“流简介”部分阅读流的介绍。
- 用于低级组件流式传输的类，如 TFiler、TReader、TWriter 和 TParser，主要由组件作者使用……甚至他们也不常使用。
- TThread 类，定义了平台无关的多线程应用程序支持。还有一个用于异步操作的类，称为 TBaseAsyncResult。
- 用于实现观察者模式的类（例如用于可视化实时绑定），包括 TObservers、TLinkObservers 和 TObserverMapping。
- 用于特定自定义特性的类，如 DefaultAttribute、NoDefaultAttribute、StoredAttribute 和 TObservableMemberAttribute。
- 基础 TComponent 类，是 VCL 和 FireMonkey 中所有可视和非可视组件的基类，本章后面将详细介绍。
- 用于操作和操作列表支持的类（操作是 UI 元素或内部发出的“命令”的抽象），包括 TBasicAction 和 TBasicActionLink。
- 表示非可视组件容器的类，TDataModule。
- 用于文件和流操作的更高级别接口，包括 TTextReader 和 TTextWriter、TBinaryReader 和 TBinaryWriter、TStringReader 和 TStringWriter、TStreamReader 和 TStreamWriter。这些类在本章中也有介绍。

