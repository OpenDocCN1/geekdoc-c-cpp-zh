

## 显示 15.11 派生类 DiscountSale（第 2 部分，共 2 部分）

```cpp
//This is the implementation for the class DiscountSale.
#include "discountsale.h"
namespace salesavitch
{
    DiscountSale::DiscountSale() : Sale(), discount(0)
    {
    }
    DiscountSale::DiscountSale(double the_price, double the_discount)
        : Sale(the_price), discount(the_discount)
    {
    }
    double DiscountSale::bill() const
    {
        double fraction = discount/100;
        return (1 - fraction) * price;
    }
} // salesavitch
```

与类 DiscountSale 一起使用。这确实是 C++ 能玩出的一个相当花哨的技巧。考虑类 DiscountSale 的对象 d1 和 d2 的函数调用 d1.savings(d2)。函数 savings 的定义（即使是针对类 DiscountSale 的对象）给在基类 Sale 的实现文件中，该文件在我们甚至还没想到类 DiscountSale 之前就已经编译了。然而，在函数调用 d1.savings(d2) 中，调用函数 bill 的那一行知道要使用类 DiscountSale 中给出的函数 bill 的定义。

这是如何工作的？为了编写 C++ 程序，你可以假设它是靠魔法实现的，但真正的解释已在本节的介绍中给出。当你将函数标记为 virtual 时，你是在告诉 C++ 环境：“等到这个函数在程序中被使用时，再获取与调用对象对应的实现。”

显示 15.12 给出了一个示例程序，说明虚函数 bill 以及使用 bill 的函数在完整程序中是如何工作的。

## 显示 15.12 使用虚函数（第 1 部分，共 2 部分）

```cpp
//Demonstrates the performance of the virtual function bill.
#include <iostream>
#include "sale.h" //Not really needed, but safe due to ifndef.
#include "discountsale.h"
using namespace std;
using namespace salesavitch;
```

```cpp
int main()
{
   Sale simple(10.00); //One item at $10.00.
   DiscountSale discount(11.00, 10);//One item at $11.00 at 10% discount.

   cout.setf(ios::fixed);
   cout.setf(ios::showpoint);
   cout.precision(2);

   if (discount < simple)
   {
      cout << "Discounted item is cheaper.\n";
      cout << "Savings is $" << simple.savings(discount) << endl;
   }
   else
      cout << "Discounted item is not cheaper.\n";

   return 0;
}
```

### 示例对话

> 折扣商品更便宜。
> 节省金额为 $0.10

要在 C++ 中使用虚函数，你需要知道一些技术细节。我们在此列出：

- 如果一个函数在派生类中的定义与基类不同，并且你希望它是虚函数，则在基类的函数声明中添加关键字 virtual。你不需要在派生类的函数声明中添加保留字 virtual。如果一个函数在基类中是虚函数，那么它在派生类中也自动是虚函数。（然而，在派生类的函数声明中标记 virtual 仍是个好主意，尽管这不是必须的。）

- 保留字 virtual 添加到函数声明中，而不是函数定义中。

- 除非使用关键字 virtual，否则你无法获得虚函数及其带来的好处。

既然虚函数如此出色，为什么不把所有成员函数都设为虚函数呢？不总是使用虚函数的几乎唯一原因是效率。编译器和运行时环境需要为虚函数做更多工作，因此如果你将比需要更多的成员函数标记为 `virtual`，你的程序效率会更低。

## 重写

当派生类中更改虚函数定义时，程序员通常说该函数定义被重写。在 C++ 文献中，有时会对 redefined 和 overridden 这两个术语做出区分。这两个术语都指更改派生类中函数的定义。如果该函数是虚函数，则称为重写。如果该函数不是虚函数，则称为重新定义。这对你这个程序员来说可能似乎是个愚蠢的区分，因为在两种情况下你做的是同一件事，但编译器对这两种情况的处理方式不同。

## 多态性

