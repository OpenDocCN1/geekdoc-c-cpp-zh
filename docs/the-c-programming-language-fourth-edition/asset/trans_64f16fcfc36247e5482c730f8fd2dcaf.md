
## 第39章 区域设置

9688.321
...
3 juillet 1950
10,3
3 juillet 1951
134,45
3 juillet 1952
67,9
...

该程序将产生：

12 avril 1999 1000,3
13 avril 1999 345,45
14 avril 1999 9688,321
...

July 3, 1950 10.3
July 3, 1951 134.45
July 3, 1952 67.9
...

本章其余大部分内容将致力于描述使这一点成为可能的机制，并解释如何使用它们。然而，大多数程序员几乎没有理由处理**区域设置**的细节，也永远不会显式地操作**区域设置**。他们最多只会检索一个标准区域设置，并将其植入流中（§38.4.5.1）。

本地化（国际化）的概念很简单。然而，实际约束使得**区域设置**的设计和实现相当复杂：

- [1] **区域设置**封装文化约定，例如日期的外观。这些约定以许多微妙且非系统的方式变化。这些约定与编程语言无关，因此编程语言无法标准化它们。
- [2] **区域设置**的概念必须是可扩展的，因为不可能枚举出对每个 C++ 用户都重要的每一种文化约定。
- [3] **区域设置**用于人们要求运行时效率的操作（例如 I/O 和排序）。
- [4] **区域设置**必须对大多数希望受益于“做正确的事”的功能而无需确切知道“正确的事”是什么以及如何实现它的程序员不可见。
- [5] **区域设置**必须可供处理超出标准范围的文化敏感信息的功能设计者使用。

用于组合这些**区域设置**并使它们易于使用的机制构成了它们自己的一个小型编程语言。

**区域设置**由控制各个方面的**刻面**组成，例如浮点值输出中用于标点的字符（decimal_point()；§39.4.2）以及用于读取货币值的格式（moneypunct；§39.4.3）。刻面是派生自 locale::facet 类的对象（§39.3）。我们可以将区域设置视为刻面的容器（§39.2、§39.3.1）。

## 39.2 locale 类

locale 类及其相关设施在 `<locale>` 中给出。

### locale 成员（§iso.22.3.1）

```cpp
locale loc {};
```

loc 是当前全局区域设置的副本；noexcept

```cpp
locale loc {loc2};
```

复制构造函数：loc 保存 loc2 的副本：

```cpp
loc.name()==loc2.name(); noexcept
```

```cpp
locale loc {s};
```

将 loc 初始化为名称为 s 的区域设置；s 可以是 string 或 C 风格字符串；loc.name()==s；

```cpp
explicit locale loc {loc2,s,cat};
```

loc 是 loc2 的副本，但类别为 cat 的刻面除外，该刻面从 locale{s} 复制；s 可以是 string 或 C 风格字符串；如果 loc2 有名称，则 loc 也有名称

```cpp
locale loc {loc2,pf};
```

loc 是 loc2 的副本，但刻面 *pf 除外（前提是 pf!=nullptr）；loc 没有名称

```cpp
locale loc {loc2,loc3,cat};
```

loc 是 loc2 的副本，但类别为 cat 的刻面除外，该刻面从 loc3 复制；如果 loc2 和 loc3 都有名称，则 loc 有名称

```cpp
loc.~locale()
```

析构函数；非虚函数；noexcept

```cpp
loc2=loc
```

赋值：loc2 是 loc 的副本；noexcept

```cpp
loc3=loc.combine<F>(loc2)
```

loc3 是 loc 的副本，但刻面 F 除外，该刻面从 loc2 复制；loc3 没有名称

```cpp
s=loc.name()
```

s 是 loc 的区域设置名称或 "*"

```cpp
loc==loc2
```

loc 与 loc2 是同一个区域设置吗？

```cpp
loc!=loc2
```

!(loc==loc2)

```cpp
loc()(s,s2)
```

使用 loc 的 collate<C> 刻面比较 basic_string<C> s 和 s2

```cpp
loc2=global(loc)
```

将全局区域设置设置为 loc；loc2 是之前的全局区域设置

```cpp
loc=classic()
```

loc 是经典 "C" 区域设置

如果给定名称的区域设置或所引用的刻面不存在，则以其命名的区域设置操作会抛出 runtime_error。

