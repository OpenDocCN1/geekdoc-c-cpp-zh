

要以某种积极的方式处理内存不足的情况，显然，你必须有某种将内存返回到自由存储区的手段。在大多数实际情况下，这涉及对程序进行一些严肃的内存管理工作，因此这种做法并不常见。

## 函数重载

假设你已经编写了一个函数，用于确定 double 类型值数组中的最大值：

```cpp
// Function to generate the maximum value in an array of type double
double maxdouble(const double data[], const size_t len)
{
    double maximum {data[0]};

    for(size_t i {1}; i < len; i++)
        if(maximum < data[i])
            maximum = data[i];

    return maximum;
}
```

你现在想要创建一个函数，用于生成 long 类型数组中的最大值，因此你编写另一个与第一个类似的函数，其原型如下：

```cpp
long maxlong(const long data[], const size_t len);
```

你选择的函数名称反映了手头的特定任务，对于两个函数来说这没问题，但你可能还需要为几种其他参数类型使用相同的函数。看来很遗憾，你不得不不断发明新名称。理想情况下，你会使用相同的函数名 max()，而不论参数类型如何，并执行适当的版本。你可能不会感到惊讶的是，你确实可以做到这一点，而使这成为可能的 C++ 机制称为函数重载。

## 什么是函数重载？

函数重载允许你使用多个同名函数，只要它们各自的参数列表不同即可。当调用其中一个函数时，编译器会根据参数列表为任务选择正确的版本。显然，编译器必须始终能够明确决定在任何特定的函数调用实例中应选择哪个函数，因此一组重载函数中每个函数的参数列表必须是唯一的。沿用 max() 函数示例，你可以创建具有以下原型的重载函数：

```cpp
int max(const int data[], const size_t len); // Prototypes for
long max(const long data[], const size_t len); // a set of overloaded
double max(const double data[], const size_t len); // functions
```

这些函数共享一个共同名称，但具有不同的参数列表。参数数量相同的重载函数必须至少有一个参数具有唯一类型。重载函数可以与集合中的其他函数具有不同数量的参数。

请注意，不同的返回类型不足以区分函数。你不能将以下函数添加到之前的集合中：

```cpp
double max(const long data[], const size_t len); // Not valid overloading
```

原因是该函数将与具有以下原型的函数无法区分：

```cpp
long max(const long data[], const size_t len);
```

如果你这样定义函数，会导致编译器报出以下错误：

```
error C2556: 'double max(const long [],const size_t)' :
overloaded function differs only by return type from 'long max(const long
[],const size_t)'
```

这可能看起来有点不合理，直到你想起你可以编写诸如下面这样的语句：

```cpp
long numbers[] { 1, 2, 3, 3, 6, 7, 11, 50, 40};
const size_t len { _countof(numbers) };
max(numbers, len);
```

在这里调用 max() 函数意义不大，因为你丢弃了结果，但这并不使其非法。如果允许将返回类型作为区分特征，编译器将无法决定是选择 long 返回类型的版本还是 double 返回类型的版本。出于这个原因，返回类型不被视为重载函数的区分特征。

每个函数——不仅仅是重载函数——都被认为具有一个签名，函数的签名由其名称和参数列表决定。程序中的所有函数必须具有唯一的签名，否则程序无法编译。

## 试一试：使用重载函数

你可以使用已经定义的 max() 函数来练习重载功能。尝试一个包含 int、long 和 double 数组三个版本的示例。

```cpp
// Ex6_07.cpp
// Using overloaded functions
#include <iostream>
using std::cout;
using std::endl;
int max(const int data[], const size_t len); // Prototypes for
long max(const long data[], const size_t len); // a set of overloaded
double max(const double data[], const size_t len); // functions
```

```cpp
int main()
{
    int small[] { 1, 24, 34, 22};
    long medium[] {23, 245, 123, 1, 234, 2345};
    double large[] {23.0, 1.4, 2.456, 345.5, 12.0, 21.0};

    const size_t lensmall {_countof(small)};
    const size_t lenmedium {_countof(medium)};
    const size_t lenlarge {_countof(large)};

    cout << endl << max(small, lensmall);
    cout << endl << max(medium, lenmedium);
    cout << endl << max(large, lenlarge);

    cout << endl;
    return 0;
}
```

