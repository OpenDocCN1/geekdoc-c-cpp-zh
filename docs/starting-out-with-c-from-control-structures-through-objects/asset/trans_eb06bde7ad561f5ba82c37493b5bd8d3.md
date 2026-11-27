

## 程序 6-25（续）

```
10 {
11 int value = 4;
12
13 cout << "In main, value is " << value << endl;
14 cout << "Now calling doubleNum..." << endl;
15 doubleNum(value);
16 cout << "Now back in main. value is " << value << endl;
17 return 0;
18 }
19
20 //******************************************************************
21 // Definition of doubleNum. *
22 // The parameter refVar is a reference variable. The value *
23 // in refVar is doubled. *
24 //******************************************************************
25
26 void doubleNum (int &refVar)
27 {
28 refVar *= 2;
29 }
```

## 程序输出

在 main 中，value 为 4
现在调用 doubleNum...
现在回到 main。value 为 8

程序 6-25 中的参数 refVar “指向”函数 main 中的变量 value。当程序使用引用变量时，它实际上是在操作它所引用（或指向）的变量。图 6-15 说明了这一点。

## 图 6-15

![](img/cb50af9c16179642c9b2f83307a76847_379_0.png)

回顾一下，函数参数通常按值传递，这意味着参数值的副本被传递给参数变量。当使用引用参数时，据说参数是按引用传递的。

程序 6-26 是程序 6-25 的修改版。已添加函数 getNum。该函数提示用户输入一个数字，该数字存储在 userNum 中。userNum 是 main 中变量 value 的引用。

## 程序 6-26

```
// This program uses reference variables as function parameters.
#include <iostream>
using namespace std;

// Function prototypes. Both functions use reference variables
// as parameters.
void doubleNum(int &);
void getNum(int &);

int main()
{
   int value;

   // Get a number and store it in value.
   getNum(value);

   // Double the number stored in value.
   doubleNum(value);

   // Display the resulting number.
   cout << "That value doubled is " << value << endl;
   return 0;
}

//***************************************************************
// Definition of getNum.
// The parameter userNum is a reference variable. The user is *
// asked to enter a number, which is stored in userNum.       *
//***************************************************************
void getNum(int &userNum)
{
   cout << "Enter a number: ";
   cin >> userNum;
}

//***************************************************************
// Definition of doubleNum.
// The parameter refVar is a reference variable. The value *
// in refVar is doubled.                                   *
//***************************************************************
void doubleNum(int &refVar)
{
   refVar *= 2;
}
```

**程序输出（示例输入以粗体显示）**
请输入一个数字：**12** [回车]
该值加倍后为 24

注意：只有变量可以按引用传递。如果尝试将非变量参数（如字面量、常量或表达式）传递给引用参数，将会出错。以 doubleNum 函数为例，以下语句将生成错误。

```
doubleNum(5); // Error
doubleNum(userNum + 10); // Error
```

如果函数使用多个引用变量作为参数，请务必在每个引用变量名前放置 & 符号。以下是使用四个引用变量参数的函数的原型和定义：

```
// Function prototype with four reference variables
// as parameters.
void addThree(int &, int &, int &, int &);
// Definition of addThree.
// All four parameters are reference variables.
void addThree(int &num1, int &num2, int &num3,
              int &num4)
{
    cout << "Enter three integer values: ";
    cin >> num1 >> num2 >> num3;
    sum = num1 + num2 + num3;
}
```

警告！不要滥用将引用变量作为函数参数。每当允许函数修改函数外部的变量时，您都在制造潜在的调试问题。只有在情况需要时，才应将引用变量用作参数。

## 检查点

myprogramminglab www.myprogramminglab.com

- 6.19 可以指定哪些类型的值作为默认参数？
- 6.20 为名为 compute 的函数编写原型和函数头。该函数应有三个参数：一个 int、一个 double 和一个 long（顺序不一定）。int 参数应有一个默认参数 5，long 参数应有一个默认参数 65536。double 参数不应有默认参数。
- 6.21 为名为 calculate 的函数编写原型和函数头。该函数应有三个参数：一个 int、一个 double 的引用和一个 long（顺序不一定）。只有 int 参数应有一个默认参数，即 47。
- 6.22 以下程序的输出是什么？

