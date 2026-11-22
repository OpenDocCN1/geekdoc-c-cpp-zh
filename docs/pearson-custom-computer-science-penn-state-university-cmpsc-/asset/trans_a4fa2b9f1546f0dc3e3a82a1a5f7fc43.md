

## 程序 23

```cpp
// This program shows that a static local variable is only
// initialized once.
#include <iostream>
using namespace std;

void showStatic(); // Function prototype

int main()
{
   // Call the showStatic function five times.
   for (int count = 0; count < 5; count++)
      showStatic();
   return 0;
}

//**************************************************************
// Definition of function showStatic. *
// statNum is a static local variable. Its value is displayed *
// and then incremented just before the function returns. *
//**************************************************************
void showStatic()
{
   static int statNum = 5;

   cout << "statNum is " << statNum << endl;
   statNum++;
}
```

## 程序输出

```
statNum is 5
statNum is 6
statNum is 7
statNum is 8
statNum is 9
```

尽管第 24 行定义 statNum 的语句将其初始化为 5，但初始化并不会在每次调用函数时发生。如果这样，变量就无法在函数调用之间保留其值。

## 检查点

- 16 静态局部变量和全局变量有什么区别？

- 17 以下程序的输出是什么？

```cpp
#include <iostream>
using namespace std;
void myFunc(); // Function prototype
int main()
{
   int var = 100;
   cout << var << endl;
   myFunc();
   cout << var << endl;
   return 0;
}
// Definition of function myFunc
void myFunc()
{
    int var = 50;
    cout << var << endl;
}
```

- 18 以下程序的输出是什么？

```cpp
#include <iostream>
using namespace std;
void showVar(); // Function prototype
int main()
{
    for (int count = 0; count < 10; count++)
        showVar();
    return 0;
}
// Definition of function showVar
void showVar()
{
    static int var = 10;
    cout << var << endl;
    var++;
}
```

## 12 默认参数

**概念：** 如果在函数调用中未提供实参，默认参数会自动传递给形参。

可以为函数参数分配 *默认参数*。当函数调用中省略实际参数时，默认参数会传递给该形参。默认参数通常列在函数原型中。以下是一个示例：

```cpp
void showArea(double = 20.0, double = 10.0);
```

默认参数是带有 = 运算符的字面值或常量，出现在函数原型列出的数据类型之后。由于函数原型中参数名称是可选的，上述原型也可以声明为

```cpp
void showArea(double length = 20.0, double width = 10.0);
```

在两个示例原型中，函数 showArea 有两个 double 形参。第一个被赋予默认参数 20.0，第二个被赋予默认参数 10.0。以下是该函数的定义：

```cpp
void showArea(double length, double width)
{
   double area = length * width;
   cout << "The area is " << area << endl;
}
```

length 的默认参数是 20.0，width 的默认参数是 10.0。由于两个形参都有默认参数，因此在函数调用中可以省略它们，如下所示：

```cpp
showArea();
```

在此函数调用中，两个默认参数都将传递给形参。形参 length 将取值 20.0，width 将取值 10.0。该函数的输出为

The area is 200

仅当实际参数从函数调用中省略时，才会使用默认参数。在以下调用中，指定了第一个参数，但省略了第二个：

```cpp
showArea(12.0);
```

值 12.0 将传递给 length，而默认值 10.0 将传递给 width。该函数的输出为

The area is 120

当然，所有默认参数都可以被覆盖。在以下函数调用中，为两个形参都提供了实参：

```cpp
showArea(12.0, 5.5);
```

上述函数调用的输出为

The area is 66

![](img/ea048bc65e8ee21d98a0fbb890f80641_351_0.png)

> **注意：** 如果函数没有原型，默认参数可以在函数头中指定。showArea 函数可以定义如下：
> 
> ```cpp
> void showArea(double length = 20.0, double width = 10.0)
> {
>    double area = length * width;
>    cout << "The area is " << area << endl;
> }
> ```

![](img/ea048bc65e8ee21d98a0fbb890f80641_351_1.png)

> **警告！** 函数的默认参数应在函数名最早出现的位置进行赋值。这通常是函数原型。

程序 24 使用一个在屏幕上显示星号的函数。将实参传递给该函数，指定要显示的星号列数和行数。提供了默认参数，用于显示一行 10 个星号。

## 程序 24

```cpp
// This program demonstrates default function arguments.
#include <iostream>
using namespace std;

// Function prototype with default arguments
void displayStars(int = 10, int = 1);

int main()
{
    displayStars();     // Use default values for cols and rows.
    cout << endl;
    displayStars(5);    // Use default value for rows.
    cout << endl;
    displayStars(7, 3); // Use 7 for cols and 3 for rows.
    return 0;
}

//////////////////////////////////////////////////////////////
// Definition of function displayStars.                   *
// The default argument for cols is 10 and for rows is 1. *
// This function displays a square made of asterisks.     *
//////////////////////////////////////////////////////////////

void displayStars(int cols, int rows)
{
    // Nested loop. The outer loop controls the rows
    // and the inner loop controls the columns.
    for (int down = 0; down < rows; down++)
    {
        for (int across = 0; across < cols; across++)
            cout << "*";
        cout << endl;
    }
}
```

## 程序输出

```
**********
********
******
******
******
******
```

尽管 C++ 的默认参数非常方便，但在使用上并不完全灵活。当函数调用中省略一个参数时，其后的所有参数也必须省略。在程序 24 的 displayStars 函数中，不可能在省略 rows 参数的同时省略 cols 参数。例如，以下函数调用是非法的：

```cpp
displayStars( , 3); // illegal function call.
```

## 函数

函数可以带有一些有默认参数的形参和一些没有默认参数的形参。例如，在以下函数中（用于显示员工的总工资），只有最后一个形参有默认参数：

```cpp
// Function prototype
void calcPay(int empNum, double payRate, double hours = 40.0);

// Definition of function calcPay
void calcPay(int empNum, double payRate, double hours)
{
    double wages;

    wages = payRate * hours;
    cout << fixed << showpoint << setprecision(2);
    cout << "Gross pay for employee number ";
    cout << empNum << " is " << wages << endl;
}
```

调用此函数时，必须始终为前两个形参（empNum 和 payRate）指定实参，因为它们没有默认参数。以下是有效调用的示例：

```cpp
calcPay(769, 15.75);    // Use default arg for 40 hours
calcPay(142, 12.00, 20); // Specify number of hours
```

当函数使用既有默认参数又没有默认参数的形参混合时，带有默认参数的形参必须定义在最后。在 calcPay 函数中，hours 不能定义在其他任何形参之前。以下原型是非法的：

```cpp
// Illegal prototype
void calcPay(int empNum, double hours = 40.0, double payRate);

// Illegal prototype
void calcPay(double hours = 40.0, int empNum, double payRate);
```

以下是关于默认参数的重要要点总结：

- 默认参数的值必须是字面值或命名常量。
- 当函数调用中省略一个参数（因为它有默认值）时，其后的所有参数也必须省略。
- 当函数既有带默认参数的形参又有不带默认参数的形参时，带默认参数的形参必须声明在最后。

## 13 将引用变量用作参数

- **概念：** 当用作参数时，引用变量允许函数访问参数的原始实参。对参数的更改也会应用到实参。

此前您了解到，实参通常按值传递给函数，函数无法更改实参的来源。C++ 提供了一种特殊的变量类型