```cpp
// Maximum of ints
int max(const int x[], const size_t len)
{
    int maximum {x[0]};
    for(size_t i {1}; i < len; i++)
        if(maximum < x[i])
            maximum = x[i];
    return maximum;
}
```

```cpp
// Maximum of longs
long max(const long x[], const size_t len)
{
    long maximum {x[0]};
    for(size_t i {1}; i < len; i++)
        if(maximum < x[i])
            maximum = x[i];
    return maximum;
}
```

```cpp
// Maximum of doubles
double max(const double x[], const size_t len)
{
    double maximum {x[0]};
    for(size_t i {1}; i < len; i++)
        if(maximum < x[i])
            maximum = x[i];
    return maximum;
}
```

该示例按预期工作，并生成以下输出：

34
2345
345.5

## 工作原理

你为函数 max() 的三个重载版本拥有三个原型。在每个输出语句中，编译器都会根据参数列表类型选择适当的 max() 函数版本。之所以可行，是因为 max() 的每个版本都具有唯一的签名，因为每个参数列表都与其他版本不同。

## 引用类型与重载选择

当在重载函数中为参数使用引用类型时，必须小心确保编译器可以选择合适的重载。假设你定义了具有以下原型的函数：

```cpp
void f(int n);
void f(int& rn);
```

这些函数由参数类型区分，但使用这些函数的代码无法编译。当你用 int 类型的参数调用 f() 时，编译器无法确定应选择哪个函数，因为两个函数都同样适用。一般来说，你不能对给定类型、该类型以及该类型的左值引用 type& 进行重载。

然而，编译器可以区分具有以下原型的重载函数：

```cpp
void f(int& arg);        // lvalue reference parameter
void f(int&& arg);       // Rvalue reference parameter
```

尽管对于某些参数类型，两个函数都可能适用，但编译器会采用首选选择。当参数是左值时，始终会选择 f(int&) 函数。f(int&&) 版本仅在参数是右值时才会被选择。例如：

```cpp
int num[5];
f(num);        // Calls f(int&)
f(2*num);      // Calls f(int&&)
f(25);         // Calls f(int&)
f(num++);      // Calls f(int&)
f(++num);      // Calls f(int&)
```

只有第一条和最后一条语句调用带有左值引用参数的重载，因为其他语句使用的是右值参数调用函数。

> 注意 右值引用类型参数主要用于解决你在学习定义类时将要了解的特定问题。

## 何时重载函数

函数重载为你提供了一种手段，以确保函数名称描述所执行的功能，而不会被诸如正在处理的数据类型等无关信息所混淆。这与 C++ 中基本操作的情况类似。要相加两个数字，你使用相同的运算符，而不论操作数的类型如何。我们的重载函数 max() 具有相同的名称，而不论正在处理的数据类型如何。这有助于使代码更易读，并使这些函数更易于使用。

> 注意 函数重载的意图很明确：使用单个函数名对不同操作数执行相同操作。因此，每当你有一系列本质上做相同事情但参数类型不同的函数时，你应该对它们进行重载并使用一个共同的函数名，或者编写一个函数模板，这将在下一部分介绍。

## 函数模板

上一个示例有些繁琐，因为你必须为每个函数重复基本相同的代码，只是变量和参数类型不同。但是，有一种方法可以避免这种情况。你有可能创建一个配方，使编译器能够自动生成具有各种参数类型的函数。定义生成特定函数组配方的代码称为函数模板。

函数模板具有一个或多个类型参数，你通过为模板的每个参数提供具体类型实参来生成特定函数。因此，由具体模板生成的函数都具有相同的基本代码，但由你提供的类型实参进行定制。你可以通过为前一个示例中的函数 max() 定义函数模板，来了解这在实践中是如何工作的。

## 使用函数模板

你可以按如下方式为函数 max() 定义模板：

```cpp
template<class T> T max(const T x[], const size_t len)
{
    T maximum {x[0]};
    for(size_t i {1}; i < len; i++)
    if (maximum < x[i])
    maximum = x[i];
    return maximum;
}
```

template 关键字将此标识为模板定义。template 关键字后的尖括号括起来的是用于创建特定函数实例的类型参数，参数之间用逗号分隔；在此示例中，你只有一个类型参数 T。The