区域设置的命名有点奇特。当你从另一个区域设置加上一个刻面创建新的区域设置，并且生成的区域设置有名称时，该名称是实现定义的。通常，这种实现定义的名称会包含提供大多数刻面的区域设置的名称。对于没有名称的区域设置，`name()` 返回 `"*"`。

区域设置可以看作是到 map<id,facet*> 的接口，也就是说，它允许我们使用 locale::id 找到派生自 locale::facet 类的相应对象。locale 的真实实现是这一思想的高效变体。其布局大致如下：

```cpp
locale:
compare()
hash()
...
numpunct<char> :
decimal_point()
truename()
...
```

这里，collate<char> 和 numpunct<char> 是标准库刻面（§39.4）。所有刻面都派生自 locale::facet。

区域设置旨在可以自由且低成本地复制。因此，区域设置几乎肯定会实现为指向构成其主要实现部分的专用 map<id,facet*> 的句柄。刻面必须能在区域设置中快速访问。因此，专用 map<id,facet*> 将被优化以提供类似数组的快速访问。区域设置的刻面通过使用 use_facet<Facet>(loc) 记法访问；参见 §39.3.1。

标准库提供了一组丰富的刻面。为了帮助程序员以逻辑组的方式操作刻面，标准刻面被分组为类别，例如数值和排序（§39.4）：

### 刻面类别（§iso.22.3.1）

- 排序（collate）
  - 例如，collate；§39.4.1
- 字符分类（ctype）
  - 例如，ctype；§39.4.5
- 数值（numeric）
  - 例如，num_put、num_get、numpunct；§39.4.2
- 货币（monetary）
  - money_put、money_get、moneypunct；§39.4.3
- 时间（time）
  - 例如，time_put、time_get；§39.4.4
- 消息（messages）
  - messages；§39.4.7
- 全部（all）
  - collate | ctype | monetary | numeric | time | messages
- 无（none）

程序员无法为新创建的**区域设置**指定名称字符串。名称字符串要么在程序执行环境中定义，要么由**区域设置**构造函数创建为这些名称的组合。

程序员可以替换现有类别中的**刻面**（§39.4、§39.4.2.1）。然而，程序员无法定义新类别。“类别”的概念仅适用于标准库刻面，并且不可扩展。因此，刻面不必属于任何类别，许多用户定义的刻面也不属于。

如果**区域设置** x 没有名称字符串，则**locale::global(x)** 是否影响 C 全局区域设置是未定义的。这意味着 C++ 程序无法可靠且可移植地将 C 区域设置设置为未从执行环境检索到的区域设置。C 程序没有标准方法设置 C++ 全局区域设置（除非调用 C++ 函数来执行此操作）。在 C 和 C++ 混合程序中，使 C 全局区域设置不同于 **global()** 容易出错。

到目前为止，**区域设置**最主要的用法是隐式的，在流 I/O 中。每个 **istream** 和 **ostream** 都有自己的**区域设置**。流创建时，流的**区域设置**默认是全局**区域设置**（§39.2.1）。流的**区域设置**可以通过 **imbue()** 操作设置，我们可以使用 **getloc()** 提取流**区域设置**的副本（§38.4.5.1）。

设置全局**区域设置**不会影响现有的 I/O 流；它们仍使用在全局**区域设置**重置之前植入它们的**区域设置**。

### 39.2.1 命名区域设置

**区域设置**由另一个**区域设置**和**刻面**构造。创建**区域设置**最简单的方法是复制一个现有的区域设置。例如：

```cpp
locale loc1;
// copy of the current global locale
locale loc2 {""};
// copy of “the user’s preferred locale”
locale loc3 {"C"};
// copy of the “C” locale
locale loc4 {locale::classic()};
// copy of the “C” locale
locale loc5 {"POSIX"};
// copy of the locale named "POSIX"
locale loc6 {"Danish_Denmark.1252"};
// copy of the locale named "Danish_Denmark.1252"
locale loc7 {"en_US.UTF-8"};
// copy of the locale named "en_US.UTF-8"
```

`locale{"C"}` 的含义由标准定义为“经典”C 区域设置；这就是本书中一直使用的区域设置。其他区域设置名称是实现定义的。

`locale{""}` 被视为“用户首选区域设置”。此区域设置在程序执行环境中通过非语言手段设置。因此，为了
