

### 软件维护案例研究：更改循环实现

编写这些模块非常简单。我们在此展示记录的声明和函数原型，并将其余编码留作练习。请注意，由于计数器被封装到名为 Counters 的记录中，我们从变量名中删除了单词 "Counter"。此外，我们还需要添加一个模块：初始化 Counters。此初始化可以在 main 中完成，但创建一个单独的函数来处理此任务风格更好。

```cpp
struct Counters
{
   int uppercase;      // Number of uppercase letters
   int lowercase;      // Number of lowercase letters
   int blank;          // Number of blanks
   int digit;          // Number of digits
   int punctuation;    // Number of end '.', '?', '!'
   int allElse;        // Remaining characters
};
```

```cpp
void PrepareFile(ifstream& text);
// This function reads in a file name and opens the file.
// If the file is not found, an error code is returned

void IncrementCounters(Counters& counters, char character);
// This function increments the appropriate character counter

void InitializeCounters(Counters& counters);
// This function initializes the counter fields to zero

void CalculateAndPrint(Counters counters);
// This function prints the percentage of the total of each
// character category
```

- 10.4.1 匿名用户定义类型可以作为函数参数吗？（第 484 页）
- 10.4.2 结构体定义的花括号之间包含什么？（第 478 页）
- 10.4.3 哪个运算符用作结构体的成员选择符？（第 480 页）
- 10.4.4 何时为 C++ 结构体分配内存？（第 478 页）

## 10.5 层次记录

> 层次记录 - 至少一个组件本身是记录的记录。

我们已经看到过记录的组件是简单变量和字符串的示例。记录的组件也可以是另一个记录。组件本身是记录的记录称为层次记录。让我们看一个层次结构合适的示例。假设一个小型机械车间保存其每台机器的信息。这些数据包括描述性信息，例如识别号、机器描述、购买日期和成本。它们还包括统计信息，例如停机天数、故障率和上次服务日期。以何种方式表示所有这些信息比较合理？首先，让我们看看存储这些信息的扁平（非层次）记录结构。

```cpp
struct MachineRec
{
    int     idNumber;
    string  description;
    float   failureRate;
    int     lastServicedMonth;  // Assume 1..12
    int     lastServicedDay;    // Assume 1..31
    int     lastServicedYear;   // Assume 1900..2050
    int     downDays;
    int     purchaseDateMonth;  // Assume 1..12
    int     purchaseDateDay;    // Assume 1..31
    int     purchaseDateYear;   // Assume 1900..2050
    float   cost;
};
```

The MachineRec type has 11 members. There is so much detailed information here that it is difficult to quickly get a feeling for what the record represents. Let's see if we can reorganize it into a hierarchical structure that makes more sense. We can divide the information into two groups: information that changes and information that does not. There are also two dates to be kept: date of purchase and date of last service. These observations suggest use of a record describing a date, a record describing the statistical data, and an overall record containing the other two as components. The following type declarations reflect this structure.

MachineRec 类型有 11 个成员。这里有太多详细信息，以至于难以快速了解记录表示的内容。让我们看看能否将其重新组织成更合理的层次结构。我们可以将信息分为两组：会变化的信息和不会变化的信息。还需要保存两个日期：购买日期和上次服务日期。这些观察表明应使用描述日期的记录、描述统计数据的记录，以及将其他两个作为组件的总体记录。以下类型声明反映了此结构。

```cpp
struct Date
{
    int month;   // Assume 1..12
    int day;     // Assume 1..31
    int year;    // Assume 1900..2050
};
```

```cpp
struct Statistics
{
    float   failRate;
    Date    lastServiced;
    int     downDays;
};
```

```cpp
struct MachineRec
{
    int         idNumber;
    string      description;
    Statistics  history;
    Date        purchaseDate;
    float       cost;
};
```

MachineRec machine;

The contents of a machine record are now much more obvious. Two of the components of the struct type MachineRec are themselves structs: purchaseDate is of struct type Date, and history is of struct type Statistics. One of the components of struct type Statistics is, in turn, a struct of type Date.