```
#include <iostream>
using namespace std;
void test(int = 2, int = 4, int = 6);

int main()
{
    test();
    test(6);
    test(3, 9);
    test(1, 5, 7);
    return 0;
}

void test (int first, int second, int third)
{
    first += 3;
    second += 6;
    third += 9;
    cout << first << " " << second << " " << third << endl;
}
```

- 6.23 以下程序提示用户输入两个数字。如果用户输入 12 和 14，程序的输出是什么？

```
#include <iostream>
using namespace std;
void func1(int &a, int &b);
void func2(int &a, int &b, int &c);
void func3(int, int, int);

int main()
{
    int x = 0, y = 0, z = 0;
    cout << x << " " << y << " " << z << endl;
    func1(x, y);
    cout << x << " " << y << " " << z << endl;
    func2(x, y, z);
    cout << x << " " << y << " " << z << endl;
    func3(x, y, z);
    cout << x << " " << y << " " << z << endl;
    return 0;
}

void func1(int &a, int &b)
{
    cout << "Enter two numbers: ";
    cin >> a >> b;
}

void func2(int &a, int &b, int &c)
{
    b++;
    c--;
    a = b + c;
}

void func3(int a, int b, int c)
{
    a = b - c;
}
```

## 6.14 函数重载

概念：只要参数列表不同，两个或多个函数可以具有相同的名称。

有时您会创建两个或多个执行相同操作的函数，但使用不同的参数集或不同数据类型的参数。例如，在程序 6-13 中有一个使用 double 参数的 square 函数。但是，假设您还想要一个专门用于整数的 square 函数，接受 int 作为其参数。这两个函数将做同样的事情：返回其参数的平方。唯一的区别在于操作中涉及的数据类型。如果您在同一个程序中使用这两个函数，可以为每个函数分配一个唯一的名称。例如，对 int 进行平方的函数可能命名为 squareInt，而对 double 进行平方的函数可能命名为 squareDouble。然而，C++ 允许您重载函数名。这意味着您可以为多个函数分配相同的名称，只要它们的参数列表不同。程序 6-27 使用了两个重载的 square 函数。

## 程序 6-27

```
// This program uses overloaded functions.
#include <iostream>
#include <iomanip>
using namespace std;

// Function prototypes
int square(int);
double square(double);

int main()
{
   int userInt;
   double userFloat;

   // Get an int and a double.
   cout << fixed << showpoint << setprecision(2);
   cout << "Enter an integer and a floating-point value: ";
   cin >> userInt >> userFloat;

   // Display their squares.
   cout << "Here are their squares: ";
   cout << square(userInt) << " " << square(userFloat);
   return 0;
}

/*************************************************************
 * Definition of overloaded function square.                 *
 * This function uses an int parameter, number. It returns   *
 * the square of number as an int.                           *
 *************************************************************/

int square(int number)
{
    return number * number;
}

//************************************************************
// Definition of overloaded function square. *
// This function uses a double parameter, number. It returns *
// the square of number as a double. *
//************************************************************

double square(double number)
{
    return number * number;
}
```

> **程序输出（示例输入以粗体显示）**
> 请输入一个整数和一个浮点数值：**12 4.2 [回车]**
> 它们的平方如下：144 和 17.64

以下是程序 6-27 中使用的 square 函数的函数头：

```
int square(int number)
double square(double number)
```

在 C++ 中，每个函数都有一个签名。*函数签名* 是函数的名称和函数参数的数据类型（按正确顺序）。程序 6-27 中的 square 函数将具有以下签名：

```
square(int)
square(double)
```

调用重载函数时，C++ 使用函数签名将其与同名的其他函数区分开来。在程序 6-27 中，当将 int 参数传递给 square 时，将调用具有 int 参数的函数版本。同样，当将 double 参数传递给 square 时，将调用具有 double 参数的版本。

请注意，函数的返回值不是签名的一部分。以下函数不能在同一个程序中使用，因为它们的参数列表相同。

```
int square(int number)
{
    return number * number
}

double square(int number) // Wrong! Parameter lists must differ
{
    return number * number
}
```

