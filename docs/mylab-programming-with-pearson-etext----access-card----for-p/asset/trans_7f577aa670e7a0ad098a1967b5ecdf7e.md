

你应该认识到以下是声明 SampleClass 类型对象并调用该类构造函数的合法方式：

```cpp
SampleClass my_object(7, 7.77);
```

然而，你可能会惊讶地发现以下是非法的：

```cpp
SampleClass your_object;
```

编译器将此声明解释为包含对无参数构造函数的调用，但没有零参数构造函数的定义。你必须为 your_object 的声明添加两个参数，或者为无参数构造函数添加构造函数定义。

可无需参数即可调用的构造函数称为**默认构造函数**，因为它适用于不指定任何参数即声明对象的默认情况。由于你有时可能希望在不提供任何构造函数参数的情况下声明对象，因此你应始终包含一个默认构造函数。SampleClass 的以下重新定义版本包含一个默认构造函数：

```cpp
class SampleClass
{
public:
    SampleClass(int parameter1, double parameter2);
    SampleClass(); // Default constructor
    void do_stuff();
private:
    int data1;
    double data2;
};
```

如果以这种方式重新定义 SampleClass 类，那么之前的 your_object 声明将是合法的。

如果你不希望默认构造函数初始化任何成员变量，可以在实现时简单地给它一个空函数体。以下构造函数定义完全合法。调用时除了让编译器满意之外什么也不做：

```cpp
SampleClass::SampleClass()
{
    // Do nothing.
}
```

请注意，如果使用 new 运算符将类创建为动态变量，则会调用默认构造函数。

## 陷阱：无参数构造函数

如果名为 BankAccount 的类的构造函数有两个形式参数，你声明对象并将参数传递给构造函数，如下所示：

```cpp
BankAccount account1(100, 2.3);
```

要调用无参数构造函数，你自然会认为应按以下方式声明对象：

```cpp
BankAccount account2(); // THIS WILL CAUSE PROBLEMS.
```

毕竟，当你调用一个没有参数的函数时，你会包含一对空括号。然而，对于构造函数来说这是错误的。此外，它可能不会产生错误消息，因为它确实有一个非预期的含义。编译器会认为这段代码是名为 account2 的函数的声明，该函数不接受参数并返回 BankAccount 类型的值。

当你声明对象并希望 C++ 使用无参数构造函数时，不要包含括号。使用无参数构造函数声明 account2 的正确方式如下：

```cpp
BankAccount account2;
```

然而，如果你在赋值语句中显式调用构造函数，则确实使用括号。如果定义和声明如显示 10.6 所示，则以下代码将把 account1 的账户余额设置为 $0.00 并将利率设置为 0.0%：

```cpp
account1 = BankAccount();
```

## 无参数构造函数

当你声明对象并希望调用零参数构造函数时，不包含任何括号。例如，要声明对象并向构造函数传递两个参数，你可以执行以下操作：

```cpp
BankAccount account1(100, 2.3);
```

然而，如果你希望使用零参数构造函数，请按以下方式声明对象：

```cpp
BankAccount account1;
```

你不应按以下方式声明对象：

```cpp
BankAccount account1(); // INCORRECT DECLARATION
```

（问题是，此语法声明了一个名为 account1 的函数，该函数返回 BankAccount 对象且没有参数。）

## C++11 中的成员初始化器和构造函数委托

![](img/5a11fc34633840a56950175c34ea4b9c_617_0.png)

C++11 支持一项名为*成员初始化*的功能，该功能在大多数面向对象编程语言中都存在。此功能允许你为成员变量设置默认值。创建对象时，成员变量会自动初始化为指定值。请考虑 `Coordinate` 类的以下定义和实现：

```cpp
class Coordinate
{
    public:
        Coordinate();
        Coordinate(int x);
        Coordinate(int x, int y);
        int getX();
        int getY();

    private:
        int x = 1;
        int y = 2;
};
Coordinate::Coordinate()
{
}
Coordinate::Coordinate(int xval) : x(xval)
{
}
Coordinate::Coordinate(int xval, int yval) : x(xval), y(yval)
{
}
int Coordinate::getX()
{
    return x;
}
int Coordinate::getY()
{
    return y;
}
```

