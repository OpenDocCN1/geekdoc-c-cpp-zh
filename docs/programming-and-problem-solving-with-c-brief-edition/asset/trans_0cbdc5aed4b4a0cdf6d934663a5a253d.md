
将结构体变量 student 的全部内容逐个成员地复制到变量 anotherStudent 中。

相比之下，不支持聚合算术运算和比较（主要是因为它们没有意义）：

```
student = student * anotherStudent; // Not allowed
if (student < anotherStudent) // Not allowed
```

此外，不支持聚合 I/O：

```
cin >> student; // Not allowed
```

我们必须一次一个成员地输入或输出结构体变量：

```
cin >> student.firstName;
cin >> student.lastName;
```

根据表格，整个结构体可以作为参数传递，就像我们在前面的示例中所做的那样。结构体变量 student 是作为值参数传递的，因为我们没有修改任何字段。如果需要修改，我们就会将其作为引用参数传递。结构体也可以作为返回值函数的返回值。

让我们定义另一个函数，它以 StudentRec 变量作为参数。该函数的任务是确定学生在某门课程中的成绩是否与其总平均绩点（GPA）一致。我们将一致定义为：课程成绩与四舍五入后的 GPA 正确对应。GPA 采用四点制计算，其中 A 为 4，B 为 3，C 为 2，D 为 1，F 为 0。如果四舍五入后的 GPA 为 4 且课程成绩为 A，则函数返回 true。如果四舍五入后的 GPA 为 4 且课程成绩不是 A，则函数返回 false。其他各等级的测试方式相同。

Consistent 函数的代码如下。参数 aStudent 是类型为 StudentRec 的结构体变量，按值传递。

```
bool Consistent(StudentRec aStudent)
// Returns true if the course grade is consistent
// with the overall GPA; false, otherwise
{
int roundedGPA = int(aStudent.gpa + 0.5);
switch (roundedGPA)
{
case 0: return (aStudent.courseGrade == F);
case 1: return (aStudent.courseGrade == D);
case 2: return (aStudent.courseGrade == C);
case 3: return (aStudent.courseGrade == B);
case 4: return (aStudent.courseGrade == A);
}
}
```

## 关于结构体声明的更多内容

为了完整地初步了解 C++ 结构体，我们给出了结构体类型声明的更完整的语法模板：

![](img/2f70687b46b1c97cd2f65c31b526af4b_514_0.png)

如语法模板所示，有两项是可选的：TypeName（正在声明的结构体类型的名称）和 VariableList（右花括号与分号之间的变量名列表）。迄今为止的示例都声明了类型名，但未包含变量列表。变量列表不仅允许你声明结构体类型，还允许在同一条语句中声明该类型的变量。例如，你可以将声明写成

```
struct StudentRec
{
    string firstName;
    string lastName;
    ...
};
StudentRec firstStudent;
StudentRec student;
```

更紧凑的形式为

```
struct StudentRec
{
    string firstName;
    string lastName;
    ...
} firstStudent, student;
```

在本书中，我们避免将变量声明与类型声明合并，倾向于将这两个概念分开。

如果你省略类型名但包含变量列表，则会创建一个匿名类型：

```
struct
{
    int firstMember;
    float secondMember;
} someVar;
```

在这里，someVar 是匿名类型的一个变量。由于该类型没有名称，无法声明其他同类型的变量。因此，someVar 不能参与赋值或参数传递等聚合操作。先前针对枚举类型匿名化提出的警告同样适用于结构体类型。

## 绑定相关项目

当数据明显相关时，应将其收集到记录中。例如，一个姓名由名、中间名（或首字母）和姓组成。与其将这三个值作为独立变量保存，不如将它们绑定到一个记录中。

```
struct Name
{
   string firstName;
   string middleName;
   string lastName;
};
```

在第 8 章的草坪护理服务账单程序中，输入和输出文件被传递给每个模块。将这些文件绑定到一个记录中并作为一个变量（而非两个变量）传递会更加方便。

```
struct Files
{
   istream inFile;
   ostream outFile;
};
```