机器记录的内容现在更加明显。结构体类型 MachineRec 的两个组件本身也是结构体：purchaseDate 是结构体类型 Date，history 是结构体类型 Statistics。结构体类型 Statistics 的一个组件，反过来，是类型 Date 的结构体。

![](img/072322c3be4443731901ac3fb2a79d1a_515_0.png)

图 10.6 机器变量中的层次记录

How do we access the components of a hierarchical structure such as this one? We build the accessing expressions (member selectors) for the members of the embedded structs from left to right, beginning with the struct variable name. Here are some expressions and the components they access:

我们如何访问此类层次结构的组件？我们从左到右，从结构体变量名开始，为嵌入结构体的成员构建访问表达式（成员选择符）。以下是一些表达式及其访问的组件：

| 表达式 | 访问的组件 |
| :--- | :--- |
| machine.purchaseDate | Date 结构体变量 |
| machine.purchaseDate.month | Date 结构体变量的 month 成员 |
| machine.purchaseDate.year | Date 结构体变量的 year 成员 |
| machine.history.lastServiced.year | 包含在 Statistics 类型结构体中的 Date 结构体变量的 year 成员 |

图 10.6 是带有值的机器的图形表示。仔细查看每个组件的访问方式。

- 10.5.1 我们称由包含其他结构体类型的结构体实现的数据结构为什么？（第 486 页）
- 10.5.2 如何编写表达式来访问名为 time 的结构体的 hour 成员，该结构体本身是名为 date 的结构体变量的成员？（第 486–488 页）
- 10.5.3 层次记录有什么用处？（第 486–488 页）

## 10.6 联合体

在图 10.3 中，我们展示了一个图表，显示了 C++ 中可用的四种结构化类型。我们已经讨论了结构体类型，现在简要看一下联合体类型。在 C++ 中，联合体被定义为在程序执行期间一次只保存一个成员的结构体。以下是联合体类型和联合体变量的声明：

```cpp
union WeightType
{
    long wtInOunces;
    int wtInPounds;
    float wtInTons;
};
```

WeightType weight;

声明联合体类型的语法与我们之前为结构体类型展示的语法相同，只是将单词 union 替换为 struct。

运行时，分配给变量 weight 的内存空间不包括三个不同组件的空间。相反，weight 只能包含以下之一：long 值、int 值或 float 值。假设程序在执行期间永远不会同时需要盎司重量、磅重量和吨重量。联合体的目的是通过强制多个值一次使用相同的内存空间来节省内存。以下代码展示了 weight 变量可能的用法：

```cpp
weight.wtInTons = 4.83;
// Weight in tons is no longer needed. Reuse the memory space.

weight.wtInPounds = 35;
```

最后一条赋值语句之后，之前的 float 值 4.83 消失了，被 int 值 35 替换。

认为联合体根本不是一种数据结构是相当合理的。它不表示一组值；它只表示几个潜在值中的单个值。尽管如此，联合体因其与结构体的相似性而与结构化类型归为一类。

关于联合体还有很多可说的，包括与其声明和使用相关的微妙问题。然而，这些问题更适合在数据结构和系统编程的高级学习中讨论。我们在此介绍联合体，仅是为了展示 C++ 提供的结构化类型的完整图景，并让您了解一般概念，以防您在其他 C++ 程序中遇到联合体。

在前面的章节中，我们研究了 C++ 中可用的简单类型和结构化类型。现在只剩下两个内置数据类型需要介绍：指针类型和引用类型（参见图 10.7）。这些类型是简单数据类型，但在图 10.7 中我们将它们与其他简单类型分开列出，因为它们的目的非常特殊。我们将指针类型和引用类型称为地址类型。

这些类型之一的变量不包含数据值；它包含另一个变量或结构的内存地址。地址类型有两个主要目的：它们可以使程序更高效——无论是速度方面还是内存使用方面——并且可以用于构建复杂的数据结构。我们在此强调的是后一种用法。