如果创建一个 `Coordinate` 对象，则成员变量 `x` 默认设置为 1，成员变量 `y` 默认设置为 2。如果调用显式设置变量的构造函数，可以覆盖这些值。在以下代码片段中，`c1` 的 `x` 和 `y` 默认值已设置，但对于 `c2`，默认值仅针对 `y` 设置，因为 `x` 显式设置为输入参数：

```cpp
Coordinate c1, c2(10);
cout << c1.getX() << " " << c1.getY() << endl; // Outputs 1 2
cout << c2.getX() << " " << c2.getY() << endl; // Outputs 10 2
```

C++11 支持的相关功能是*构造函数委托》。简单来说，这允许一个构造函数调用另一个构造函数。例如，我们可以修改默认构造函数的实现，使其调用带有两个参数的构造函数：

```cpp
Coordinate::Coordinate() : Coordinate(99, 99)
{ }
```

由 `Coordinate c1;` 定义的对象将调用默认构造函数，而默认构造函数又会调用构造函数将 x 设置为 99 并将 y 设置为 99。

## 自测练习

22. 假设你的程序包含以下类定义（以及成员函数的定义）：

```cpp
class YourClass
{
public:
    YourClass(int new_info, char more_new_info);
    YourClass();
    void doStuff();
private:
    int information;
    char moreInformation;
};
```

以下哪些是合法的？

- `YourClass an_object(42, 'A');`
- `YourClass another_object;`
- `YourClass yet_another_object();`
- `an_object = YourClass(99, 'B');`
- `an_object = YourClass();`
- `an_object = YourClass;`

23. 你将如何修改显示 10.4 中 DayOfYear 类的定义，使其具有两个版本的（重载）构造函数？一个版本应有两个 int 形式参数（一个用于月份，一个用于日期），并应将私有成员变量设置为表示该月份和日期。另一个版本不应有形式参数，并应将表示的日期设置为 1 月 1 日。在两个构造函数中都不要使用构造函数初始化部分。

24. 重做上一题，但这次使用构造函数初始化部分在每个构造函数中初始化所有成员变量。

> 我们都知道——《泰晤士报》也知道——但我们假装自己不知道。
>
> 弗吉尼亚·伍尔夫，《星期二或星期一》

## 10.3 抽象数据类型

像 *int* 这样的数据类型具有某些指定值，例如 0、1、-1、2 等等。你倾向于认为数据类型就是这些值，但对这些值的操作与值本身同样重要。如果没有操作，你就无法对这些值做任何有意义的事情。类型 *int* 的操作包括 +、-、*、/、% 以及一些其他运算符和预定义库函数。你不应认为数据类型仅仅是值的集合。**数据类型**由值的集合以及定义在这些值上的一组基本操作组成。

如果使用该类型的程序员无法访问值和操作的实现细节，则该数据类型称为**抽象数据类型**（缩写为 ADT）。预定义类型，例如 *int*，是抽象数据类型（ADT）。你不知道类型 *int* 的操作（例如 + 和 *）是如何实现的。即使你知道，你也不会在任何 C++ 程序中使用这些信息。

程序员定义的类型，例如结构类型和类类型，并不自动成为 ADT。除非定义和使用得当，否则程序员定义的类型可能以非直观的方式使用，使程序难以理解和难以修改。避免这些问题的最佳方法是确保你定义的所有数据类型都是 ADT。在 C++ 中，你通过使用类来实现这一点，但并非每个类都是 ADT。要使其成为 ADT，你必须以某种方式定义类，这将是下一小节的主题。

### 用于生成抽象数据类型的类

类是你定义的一种类型，与已经为你定义好的 *int* 和 *char* 等类型相对。类类型的值是成员变量的值的集合。例如，显示 10.6 中 `BankAccount` 类型的值由两个 `double` 类型的数字组成。为方便参考，我们重复类定义（仅省略注释）：

```cpp
class BankAccount
{
public:
   BankAccount(int dollars, int cents, double rate);
   BankAccount(int dollars, double rate);
   BankAccount();
   void set(int dollars, int cents, double rate);
   void set(int dollars, double rate);
   void update();
   double get_balance();
   double get_rate();
   void output(ostream& outs);
private:
   double balance;
   double interest_rate;
   double fraction(double percent);
};
```

