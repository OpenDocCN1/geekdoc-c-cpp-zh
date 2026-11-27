

通过this指针。对象本身的值可以通过解引用this指针来获取并返回：

```
operator *() const {
    return *this;
}
```

修改后的赋值运算符函数的代码如下

```
Memberwise& Memberwise::operator=(const Memberwise &rhs)
{
    if (this != &rhs)
    {
        delete [] pData;
        pData = new char[strlen(rhs.pData) + 1];
        strcpy(pData, rhs.pData);
    }
    return *this;
}
```

## 重载其他运算符

C++允许程序员重载赋值运算符以外的其他运算符。在很多情况下，重载C++的一些内置运算符以使其能够与程序员定义的类一起工作是很自然的。例如，假设存在一个名为date的类，且date类的对象保存日、月和年。假设你想要使用名为add的成员函数向date类添加五天。

add成员函数向日期添加若干天，并在日期进入另一个月或另一年时调整成员变量。例如，以下语句向today对象中存储的日期添加五天：

```
today.add(5);
```

虽然该语句显然是向today中存储的日期添加五天，但使用运算符可能更直观。例如，请看以下语句：

```
today += 5;
```

该语句使用标准+=运算符向today添加5。然而，这种行为不会自动发生。必须重载+=运算符才能使此操作发生。在本节中，你将学习如何重载许多C++运算符，以对类对象执行专门的操作。

注意：你已经体验过重载运算符的行为。+=运算符执行两种类型的除法：浮点数和整数。如果运算符的一个操作数是浮点类型，结果将是浮点值。然而，如果/运算符的两个操作数都是整数，则会发生不同的行为：结果是整数，小数部分被舍弃。

## 运算符重载的一般问题

现在你已经了解了运算符重载的基础，让我们来看看这种编程技术涉及的一些一般问题。

首先，如果你希望如此，可以更改运算符的整个含义。没有什么能阻止你将符号从赋值运算符更改为“显示”运算符。例如，以下类正是如此：

```
class DateInt {
public:
private:
DateInt(int i);
void operator++(int)
{
    value = value + 1;
}
if (cost == right.value)
    return true;
else
    return false;
}
```

虽然operator=函数重载了赋值运算符，但该函数并不执行赋值。重载运算符所做的全部就是显示right.value的内容。请考虑以下程序片段：

虽然语句a = b看起来像是一个赋值语句，但实际上它会导致b的value成员的内容显示在屏幕上：

运算符重载的另一个问题是，你不能更改运算符所接受的操作数的数量。+符号必须始终是二元运算符。同样，++和--必须始终是一元运算符。

最后一个问题是，虽然你可以重载大多数C++运算符，但不能重载所有运算符。表11-1显示了所有可以重载的C++运算符。

注意：表11-1中的一些运算符超出了本书的范围，未予介绍。

## 表11-1 可以重载的运算符

| + | - | * | / | % | ^ | & | | ~ | ! | , | = | < | > | <= | >= | == | != | && | || | ++ | -- | << | >> |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| += | -= | *= | /= | %= | ^= | &= | |= | <<= | >>= | | | | | | | | | | | | | |
| [] | () | -> | ->* | , | new | delete | | | | | | | | | | | | | | | | | | |

唯一不能重载的运算符是

- ?:
- ::
- .
- .*

## 运算符重载的方法

你可以采用两种方法来重载运算符：

1. 将重载运算符设为类的成员函数。这允许运算符函数访问类的私有成员。它还允许函数使用隐式this指针参数来访问调用对象。

2. 将重载成员函数设为单独的独立函数。以这种方式重载时，运算符函数必须被声明为类的友元，才能访问类的私有成员。

有些运算符，例如流输入和输出运算符>>和<<，必须作为独立函数来重载。其他运算符可以作为成员函数或独立函数来重载。请考虑以下类

```
class length
{
private:
    int len_inches;
public:
    length(int feet, int inches)
    {
        setlength(feet, inches);
    }
    length(int inches) // len_inches = inches;
    {
        len_inches = inches;
    }
    int getfeet() // return len_inches / 12 ;
    {
        return(len_inches / 12);
    }
    int getinches() // return len_inches % 12 ;
    {
        return(len_inches % 12);
    }
    len_inches = 12 * feet + inches;
}
```

该类旨在表示长度测量值。该类在内部以英寸表示项目的长度，但允许其客户端通过setFeetInches()函数以英尺和英寸指定测量值。该类还提供成员函数getFeet()和getInches()，以允许分别查看测量值的英尺和英寸部分。

## 重载算术和关系运算符

该类的客户端必须能够添加和减去测量值。此外，他们应该能够比较两个测量值，以查看它们是否相等，或者其中一个是否小于或大于另一个。我们将通过作为独立函数重载运算符+、-、<和==来提供所有这些功能。我们首先向Length类添加以下声明：

```
friend Length operator+(Length a, Length b);
friend Length operator-(Length a, Length b);
friend bool operator==(Length a, Length b);
friend bool operator<(Length a, Length b);
```

要了解如何得出这些声明，请考虑两个Length对象的加法。加法需要将两个Length对象a和b作为参数，并生成一个第三个Length对象，即a和b的和。同样，小于运算符需要将两个Length对象作为参数并返回一个布尔值。

要了解如何编写实现这些函数的代码，请再次考虑加法运算符。给定两个输入参数a和b，它需要返回一个Length对象，其len_inches成员是a和b的len_inches成员之和。可以通过编写以下代码来实现：

```
Length operator+(Length a, Length b)
{
    Length result(a.len_inches + b.len_inches);
    return result;
}
```

或更简洁地：

```
Length operator+(Length a, Length b)
{
    return Length(a.len_inches + b.len_inches);
}
```

我们可以以类似的方式推导出运算符函数-、<和==的定义。以下是一个完整程序，展示了类及其重载运算符，以说明它们的用法。

### Length.h的内容

```
#ifndef __LENGTH_H
#define __LENGTH_H
#include <iostream>
using namespace std;
class Length
{
private:
    int len_inches;
public:
    Length(int feet, int inches)
    {
        setlength(feet, inches);
    }
    Length(int inches) : len_inches(inches) {}
    Length() : len_inches(0) {}
    int getinches() { return len_inches; }
    void setlength(int feet, int inches)
    {
        len_inches = 12 * feet + inches;
    }
    friend Length operator+(Length a, Length b);
    friend Length operator-(Length a, Length b);
    friend bool operator<(Length a, Length b);
    friend bool operator==(Length a, Length b);
};
#endif
```

