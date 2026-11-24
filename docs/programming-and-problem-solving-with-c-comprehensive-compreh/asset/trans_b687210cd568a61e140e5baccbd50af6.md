
更紧凑的形式为

```
struct StudentRec
{
    string firstName;
    string lastName;
    ...
} firstStudent, student;
```

在本书中，我们避免将变量声明与类型声明合并，而是倾向于保持这两个概念的分离。

如果你省略类型名但包含变量列表，则会创建一个匿名类型：

```
struct
{
    int firstMember;
    float secondMember;
} someVar;
```

这里，**someVar** 是一个匿名类型的变量。由于该类型没有名称，无法声明其他该类型的变量。因此，**someVar** 不能参与赋值或参数传递等聚合操作。先前针对枚举类型匿名化所给出的警告同样适用于 **struct** 类型。

## 将相关项绑定

当数据明显相关时，应将其收集到一个记录中。例如，姓名由名、中间名（或缩写）和姓组成。与其将这三个值作为独立变量保存，不如将它们绑定到一个记录中。

```
struct Name
{
    string firstName;
    string middleName;
    string lastName;
};
```

在第 8 章的草坪护理服务账单程序中，输入和输出文件被传递给每个模块。将这些文件绑定到一个记录并作为一个变量传递，而不是两个，会更容易。

```
struct Files
{
    istream inFile;
    ostream outFile;
};
```

## 软件维护案例研究：更改循环实现

维护任务：还记得第 7 章中的“富有的叔叔”案例研究吗？该问题统计了文本文件中某些字符出现的次数。既然我们知道如何将模块实现为函数，让我们重写该程序。与其查看代码，不如回到自顶向下的设计。

- 主层级 0
  - 打开文件以进行处理
  - 如果文件未成功打开
  - 写入错误消息
  - 返回 1
  - 获取一个字符
  - DO
  - 处理字符
  - 获取一个字符
  - WHILE (更多数据)
  - 打印表格
  - 关闭文件

让我们将文件处理封装在一个单独的模块中，该模块以文件名作为参数。

- PrepareFile (输入/输出: 文本)
  - 提示输入文件名
  - 读取文件名
  - 打开文件
  - 如果文件未成功打开

```
Write error message
Return 1
Return
```

下一个模块是计数器递增的地方。计数器应绑定到一个记录（Counters）中，并将该记录连同字符一起作为参数传递给模块。

### IncrementCounters(输入/输出: 计数器, 输入: 字符)

### 层级 1

```
IF (isupper(character))
Increment uppercaseCounter
ELSE IF (islower(character))
Increment lowercaseCounter
ELSE IF (isdigit(character))
Increment digitCounter
SWITCH (character)
Case ' ': Increment blankCounter
Case '.':
Case '?':
Case '!': Increment punctuationCounter
```

最后一个模块计算并打印百分比。由于输出发送到标准输出设备，因此仅传递包含计数器的记录作为参数。

### 计算并打印百分比(输入: 计数器)

```
Set Total to sum of 6 counters
Print 'Percentage of uppercase letters:', uppercaseCounter / Total * 100
Print 'Percentage of lowercase letters:', lowercaseCounter / Total * 100
Print 'Percentage of decimal digits:', digitCounter / Total * 100
Print 'Percentage of blanks:', blankCounter / Total * 100
Print 'Percentage of end-of-sentence punctuation:', punctuationCounter / Total * 100
```

对这些模块进行编码非常简单。我们在此展示记录的声明和函数原型，其余编码留作练习。请注意，由于计数器被封装到名为 Counters 的记录中，我们从变量名中删除了单词“Counter”。此外，我们还需要添加一个模块：Initialize Counters。此初始化可以在 main 中完成，但创建一个单独的函数来处理此任务风格更好。

```
struct Counters
{
    int uppercase;    // Number of uppercase letters
    int lowercase;    // Number of lowercase letters
    int blank;        // Number of blanks
    int digit;        // Number of digits
    int punctuation;  // Number of end '.', '?', '!'
    int allElse;      // Remaining characters
};

void PrepareFile(ifstream& text);
// This function reads in a file name and opens the file.
// If the file is not found, an error code is returned

void IncrementCounters(Counters& counters, char character);
// This function increments the appropriate counter

void InitializeCounters(Counters& counters);
// This function initializes the counter fields to zero

void CalculateAndPrint(Counters counters);
// This function prints the percentage of the total of each
// character category
```

