

`class ifstream` 从 `class istream` 派生而来，以提供文件输入操作。同样，`class ofstream` 从 `class ostream` 派生而来，以提供文件输出操作。类型为 `ifstream` 的对象用于文件输入；类型为 `ofstream` 的对象用于文件输出。头文件 `fstream` 包含 `classes ifstream` 和 `ofstream` 的定义。

## 类的 protected 成员

类的 `private` 成员对该类是 `private` 的，不能在类外部直接访问。只有该类的成员函数可以访问 `private` 成员。如前所述，派生类不能直接访问基类的 `private` 成员。但是，有时派生类直接访问基类的 `private` 成员是必要的（例如，为了提高效率和/或简化代码）。如果将 `private` 成员设为 `public`，那么任何人都可以访问该成员。回顾一下，类的成员分为三类：`public`、`private` 和 `protected`。派生类可以直接访问基类的 `protected` 成员。因此，为了让基类将成员访问权限授予其派生类，同时仍防止在类外部直接访问，必须在 `memberAccessSpecifier protected` 下声明该成员。因此，类中 `protected` 成员的可访问性介于 `public` 和 `private` 之间。

总而言之，如果基类的成员需要被派生类访问，则该成员在 `memberAccessSpecifier protected` 下声明。

## 作为 public、protected 或 private 的继承

假设 `class B` 从 `class A` 派生。那么，`B` 不能直接访问 `A` 的 `private` 成员。也就是说，`A` 的 `private` 成员在 `B` 中被隐藏。那 `A` 的 `public` 和 `protected` 成员呢？本节给出了访问基类成员时通常适用的规则。

考虑以下语句：

```
class B: memberAccessSpecifier A
{
.
.
.
};
```

在此语句中，`memberAccessSpecifier` 可以是 `public`、`protected` 或 `private`。

- 1. 如果 `memberAccessSpecifier` 是 `public`——即继承是 `public`——则：
  - a. `A` 的 `public` 成员是 `B` 的 `public` 成员。它们可以在 `class B` 中直接访问。
  - b. `A` 的 `protected` 成员是 `B` 的 `protected` 成员。它们可以由 `B` 的成员函数（和 **友元** 函数）直接访问。
  - c. A 的 **私有** 成员在 B 中被隐藏。它们不能在 B 中直接访问。它们可以通过 A 的 **公有** 或 **受保护** 成员由 B 的成员函数（和 **友元** 函数）访问。

- 2. 如果成员访问说明符是 **受保护**——即继承是 **受保护**——则：
  - a. A 的 **公有** 成员是 B 的 **受保护** 成员。它们可以由 B 的成员函数（和 **友元** 函数）访问。
  - b. A 的 **受保护** 成员是 B 的 **受保护** 成员。它们可以由 B 的成员函数（和 **友元** 函数）访问。
  - c. A 的 **私有** 成员在 B 中被隐藏。它们不能在 B 中直接访问。它们可以通过 A 的 **公有** 或 **受保护** 成员由 B 的成员函数（和 **友元** 函数）访问。

- 3. 如果成员访问说明符是 **私有**——即继承是 **私有**——则：
  - a. A 的 **公有** 成员是 B 的 **私有** 成员。它们可以由 B 的成员函数（和 **友元** 函数）访问。
  - b. A 的 **受保护** 成员是 B 的 **私有** 成员。它们可以由 B 的成员函数（和 **友元** 函数）访问。
  - c. A 的 **私有** 成员在 B 中被隐藏。它们不能在 B 中直接访问。它们可以通过 A 的 **公有** 或 **受保护** 成员由 B 的成员函数（和 **友元** 函数）访问。

第 13 章介绍了 **友元** 函数。

示例 11-5 说明了派生类的成员函数如何直接访问基类的 **受保护** 成员。

## 示例 11-5

### （在派生类中访问受保护成员）

考虑类 bClass 的以下定义：

```
class bClass
{
public:
   void setData(double);
   void setData(char, double);
   void print() const;
   bClass(char ch = '*', double u = 0.0);
protected:
   char bCh;
private:
   double bX;
};
```

类 bClass 的定义包含一个类型为 char 的 protected 成员变量 bCh 和一个类型为 double 的 private 成员变量 bX。它还包含一个重载的成员函数 setData。一个版本用于设置两个成员变量；另一个版本仅用于设置 private 成员变量。该类还带有默认参数的构造函数。假设成员函数和构造函数的定义如下：

