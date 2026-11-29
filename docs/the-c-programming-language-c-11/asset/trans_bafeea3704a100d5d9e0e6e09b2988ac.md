

- [3] 区域设置用于人们要求运行时效率的操作（例如，I/O 和排序）。
- [4] 区域设置对大多数程序员必须是不可见的，这些程序员希望从“自动做对的事情”的设施中受益，而无需确切知道“自动做对的事情”是什么或如何实现。
- [5] 区域设置必须可供处理超出标准范围的文化敏感信息的设施的设计者使用。

提供用于组合这些区域设置并使其易于使用的机制，构成了一种小型编程语言。

区域设置由控制单个方面的 Facet 组成，例如浮点值输出中用于标点的字符（decimal::punct；§39.4.2）以及读取货币值所用的格式（moneypunct；§39.4.3）。Facet 是派生自类 locale::facet（§39.3）的类的对象。我们可以将区域设置视为 Facet 的容器（§39.2，§39.3.1）。

## 39.2 类 locale

locale 类及其相关设施在 <locale> 中介绍。

| locale 成员 (§iso.22.3.1) | |
| --- | --- |
| `locale loc {};` | `loc` 是当前全局区域设置的副本；`noexcept` |
| `locale loc (loc2);` | 拷贝构造函数：`loc` 持有 `loc2` 的副本； |
| `locale::name()=locale::name();` | `noexcept` |
| `locale loc (s);` | 将 `loc` 初始化为名为 `s` 的区域设置； |
| | `s` 可以是字符串或 C 风格字符串；`locale::name()==s`；`explicit` |
| `locale loc (loc2,s,cat);` | `loc` 是 `loc2` 的副本，除了类别 `cat` 的 Facet， |
| | 该 Facet 从 `locale(s)` 复制；`s` 可以是字符串或 C 风格字符串； |
| | 如果 `loc2` 有名称，`loc` 有名称 |
| `locale loc (loc2,pf);` | `loc` 是 `loc2` 的副本，除了 Facet `pf` |
| | 前提 `pf=nullptr`；`loc` 没有名称 |
| `locale loc (loc2,loc3,cat);` | `loc` 是 `loc2` 的副本，除了类别 `cat` 的 Facet， |
| | 该 Facet 从 `loc3` 复制； |
| | 如果 `loc2` 和 `loc3` 都有名称，`loc` 有名称 |
| `loc.~locale()` | 析构函数；非虚；`noexcept` |
| `loc2=loc` | 赋值：`loc2` 是 `loc` 的副本；`noexcept` |
| `loc3=locale::combine<Facet>(loc2)` | `loc3` 是 `loc` 的副本，除了 Facet `F`； |
| | 该 Facet 从 `loc2` 复制；`loc3` 没有名称 |
| `s=loc.name()` | `s` 是 `loc` 的区域设置名称或 “” |
| `loc==loc2` | `loc` 是否与 `loc` 是同一区域设置？ |
| `loc1!=loc2` | `!(loc1==loc2)` |
| `loc(s1,s2)` | 使用 `loc` 的 `collate<char>` Facet 比较 `basic_string<char> s1` 和 `s2` |
| `loc2=global(loc)` | 将全局区域设置设置为 `loc`；`loc2` 是之前的全局区域设置 |
| `loc=classic()` | `loc` 是经典 “C” 区域设置 |

如果给定名称的区域设置或引用的 Facet 不存在，则命名该区域设置的区域设置操作会抛出 `runtime_error`。

区域设置的命名有点奇怪。当你从另一个区域设置加上一个 Facet 创建新区域设置，并且生成的区域设置有名称时，该名称是实现定义的。通常，这样的实现定义名称包括提供大部分 Facet 的区域设置的名称。对于没有名称的区域设置，`name()` 返回 “”。*

区域设置可以被视为 `map<id,facet*>` 的接口，即允许我们使用 `locale::id` 找到派生自 `locale::facet` 类的相应对象的东西。`locale` 的真实实现是这种思想的高效变体。布局将类似于这样：

![](img/998771956065977f4779cce408a47b13_1127_0.png)

这里，`collate<char>` 和 `numpunct<char>` 是标准库 Facet（§39.4）。所有 Facet 都派生自 `locale::facet`。

区域设置旨在自由且廉价地拷贝。因此，区域设置几乎肯定被实现为指向专门化的 `map<id,facet*>` 的句柄，该映射构成其实现的主体。Facet 在区域设置中必须可快速访问。因此，专门化的 `map<id,facet*>` 将被优化以提供类似数组的快速访问。区域设置的 Facet 通过使用 `use_facet<Facet>(loc)` 表示法访问；参见 §39.3.1。

标准库提供了一组丰富的 Facet。为了帮助程序员以逻辑组操作 Facet，标准 Facet 被分组为类别，例如 `numeric` 和 `collate`（§39.4）：

| Facet 类别 (§iso.22.3.1) | |
| --- | --- |
| `collate` | 例如，`collate`；§39.4.1 |
| `ctype` | 例如，`ctype`；§39.4.5 |
| `numeric` | 例如，`num_put`、`num_get`、`numpunct`；§39.4.2 |
| `monetary` | `money_put`、`money_get`、`moneypunct`；§39.4.3 |
| `time` | 例如，`time_put`、`time_get`；§39.4.4 |
| `messages` | `messages`；§39.4.7 |
| `all` | `collate`、`ctype`、`monetary`、`numeric`、`time`、`messages` |
| `none` | |

