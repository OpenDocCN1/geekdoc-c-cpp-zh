

```cpp
using namespace std;

int main()
{
    TimeOfDay time1(5, 30, 0);
    TimeOfDay time2;

    cout << "time1: " << time1.GetHours() << ':' << time1.GetMinutes() << ':' << time1.GetSeconds() << endl;

    cout << "time2: " << time2.GetHours() << ':' << time2.GetMinutes() << ':' << time2.GetSeconds() << endl;

    switch (time1.ComparedTo(time2))
    {
    case BEFORE : cout << "first time comes before second time" << endl;
    break;
    case SAME : cout << "times are the same " << endl;
    break;
    case AFTER : cout << "second time comes before first time" << endl;
    break;
    }

    switch (time2.ComparedTo(time1))
    {
    case BEFORE : cout << "first time comes before second time" << endl;
    break;
    case SAME : cout << "times are the same " << endl;
    break;
    case AFTER : cout << "second time comes before first time" << endl;
    break;
    }

    switch (time1.ComparedTo(time1))
    {
    case BEFORE : cout << "first time comes before second time" << endl;
    break;
    case SAME : cout << "times are the same " << endl;
    break;
    case AFTER : cout << "second time comes before first time" << endl;
    break;
    }

    return 0;
}
```

最后，输出如下：

```
time1: 5:30:0
time2: 5:0:0
second time comes before first time
first time comes before second time
times are the same
```

## 快速检查

![](img/bd41361c8cd4e736eeb035c1237fbe0f_852_0.png)

- 12.5.1 什么是设计规格说明？(第 625 页)
- 12.5.2 改变对象状态的方法称为什么？(第 628 页)
- 12.5.3 如何判断一个类是否不可变？(第 627–628 页)

## 12.6 名称 ADT

我们已经介绍了 ADT TimeOfDay 并将其实现为一个 C++ 类。它位于一个文件中，随时可供任何需要 **TimeOfDay** 对象的程序使用。现在让我们看看另一个未来会有用的 ADT：名称 ADT。

在第 4 章中，我们以不同格式显示了姓名。在第 9 章中，健康档案程序使用了姓名。将姓名添加到 BMI 和抵押贷款程序中也是合理的。姓名通常是必需的信息。让我们停止这种重复劳动，一劳永逸地完成这项工作——让我们编写代码，将姓名作为抽象数据类型来支持。

我们需要使域和操作足够通用，以便可以用于任何跟踪姓名的程序。ADT 的非正式规范如下：

### 类型

- 名称
- 域
- 每个 Name 都是以名、中间名、姓形式的姓名。
- 操作
- 构造一个 Name 实例
- 检查名
- 检查中间名
- 检查姓
- 检查中间名首字母
- 比较两个姓名的“先于”、“相同”和“后于”

请注意，没有任何操作以特定格式输出姓名。因为我们允许用户检查姓名的各个部分，用户可以根据自己的目的组合这些部分。

我们分两个阶段创建 Name ADT：规范，然后是实现。第一阶段的结果是一个包含 **Name** 类声明的 C++ 规范（.h）文件。该文件还必须为用户描述每个 ADT 操作的精确语义。

第二阶段——实现——要求我们 (1) 为姓名选择具体的数据表示，(2) 将每个操作实现为 C++ 函数定义。结果是一个 C++ 实现文件。

### ADT 的规范

我们 ADT 的域是由名、中间名和姓组成的所有姓名的集合。要将 Name ADT 表示为程序代码，我们使用一个名为 **Name** 的 C++ 类。ADT 操作成为类的公共成员函数。现在让我们更仔细地指定这些操作。

### 构造 Name 实例

我们使用 C++ 默认构造函数来创建 Name ADT 的实例。**TimeOfDay** 的默认构造函数将小时、秒和分钟设置为零。对于类 **Name**，空白将是其逻辑等价物。

参数化构造函数必须为此操作提供三个参数：名、中间名和姓。虽然我们尚未确定姓名的具体数据表示，但必须决定客户端应为这些参数使用哪些数据类型。合理的选择是让每个值由字符串表示。但是，如果我们想在构造后更改姓名怎么办？我们不允许用户这样做；也就是说，让我们将 **Name** 设为不可变类。

### 检查 Name 的名、中间名和姓

这三个操作都是观察者操作。它们（尽管是间接地）让客户端访问私有数据。在 **Name** 类中，我们将这些操作表示为带有以下原型的返回值成员函数：

```cpp
string GetFirstName();
string GetMiddleName();
string GetLastName();
```

### 检查中间名首字母

此操作要求提取并返回中间名的首字母。在第 4 章中，我们将中间名首字母作为单字符字符串访问。这里应该将其作为字符串还是 char 变量返回？只要我们在代码和文档中保持一致，这真的无关紧要。让我们将此函数设为 char 函数，仅仅是为了变化一下。

### 比较两个姓名

此操作比较两个姓名，并确定第一个姓名是排在第二个之前、两个姓名相同，还是第一个姓名排在第二个之后。为了指示比较结果，我们使用 TimeOfDay 类中使用的枚举类型：enum RelationType {BEFORE, SAME, AFTER};
然后我们可以将比较操作编码为返回 RelationType 类型值的类成员函数。以下是函数原型：RelationType ComparedTo(Name otherName) const;
因为这是一个类成员函数，与 otherName 进行比较的姓名是调用该成员函数的对象（实例）。例如，以下客户端代码测试 name1 是否排在 name2 之前

```cpp
Name name1(string, string, string);
Name name2(string, string, string).
.
.
.
switch (name1.ComparedTo(name2))
{
case BEFORE : . . .
case SAME : . . .
case AFTER : . . .
}
```

我们现在几乎准备好为 **Name** 类编写 C++ 规范文件了。但是，类声明要求我们包含私有部分——即 ADT 具体数据表示的私有变量。选择具体的数据表示属于实现阶段，而非规范阶段。然而，为了满足 C++ 类声明的要求，我们现在选择一种数据表示。姓名最简单的表示是三个字符串值——分别对应名、中间名和姓。下面是包含 **Name** 类声明的规范文件。

```cpp
// SPECIFICATION FILE (Name.h)
// This file gives the specification of the Name abstract
// data type. There are two constructors: one takes the first,
// middle, and last name as parameters and the second sets first,
// middle, and last to blanks
/////////////////////////////////////////////////////////////////
#include <iostream>
#include <string>
#include "RelationType.h"
using namespace std;

class Name
{
  public:
    Name();        // Default constructor
                 // Post: first, middle, and last have been set to blanks
    Name(string firstName, string middleName, string lastName );
                 // Parameterized constructor
                 // Post: Data fields have been set to parameters

    // Knowledge Responsibilities
    string GetFirstName() const;
                 // Post: Return value is this person's first name
    string GetLastName() const;
                 // Post: Return value is this person's last name

    string GetMiddleName() const;
                 // Post: Return value is this person's middle name
    char GetMiddleInitial() const;
                 // Post: Return value is this person's middle initial

    RelationType ComparedTo(Name otherName ) const;
                 // Post: Return value is
                 //       BEFORE, if this name comes before otherName
                 //       SAME, if this name and otherName are the same
                 //       AFTER, if this name is after otherName

  private:
    string first;   // Person's first name
    string last;    // Person's last name
    string middle;  // Person's middle name
};
```

请注意，我们在观察者函数的名称中使用了“Get”一词。我们在 TimeOfDay 类中也这样做了。将“Get”用作字段名的前缀是许多程序员采用的面向对象惯例。更改字段值的转换器的相应名称是在字段前加上“Set”。事实上，许多程序员将此类操作称为

