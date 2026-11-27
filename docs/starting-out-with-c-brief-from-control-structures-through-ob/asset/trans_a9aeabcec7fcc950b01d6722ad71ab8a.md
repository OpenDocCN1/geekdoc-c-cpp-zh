

### Sale.h 的内容（版本 1）

```
// Specification file for the Sale class.
#ifndef SALE_H
#define SALE_H

class Sale
{
   private:
      double itemCost;    // Cost of the item
      double taxRate;     // Sales tax rate

   public:
      Sale(double cost, double rate)
      {  itemCost = cost;
         taxRate = rate;  }

      double getItemCost() const
      {  return itemCost;  }

      double getTaxRate() const
      {  return taxRate;  }

      double getTax() const
      {  return (itemCost * taxRate);  }

      double getTotal() const
      {  return (itemCost + getTax());  }
};
#endif
```

第 8 行声明的 itemCost 成员变量保存物品的售价。第 9 行声明的 taxRate 成员变量保存销售税率。构造函数出现在第 11 至 13 行。请注意，构造函数是内联编写的。它接受两个参数：物品成本和销售税率。这些参数用于初始化 itemCost 和 taxRate 成员变量。第 15 至 16 行的 getItemCost 成员函数返回 itemCost 中的值，第 18 至 19 行的 getTaxRate 成员函数返回 taxRate 中的值。第 21 至 22 行的 getTax 成员函数计算并返回购买的销售税金额。第 24 至 25 行的 getTotal 成员函数计算并返回销售总额。总额是物品成本加上销售税。程序 13-8 演示了该类。（此文件存储在学生源代码文件夹 第 13 章\Sale 版本 1 中。）

### 程序 13-8

```
// This program demonstrates passing an argument to a constructor.
#include <iostream>
#include <iomanip>
#include "Sale.h"
using namespace std;

int main()
{
   const double TAX_RATE = 0.06; // 6 percent sales tax rate
   double cost; // To hold the item cost

   // Get the cost of the item.
   cout << "Enter the cost of the item: ";
   cin >> cost;

   // Create a Sale object for this transaction.
   Sale itemSale(cost, TAX_RATE);

   // Set numeric output formatting.
   cout << fixed << showpoint << setprecision(2);

   // Display the sales tax and total.
   cout << "The amount of sales tax is $"
      << itemSale.getTax() << endl;
   cout << "The total of the sale is $";
   cout << itemSale.getTotal() << endl;

   return 0;
}
```

### 带有粗体示例输入的程序输出

Enter the cost of the item: **10.00 [Enter]**
The amount of sales tax is $0.60
The total of the sale is $10.60

在程序的示例运行中，用户输入 10.00 作为物品的成本。该值存储在局部变量 cost 中。在第 17 行，创建了 itemSale 对象。cost 变量和 TAX_RATE 常量的值作为参数传递给构造函数。结果，对象的 cost 成员变量被初始化为值 10.00，rate 成员变量被初始化为值 0.06。图 13-17 说明了这一点。

### 图 13-17

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_772_0.png)

## 将默认参数与构造函数一起使用

与其他函数一样，构造函数可以有默认参数。回顾第 6 章，如果在函数调用中未提供参数，则默认参数会自动传递给参数。默认值列在函数声明或函数头的参数列表中。以下代码显示了 Sale 类的修改版本。此版本的构造函数为税率使用默认参数。（此文件存储在学生源代码文件夹 第 13 章\Sale 版本 2 中。）

### Sale.h 的内容（版本 2）

```
1 // This version of the Sale class uses a default argument
2 // in the constructor.
3
4 #ifndef SALE_H
5 #define SALE_H
6
7 class Sale
8 {
9    private:
10      double itemCost;    // Cost of the item
11      double taxRate;     // Sales tax rate
12    public:
13      Sale(double cost, double rate = 0.05)
14      {  itemCost = cost;
15         taxRate = rate;  }
16      double getItemCost() const
17      { return itemCost; }
18
19      double getTaxRate() const
20      { return taxRate; }
21
22      double getTax() const
23      { return (itemCost * taxRate); }
24
25      double getTotal() const
26      { return (itemCost + getTax()); }
27 };
28 #endif
```

