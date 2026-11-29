
除非出于美观原因，否则不要使用 **endl**；§38.4.5.2。

如果 **iostream** 格式化变得过于繁琐，就编写自己的操纵符；§38.4.5.3。

通过定义一个简单的函数对象，你可以实现三元运算符的效果（和效率）；§38.4.5.3。

# 区域设置

> *身在罗马，*
> *就按罗马人的方式行事。*
> *——谚语*

- 处理文化差异
- **locale** 类
  - 命名 **locale**；比较 **string**；
- **facet** 类
  - 在 **locale** 中访问 **facet**；一个简单的用户自定义 **facet**；**locale** 和 **facet** 的用途
- 标准 **facet**
  - **string** 比较；数值格式化；货币格式化；日期和时间格式化；字符分类；字符代码转换；消息
- 便捷接口
  - 字符分类；字符转换；字符串转换；缓冲区转换
- 建议

## 39.1 处理文化差异

**locale**（区域设置）是一个对象，表示一组文化偏好，例如字符串如何比较、数字以人类可读输出形式呈现的方式，以及字符在外部存储中的表示方式。*locale* 的概念是可扩展的，因此程序员可以向 *locale* 添加新的 **facet**（刻面），以表示标准库未直接支持的特定于 locale 的实体，例如邮政编码（*zip* 码）和电话号码。标准库中 **locale** 的主要用途是控制写入 **ostream** 的信息的外观以及 **istream** 读取的数据的格式。

本章描述如何使用 **locale**、**locale** 如何由 **facet** 构成，以及 **locale** 如何影响 I/O 流。

locale 的概念主要不是 C++ 的概念。大多数操作系统和应用程序环境都有 locale 的概念。这样的概念——原则上——由系统上的所有程序共享，与它们用哪种编程语言编写无关。因此，C++ 标准库中的 locale 概念可以看作 C++ 程序访问在不同系统上具有非常不同表示的信息的一种标准且可移植的方式。除此之外，C++ **locale** 是系统信息的一个接口，这些信息在不同系统上以不兼容的方式表示。

考虑编写一个需要在多个国家使用的程序。以允许这种使用的方式编写程序通常称为*国际化*（强调程序在许多国家中的使用）或*本地化*（强调程序对当地条件的适应）。程序所操作的许多实体在这些国家中按惯例会以不同方式显示。我们可以通过编写 I/O 例程来考虑这一点。例如：

```c++
void print_date(const Date& d)     // print in the appropriate format
{
    switch(where_am_I) {  // user-defined style indicator
    case DK:
        // e.g., 7. marts 1999
        cout << d.day() << "." << dk_month[d.month()] << " " << d.year();
        break;
    case ISO:       // e.g., 1999-3-7
        cout << d.year() << "-" << d.month() << "/" << d.day();
        break;
    case US:        // e.g., 3/7/1999
        cout << d.month() << "/" << d.day() << "/" << d.year();
        break;
    // ...
    }
}
```

这种代码风格可以完成任务。然而，这样的代码丑陋且难以维护。特别是，我们必须一致地使用这种风格，以确保所有输出都适当地调整为符合当地惯例。如果我们想添加一种新的日期书写方式，就必须修改应用程序代码。更糟的是，写日期只是文化差异的众多例子之一。

因此，标准库提供了一种可扩展的方式来处理文化惯例。**iostream** 库依赖此框架来处理内置类型和用户定义类型（§38.1）。例如，考虑一个简单的循环，复制可能表示一系列测量或一组交易的 (Date,double) 对：

```c++
void copy(istream& is, ostream& os)// copy (Date,double) stream
{
    Date d;
    double volume;

    while (is >> d >> volume)
        os << d << ' ' << volume << '\n';
}
```

当然，真正的程序会对这些记录做一些处理，并且理想情况下还会对错误处理更加小心一些。

我们如何使这个程序读取一个符合法国惯例的文件（其中逗号是用于表示浮点数中小数点的字符；例如，**12.5** 表示十二点五），并根据美国惯例写出它？我们可以定义 **locale** 和 I/O 操作，使得 `copy()` 可用于在惯例之间转换：

```cpp
void f(Istream& fin, ostream& fout, Istream& fin2, ostream& fout2)
{
    fin.imbue(locale("en_US.UTF-8"));      // American English
    fout.imbue(locale("fr_FR.UTF-8"));     // French
    copy(fin,fout);
    // ...

    fin2.imbue(locale("fr_FR.UTF-8"));     // French
    fout2.imbue(locale("en_US.UTF-8"));    // American English
    copy(fin2,fout2);
    // ...
    // read French, write American English
}
```