程序员没有设施为新创建的区域设置指定名称字符串。名称字符串要么在程序的执行环境中定义，要么由区域设置构造函数将此类名称组合创建。

程序员可以替换现有类别中的 Facet（§39.4，§39.4.2.1）。但是，程序员无法定义新类别。“类别”的概念仅适用于标准库 Facet，并且不可扩展。因此，Facet 不必属于任何类别，许多用户定义的 Facet 也不属于。

如果区域设置 `x` 没有名称字符串，则 `locale::global(x)` 是否影响 C 全局区域设置是未定义的。这意味着 C++ 程序无法可靠且可移植地将 C 区域设置设置为非从执行环境中获取的区域设置。C 程序没有标准方法来设置 C++ 全局区域设置（除非调用 C++ 函数来执行此操作）。在混合 C 和 C++ 程序中，让 C 全局区域设置与 `global()` 不同是容易出错的。

到目前为止，区域设置的主要用途是隐式地在流 I/O 中。每个 `istream` 和 `ostream` 都有自己的区域设置。流的区域设置默认为流创建时的全局区域设置（§39.2.1）。流的区域设置可以通过 `imbue()` 操作设置，我们可以使用 `getloc()`（§38.4.5.1）提取流区域设置的副本。

设置全局区域设置不会影响现有的 I/O 流；它们仍然使用在重置全局区域设置之前所赋予的区域设置。

### 39.2.1 命名的区域设置

区域设置是从另一个区域设置和 Facet 构造的。创建区域设置的最简单方法是拷贝现有区域设置。例如：

```
locale loc1;             // copy of the current global locale
locale loc2 ("");        // copy of "the user's preferred locale"
locale loc3 ("C");       // copy of the "C" locale
locale loc4 (locale::classic()); // copy of the "C" locale
locale loc5 ("POSIX");   // copy of the locale named "POSIX"
locale loc6 ("Danish.Denmark.1252"); // copy of the locale named "Danish.Denmark.1252"
locale loc7 ("en_US.UTF-8"); // copy of the locale named "en_US.UTF-8"
```

`locale("")` 的含义由标准定义为经典 “C” 区域设置：这是本书中一直使用的区域设置。其他区域设置名称是实现定义的。

`locale("")` 被视为“用户首选区域设置”。此区域设置通过程序执行环境中的非语言手段设置。因此，要查看当前的“首选区域设置”，请编写：

```
locale loc("");
cout << loc.name() << '\n';
```

在我的 Windows 笔记本电脑上，我得到了：

```
English_United States.1252
```

在我的 Linux 机器上，我得到了：

```
en_US.UTF-8
```

C++ 中的区域设置名称未标准化。相反，POSIX 和 Microsoft 等各种组织在不同编程语言中维护各自（不同的）标准。例如：

| ja_JP | 日本的日语 |
| da_DK | 丹麦的丹麦语 |
| en_DK | 丹麦的英语 |
| de_CH | 瑞士的德语 |
| de_DE | 德国的德语 |
| en_GB | 英国的英语 |
| en_US | 美国的英语 |
| fr_CA | 加拿大的法语 |
| de_DE | 德国的德语 |
| de_DE@euro | 带有欧元符号 € 的德国德语 |
| de_DE.utf8 | 使用 UTF-8 的德国德语 |
| de_DE.utf8@euro | 使用 UTF-8 并带有欧元符号 € 的德国德语 |

POSIX 建议小写语言名称的格式，可选后跟大写国家名称，可选后跟编码说明符，例如 `sv_FI@euro`（包括欧元符号的芬兰瑞典语）。

| |
| --- |
| Arabic_Qatar.1256 |
| Basque_Spain.1252 |
| Chinese_Singapore.936 |
| English_United Kingdom.1252 |
| English_United States.1252 |
| French_Canada.1252 |
| Greek_Greece.1253 |
| Hebrew_Israel.1255 |
| Hindi_India.1252 |
| Russian_Russia.1251 |

Microsoft 使用语言名称后跟国家名称，可选后跟代码页号。_代码页_ 是命名（或编号）的字符编码。

大多数操作系统都有为程序设置默认区域设置的方法。通常，这是通过名为 `LC_ALL`、`LC_COLLATE` 和 `LANG` 等环境变量来完成的。通常，当某人首次遇到系统时，会为该人选择适合的区域设置。例如，我会期望配置 Linux 系统以使用阿根廷西班牙语作为默认设置的人会发现 `locale("")` 意味着 `locale("es_AR")`。但是，这些名称在不同平台之间未标准化。因此，要在给定系统上使用 **区域设置**，程序员必须参考系统文档并进行实验。

通常，最好避免在程序文本中嵌入 **区域设置** 名称字符串。在程序文本中提及文件名或系统常量会限制程序的可移植性，并且通常会迫使想要将程序调整到新环境的程序员查找并更改此类值。提及 **区域设置** 名称字符串有类似的不愉快后果。相反，**区域设置** 可以从程序的执行环境中获取（例如，使用 `locale("")` 或

