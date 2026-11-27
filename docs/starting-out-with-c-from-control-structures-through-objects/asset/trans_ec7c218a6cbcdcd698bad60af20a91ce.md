

- 每个函数和类成员函数的参数及返回类型应事先确定。
- 该程序最好实现为多文件程序。

2. 你将编写一个程序，计算患者住院的账单。程序的不同组件包括

- PatientAccount 类
- Surgery 类
- Pharmacy 类
- 主程序

- PatientAccount 类将记录患者费用的总额。它还将跟踪在医院度过的天数。小组必须决定医院的每日费率。

- Surgery 类将存储至少五种手术的费用。它可以更新 PatientAccount 类的 charges 变量。

- Pharmacy 类将存储至少五种药物的价格。它可以更新 PatientAccount 类的 charges 变量。

- 设计主程序的学生将设计一个菜单，允许用户输入手术类型和药物类型，并为患者办理出院手续。当患者出院时，应显示总费用。

| 14.1 | 实例和静态成员 | 14.6 | 对象转换 |
| --- | --- | --- | --- |
| 14.2 | 类的友元 | 14.7 | 聚合 |
| 14.3 | 成员逐项赋值 | 14.8 | 面向对象设计聚焦：类协作 |
| 14.4 | 拷贝构造函数 | | |
| 14.5 | 运算符重载 | | |

## 14.1 实例和静态成员

**概念：** 类的每个实例都有其自身的类实例变量副本。但是，如果将成员变量声明为 static，则该类的所有实例都可以访问该变量。如果将成员函数声明为 static，则可以在未定义该类任何实例的情况下调用它。

### 实例变量

每个类对象（类的一个实例）都有其自身的类成员变量副本。对象的成员变量与同类其他对象的成员变量是分开且不同的。例如，回顾第 13 章讨论的 Rectangle 类有两个成员变量：width 和 length。假设我们定义两个 Rectangle 类对象，并按以下代码所示设置它们的 width 和 length 成员变量。

```
Rectangle box1, box2;

// Set the width and length for box1.
box1.setWidth(5);
box1.setLength(10);

// Set the width and length for box2.
box2.setWidth( 500 );
box2.setLength( 1000 );
```

此代码创建 box1 和 box2，它们是两个不同的对象。每个对象都有其自身的 width 和 length 成员变量，如图 14-1 所示。

### 图 14-1

![](img/cb50af9c16179642c9b2f83307a76847_827_0.png)

调用 getWidth 成员函数时，它将返回调用对象的 width 成员变量中存储的值。例如，以下语句显示 5 500。

```
cout << box1.getWidth() << " " << box2.getWidth() << endl;
```

在面向对象编程中，诸如 Rectangle 类的 width 和 length 成员等成员变量称为实例变量。它们被称为实例变量，是因为类的每个实例都有其自身的变量副本。

### 静态成员

可以创建不属于类任何实例的成员变量或成员函数。此类成员称为静态成员变量和静态成员函数。当值存储在静态成员变量中时，它不存储在类的实例中。事实上，类的实例甚至不需要存在，值也可以存储在类的静态成员变量中。同样，静态成员函数不操作实例变量。相反，它们只能操作静态成员变量。你可以将静态成员变量和静态成员函数视为属于类，而不是属于类的实例。在本节中，我们将更仔细地查看静态成员。首先，我们将检查静态成员变量。

### 静态成员变量

当使用关键字 static 声明成员变量时，无论类可能存在多少个实例，内存中都只有一个成员变量副本。类的静态成员变量的单个副本由类的所有实例共享。例如，以下 Tree 类使用静态成员变量来跟踪创建的类实例数量。

### Tree.h 的内容

```
1 // Tree class
2 class Tree
3 {
4 private:
5 static int objectCount; // Static member variable.
public:
// Constructor
Tree()
{
 objectCount++;
}
// Accessor function for objectCount
int getObjectCount() const
{
 return objectCount;
}
};
// Definition of the static member variable, written
// outside the class.
int Tree::objectCount = 0;
```

首先，请注意第 5 行中名为 objectCount 的静态成员变量的声明：通过在变量的数据类型前放置关键字 static 来创建静态成员变量。还请注意，在第 18 行中，我们为 objectCount 变量编写了定义语句，且该语句位于类声明之外。此外部定义语句会在内存中创建该变量，并且是必需的。在第 18 行中，我们显式地将 objectCount 变量初始化为值 0。我们本可以省略初始化，因为 C++ 会自动将 0 存储在所有未初始化的静态成员变量中。不过，最好还是初始化该变量，以便任何阅读代码的人都清楚该变量初始值为 0。

接下来，请查看第 8 行和第 9 行中的构造函数。在第 9 行中，++ 运算符用于递增 objectCount。每次创建 Tree 类的实例时，都会调用构造函数，并且 objectCount 成员变量将被递增。结果，objectCount 成员变量将包含已创建的 Tree 类实例数量。第 12 行和第 13 行中的 getObjectCount 函数返回 objectCount 中的值。程序 14-1 演示了此类。

### 程序 14-1

```
// This program demonstrates a static member variable.
#include <iostream>
#include "Tree.h"

using namespace std;

int main()
{
 // Define three Tree objects.
 Tree oak;
 Tree elm;
 Tree pine;

 // Display the number of Tree objects we have.
 cout << "We have " << pine.getObjectCount()
 << " trees in our program\n";
 return 0;
}
```

### 程序输出

We have 3 trees in our program!

该程序创建 Tree 类的三个实例，存储在变量 oak、elm 和 pine 中。虽然该类有三个实例，但静态 objectCount 变量只有一个副本。如图 14-2 所示。

### 图 14-2

![](img/cb50af9c16179642c9b2f83307a76847_829_0.png)

在第 14 行中，程序调用 getObjectCount 成员函数以检索已创建的实例数量。尽管程序使用 pine 对象来调用成员函数，但如果使用任何其他对象，将返回相同的值。例如，以下三条 cout 语句都将显示相同的内容。

```
cout << "We have " << oak.getObjectCount() << " trees\n";
cout << "We have " << elm.getObjectCount() << " trees\n";
cout << "We have " << pine.getObjectCount() << " trees\n";
```

程序 14-2 演示了静态成员变量更实际的用途。Budget 类用于收集公司所有分部的预算请求。该类使用静态成员 corpBudget 来保存整体企业预算的金额。调用成员函数 addBudget 时，其参数将添加到 corpBudget 的当前内容中。到程序结束时，corpBudget 将包含所有 Budget 类对象放入其中的所有值的总和。（这些文件存储在学生源代码文件夹 Chapter 14\Budget Version 1 中。）

### Budget.h 的内容（版本 1）

```
#ifndef BUDGET_H
#define BUDGET_H

// Budget class declaration
class Budget
{
private:
    static double corpBudget; // Static member
    double divisionBudget; // Instance member
public:
    Budget()
    { divisionBudget = 0; }
```