```
void bClass::setData(double u)
{
bX = u;
}
void bClass::setData(char ch, double u)
{
bCh = ch;
bX = u;
}
```

```
void bClass::print() const
{
cout << "Base class: bCh = " << bCh << ", bX = " << bX
<< endl;
}
```

```
bClass::bClass(char ch, double u)
{
bCh = ch;
bX = u;
}
```

接下来，我们使用 public 继承从类 bClass 派生一个类 dClass，如下所示：

```
class dClass: public bClass
{
public:
void setData(char, double, int);
void print() const;
dClass(char ch = '*', double u = 0.0, int x = 0);
private:
int dA;
};
```

类 dClass 包含一个类型为 int 的 private 成员变量 dA。它还包含一个构造函数、一个带有三个参数的成员函数 setData 和函数 print。

现在让我们编写函数 setData 的定义。因为 bCh 是类 bClass 的 protected 成员变量，所以可以在函数 setData 的定义中直接访问它。但是，因为 bX 是类 bClass 的 private 成员变量，函数 setData 不能直接访问它。因此，函数 setData 必须通过使用类 bClass 的函数 setData 来设置 bX。类 dClass 的函数 setData 的定义可以写成如下：

```
void dClass::setData(char ch, double v, int a)
{
    bClass::setData(v);

    bCh = ch; //initialize bCh using the assignment statement
    dA = a;
}
```

请注意，函数 setData 的定义调用带有一个参数的函数 bClass::setData 来设置成员变量 bX，然后直接设置 bCh 的值。

现在我们编写类 dClass 的函数 print 的定义。请注意，在类 bClass 的定义中，成员函数 print 不像成员函数 setData 那样被重载。它打印两个成员变量 bCh 和 bX 的值。成员变量 bX 是 private 成员变量，因此不能在类 dClass 中直接访问。尽管 bCh 是 protected 成员变量且可以在类 dClass 中直接访问，但我们必须使用类 bClass 的函数 print 来打印其值，因为我们希望此函数输出 bCh（受保护）和 bX（private 且 dClass 无法访问）的值。出于此原因，我们先调用函数 bClass::print 来输出 bCh 和 bX，然后输出 dA 的值。函数 print 的定义如下：

```
void dClass::print() const
{
    bClass::print();

    cout << "Derived class dA = " << dA << endl;
}
```

构造函数的定义如下：

```
dClass::dClass(char ch, double u, int x)
    : bClass(ch, u)
{
    dA = x;
}
```

请注意，dClass 构造函数拥有 dClass 和 bClass 构造函数所需的所有值的参数，使用其中一个参数设置其自身成员，然后将其余参数传递给 bClass 构造函数。

以下程序说明了 bClass 和 dClass 对象的工作方式。我们假设类 bClass 的定义在头文件 protectMembClass.h 中，类 dClass 的定义在头文件 protectMembInDerivedCl.h 中。

```
//Accessing protected members of a base class in the derived
//class.

#include <iostream>
#include "protectMembClass.h"
#include "protectMembInDerivedCl.h"

using namespace std;

int main()
{
    bClass bObject;                          //Line 1
    dClass dObject;                          //Line 2

    bObject.print();                         //Line 3
    cout << endl;

    cout << "*** Derived class object ***" << endl; //Line 5
    dObject.setData('g', 2.5, 7);            //Line 6
    dObject.print();                         //Line 7

    return 0;
}
```

示例运行：

Base class: bCh = *, bX = 0
*** Derived class object ***
Base class: bCh = g, bX = 2.5
Derived class dA = 7

当你编写类 dClass 的成员函数定义时，protected 成员变量 bCh 可以直接访问。但是，dClass 对象不能直接访问 bCh。也就是说，以下语句是非法的（实际上是语法错误）：

```
dObject.bCh = 'g'; //illegal
```

## 组合（聚合）

组合（聚合）是关联两个类的另一种方式。在组合（聚合）中，一个类的一个或多个成员是另一个类类型的对象。组合是一种“has-a”关系；例如，“每个人都有出生日期。”

第 10 章中的示例 10-10 定义了一个名为 personType 的类。类 personType 存储一个人的名和姓。假设我们想要跟踪其他

