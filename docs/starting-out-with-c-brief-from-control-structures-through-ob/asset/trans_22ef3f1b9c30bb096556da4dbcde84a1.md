

public:
// Constructor
InventoryItem(char *desc, double c, int u)
{
    // Allocate just enough memory for the description.
    description = new char[strlen(desc) + 1];

    // Copy the description to the allocated memory.
    strcpy(description, desc);

    // Assign values to cost and units.
    cost = c;
    units = u;
}
// Destructor
~InventoryItem()
{
    delete [] description;
}
const char *getDescription() const
{
    return description;
}
double getCost() const
{
    return cost;
}
int getUnits() const
{
    return units;
}
#endif

请注意，第30至31行中 `getDescription` 函数的返回类型是 `const char *`。这意味着该函数返回指向常量 `char` 的指针。这是一种安全措施。它防止任何调用该函数的代码更改指针所指向的字符串。

## 程序 13-11

#include <iostream>
#include <iomanip>
#include "InventoryItem.h"
using namespace std;

int main()
{
    // Define an InventoryItem object with the following data:
    // Description: Wrench Cost: 8.75 Units on hand: 20
    InventoryItem stock("Wrench", 8.75, 20);

    // Set numeric output formatting.
    cout << setprecision(2) << fixed << showpoint;

    // Display the object's data.
    cout << "Item Description: " << stock.getDescription() << endl;
    cout << "Cost: $" << stock.getCost() << endl;
    cout << "Units on hand: " << stock.getUnits() << endl;
    return 0;
}

**程序输出**
Item Description: Wrench
Cost: $8.75
Units on hand: 20

除了对象被销毁时析构函数会自动被调用这一事实之外，还应提及以下几点：

- 像构造函数一样，析构函数没有返回类型。
- 析构函数不能接受参数，因此它们永远没有参数列表。

## 析构函数与动态分配的类对象

如果类对象是由 `new` 运算符动态分配的，那么在不再需要该对象时应释放其内存。例如，在以下代码中，`objectPtr` 是指向动态分配的 `InventoryItem` 类对象的指针。

// Define an InventoryItem pointer.
InventoryItem *objectPtr;

// Dynamically create an InventoryItem object.
objectPtr = new InventoryItem("Wrench", 8.75, 20);

以下语句展示了使用 `delete` 运算符销毁动态创建的对象。

delete objectPtr;

当 `objectPtr` 指向的对象被销毁时，其析构函数会自动被调用。

## 检查点

- 13.12 简要描述构造函数的用途。
- 13.13 简要描述析构函数的用途。
- 13.14 从未声明返回数据类型，但可能带有参数的成员函数是
  - A) 构造函数
  - B) 析构函数
  - C) 构造函数和析构函数
  - D) 既不是构造函数也不是析构函数

- 13.15 从未声明返回数据类型且绝不能带有参数的成员函数是
  - A) 构造函数
  - B) 析构函数
  - C) 构造函数和析构函数
  - D) 既不是构造函数也不是析构函数

- 13.16 析构函数名称始终以以下字符开头
  - A) 数字
  - B) 波浪号字符 (~)
  - C) 数据类型名称
  - D) 以上都不是

- 13.17 不需要参数的构造函数称为
  - A) 默认构造函数
  - B) 重载构造函数
  - C) 空构造函数
  - D) 以上都不是

- 13.18 判断正误：构造函数从不声明返回数据类型。
- 13.19 判断正误：析构函数从不声明返回类型。
- 13.20 判断正误：析构函数可以接受任意数量的参数。

## 13.10 重载构造函数

> 概念：一个类可以有多个构造函数。

回顾第6章，当两个或多个函数共享相同名称时，该函数被认为是重载的。在 C++ 程序中，可以存在多个同名函数，只要它们的参数列表不同即可。

类的成员函数可以被重载，构造函数也不例外。例如，一个构造函数可能接受整数参数，而另一个构造函数接受双精度浮点数。甚至可能有一个第三个构造函数接受两个整数。只要每个构造函数接受不同的参数列表，编译器就能将它们区分开。例如，在第10章中介绍的 `string` 类就有多个重载构造函数。以下语句创建一个不向构造函数传递参数的 `string` 对象：

`string str;`

这将执行 `string` 类的默认构造函数，在对象中存储一个空字符串。创建 `string` 对象的另一种方法是将字符串字面量作为参数传递给构造函数，如下所示：

`string str("Hello");`

这将执行一个重载构造函数，在对象中存储字符串“Hello”。

以下代码清单中出现了带有三个构造函数的 `InventoryItem` 类的新版本。为了简化代码清单，所有成员函数都以内联方式编写。（该文件存储在学生源代码文件夹 Chapter 13\\InventoryItem Version 2 中。）

## InventoryItem.h (Version 2) 的内容

#ifndef INVENTORYITEM_H
#define INVENTORYITEM_H
#include <cstring> // Needed for strlen and strcpy

// Constant for the description's default size
const int DEFAULT_SIZE = 51;

class InventoryItem
{
private:
    char *description; // The item description
    double cost; // The item cost
    int units; // Number of units on hand
public:
    // Constructor #1
    InventoryItem()
    { // Allocate the default amount of memory for description.
        description = new char[DEFAULT_SIZE];
        // Store a null terminator in the first character.
        *description = '\0';
        // Initialize cost and units.
        cost = 0.0;
        units = 0;
    }
    // Constructor #2
    InventoryItem(char *desc)
    { // Allocate enough memory for the description.
        description = new char[strlen(desc) + 1];
        // Copy the description to the allocated memory.
        strcpy(description, desc);
        // Initialize cost and units.
        cost = 0.0;
        units = 0;
    }
    // Constructor #3
    InventoryItem(char *desc, double c, int u)
    { // Allocate enough memory for the description.
        description = new char[strlen(desc) + 1];
        // Copy the description to the allocated memory.
        strcpy(description, desc);
        // Assign values to cost and units.
        cost = c;
        units = u;
    }
    // Destructor
    ~InventoryItem()
    { delete [] description; }
    // Mutator functions
    void setDescription(char *d)
    { strcpy(description, d); }
    void setCost(double c)
    { cost = c; }
    void setUnits(int u)
    { units = u; }
    // Accessor functions
    const char *getDescription() const
    { return description; }
    double getCost() const
    { return cost; }
    int getUnits() const
    { return units; }
}
#endif

第一个构造函数出现在第17至26行。它不接受任何参数，因此是默认构造函数。它动态分配一个足够容纳51个字符的内存块，并将该块的地址存储在 `description` 指针中。`cost` 和 `units` 变量被初始化为0。

第二个构造函数出现在第29至38行。此构造函数仅接受一个参数，即指向项目描述的指针。`cost` 和 `units` 变量被初始化为0。

第三个构造函数出现在第41至50行。此构造函数（即类第一个版本中出现的同一个构造函数）接受描述、成本和单位的参数。

我们还添加了用于设置 `description`、`cost` 和 `units` 值的修改函数。程序 13-12 演示了该类。（该文件也存储在学生源代码文件夹 Chapter 13\\InventoryItem Version 2 中。）

## 程序 13-12

// This program demonstrates a class with overloaded constructors.
#include <iostream>
#include <iomanip>
#include "InventoryItem.h"
using namespace std;