给定这些流：

```
Apr 12, 1999  1000.3
Apr 13, 1999   345.45
Apr 14, 1999  9688.321
...
3 juillet 1950  10.3
3 juillet 1951 134.45
3 juillet 1952  67.9
```

此程序将产生：

```
12 avril 1999 1000.3
13 avril 1999 345.45
14 avril 1999 9688.321
...
July 3, 1950 10.3
July 3, 1951 134.45
July 3, 1952 67.9
```

本章其余大部分内容致力于描述使这一切成为可能的机制，并解释如何使用它们。然而，大多数程序员几乎没有理由处理 **locale** 的细节，也永远不会显式地操作 *locale*。最多，他们只会获取一个标准 locale，并将其赋予一个流（§38.4.5.1）。

本地化（国际化）的概念很简单。然而，实际约束使得 *locale* 的设计和实现相当复杂：

1. **locale** 封装了文化惯例，例如日期的外观。这些惯例在许多微妙且非系统化的方式上各不相同。这些惯例与编程语言无关，因此编程语言无法将它们标准化。
2. **locale** 的概念必须是可扩展的，因为不可能枚举出对每个 C++ 用户都重要的每一种文化惯例。
3. **locale** 用于人们要求运行时效率的操作（例如 I/O 和排序）中。
4. **locale** 必须对大多数程序员不可见，这些程序员希望从“做正确的事”的设施中受益，而无需确切知道“正确的事”是什么以及如何实现它。
5. **locale** 必须可供处理标准范围之外的文化敏感信息设施的设计者使用。

用于组合这些 **locale** 并使它们易于使用的机制构成了它们自己的一个小型编程语言。

一个 **locale** 由控制各个方面的 **facet** 组成，例如浮点值输出中用于标点的字符（**decimal_point()**；§39.4.2）以及用于读取货币值的格式（**moneypunct**；§39.4.3）。**facet** 是派生自类 **locale::facet** 的类的对象（§39.3）。我们可以把 **locale** 看作 **facet** 的容器（§39.2，§39.3.1）。

## 39.2 locale 类

**locale** 类及其相关设施在 `<locale>` 中给出。

**locale** 成员（§10.22.3.1）

| 语法 | 描述 |
| :--- | :--- |
| `locale locale{};` | **locale** 是当前全局 locale 的副本；无效果 |
| `locale locale{locale2};` | 复制构造函数：**locale** 持有 **locale2** 的副本；**locale.name()=locale2.name()**；无效果 |
| `locale locale{s};` | 将 **locale** 初始化为名称为 **s** 的 **locale**；**s** 可以是 **string** 或 C 风格字符串；**locale.name()=s**；explicit |
| `locale locale{locale2,s,cat};` | **locale** 是 **locale2** 的副本，但类别为 **cat** 的 facet 除外，该 facet 从 **locale(s)** 复制；**s** 可以是 **string** 或 C 风格字符串；如果 **locale2** 有名称，则 **locale** 也有名称 |
| `locale locale{locale2,pf};` | **locale** 是 **locale2** 的副本，但 *pf* 提供的 facet 除外，前提是 **pf!=nullptr**；**locale** 没有名称 |
| `locale locale{locale2,locale3,cat};` | **locale** 是 **locale2** 的副本，但类别为 **cat** 的 facet 除外，该 facet 从 **locale3** 复制；如果 **locale2** 和 **locale3** 都有名称，则 **locale** 有名称 |
| `locale ~locale()` | 析构函数；非虚函数；无效果 |
| `locale2=locale` | 赋值：**locale2** 是 **locale** 的副本；无效果 |
| `locale3=locale.combine<F>(locale2)` | **locale3** 是 **locale** 的副本，但 facet **F** 除外，该 facet 从 **locale2** 复制；**locale3** 没有名称 |
| `s=locale.name()` | **s** 是 **locale** 的 **locale** 的名称或“C” |
| `locale==locale2` | **locale** 与 **locale2** 是同一个 **locale** 吗？ |
| `locale!=locale2` | !(**locale==locale2**) |
| `locale(s1,s2)` | 使用 **locale** 的 **collate<C>** facet 比较 **basic_string<C> s** 和 **s2** |
| `locale2=global(locale)` | 将全局 **locale** 设置为 **s**；**locale2** 是之前的全局 **locale** |
| `locale=classical()` | **locale** 是经典的“C” **locale** |
