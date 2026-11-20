

## 编程示例：复数

形式为 a + ib 的数，其中 i² = -1，a 和 b 为实数，称为复数。我们称 a 为 a + ib 的实部，b 为虚部。复数也可以表示为有序对 (a, b)。复数的加法和乘法由以下规则定义：

(a + ib) + (c + id) = (a + c) + i(b + d)
(a + ib) * (c + id) = (ac - bd) + i(ad + bc)

使用有序对表示法，这些规则写作：

(a, b) + (c, d) = ((a + c), (b + d))
(a, b) * (c, d) = ((ac - bd), (ad + bc))

C++ 没有内置数据类型允许我们操作复数。在本示例中，我们将构造一个数据类型 complexType，可用于处理复数。我们将重载流插入运算符和流提取运算符，以便于输入和输出。我们还将重载运算符 + 和 * 以执行复数的加法和乘法。如果 x 和 y 是复数，我们可以计算诸如 x + y 和 x * y 之类的表达式。

```cpp
//Specification file complexType.h

#ifndef H_complexTypeNumber
#define H_complexTypeNumber

#include <iostream>
using namespace std;

class complexType
{
    //Overload the stream insertion and extraction operators
    friend ostream& operator<<(ostream&, const complexType&);
    friend istream& operator>>(istream&, complexType&);

public:
    void setComplex(const double& real, const double& imag);
    //Function to set the complex numbers according to
    //the parameters.
    //Postcondition: realPart = real; imaginaryPart = imag;

    void getComplex(double& real, double& imag) const;
    //Function to retrieve the complex number.
    //Postcondition: real = realPart; imag = imaginaryPart;

    complexType(double real = 0, double imag = 0);
    //Constructor
    //Initializes the complex number according to
    //the parameters.
    //Postcondition: realPart = real; imaginaryPart = imag;

    complexType operator+
    //Overload the operator +
    (const complexType& otherComplex) const;

    complexType operator*
    //Overload the operator *
    (const complexType& otherComplex) const;

    bool operator== (const complexType& otherComplex) const;
    //Overload the operator ==

private:
    double realPart; //variable to store the real part
    double imaginaryPart; //variable to store the
    //imaginary part
};
#endif
```

图 13-2 显示了类 complexType 的 UML 类图。

![](img/aa84ba351d82a9d82a66bc1df372151c_1004_0.png)

图 13-2 类 complexType 的 UML 类图

接下来，我们编写函数定义以实现类 complexType 的各种操作。

这些函数中的大多数定义都很简单。我们将只讨论重载流插入运算符 << 和流提取运算符 >> 的函数定义。

要以以下形式输出复数：

```
(a, b)
```

其中 a 是实部，b 是虚部，算法如下：

- a. 输出左括号，(。
- b. 输出实部。
- c. 输出逗号和一个空格。
- d. 输出虚部。
- e. 输出右括号，)。

因此，函数 operator<< 的定义如下：

```cpp
ostream& operator<<(ostream& osObject,
                    const complexType& complex)
{
    osObject << "(";       //Step a
    osObject << complex.realPart;  //Step b
    osObject << ", ";      //Step c
    osObject << complex.imaginaryPart; //Step d
    osObject << ")";       //Step e

    return osObject;       //return the ostream object
}
```

接下来，我们讨论重载流提取运算符 >> 的函数定义。

输入的形式如下：

```
(3, 5)
```

在此输入中，复数的实部为 3，虚部为 5。读取此复数的算法如下：

- a. 读取并丢弃左括号。
- b. 读取并存储实部。
- c. 读取并丢弃逗号。
- d. 读取并存储虚部。
- e. 读取并丢弃右括号。

按照这些步骤，函数 operator>> 的定义如下：

```cpp
istream& operator>>(istream& isObject, complexType& complex)
{
    char ch;

    isObject >> ch;        //Step a
    isObject >> complex.realPart;  //Step b
    isObject >> ch;        //Step c
    isObject >> complex.imaginaryPart; //Step d
    isObject >> ch; //Step e
    return isObject; //return the istream object
}
```

其他函数的定义如下：

