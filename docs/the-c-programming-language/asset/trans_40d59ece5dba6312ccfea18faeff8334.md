

还使程序更简洁。此外，它使许多类型的代码分析成为可能。特别是，它使编译器能够检测对象的非法使用，否则这些非法使用只能通过穷尽测试才能发现。

定义新类型的基本思想是将实现的附带细节（例如，用于存储该类型对象的数据布局）与正确使用它所必需的性质（例如，可以访问数据的函数的完整列表）分离开来。这种分离最好通过将所有对数据结构及其内部维护例程的使用都经由特定接口进行来表达。

本章重点介绍相对简单的“具体”用户定义类型，它们在逻辑上与内置类型差别不大：

-   §16.2 类基础 介绍定义类及其成员的基本设施。
-   §16.3 具体类 讨论优雅且高效的具体类的设计。

后续章节将更详细地介绍抽象类和类层次结构：

-   **第17章** *构造、清理、复制和移动* 介绍控制类的对象初始化的各种方式、如何复制和移动对象，以及如何提供在对象被销毁时（例如，超出作用域）要执行的“清理操作”。
-   **第18章** *运算符重载* 解释如何为用户定义类型定义一元和二元运算符（如 `+`、`*` 和 `/`）以及如何使用它们。
-   **第19章** *特殊运算符* 考虑如何定义和使用运算符（如 `[]`、`()`、`->`、`new`），这些运算符之所以“特殊”，是因为它们通常以不同于算术和逻辑运算符的方式使用。特别是，本章展示如何定义一个字符串类。
-   **第20章** *派生类* 介绍支持面向对象编程的基本语言特性。涵盖基类和派生类、虚函数以及访问控制。
-   **第21章** *类层次结构* 重点介绍如何使用基类和派生类围绕类层次结构的概念有效组织代码。本章大部分内容用于讨论编程技术，但也涵盖多重继承（具有多个基类的类）的技术方面。
-   **第22章** *运行时类型信息* 描述显式导航类层次结构的技术。特别是，介绍了类型转换操作 *dynamic_cast* 和 *static_cast*，以及给定对象的某个基类来确定对象类型的操作（*typeid*）。

## 16.2 类基础

以下是类的简要总结：

-   类是一种用户定义类型。
-   类由一组成员组成。最常见的成员种类是数据成员和成员函数。
-   成员函数可以定义初始化（创建）、复制、移动和清理（销毁）的含义。
-   成员使用 .（点）访问对象，使用 ->（箭头）访问指针。
-   可以为类定义运算符，例如 `+`、`*` 和 `/`。
-   类是一个包含其成员的命名空间。
-   **public** 成员提供类的接口，*private* 成员提供实现细节。
-   **struct** 是一种成员默认为 **public** 的 **class**。

例如：

```cpp
class X {
    private:
        int m;                   // the representation (implementation) is private
    public:
        X(int i = 0) : m{i} { }  // a constructor (initialize the data member m)

        int mf(int i)            // a member function
        {
            int old = m;
            m = i;               // set a new value
            return old;          // return the old value
        }
};

X var {7}; // a variable of type X, initialized to 7

int user(X var, X* ptr)
{
    int x = var.mf(7);          // access using . (dot)
    int y = ptr->mf(9);         // access using -> (arrow)
    int z = var.m;              // error: cannot access private member
}
```

以下各节对此进行扩展并给出理由。风格是教程式的：逐步展开思想，细节推迟到后面介绍。

### 16.2.1 成员函数

考虑使用 **struct**（§2.3.1，§8.2）来实现日期的概念，以定义 **Date** 的表示以及一组用于操作该类型变量的函数：

```cpp
struct Date {                    // representation
    int d, m, y;
};

void init_date(Date& d, int dd, int mm, int yy);   // initialize d
void add_year(Date& d, int n);                     // add n years to d
void add_month(Date& d, int n);                    // add n months to d
void add_day(Date& d, int n);                      // add n days to d
```

数据类型 **Date** 与这些函数之间没有显式连接。可以通过将这些函数声明为成员来建立这种连接：

```cpp
struct Date {
    int d, m, y;

    void init(int dd, int mm, int yy);    // initialize
    void add_year(int n);                 // add n years
    void add_month(int n);                // add n months
    void add_day(int n);                  // add n days
};
```

在类定义中声明的函数（**struct** 是一种类；§16.2.4）称为**成员函数**，只能使用结构成员访问的标准语法（§8.2）针对适当类型的特定变量调用。例如：

```cpp
Date my_birthday;

void f()
{
    Date today;

    today.init(16, 10, 1996);
    my_birthday.init(30, 12, 1950);

    Date tomorrow = today;
    tomorrow.add_day(1);
    // ...
}
```

由于不同的结构可以具有同名的成员函数，因此在定义成员函数时必须指定结构名：

```cpp
void Date::init(int dd, int mm, int yy)
{
    d = dd;
    m = mm;
    y = yy;
}
```

在成员函数中，成员名可以在不显式引用对象的情况下使用。此时，该名称指的是调用该函数的对象的相应成员。例如，当为 **today** 调用 **Date::init()** 时，**m=mm** 赋值给 **today.m**。另一方面，当为 **my_birthday** 调用 **Date::init()** 时，**m=mm** 赋值给 **my_birthday.m**。类成员函数“知道”它是为哪个对象调用的。但关于 **static** 成员的概念，请参见 §16.2.12。

### 16.2.2 默认复制

默认情况下，对象可以被复制。特别是，类对象可以用其类的对象的副本进行初始化。例如：

```cpp
Date d1 = my_birthday;   // initialization by copy
Date d2(my_birthday);    // initialization by copy
```

默认情况下，类对象的复制是每个成员的复制。如果该默认行为不是类 X 所需的行为，可以提供更合适的行为（§3.3，§17.5）。类似地，类对象默认可以通过赋值进行复制。例如：

```cpp
void f(Date& d)
{
    d = my_birthday;
}
```

同样，默认语义是逐成员复制。如果这对类 X 来说不是正确的选择，用户可以定义适当的赋值运算符（§3.3，§17.5）。

### 16.2.3 访问控制

上一小节中 **Date** 的声明提供了一组用于操作 **Date** 的函数。然而，它并没有指定这些函数应该是唯一直接依赖于 **Date** 的表示并唯一直接访问 **Date** 类对象的函数。这种限制可以通过使用 **class** 而不是 **struct** 来表达：

```cpp
class Date {
    int d, m, y;
public:
    void init(int dd, int mm, int yy);    // initialize

    void add_year(int n);                 // add n years
    void add_month(int n);                // add n months
    void add_day(int n);                  // add n days
};
```

**public** 标签将类体分成两部分。第一部分（*private*）中的名称只能由成员函数使用。第二部分（**public**）构成该类对象的公共接口。**struct** 只是成员默认为 public 的 **class**（§16.2.4）；成员函数的定义和使用与之前完全相同。例如：

```cpp
void Date::add_year(int n)
{
    y += n;
}
```

然而，非成员函数禁止使用 *private* 成员。例如：

```cpp
void timewarp(Date& d)
{
    d.y -= 200;        // error: Date::y is private
}
```

**init()** 函数现在是必不可少的，因为将数据设为 *private* 迫使我们提供一种初始化成员的方法。例如：

```cpp
Date dx;
dx.m = 3;              // error: m is private
dx.init(25,3,2011);    // OK
```

