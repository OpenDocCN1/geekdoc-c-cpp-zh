

```
newString str3; //initialize str3 to the empty string
newString str4; //initialize str4 to the empty string

cout << "Line 1: " << str1 << " " << str2
    << " ****" << str3 << " ****" << endl; //Line 1

if (str1 <= str2) //compare str1 and str2; Line 2
    cout << "Line 3: " << str1 << " is less "
    << "than or equal to " << str2 << endl; //Line 3
else
    cout << "Line 5: " << str2 << " is less "
    << "than " << str1 << endl; //Line 5

cout << "Line 6: Enter a string with a length "
    << "of at least 7: "; //Line 6
cin >> str1; //input str1; //Line 7
cout << endl; //Line 8

cout << "Line 9: The new value of "
    << "str1 = " << str1 << endl; //Line 9

str4 = str3 = "Birth Day"; //Line 10

cout << "Line 11: str3 = " << str3
    << ", str4 = " << str4 << endl; //Line 11

str3 = str1; //Line 12
cout << "Line 13: The new value of str3 = "
    << str3 << endl; //Line 13

str1 = "Bright Sky"; //Line 14

str3[1] = str1[5]; //Line 15
cout << "Line 16: After replacing the second "
    << "character of str3 = " << str3 << endl; //Line 16

str3[2] = str2[0]; //Line 17
cout << "Line 18: After replacing the third "
    << "character of str3 = " << str3 << endl; //Line 18

str3[5] = 'g'; //Line 19
cout << "Line 20: After replacing the sixth "
    << "character of str3 = " << str3 << endl; //Line 20

return 0;
}
```

示例运行：在此示例运行中，用户输入处有阴影。
第1行：Sunny Warm ****。
第3行：Sunny 小于或等于 Warm

第6行：输入一个长度至少为 7 的字符串：123456789
第9行：str1 的新值 = 123456789
第11行：str3 = Birth Day, str4 = Birth Day
第13行：str3 的新值 = 123456789
第16行：将 str3 的第二个字符替换后 = 163456789
第18行：将 str3 的第三个字符替换后 = 16W456789
第20行：将 str3 的第六个字符替换后 = 16W45g789

前面的程序工作原理如下。第1行的语句输出 str1、str2 和 str3 的值。请注意，str3 的值将在 *** 和 ### 之间打印。因为 str3 为空，所以 *** 和 ### 之间不打印任何内容；参见示例运行中的第1行。第2行至第5行的语句比较 str1 和 str2 并输出结果。第7行的语句将一个长度至少为 7 的字符串输入到 str1 中，第9行的语句输出 str1 的新值。请注意，在语句中（参见第10行）：

```
str4 = str3 = "Birth Day";
```

由于赋值运算符的结合性是从右到左，首先执行语句 str3 = "Birth Day";，然后执行语句 str4 = str3;。第11行的语句输出 str3 和 str4 的值。第15、17 和 19 行的语句使用数组下标运算符 [] 单独操作 str3 的字符。其余语句的含义都很直观。

## 函数重载

上一节讨论了运算符重载。运算符重载为程序员提供了与内置类型的运算符相同的简洁表示法，用于用户定义的数据类型。与运算符一起使用的参数类型决定要采取的操作。与运算符重载类似，C++允许程序员重载函数名。第6章介绍了函数重载。为了便于后续讨论的参考，让我们回顾一下这个概念。

请回顾，一个类可以有多个构造函数，但类的所有构造函数都有相同的名称，即类的名称。这是函数重载的一个示例。请进一步回顾，函数重载是指拥有多个名称相同但参数列表不同的函数。参数列表决定哪个函数将执行。

为了使函数重载工作，我们必须给出每个函数的定义。下一节将教你如何使用单个代码段重载函数，并将为单独函数生成代码的工作留给编译器。

## 模板

模板是 C++ 的一个非常强大的特性。它们允许你为一组相关函数编写单个代码段，称为 **函数模板**，并为一组相关类编写单个代码段，称为 **类模板**。我们用于模板的语法是：

```
template <class Type>
declaration;
```

