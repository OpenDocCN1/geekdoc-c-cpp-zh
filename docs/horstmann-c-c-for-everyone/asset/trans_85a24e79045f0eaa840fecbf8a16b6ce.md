

![](img/a735f9b626e35f219906b2e4385b73b7_426_0.png)

这个隐式参数是对应用成员函数的对象的引用。

当在对象上调用成员函数时，隐式参数是对该对象的引用。
你可以把 add_item 函数的代码想象成这样：
```cpp
void CashRegister::add_item(double price)
{
    implicit parameter.item_count++;
    implicit parameter.total_price = implicit parameter.total_price + price;
}
```

成员函数的显式参数列在函数定义中。

在 C++ 中，你实际上不会在函数定义中写出隐式参数。
正因如此，该参数被称为“隐式”。
相比之下，函数定义中明确提到的参数变量（例如 price 参数变量）被称为显式参数。每个成员函数都恰好有一个隐式参数和零个或多个显式参数。

## 9.4.3 从成员函数中调用成员函数

在同一对象上调用另一个成员函数时，不要使用点表示法。

当一个成员函数在同一对象上调用另一个成员函数时，你不使用点表示法。相反，你只需使用另一个函数的名称。
下面是一个示例。假设我们想要实现一个成员函数来添加多个相同的项目。实现此函数的简单方法是反复调用 add_item 函数：
```cpp
void CashRegister::add_items(int quantity, double price)
{
for (int i = 1; i <= quantity; i++)
{
    add_item(price);
}
}
```

这里，`add_item` 成员函数在隐式参数上被调用。

```cpp
for (int i = 1; i <= quantity; i++)
    implicit parameter.add_item(price);
```

即调用 `add_items` 函数的那个对象。例如，在调用 `register1.add_items(6, 0.95);` 中，`add_item` 函数在 `register1` 上被调用六次。

## 语法 9.2 成员函数定义

![](img/a735f9b626e35f219906b2e4385b73b7_427_0.png)

```cpp
ch09/registertest1.cpp
1 #include <iostream>
2 #include <iomanip>
3
4 using namespace std;
5
6 /**
7  * A simulated cash register that tracks the item count and
8  * the total amount due.
9  */
10 class CashRegister
11 {
12 public:
13 /**
14  * Clears the item count and the total.
15  */
16 void clear();
```

```cpp
/**
 * Adds an item to this cash register.
 * @param price the price of this item
 */
void add_item(double price);
/**
 * @return the total amount of the current sale
 */
double get_total() const;
/**
 * @return the item count of the current sale
 */
int get_count() const;
private:
int item_count;
double total_price;
};
```

```cpp
void CashRegister::clear()
{
item_count = 0;
total_price = 0;
}
```

```cpp
void CashRegister::add_item(double price)
{
item_count++;
total_price = total_price + price;
}
```

```cpp
double CashRegister::get_total() const
{
return total_price;
}
```

```cpp
int CashRegister::get_count() const
{
return item_count;
}
```

```cpp
/**
Displays the item count and total price of a cash register.
@param reg the cash register to display
*/
void display(CashRegister reg)
{
cout << reg.get_count() << " " << fixed << setprecision(2)
<< reg.get_total() << endl;
}
```

```cpp
int main()
{
CashRegister register1;
register1.clear();
register1.add_item(1.95);
display(register1);
}
```

```cpp
77 register1.add_item(0.95);
78 display(register1);
79 register1.add_item(2.50);
80 display(register1);
81 return 0;
82 }
```

## 程序运行

```
1 $1.95
2 $2.90
3 $5.40
```

![](img/a735f9b626e35f219906b2e4385b73b7_429_0.png)

- 15. get_total 成员函数的这个实现有什么问题？
  ```cpp
  int get_total()
  {
      return total_price;
  }
  ```

- 16. 不调用 add_item，实现第 9.4.3 节中描述的 add_items 成员函数。

- 17. 实现 CashRegister 类的 get_dollars 成员函数，返回总销售额的美元金额（不含美分）。

- 18. 考虑 string 类的 substr 成员函数。它有多少个参数，参数类型是什么？

- 19. 考虑 string 类的 length 成员函数。它有多少个参数，参数类型是什么？

## 练习

现在你可以尝试本章末尾的这些练习：P9.3、P9.4、P9.6。

## 编程提示 9.1

### 所有数据成员都应为私有；大多数成员函数都应为公有

![](img/a735f9b626e35f219906b2e4385b73b7_429_1.png)

