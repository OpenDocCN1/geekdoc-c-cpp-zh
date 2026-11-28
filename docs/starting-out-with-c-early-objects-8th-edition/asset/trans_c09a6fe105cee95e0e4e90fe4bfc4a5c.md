

## 程序 11-9（续）

```cpp
//***************************************************************
//Sets the value stored in all entries of the array. *
//***************************************************************
void NumberArray::setValue(double value)
{
    for(int index = 0; index < arraySize; index++)
        aPtr[index] = value;
}
```

```cpp
//***************************************************************
//Print out all entries in the array. *
//***************************************************************
void NumberArray::print() const
{
    for(int index = 0; index < arraySize; index++)
        cout << aPtr[index] << " ";
}
```

## Pr11-9.cpp 的内容

```cpp
// This program demonstrates overloading of
// the assignment operator.
#include <iostream>
#include <iomanip>
#include "overload.h"
using namespace std;

int main()
{
    NumberArray first(3, 10.5);
    NumberArray second(5, 20.5);

    // Display the values of the two objects
    cout << setprecision(2) << fixed << showpoint;
    cout << "First object's data is ";
    first.print();
    cout << endl << "Second object's data is ";
    second.print();

    // Call the overloaded operator
    cout << "\nNow we will assign the second object "
        << "to the first." << endl;
    first = second;

    // Display the new values of the two objects
    cout << "First object's data is ";
    first.print();
    cout << endl << "The second object's data is ";
    second.print();

    return 0;
}
```

```text
Program Output
First object's data is 10.50 10.50 10.50
Second object's data is 20.50 20.50 20.50 20.50 20.50
Now we will assign the second object to the first.
First object's data is 20.50 20.50 20.50 20.50 20.50
The second object's data is 20.50 20.50 20.50 20.50 20.50
```

## = 运算符的返回值

Program 11-8 中所示的重载 = 运算符只有一个问题：它的返回类型是 void。C++ 的内置赋值运算符允许多重赋值语句，例如

```cpp
a = b = c;
```

多重赋值语句之所以有效，是因为内置赋值运算符的实现方式是在赋值完成后返回其左操作数的值。因此，在这条语句中，表达式 b = c 会将 c 赋值给 b，然后返回 b 的值。返回值随后被存储在 a 中。

为了让重载的赋值运算符表现得类似，我们必须重新定义运算符函数，使其在赋值完成后也返回其左操作数的值。特别是，我们需要将运算符函数声明为返回与类相同类型的返回类型。这在 NumberArray 类的最终修改中有所体现：

```cpp
class NumberArray
{
private:
    double *aPtr;
    int arraySize;
public:
    NumberArray operator=(const NumberArray &right);
    NumberArray(const NumberArray &);
    NumberArray(int size, double value);
    ~NumberArray() { if (arraySize > 0) delete [] aPtr; }
    void print() const;
    void setValue(double value);
};
```

我们需要对赋值运算符函数进行的唯一修改是在其末尾添加一条返回其左操作数值的语句。由于赋值等效于语句

```cpp
left.operator=(right);
```

返回左操作数的值是通过运算符函数返回通过其调用的对象的值来实现的。回顾一下，C++ 为每个非静态成员函数的调用提供了调用对象的地址，并且该对象的地址是通过指针 this 访问的。对象本身的值可以通过解引用 this 指针来获取并返回：

```cpp
return *this;
```

修改后的赋值运算符函数的代码是

```cpp
NumberArray NumberArray::operator=(const NumberArray &right)
{
    if (arraySize > 0) delete [] aPtr;
    arraySize = right.arraySize;
    aPtr = new double[arraySize];
    for (int index = 0; index < arraySize; index++)
        aPtr[index] = right.aPtr[index];
    return *this;
}
```

## 重载其他运算符

C++ 允许程序员重载除赋值以外的其他运算符。很多时候，重载 C++ 的一些内置运算符以使其能够与程序员定义的类一起工作是很自然的。例如，假设存在一个名为 Date 的类，并且 Date 类的对象在成员变量中保存日、月和年。假设 Date 类有一个名为 add 的成员函数。add 成员函数向日期添加若干天，并在日期进入另一个月或年时调整成员变量。例如，以下语句向 today 对象中存储的日期添加五天：

```cpp
today.add(5);
```

虽然很明显该语句正在向 today 中存储的日期添加五天，但使用运算符可能更直观。例如，看以下语句：

```cpp
today += 5;
```

这条语句使用标准 += 运算符向 today 添加 5。然而，这种行为不会自动发生。必须重载 += 运算符才能发生此操作。在本节中，你将学习如何重载 C++ 的许多运算符，以对类对象执行专门的操作。

> 注意：你已经体验过重载运算符的行为了。/ 运算符执行两种类型的除法：浮点除法和整数除法。如果运算符的一个操作数是浮点类型，结果将是浮点值。但是，如果 / 运算符的两个操作数都是整数，则会发生不同的行为：结果是整数，小数部分被舍弃。

## 运算符重载的一些一般问题

现在你已经了解了运算符重载的介绍，让我们来看看这种编程技术涉及的一些一般问题。

首先，如果你希望这样做，可以更改运算符的整个含义。没有什么能阻止你将 = 符号从赋值运算符更改为“显示”运算符。例如，以下类就是这样做的：

```cpp
class Weird
{
private:
    int value;
public:
    Weird(int v)
    {value = v; }
    void operator=(const Weird &right)
    { cout << right.value << endl; }
};
```

虽然 operator= 函数重载了赋值运算符，但该函数并不执行赋值。重载运算符所做的只是显示 right.value 的内容。考虑以下程序片段：

```cpp
Weird a(5), b(10);
a = b;
```

虽然语句 a = b 看起来像赋值语句，但它实际上会在屏幕上显示 b 的 value 成员的内容：

10

另一个运算符重载问题是，你不能更改运算符所接受的操作数的数量。= 符号必须始终是二元运算符。同样，++ 和 -- 必须始终是一元运算符。

最后一个问题是，虽然你可以重载大多数 C++ 运算符，但不能重载所有运算符。表 11-1 显示了所有可以重载的 C++ 运算符。

> 注意：表 11-1 中的一些运算符超出了本书的范围，未予介绍。

## 表 11-1 可重载的运算符

| + | - | * | / | % | ^ | & | | ~ | ! | = | < |
| > | += | -= | *= | /= | %= | ^= | &= | |= | << | >> | >>= |
| <<= | == | != | <= | >= | && | || | ++ | -- | ->* | , | -> |
| [] | () | new | delete | | | | | | | | |

唯一不能重载的运算符是

```cpp
?: . .* :: sizeof
```

## 运算符重载的方法

你可以采用两种方法来重载运算符：

- 1. 将重载的运算符作为类的成员函数。这允许运算符函数访问类的私有成员。它还允许函数使用隐式 this 指针参数来访问调用对象。

- 2. 将重载的成员函数作为单独的独立函数。以这种方式重载时，运算符函数必须被声明为类的友元，以便访问类的私有成员。

