

## 程序 6-7

```
// This program demonstrates a function with a parameter.
#include <iostream>
using namespace std;
// Function Prototype
void displayValue(int);
int main()
{
   cout << "I am passing several values to displayValue.\n";
   displayValue(5); // Call displayValue with argument 5
   displayValue(10); // Call displayValue with argument 10
   displayValue(2); // Call displayValue with argument 2
   displayValue(16); // Call displayValue with argument 16
   cout << "Now I am back in main.\n";
   return 0;
}
/****************************************************************
 * Definition of function displayValue. *
 * It uses an integer parameter whose value is displayed. *
 ****************************************************************/
void displayValue(int num)
{
   cout << "The value is " << num << endl;
}
```

## 程序输出

I am passing several values to displayValue.
The value is 5
The value is 10
The value is 2
The value is 16
Now I am back in main.

> 警告！当将变量作为参数传递时，只需在函数调用的括号内写上变量名。不要在函数调用中写入参数变量的数据类型。例如，以下函数调用会导致错误：
> displayValue(int x); // Error!
> 函数调用应显示为
> displayValue(x); // Correct

在程序 6-7 中每次调用函数时，num 都会采用不同的值。任何通常可以赋值给 num 的表达式都可以用作参数。例如，以下函数调用会将值 8 传递给 num：

```
displayValue(3 + 5);
```

如果传递的参数类型与形参的类型不同，则该参数会自动提升或降级。例如，以下函数调用中的参数会被截断，导致值 4 传递给 num：

```
displayValue(4.7);
```

通常，将多个参数传递给函数很有用。程序 6-8 显示了带有三个形参的函数定义。

## 程序 6-8

```
// This program demonstrates a function with three parameters.
#include <iostream>
using namespace std;
// Function Prototype
void showSum(int, int, int);

int main()
{
   int value1, value2, value3;

   // Get three integers.
   cout << "Enter three integers and I will display ";
   cout << "their sum: ";
   cin >> value1 >> value2 >> value3;

   // Call showSum passing three arguments.
   showSum(value1, value2, value3);
   return 0;
}

//****************************************************************
 // Definition of function showSum. *
 // It uses three integer parameters. Their sum is displayed. *
 //****************************************************************
void showSum(int num1, int num2, int num3)
{
   cout << (num1 + num2 + num3) << endl;
}
```

## 带有示例输入（以粗体显示）的程序输出

```
Enter three integers and I will display their sum 4 8 7 [Enter] 19
```

在 showSum 的函数头中，参数列表包含用逗号分隔的三个变量定义：

```
void showSum(int num1, int num2, int num3)
```

> 警告！参数列表中的每个参数变量在其名称之前必须列出数据类型。例如，如果 showSum 函数的参数列表定义如下所示的头，则会发生编译器错误：
> void showSum(int num1, num2, num3) // Error!

必须为所有三个参数变量列出数据类型，如下所示：

```
void showSum(int num1, int num2, int num3) // Correct
```

在第 18 行的函数调用中，变量 value1、value2 和 value3 被作为实参传递：

```
showSum(value1, value2, value3);
```

当调用带有多个参数的函数时，实参会按顺序传递给形参。图 6-7 对此进行了说明。

## 图 6-7

![](img/cb50af9c16179642c9b2f83307a76847_344_0.png)

以下函数调用会将 5 传递给 num1 形参，将 10 传递给 num2，并将 15 传递给 num3：

```
showSum(5, 10, 15);
```

然而，以下函数调用会将 15 传递给 num1 形参，将 5 传递给 num2，并将 10 传递给 num3：

```
showSum(15, 5, 10);
```

> 注意：函数原型必须列出每个参数的数据类型。

> 注意：与所有变量一样，形参具有作用域。形参的作用域仅限于使用它的函数体。

## 6.5 按值传递数据

**概念：** 当将实参传递给形参时，只传递实参值的副本。对形参的更改不会影响原始实参。

如本章所示，形参是在函数定义的括号内定义的特殊用途变量。它们与函数调用括号内列出的实参是分开且不同的。存储在形参变量中的值是实参的副本。通常，当函数内部更改形参的值时，它对原始实参没有影响。程序 6-9 演示了这一概念。

### 程序 6-9

```
1 // This program demonstrates that changes to a function parameter
2 // have no effect on the original argument.
3 #include <iostream>
4 using namespace std;
5
6 // Function Prototype
7 void changeMe(int);
8
9 int main()
10 {
11 int number = 12;
12
13 // Display the value in number.
14 cout << "number is " << number << endl;
15
16 // Call changeMe, passing the value in number
17 // as an argument.
18 changeMe(number);
19
20 // Display the value in number again.
21 cout << "Now back in main again, the value of ";
22 cout << "number is " << number << endl;
23 return 0;
24 }
25
26 //***************************************************************
27 // Definition of function changeMe. *
28 // This function changes the value of the parameter myValue. *
29 //***************************************************************
void changeMe(int myValue)
{
   // Change the value of myValue to 0.
   myValue = 0;

   // Display the value in myValue.
   cout << " Now the value is " << myValue << endl;
}
```

## 程序输出

number is 12
Now the value is 0
Now back in main again, the value of number is 12

尽管在 changeMe 函数中更改了形参变量 myValue，但实参 number 未被修改。myValue 变量仅包含 number 变量的副本。

changeMe 函数无法访问原始实参。当仅将实参的副本传递给函数时，这被称为按值传递。这是因为函数接收实参值的副本，无法访问原始实参。

图 6-8 说明形参变量在内存中的存储位置与原始实参的存储位置是分开的。

## 图 6-8

![](img/cb50af9c16179642c9b2f83307a76847_346_0.png)

> 注意：本章稍后您将学习如何让函数访问其原始实参。

## 软件工程聚焦：在菜单驱动程序中使用函数

**概念：** 函数非常适合用于菜单驱动程序。当用户从菜单中选择一项时，程序可以调用相应的函数。

在第 4 章和第 5 章中，您看到了一个计算健身俱乐部会员费的菜单驱动程序。程序 6-10 显示了重新设计为模块化程序的程序。模块化程序被分解为执行特定任务的函数。

## 程序 6-10

```
// This is a menu-driven program that makes a function call
// for each selection the user makes.
//#include <iostream>
#include <iomanip>
using namespace std;

// Function prototypes
void showMenu();
void showFees(double, int);

int main()
{
   int choice; // To hold a menu choice
   int months; // To hold a number of months

   // Constants for the menu choices
   const int ADULT_CHOICE = 1,
             CHILD_CHOICE = 2,
             SENIOR_CHOICE = 3,
             QUIT_CHOICE = 4;

   // Constants for membership rates
   const double ADULT = 40.0,
                CHILD = 20.0,
                SENIOR = 30.0,

   // Set up numeric output formatting.
   cout << fixed << showpoint << setprecision(2);

   do
   {
      // Display the menu and get the user's choice.
      showMenu();
      cin >> choice;

      // Validate the menu selection.
      while (choice < ADULT_CHOICE || choice > QUIT_CHOICE)
      {