## 快速检查

- 10.4.1 匿名用户定义类型可以作为函数的参数吗？（第 484 页）
- 10.4.2 struct 定义的花括号之间包含什么？（第 478 页）
- 10.4.3 哪个运算符用作 struct 的成员选择符？（第 480 页）

## 10.5 层次记录

我们已经看到过记录的组件是简单变量和字符串的示例。记录的组件也可以是另一个记录。组件本身为记录的记录称为层次记录。

层次记录 至少一个组件本身是记录的记录。

让我们看一个适合使用层次结构的示例。假设一个小型机械加工店保存每台机器的信息。这些数据包括描述性信息，例如识别号、机器描述、购买日期和成本。它们还包括统计信息，例如停机天数、故障率和上次服务日期。以合理的方式表示所有这些信息？首先，让我们看看一个扁平（非层次）记录结构，它保存这些信息。

```
struct MachineRec
{
    int idNumber;
    string description;
    float failRate;
    float lastServicedMonth; // Assume 1..12
    int lastServicedDay; // Assume 1..31
    int lastServicedYear; // Assume 1900..2050
    int downDays;
    int purchaseDateMonth; // Assume 1..12
    int purchaseDateDay; // Assume 1..31
    int purchaseDateYear; // Assume 1900..2050
    float cost;
};
```

MachineRec 类型有 11 个成员。这里有如此多的详细信息，以至于很难快速了解记录表示的内容。让我们看看是否可以将其重新组织成一个更合理的层次结构。我们可以将信息分为两组：会变化的信息和不会变化的信息。还需要保存两个日期：购买日期和上次服务日期。这些观察结果表明，应使用一个描述日期的记录、一个描述统计数据的记录，以及一个将其他两个作为组件的总体记录。以下类型声明反映了这种结构。

```
struct Date
{
    int month; // Assume 1..12
    int day; // Assume 1..31
    int year; // Assume 1900..2050
};
struct Statistics
{
    float failRate;
    float lastServiced;
    int downDays;
};
struct MachineRec
{
    int idNumber;
    string description;
    Statistics history;
    Date purchaseDate;
    float cost;
};
MachineRec machine;
```

现在，**machine** 记录的内容要清晰得多。**struct** 类型 **MachineRec** 的两个组件本身就是 **structs**：**purchaseDate** 是 **struct** 类型 **Date**，**history** 是 **struct** 类型 **Statistics**。**struct** 类型 **Statistics** 的一个组件，反过来又是类型为 **Date** 的 **struct**。

![](img/bd41361c8cd4e736eeb035c1237fbe0f_660_0.png)

### 图 10.6 machine 变量中的层次记录

我们如何访问这种层次结构的组件？我们从左到右，从 **struct** 变量名开始，为嵌入 **structs** 的成员构建访问表达式（成员选择符）。以下是一些表达式及其访问的组件：

| 表达式 | 访问的组件 |
| :--- | :--- |
| machine.purchaseDate | Date 结构体变量 |
| machine.purchaseDate.month | Date 结构体变量的 month 成员 |
| machine.purchaseDate.year | Date 结构体变量的 year 成员 |
| machine.history.lastServiced.year | 包含在 Statistics 类型结构体中的 Date 结构体变量的 year 成员 |

图 10.6 是带有值的 machine 的图形表示。请仔细查看每个组件的访问方式。

## 快速检查

- 10.5.1 由包含其他 **struct** 类型的 **struct** 实现的数据结构称为什么？（第 486 页）
- 10.5.2 如何编写表达式来访问名为 **date** 的 **struct** 变量的成员 **time**（本身也是一个 **struct**）中的 **hour** 成员？（第 486–488 页）
- 10.5.3 层次记录有什么用处？（第 486–488 页）

## 10.6 联合体

在图 10.3 中，我们展示了一个图表，显示了 C++ 中可用的四种结构化类型。我们已经讨论了 **struct** 类型，现在简要地看一下 **union** 类型。

在 C++ 中，联合体被定义为在程序执行期间一次只保存一个成员的 struct。以下是 **union** 类型的声明和一个
