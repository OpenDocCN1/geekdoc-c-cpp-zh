

## 检查点

myprogramminglab www.myprogramminglab.com

- 6.1 以下是函数定义还是函数调用？
- calcTotal();

- 6.2 以下是函数定义还是函数调用？
- void showResults()

- 6.3 如果用户输入 10，以下程序的输出将是什么？
```cpp
#include <iostream>
using namespace std;
void func1()
{
    cout << "Able was I\n";
}
void func2()
{
    cout << "I saw Elba\n";
}
int main()
{
    int input;
    cout << "Enter a number: ";
    cin >> input;
    if (input < 10)
    {
        func1();
        func2();
    }
    else
    {
        func2();
        func1();
    }
    return 0;
}
```

- 6.4 以下程序骨架用于确定一个人是否符合信用卡资格。要符合资格，该人在当前工作上必须工作至少两年，并且年收入至少为 17,000 美元。通过编写 qualify 和 noQualify 函数的定义来完成程序。qualify 函数应说明申请人符合该卡资格，且年利率为 12%。noQualify 函数应说明申请人不符合该卡资格，并给出一般性解释。
```cpp
#include <iostream>
using namespace std;
// You must write definitions for the two functions qualify
// and noQualify.
int main()
{
    double salary;
    int years;

    cout << "This program will determine if you qualify\n";
    cout << " for our credit card. \n";
    cout << "What is your annual salary? ";
    cin >> salary;
    cout << "How many years have you worked at your ";
    cout << "current job? ";
    cin >> years;
    if (salary >= 17000.0 && years >= 2)
        qualify();
    else
        noQualify();

    return 0;
}
```

## 6.3 函数原型

**概念：** 函数原型消除了将函数定义放在所有函数调用之前的需要。

在编译器遇到对特定函数的调用之前，它必须已经知道该函数的返回类型、它使用的参数数量以及每个参数的类型。（您将在下一节中学习如何使用参数。）

确保编译器拥有这些信息的一种方法是将函数定义放在对该函数的所有调用之前。这是在程序 6-1、6-2、6-3 和 6-4 中采用的方法。另一种方法是使用 _函数原型_ 声明函数。以下是程序 6-1 中 displayMessage 函数的原型：

```
void displayMessage();
```

原型与函数定义类似，只是末尾有一个分号。上述语句告诉编译器，函数 displayMessage 具有 void 返回类型（不返回值）且不使用参数。

**注意：** 函数原型也称为 _函数声明_。

**警告！** 您必须将函数定义或函数原型放在对函数的所有调用之前。否则程序将无法编译。

函数原型通常放在程序的顶部附近，以便编译器在任何函数调用之前遇到它们。程序 6-5 是程序 6-3 的修改版。函数 first 和 second 的定义已放在 main 之后，函数原型已放在 using namespace std 语句之后。

### 程序 6-5

```cpp
// This program has three functions: main, first, and second.
#include <iostream>
using namespace std;
// Function Prototypes
void first();
void second();
int main()
{
   cout << "I am starting in function main.\n";
   first(); // Call function first
   second(); // Call function second
   cout << "Back in function main again.\n";
   return 0;
}
//*********************************************************
// Definition of function first. *
// This function displays a message. *
//*********************************************************
void first()
{
   cout << "I am now inside the function first.\n";
}
//*********************************************************
// Definition of function second. *
// This function displays a message. *
//*********************************************************
void second()
{
   cout << "I am now inside the function second.\n";
}
```

### 程序输出

（该程序的输出与程序 6-3 的输出相同。）

当编译器读取程序 6-5 时，它会在第 12 行和第 13 行遇到对函数 first 和 second 的调用，此时尚未读取这些函数的定义。但是，由于函数原型，编译器已经知道 first 和 second 的返回类型和参数信息。

注意：虽然有些程序员将 main 放在程序的最后，但许多人更喜欢将其放在第一位，因为它是程序的起点。

## 6.4 向函数传递数据

**概念：** 当调用函数时，程序可以将值发送到函数中。

![](img/cb50af9c16179642c9b2f83307a76847_340_0.png)

发送到函数的值称为 _参数_。您已经熟悉如何在函数调用中使用参数。在以下语句中，函数 pow 正在被调用，并且两个参数 2.0 和 4.0 被传递给它：

```
result = pow(2.0, 4.0);
```

通过使用 _形参_，您可以设计以这种方式接受数据的自定义函数。形参是一种特殊变量，用于保存传递到函数中的值。以下是使用形参的函数定义：

```
void displayValue(int num)
{
    cout << "The value is " << num << endl;
}
```

请注意括号内的整数变量定义（ `int num` ）。变量 `num` 是一个形参。这使得函数 `displayValue` 能够接受整数值作为参数。程序 6-6 是使用此函数的完整程序。

> **注意：** 在本教材中，传递到函数的值称为参数，接收这些值的变量称为形参。这些术语有几种使用变体。有些人将参数称为 _实际参数_，将形参称为 _形式参数_。其他人使用 _实际参数_ 和 _形式参数_ 等术语。无论使用哪组术语，保持一致性都很重要。

### 程序 6-6

```cpp
1 // This program demonstrates a function with a parameter.
2 #include <iostream>
3 using namespace std;
4
5 // Function Prototype
6 void displayValue(int);
7
8 int main()
9 {
10     cout << "I am passing 5 to displayValue.\n";
11     displayValue(5); // Call displayValue with argument 5
12     cout << "Now I am back in main.\n";
13     return 0;
14 }
```

### 程序 6-6（续）

```cpp
16 //***************************************************************
17 // Definition of function displayValue. *
18 // It uses an integer parameter whose value is displayed. *
19 //***************************************************************
20
21 void displayValue(int num)
22 {
23 cout << "The value is " << num << endl;
24 }
```

### 程序输出

I am passing 5 to displayValue.
The value is 5
Now I am back in main.

首先，请注意第 6 行中 displayValue 的函数原型：

```
void displayValue(int);
```

不需要在括号内列出形参变量的名称。只需要其数据类型。上面显示的函数原型也可以选择写成：

```
void displayValue(int num);
```

但是，编译器会忽略函数原型中形参变量的名称。

在 main 中，displayValue 函数以括号内的参数 5 被调用。数字 5 被传递给 num，即 displayValue 的形参。这在图 6-6 中得到说明。

### 图 6-6

![](img/cb50af9c16179642c9b2f83307a76847_341_0.png)

函数调用括号内列出的任何参数都会被复制到函数的形参变量中。本质上，形参变量被初始化为其对应参数的值。程序 6-7 显示了多次调用 displayValue 函数，每次传递不同的参数。