其中 Type 是数据类型的名称，可以是内置类型或用户定义类型，declaration 可以是函数声明或类声明。在 C++ 中，template 是保留字。标题中的 class 关键字指任何用户定义类型或内置类型。Type 被称为模板的形式参数。（注意，在第一行 template <class Type> 中，关键字 class 可以替换为关键字 typename。）

类似于变量作为函数的参数，类型（即数据类型）是模板的参数。

## 函数模板

在第6章中，当我们介绍函数重载时，函数 larger 被重载以查找两个整数、字符、浮点数或字符串中的较大值。要实现函数 larger，我们需要为每种数据类型编写四个函数定义：一个用于 int，一个用于 char，一个用于 double，一个用于 string。然而，每个函数的函数体都相似。C++ 通过提供函数模板，简化了这种情况下函数重载的过程。

函数模板的语法是：

```
template <class Type>
function definition;
```

其中 Type 被称为模板的形式参数。它用于指定函数参数的类型和函数的返回类型，并在函数内部声明变量。

下面的语句：

```
template <class Type>
Type larger(Type x, Type y)
{
    if (x >= y)
        return x;
    else
        return y;
}
```

定义了函数模板 larger，它返回两个项目中的较大值。在函数头中，形式参数 x 和 y 的类型是 Type，它将在调用函数时由实际参数的类型指定。下面的语句：

```
cout << larger(5, 6) << endl;
```

是对函数模板 larger 的调用。因为 5 和 6 是 int 类型，数据类型 int 将替换 Type，编译器生成相应的代码。

请注意，函数模板 larger 仅适用于已定义运算符 >= 的数据类型。

如果在函数模板定义中省略了函数体，那么函数模板，如常，就是原型。

下面的示例说明了函数模板的使用。

## 示例 13-9

下面的程序使用函数模板 larger 来确定两个项目中的较大值。

```
// Template larger
#include <iostream>
#include "myString.h"
using namespace std;
template <class Type>
Type larger(Type x, Type y);
int main()
{
    cout << "Line 1: Larger of 5 and 6 = "
         << larger(5, 6) << endl;       //Line 1
    cout << "Line 2: Larger of A and B = "
         << larger('A', 'B') << endl;   //Line 2
    cout << "Line 3: Larger of 5.6 and 3.2 = "
         << larger(5.6, 3.2) << endl;   //Line 3
    newString str1 = "Hello";          //Line 4
    newString str2 = "Happy";          //Line 5
    cout << "Line 6: Larger of " << str1 << " and "
         << str2 << " = " << larger(str1, str2)
         << endl;                      //Line 6
    return 0;
}
```

```
template <class Type>
Type larger(Type x, Type y)
{
    if (x >= y)
        return x;
    else
        return y;
}
```

## 示例运行：

第1行：5 和 6 中的较大值 = 6
第2行：A 和 B 中的较大值 = B
第3行：5.6 和 3.2 中的较大值 = 5.6
第6行：Hello 和 Happy 中的较大值 = Hello

## 类模板

与函数模板类似，类模板用于为一组相关类编写单个代码段。例如，在第10章中，我们将列表定义为 ADT；我们的列表元素类型是 int。如果列表元素类型从 int 更改为 char、double 或 string 等，我们需要为每种元素类型编写单独的类。在大多数情况下，列表上的操作以及实现这些操作的算法保持不变。使用类模板，我们可以创建一个泛型类 listType，编译器可以为特定实现生成相应的源代码。

我们用于类模板的语法是：

```
template <class Type>
class declaration
```

类模板被称为参数化类型，因为根据参数类型，会生成特定的类。

下面的语句将 listType 定义为类模板：

```
template <class elemType>
class listType
{
public:
bool isEmpty() const;
//Function to determine whether the list is empty.
//Postcondition: Returns true if the list is empty,
// otherwise it returns false.
//
bool isFull() const;
//Function to determine whether the list is full.
//Postcondition: Returns true if the list is full,
// otherwise it returns false.
//
bool search(const elemType& searchItem) const;
//Function to search the list for searchItem.
//Postcondition: Returns true if searchItem
// is found in the list, and
// false otherwise.
//
```