可以在类的公有部分定义数据成员，但在你自己的代码中不应该这样做。始终使用封装，使用私有数据成员并通过成员函数进行操作。通常，成员函数应为公有。但是，有时你有一个成员函数仅由其他成员函数作为辅助函数使用。在这种情况下，你可以将辅助函数设为私有。只需在类的私有部分声明它即可。

## 编程提示 9.2

### const 正确性

![](img/a735f9b626e35f219906b2e4385b73b7_429_2.png)

你应该在 C++ 中将所有访问器函数声明为 const 保留字。（回顾一下，访问器函数是不修改其隐式参数的成员函数。）例如，假设你设计了以下类：

```cpp
class CashRegister
{
    void display() const; // Bad style--no const
    ...
```

```cpp
};
```

当你编译代码时，不会报告任何错误。但现在假设另一位程序员在一个函数中查看你的 CashRegister 类

```cpp
void display_all(const CashRegister registers[])
{
    for (int i = 0; i < NREGISTERS; i++) { registers[i].display(); }
}
```

那位程序员很认真，并将 registers 参数变量声明为 const。但随后调用 registers[i].display() 将无法编译。因为 CashRegister::display 未标记为 const，编译器怀疑调用 registers[i].display() 可能会修改 registers[i]。但该函数承诺不修改 registers 数组。

如果你与其他注重 const 的团队成员一起编写程序，那么你同样重要的是尽到自己的责任。因此，你应该养成在所有访问器成员函数中使用 const 的习惯。

## 9.5 构造函数

> 每当创建对象时，都会自动调用构造函数。

构造函数是一个成员函数，用于初始化对象的数据成员。每当创建对象时，都会自动调用构造函数。通过提供构造函数，你可以确保在任何成员函数作用于对象之前，所有数据成员都已正确设置。

为了理解构造函数的重要性，请考虑以下语句：

```cpp
CashRegister register1;
register1.add_item(1.95);
int count = register1.get_count(); // May not be 1
```

这里，程序员在添加项目之前忘记调用 clear。因此，register1 对象的数据成员被初始化为随机值。构造函数保证对象在定义时始终完全初始化。

> 构造函数的名称与类名相同。

构造函数的名称与其类的名称相同。你在类定义中声明构造函数，例如：

```cpp
class CashRegister
{
public:
    CashRegister(); // A constructor
    ...
};
```

构造函数从不返回值，但在声明它们时不使用 void 保留字。

下面是该构造函数的定义：

```cpp
CashRegister::CashRegister()
{
    item_count = 0;
    total_price = 0;
}
```

在构造函数定义中，第一个 CashRegister（:: 之前）表示我们即将定义 CashRegister 类的一个成员函数。第二个 CashRegister 是该成员函数的名称。

构造函数就像对象的一组汇编指令。

![](img/a735f9b626e35f219906b2e4385b73b7_431_0.png)

默认构造函数没有参数。

你刚才看到的构造函数没有参数。这样的构造函数称为默认构造函数。每当你定义对象且不指定任何构造参数时，都会使用它。例如，如果你定义

```cpp
CashRegister register1;
```

则会调用默认构造函数。它将 register1.item_count 和 register1.total_price 设置为零。

一个类可以有多个构造函数。

许多类不止有一个构造函数。这允许你以不同的方式定义对象。例如，考虑一个具有两个构造函数的 BankAccount 类：

```cpp
class BankAccount
{
public:
    BankAccount(); // Sets balance to 0
    BankAccount(double initial_balance); // Sets balance to initial_balance
    // Member functions omitted
private:
    double balance;
};
```

编译器选择与构造参数匹配的构造函数。

两个构造函数都与类同名，即 BankAccount。但默认构造函数没有参数变量，而第二个构造函数有一个 double 参数变量。（这是重载的一个示例——参见专题 9.2。）当你构造对象时，编译器会选择与你提供的参数匹配的构造函数。例如，

```cpp
BankAccount joes_account; // Uses default constructor
BankAccount tisas_account(499.95); // Uses BankAccount(double) constructor
```

请务必在构造函数中初始化所有数字和指针数据成员。

在实现构造函数时，你需要特别注意所有为数字或指针的数据成员。这些类型不是类，因此没有构造函数。如果你有一个是类对象（例如 string 对象）的数据成员，那么该类有一个构造函数，并且该对象会被初始化。例如，所有 string 对象都会自动初始化为空字符串。

考虑这个类：class Item {

