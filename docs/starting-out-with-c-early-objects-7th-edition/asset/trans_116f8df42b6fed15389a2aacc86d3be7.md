

## budget.cpp 的内容

```cpp
#include "budget.h"
#include <iomanip>
using namespace std;

// Definition of static member.
double Budget::corpbudg = 0;

///////////////////////////////////////////////////////////////
// Definition of static member function mainOffice *
// This function adds the main office's budget request to *
// the corpbudg variable. *
///////////////////////////////////////////////////////////////
void Budget::mainOffice(double budReq)
{
    corpbudg += budReq;
}
```

## main.cpp 的内容

```cpp
#include "budget.h"
#include "depart.h"
#include <iomanip>
using namespace std;

// Function prototype.
void addBudget(double, Department &);

///////////////////////////////////////////////////////////////
// Definition of member function addBudget *
// The addBudget function is a friend of the Budget class. *
// It adds the value of argument b to the static *
// corpbudg member variable of the Budget class. *
///////////////////////////////////////////////////////////////
void Budget::addBudget(double b)
{
    corpbudg += b;
}
```

## 主程序 prog1-4.cpp 的内容

```cpp
// This program demonstrates a static class member variable.
#include <iostream>
#include "budget.h"
#include "depart.h"
using namespace std;

int main()
{
   const int M_DIVISIONS = 4;
   // Get the budget requests for the divisions and
   // their auxiliary offices as prompted.
   double amounts;
   // Budget.mainOfficeAmount);
   // Budget.mainOfficeAmount);
   // Create the division and auxiliary offices.
   Budget divisions[M_DIVISIONS];
   Aux offices[AUX_DIVISIONS];
   cout << "Enter the budget requests for the divisions and ";
   cout << "auxiliary offices as appropriate:";
   for (int count = 0; count < M_DIVISIONS; count++)
   {
      double bud;
      cout << "Division " << (count + 1) << ": ";
      cin >> bud;
      divisions[count].addBudget(bud);
      mainOffice.addBudget(divisions[count].
                           getDivisionBudget());
   }
   cout << "Here are the division budget requests:";
   for (int count = 0; count < M_DIVISIONS; count++)
   {
      cout << "Division " << (count + 1) << ": $ ";
      cout << divisions[count].getDivisionBudget() << endl;
      cout << "Auxiliary Office of Division " << (count + 1) << ": $ ";
      cout << offices[count].getDivisionBudget() << endl;
   }
   // Print total requests.
   cout << "Total requests (including main office): $ ";
   cout << Budget::getCorpBudget() << endl;
   return 0;
}
```

程序输出，示例输入以粗体显示

输入主办公室的预算请求：100000[Enter]
输入各分部及其辅助办公室的预算请求，按提示输入：
分部 1：100000[Enter]
分部 1 的辅助办公室：50000[Enter]
分部 2：200000[Enter]
分部 2 的辅助办公室：40000[Enter]
分部 3：300000[Enter]
分部 3 的辅助办公室：70000[Enter]
分部 4：400000[Enter]
分部 4 的辅助办公室：50000[Enter]
分部 5：500000[Enter]
分部 5 的辅助办公室：60000[Enter]
以下是各分部的预算请求：
分部：分部 1 办公室 $ 100000.00
辅助：分部 1 $ 50000.00
分部：分部 2 办公室 $ 200000.00
辅助：分部 2 $ 40000.00
分部：分部 3 办公室 $ 300000.00
辅助：分部 3 $ 70000.00
分部：分部 4 办公室 $ 400000.00
辅助：分部 4 $ 50000.00
分部：分部 5 办公室 $ 500000.00
辅助：分部 5 $ 60000.00
总请求（包括主办公室）：$ 1232500.00

注意：如前所述，可以将整个类声明为另一个类的友元。主题类可以通过以下声明将 Aux 类设为其友元：

```cpp
class Aux;
```

然而，这可能不是个好主意。Aux 的每个成员函数（包括以后可能添加的函数）都将能够访问该类的私有成员。最佳实践是仅将那些必须访问类私有成员的函数声明为友元。

## 检查点

- 11.1 实例成员变量和静态成员变量有什么区别？

- 11.2 静态成员变量在类声明内部声明。静态成员变量在哪里定义？

- 11.3 静态成员变量在内存中是在其类的任何实例之前、同时还是之后存在？

- 11.4 静态成员函数有什么限制？

- 11.5 静态成员函数可以进行什么操作，而实例成员函数不行？

- 11.6 如果类 x 将函数 z 声明为友元，函数 z 是否成为类 x 的成员？

- 11.7 假设类 Y 是类 X 的友元，意味着类 Y 的成员函数可以访问类 x 的所有成员。friend 关键字应该出现在类 Y 的声明中还是类 X 的声明中？

## 11.4 成员逐个赋值

概念：= 运算符可用于将一个对象赋值给另一个对象，或使用另一个对象的数据初始化一个对象。默认情况下，一个对象的每个成员都会被复制到另一个对象的对应成员中。与其他变量（数组除外）一样，对象可以使用 = 运算符相互赋值。例如，请参阅程序 11-5，它使用一个与第 7 章中讨论的 Rectangle 类相似的类：

### 程序 11-5

```cpp
// 11.5 This program demonstrates object assignment.
#include <iostream>
#include <iomanip>
using namespace std;

class Rectangle
{
private:
    double width, length;

public:
    Rectangle(double width, double length)
    {
        this->width = width;
        this->length = length;
    }

    double getWidth() { return width; }
    double getLength() { return length; }
    double getArea()
    {
        return width * length;
    }

    void output()
    {
        cout << "Width: " << width << endl;
        cout << "Length: " << length << endl;
        cout << "Area: " << getArea() << endl;
    }
};

int main()
{
   // Set up rectangle objects.
   Rectangle box1(10, 20), box2(10, 10);

   // Display the rectangle objects.
   cout << "Box 1 data:\n";
   cout << "Width: " << box1.getWidth()
        << ", Length: " << box1.getLength() << endl;
   cout << "Box 2 data:\n";
   cout << "Width: " << box2.getWidth()
        << ", Length: " << box2.getLength() << endl;

   // Assignment.
   box2 = box1;

   // Display the rectangle objects.
   cout << "Box 1 data:\n";
   cout << "Width: " << box1.getWidth()
        << ", Length: " << box1.getLength() << endl;
   cout << "Box 2 data:\n";
   cout << "Width: " << box2.getWidth()
        << ", Length: " << box2.getLength() << endl;

   return 0;
}
```

> 程序输出
> 赋值之前
> Box 1 数据：宽度为 10，长度为 20
> Box 2 数据：宽度为 10，长度为 10
> 赋值之后
> Box 1 数据：宽度为 10，长度为 20
> Box 2 数据：宽度为 10，长度为 20

如您所见，语句 box2 = box1; 将 box1 的 width 和 length 变量直接复制到了 box2 的 width 和 length 变量中。

成员逐个赋值也发生在将一个对象赋值给另一个对象的值时。请记住赋值与初始化的区别：两个已存在对象之间的赋值，而初始化发生在正在创建的对象上。请考虑以下程序片段：

```cpp
Rectangle box2(10, 20);
```

第二条语句定义了一个 Rectangle 对象 box2，并将其初始化为 box1 中存储的值。

