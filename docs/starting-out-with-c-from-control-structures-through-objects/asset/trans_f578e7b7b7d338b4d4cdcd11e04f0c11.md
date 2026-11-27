

## 带粗体示例输入的程序输出

Enter the cost of the item 10.00 [Enter]
The amount of sales tax is $0.60
The total of the sale is $10.60

在程序的示例运行中，用户将 10.00 作为物品的成本输入。该值存储在局部变量 cost 中。在第 17 行，创建了 itemSale 对象。cost 变量和 TAX_RATE 常量的值作为参数传递给构造函数。结果，对象的 cost 成员变量被初始化为值 10.0，rate 成员变量被初始化为值 0.06。如图 13-17 所示。

## 图 13-17

![](img/cb50af9c16179642c9b2f83307a76847_774_0.png)

## 将默认参数用于构造函数

与其他函数一样，构造函数可以带有默认参数。回顾第 6 章，如果函数调用中未提供参数，默认参数会自动传递给形参。默认值列在函数声明或函数头的参数列表中。以下代码展示了 Sale 类的修改版本。该版本的构造函数为税率使用了默认参数。（此文件存储在学生源代码文件夹 Chapter 13\Sale Version 2 中。）

## Sale.h (Version 2) 的内容

```
1 // This version of the Sale class uses a default argument
2 // in the constructor.
3 #ifndef SALE_H
4 #define SALE_H
5
6 class Sale
7 {
8 private:
9 double itemCost; // Cost of the item
10 double taxRate; // Sales tax rate
11 public:
12 Sale(double cost, double rate = 0.05)
13 { itemCost = cost;
14 taxRate = rate; }
15
16 double getItemCost() const
17 { return itemCost; }
18
19 double getTaxRate() const
20 { return taxRate; }
21
22 double getTax() const
23 { return (itemCost * taxRate); }
24
25 double getTotal() const
26 { return (itemCost + getTax()); }
27 };
28 #endif
```

如果使用只传递一个参数（用于 cost 参数）的方式定义此 Sale 类的对象，则默认参数 0.05 将提供给 rate 参数。程序 13-9 演示了这一点。（此文件存储在学生源代码文件夹 Chapter 13\Sale Version 2 中。）

## 程序 13-9

```
1 // This program uses a constructor's default argument.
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
   cout << "The total of the sale is $";
   cout << itemSale.getTotal() << endl;
   return 0;
}
```

### 带粗体示例输入的程序输出
Enter the cost of the item: **10.00 [回车]**
The amount of sales tax is $0.50
The total of the sale is $10.50

## 关于默认构造函数的更多内容

前面提到过，当构造函数不接受参数时，它被称为默认构造函数。如果构造函数为其所有参数都提供了默认参数，则可以不带显式参数进行调用。它随后成为默认构造函数。例如，假设 Sale 类的构造函数编写如下：

```
Sale(double cost = 0.0, double rate = 0.05)
{
   itemCost = cost;
   taxRate = rate;
}
```

此构造函数为其每个参数都提供了默认参数。因此，可以不带参数调用该构造函数，如下所示：

```
Sale itemSale;
```

此语句定义一个 sale 对象。未向构造函数传递任何参数，因此两个参数都使用默认参数。由于此构造函数可以不带参数调用，它是默认构造函数。

## 没有默认构造函数的类

当类的所有构造函数都需要参数时，该类就没有默认构造函数。在这种情况下，创建对象时必须向构造函数传递所需参数。否则，将导致编译器错误。

## 13.9 析构函数

概念：析构函数是在对象销毁时自动调用的成员函数。

析构函数是与类同名的成员函数，前面加上波浪号字符 (~)。例如，Rectangle 类的析构函数将命名为 ~Rectangle。

析构函数在对象销毁时自动调用。就像构造函数在创建对象时进行初始化一样，析构函数在对象消亡时执行关闭过程。例如，析构函数的常见用途是释放类对象动态分配的内存。

程序 13-10 展示了一个带有构造函数和析构函数的简单类。它说明了在程序执行期间，每个函数何时被调用。

## 程序 13-10

```
1 // This program demonstrates a destructor.
2 #include <iostream>
3 
4 using namespace std;
5 
6 class Demo
7 {
8    public:
9       Demo();       // Constructor
10      ~Demo();      // Destructor
11 };
12 
13 Demo::Demo()
14 {
15      cout << "Welcome to the constructor!\n";
16 }
17 
18 Demo::~Demo()
19 {
20      cout << "The destructor is now running.\n";
21 }
22 //************************************************************
23 // Function main.                                           *
24 //************************************************************
25
26 int main()
27 {
28    Demo demoObject; // Define a demo object;
29
30    cout << "This program demonstrates an object\n";
31    cout << "with a constructor and destructor.\n";
32    return 0;
33 }
```

## 程序输出

Welcome to the constructor!
This program demonstrates an object
with a constructor and destructor.
The destructor is now running.

以下代码展示了一个带有析构函数的类的更实际示例。ContactInfo 类保存有关联系人的以下数据：

- 联系人的姓名
- 联系人的电话号码

构造函数接受这两个项目的参数。姓名和电话号码作为指向 C 字符串的指针传递。构造函数不将姓名和电话号码存储在固定大小的 char 数组中，而是获取 C 字符串的长度并动态分配足够容纳它的内存。析构函数在对象销毁时释放分配的内存。（此文件存储在学生源代码文件夹 Chapter 13\ContactInfo Version 1 中。）

## ContactInfo.h (Version 1) 的内容

```
1 // Specification file for the Contact class.
2 #ifndef CONTACTINFO_H
3 #define CONTACTINFO_H
4
5 #include <cstring> // Needed for strlen and strcpy
6
7 // ContactInfo class declaration.
8 class ContactInfo
9 {
10    private:
11       char *name; // The name
12       char *phone; // The phone number
13
14    public:
15       // Constructor
16       ContactInfo(char *n, char *p)
17       { // Allocate just enough memory for the name and phone number.
18          name = new char[strlen(n) + 1];
19          phone = new char[strlen(p) + 1];
// Copy the name and phone number to the allocated memory.
strcpy(name, n);
strcpy(phone, p);
}
// Destructor
~ContactInfo()
{
    delete [] name;
    delete [] phone;
}
const char *getName() const
{
    return name;
}
const char *getPhoneNumber() const
{
    return phone;
}
#endif
```

请注意，第 28 至 32 行中 getName 和 getPhoneNumber 函数的返回类型是 const char *。这意味着每个函数都返回指向常量 char 的指针。这是一种安全措施。它防止调用这些函数的任何代码更改指针所指向的字符串。

程序 13-11 演示了该类。（此文件也存储在学生源代码文件夹 Chapter 13\ContactInfo Version 1 中。）

## 程序 13-11

```
// This program demonstrates a class with a destructor.
#include <iostream>
#include "ContactInfo.h"
using namespace std;

int main()
{
   // Define a ContactInfo object with the following data:
   // Name: Kristen Lee Phone Number: 555-2021
   ContactInfo entry("Kristen Lee", "555-2021");

   // Display the object's data.
   cout << "Name: " << entry.getName() << endl;
   cout << "Phone Number: " << entry.getPhoneNumber() << endl;
   return 0;
}
```

## 程序输出

Name: Kristen Lee
Phone Number: 555-2021

除了析构函数在对象销毁时自动调用这一事实外，还应提及以下几点：

- 像构造函数一样，析构函数没有返回类型。
- 析构函数不能接受参数，因此它们从不具有参数列表。