## 软件维护案例研究：更改循环实现

维护任务：还记得第 7 章中的“富有的叔叔”案例研究吗？该问题统计了文本文件中某些字符出现的次数。既然我们知道如何将模块实现为函数，让我们重写该程序。与其查看代码，不如回到自顶向下的设计。

| 主模块 | 第 0 层 |
| :--- | :--- |
| 打开用于处理的文件 | |
| IF 文件未成功打开 | |
| 写入错误消息 | |
| 返回 1 | |
| 获取一个字符 | |
| DO | |
| 处理字符 | |
| 获取一个字符 | |
| WHILE（还有更多数据） | |
| 打印表格 | |
| 关闭文件 | |

让我们将文件处理封装在一个单独的模块中，该模块以文件名作为参数。

### PrepareFile(输入/输出: 文本)

```
Prompt for file name
Read file name
Open file
If file not opened okay
Write error message
Return 1
Return
```

下一个模块是计数器递增的地方。计数器应绑定在一个记录（Counters）中，并将该记录连同字符一起作为参数传递给模块。

### IncrementCounters(输入/输出: 计数器, 输入: 字符) 第 1 层

```
IF (isupper(character))
Increment uppercaseCounter
ELSE IF (islower(character))
Increment lowercaseCounter
ELSE IF (isdigit(character))
Increment digitCounter
SWITCH (character)
Case ':' : Increment blankCounter
Case ';' :
Case '.' :
Case '?' : Increment punctuationCounter
```

最后一个模块计算并打印百分比。由于输出发送到标准输入设备，因此仅传递包含计数器的记录作为参数。

### Calculate and Print Percentages(输入: 计数器)

```
Set Total to sum of 6 counters
Print "Percentage of uppercase letters: ", uppercaseCounter / Total * 100
Print "Percentage of lowercase letters: ", lowercaseCounter / Total * 100
Print "Percentage of decimal digits: ", digitCounter / Total * 100
Print "Percentage of blanks: ", blankCounter / Total * 100
Print "Percentage of end-of-sentence punctuation: ", punctuationCounter / Total * 100
```

对这些模块进行编码非常简单。我们在此展示记录的声明和函数原型，其余编码留作练习。请注意，由于计数器被封装到名为 Counters 的记录中，我们从变量名中删除了单词“Counter”。此外，我们还需要添加一个模块：Initialize Counters。此初始化可以在 main 中完成，但创建一个单独的函数来处理此任务风格更好。

```
struct Counters
{
    int uppercase; // Number of uppercase letters
    int lowercase; // Number of lowercase letters
    int blank; // Number of blanks
    int digit; // Number of digits
    int punctuation; // Number of end ‘.’, ‘?’, ‘!’
    int allElse; // Remaining characters
};

void PrepareFile(ifstream& text);
// This function reads in a file name and opens the file.
// If the file is not found, an error code is returned

void IncrementCounters(Counters& counters, char character);
// This function increments the appropriate character counter

void InitializeCounters(Counters& counters);
// This function initializes the counter fields to zero

void CalculateAndPrint(Counters counters);
// This function prints the percentage of the total each
// of character category
```

- 10.4.1 匿名用户定义类型可以作为函数参数吗？(第 490 页)
- 10.4.2 结构体定义的花括号之间包含什么？(第 484 页)
- 10.4.3 哪个运算符用作结构体的成员选择符？(第 486 页)
- 10.4.4 C++ 结构体何时分配内存？(第 484 页)

## 10.5 层次记录

> 层次记录 至少一个组件本身也是记录的记录。

我们已经看到过记录的组件是简单变量和字符串的示例。记录的组件也可以是另一个记录。组件本身也是记录的记录称为层次记录。

让我们看一个适合使用层次结构的示例。假设一个小型机械加工店保存每台机器的信息。这些数据包括描述性信息，例如识别号、机器描述、购买日期和成本。它们还包括统计信息，例如停机天数、故障率和上次服务日期。以何种方式表示所有这些信息比较合理？首先，让我们看看一个扁平（非层次）记录结构，它保存这些信息。