```cpp
bool complexType::operator==
(const complexType& otherComplex) const
{
    return (realPart == otherComplex.realPart &&
            imaginaryPart == otherComplex.imaginaryPart);
}
```

```cpp
//Constructor
complexType::complexType(double real, double imag)
{
    realPart = real;
    imaginaryPart = imag;
}
```

```cpp
//Function to set the complex number after the object
//has been declared.
void complexType::setComplex(const double& real,
                             const double& imag)
{
    realPart = real;
    imaginaryPart = imag;
}
```

```cpp
void complexType::getComplex(double& real, double& imag) const
{
    real = realPart;
    imag = imaginaryPart;
}
```

```cpp
//overload the operator +
complexType complexType::operator+
(const complexType& otherComplex) const
{
    complexType temp;
    temp.realPart = realPart + otherComplex.realPart;
    temp.imaginaryPart = imaginaryPart + otherComplex.imaginaryPart;
    return temp;
}
```

```cpp
//overload the operator *
complexType complexType::operator*
(const complexType& otherComplex) const
{
    complexType temp;
    temp.realPart = (realPart * otherComplex.realPart) -
                    (imaginaryPart * otherComplex.imaginaryPart);
    temp.imaginaryPart = (realPart * otherComplex.imaginaryPart) +
                         (imaginaryPart * otherComplex.realPart);
    return temp;
}
```

以下程序说明了类 complexType 的用法：

```cpp
//**********************************************************************
// Author: D.S. Malik
//
// This program shows how to use the class complexType.
//**********************************************************************

#include <iostream>
#include "complexType.h"

using namespace std;

int main()
{
    complexType num1(23, 34); //Line 1
    complexType num2; //Line 2
    complexType num3; //Line 3

    cout << "Line 4: Num1 = " << num1 << endl; //Line 4
    cout << "Line 5: Num2 = " << num2 << endl; //Line 5

    cout << "Line 6: Enter the complex number "
         << "in the form (a, b): "; //Line 6
    cin >> num2; //Line 7
    cout << endl; //Line 8

    cout << "Line 9: New value of num2 = "
         << num2 << endl; //Line 9

    num3 = num1 + num2; //Line 10

    cout << "Line 11: Num3 = " << num3 << endl; //Line 11

    cout << "Line 12: " << num1 << " + " << num2
         << " = " << num1 + num2 << endl; //Line 12

    cout << "Line 13: " << num1 << " * " << num2
         << " = " << num1 * num2 << endl; //Line 13

    return 0;
}
```

### 示例运行

在此示例运行中，用户输入处于阴影状态。
第 4 行：Num1 = (23, 34)
第 5 行：Num2 = (0, 0)
第 6 行：Enter the complex number in the form (a, b) (3, 4)
第 9 行：New value of num2 = (3, 4)
第 11 行：Num3 = (26, 38)
第 12 行：(23, 34) + (3, 4) = (26, 38)
第 13 行：(23, 34) * (3, 4) = (-67, 194)
你可以扩展此数据类型以对复数执行减法和除法。

接下来，我们将定义一个名为 newString 的类，并重载赋值运算符和关系运算符。也就是说，当我们声明 newString 类型的变量时，我们将能够使用赋值运算符将一个字符串复制到另一个字符串，并使用关系运算符比较两个字符串。

然而，在讨论类 newString 之前，我们将考察运算符 [] 的重载。回顾，我们已使用运算符 [] 来访问数组的组件。要访问 newString 类型字符串中的单个字符，我们必须为类 newString 重载运算符 []。

## 重载数组索引（下标）运算符（[]）

回顾，为类重载运算符 [] 的函数必须是类的成员。此外，因为数组可以声明为常量或非常量，我们需要重载运算符 [] 以处理这两种情况。

将运算符函数 operator[] 声明为类成员以用于非常量数组的语法是：

```
Type& operator[](int index);
```

将运算符函数 operator[] 声明为类成员以用于常量数组的语法是：

```
const Type& operator[](int index) const;
```

其中 Type 是数组元素的数据类型。

假设 classTest 是一个具有数组成员变量的类。classTest 重载运算符 [] 的定义是：

```
class classTest
{
public:
Type& operator[](int index);
};
```