多态性一词指的是通过后期绑定将多个含义关联到一个函数名的能力。因此，多态性、后期绑定和虚函数实际上都是同一个主题。

## 自测练习

- 11. 假设你通过删除保留字 virtual 来修改类 Sale（显示 15.9）的定义。这将如何改变显示 15.12 中程序的输出？

## 虚函数与扩展的类型兼容性

我们将讨论将类成员函数声明为 virtual 的一些进一步后果，并举一个使用其中一些特性的示例。

C++ 是一种相当强类型的语言。这意味着项目的类型始终会被检查，如果存在类型不匹配（例如，在无法自动调用转换时，实参与形参之间的类型不匹配），则会发出错误消息。这也意味着，通常分配给变量的值必须与变量的类型匹配，尽管在少数明确定义的情况下，C++ 会执行自动类型转换（称为 _强制转换_），以便看起来你可以将一种类型的值分配给另一种类型的变量。例如，C++ 允许你将类型 `char` 或 `int` 的值分配给类型 `double` 的变量。但是，C++ 不允许你将类型 `double` 或 `float` 的值分配给任何整数类型（`char`、`short`、`int`、`long`）的变量。

然而，尽管强类型很重要，但这种强类型检查会干扰面向对象编程中继承的基本概念。假设你已定义类 A 和类 B，并定义了类 A 和类 B 类型的对象。你不能总是在这些类型的对象之间进行赋值。例如，假设程序或单元包含以下类型声明：

```cpp
class Pet
{
public:
    virtual void print();
    string name;
};
```

```cpp
class Dog : public Pet
{
public:
    virtual void print(); //Keyword virtual not needed, but is
    //put here for clarity. (It is also good style!)
    string breed;
};
```

```cpp
Dog vdog;
Pet vpet;
```

现在专注于数据成员 name 和 breed。（为了保持示例简单，我们已将成员变量设为 `public`。在实际应用中，它们应该是 `private` 并带有操作它们的函数。）

任何 Dog 也是 Pet。允许程序将类型 Dog 的值视为类型 Pet 的值似乎是合理的，因此应允许以下操作：

```cpp
vdog.name = "Tiny";
vdog.breed = "Great Dane";
vpet = vdog;
```

C++ 确实允许这种赋值。你可以将 vdog 这样的值赋给父类型变量（如 vpet），但不允许进行反向赋值。虽然允许上述赋值，但赋给变量 vpet 的值会丢失其 breed 字段。这称为切片问题。以下尝试访问将产生错误消息：

```cpp
cout << vpet.breed; // Illegal: class Pet has no member named breed
```

你可以看出这很合理，因为一旦 Dog 被移动到类型 Pet 的变量中，就应该像任何其他 Pet 一样对待，而不应具有 Dog 特有的属性。这可能引发热烈的哲学辩论，但在编程中通常只是个麻烦。名为 Tiny 的狗仍然是大丹犬，我们希望能引用其品种，即使我们在某处将其视为 Pet。

幸运的是，C++ 确实为我们提供了一种方法，可以将 Dog 视为 Pet 而不丢弃品种名称。为此，我们使用指向动态对象实例的指针。假设我们添加以下声明：

```cpp
Pet *ppet;
Dog *pdog;
```

如果使用指针和动态变量，我们可以将 Tiny 视为 Pet 而不丢失其品种。以下操作是允许的：

```cpp
pdog = new Dog;
pdog->name = "Tiny";
pdog->breed = "Great Dane";
ppet = pdog;
```

此外，我们仍然可以访问 ppet 所指向节点的 breed 字段。假设

```cpp
Dog::print();
```

已按以下方式定义：

```cpp
//uses iostream
void Dog::print()
{
    cout << "name: " << name << endl;
    cout << "breed: " << breed << endl;
}
```

语句

```cpp
ppet->print();
```

将在屏幕上打印以下内容：

```
name: Tiny
breed: Great Dane
```

这是因为 print() 是虚成员函数。（无意双关。）我们在显示 15.13 中包含了测试代码。