如果定义此 Sale 类的对象时只向构造函数传递一个参数（用于 cost 参数），则默认参数 0.05 将提供给 rate 参数。程序 13-9 演示了这一点。（此文件存储在学生源代码文件夹 第 13 章\Sale 版本 2 中。）

### 程序 13-9

```
1 // This Program uses a constructor's default argument.
2 #include <iostream>
3 #include <iomanip>
4 #include "Sale.h"
5 using namespace std;
6
int main()
{
    double cost; // To hold the item cost
    // Get the cost of the item.
    cout << "Enter the cost of the item: ";
    cin >> cost;
    // Create a Sale object for this transaction.
    // Specify the item cost, but use the default
    // tax rate of 5 percent.
    Sale itemSale(cost);
    // Set numeric output formatting.
    cout << fixed << showpoint << setprecision(2);
    // Display the sales tax and total.
    cout << "The amount of sales tax is $"
         << itemSale.getTax() << endl;
    cout << "The total of the sale is $"
         << itemSale.getTotal() << endl;
    return 0;
}
```

### 带有粗体示例输入的程序输出

Enter the cost of the item: 10.00 [Enter]
The amount of sales tax is $0.50
The total of the sale is $10.50

## 关于默认构造函数的更多信息

如前所述，当构造函数不接受参数时，它被称为默认构造函数。如果构造函数为其所有参数都有默认参数，则可以不带显式参数调用它。它随后成为默认构造函数。例如，假设 Sale 类的构造函数编写如下：

```
Sale(double cost = 0.0, double rate = 0.05)
{
    itemCost = cost;
    taxRate = rate;
}
```

此构造函数为其每个参数都有默认参数。结果，可以不带参数调用构造函数，如下所示：

```
Sale itemSale;
```

此语句定义一个 Sale 对象。未向构造函数传递任何参数，因此两个参数都使用默认参数。由于此构造函数可以不带参数调用，它是默认构造函数。

## 没有默认构造函数的类

当类的所有构造函数都需要参数时，该类就没有默认构造函数。在这种情况下，创建对象时必须向构造函数传递所需参数。否则，将导致编译器错误。

## 13.9 析构函数

概念：析构函数是一种成员函数，在对象被销毁时会自动调用。

析构函数是与类同名的成员函数，前面加上波浪号字符（~）。例如，Rectangle 类的析构函数将命名为 ~Rectangle。

析构函数在对象被销毁时自动调用。就像构造函数在创建对象时设置事物一样，析构函数在对象不存在时执行关闭过程。例如，析构函数的常见用途是释放类对象动态分配的内存。

程序 13-10 显示了一个带有构造函数和析构函数的简单类。它说明了在程序执行期间，每个函数何时被调用。

### 程序 13-10

```
// This program demonstrates a destructor.
#include <iostream>
using namespace std;

class Demo
{
   public:
      Demo();       // Constructor
      ~Demo();      // Destructor
};

Demo::Demo()
{
   cout << "Welcome to the constructor!\n";
}

Demo::~Demo()
{
   cout << "The destructor is now running.\n";
}

//**************************************************************
// Function main. *
//**************************************************************
 
int main()
{
Demo demoObject; // Define a demo object;
 
cout << "This program demonstrates an object\n";
cout << "with a constructor and destructor.\n";
return 0;
}
```

### 程序输出

Welcome to the constructor!
This program demonstrates an object
with a constructor and destructor.
The destructor is now running.

以下代码显示了带有析构函数的类的更实际示例。InventoryItem 类存储关于库存中物品的以下数据：

- 物品的描述
- 物品的成本
- 库存中的单位数量

构造函数接受所有三个项目的参数。描述作为指向 C 字符串的指针传递。构造函数不将描述存储在固定大小的 char 数组中，而是获取 C 字符串的长度并动态分配足够容纳它的内存。析构函数在对象销毁时释放分配的内存。（此文件存储在学生源代码文件夹 第 13 章\InventoryItem 版本 1 中。）

### InventoryItem.h 的内容（版本 1）

```
1 // Specification file for the InventoryItem class.
2 #ifndef INVENTORYITEM_H
3 #define INVENTORYITEM_H
4 #include <cstring> // Needed for strlen and strcpy
5 
6 // InventoryItem class declaration.
7 class InventoryItem
8 {
9 private:
10 char *description; // The item description
11 double cost; // The item cost
12 int units; // Number of units on hand
```

