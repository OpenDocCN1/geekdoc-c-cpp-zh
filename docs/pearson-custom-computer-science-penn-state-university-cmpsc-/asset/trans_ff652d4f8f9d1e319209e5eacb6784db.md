

## 函数

```cpp
void changeMe(int myValue)
{
   // Change the value of myValue to 0.
   myValue = 0;

   // Display the value in myValue.
   cout << "Now the value is " << myValue << endl;
}
```

## 程序输出

数字是 12
现在的值是 0
现在回到 main 函数中，number 的值是 12

尽管在 changeMe 函数中更改了参数变量 myValue，但实参 number 未被修改。myValue 变量仅包含 number 变量的副本。

changeMe 函数无法访问原始实参。当仅将实参的副本传递给函数时，这被称为按值传递。这是因为函数接收的是实参值的副本，无法访问原始实参。

图 8 说明参数变量在内存中的存储位置与原始实参的存储位置是分开的。

![](img/ea048bc65e8ee21d98a0fbb890f80641_322_0.png)

> 注意：本章稍后您将学习如何让函数访问其原始实参。

## 关注软件工程：在菜单驱动程序中使用函数

概念：函数非常适合用于菜单驱动程序。当用户从菜单中选择一个项目时，程序可以调用相应的函数。

考虑一个计算健身俱乐部会员费的菜单驱动程序。程序 10 显示了将此程序重新设计为模块化程序的过程。模块化程序被分解为执行特定任务的函数。

## 程序 10

```cpp
// This is a menu-driven program that makes a function call
// for each selection the user makes.
#include <iostream>
#include <iomanip>
using namespace std;

// Function prototypes
void showMenu();
void showFees(double, int);

int main()
{
   int choice;       // To hold a menu choice
   int months;       // To hold a number of months

   // Constants for the menu choices
   const int ADULT_CHOICE = 1,
             CHILD_CHOICE = 2,
             SENIOR_CHOICE = 3,
             QUIT_CHOICE = 4;

   // Constants for membership rates
   const double ADULT = 40.0,
                CHILD = 20.0,
                SENIOR = 30.0;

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
         cout << "Please enter a valid menu choice: ";
         cin >> choice;
      }
      // If the user does not want to quit, proceed.
      if (choice != QUIT_CHOICE)
      {
          // Get the number of months.
          cout << "For how many months? ";
          cin >> months;

          // Display the membership fees.
          switch (choice)
          {
              case ADULT_CHOICE:
                  showFees(ADULT, months);
                  break;
              case CHILD_CHOICE:
                  showFees(CHILD, months);
                  break;
              case SENIOR_CHOICE:
                  showFees(SENIOR, months);
          }
      } while (choice != QUIT_CHOICE);
      return 0;
}
//**********************************************************************
// Definition of function showMenu which displays the menu. *
//**********************************************************************
void showMenu()
{
    cout << "\n\t\tHealth Club Membership Menu\n\n"
         << "1. Standard Adult Membership\n"
         << "2. Child Membership\n"
         << "3. Senior Citizen Membership\n"
         << "4. Quit the Program\n\n"
         << "Enter your choice: ";
}
//**********************************************************************
// Definition of function showFees. The memberRate parameter holds *
// the monthly membership rate and the months parameter holds the *
// number of months. The function displays the total charges. *
//**********************************************************************
void showFees(double memberRate, int months)
{
    cout << "The total charges are $"
         << (memberRate * months) << endl;
}
```

## 程序 10（续）

## 程序输出（示例输入以粗体显示）

```
Health Club Membership Menu
1. Standard Adult Membership
2. Child Membership
3. Senior Citizen Membership
4. Quit the Program

Enter your choice: 1 [Enter]
For how many months? 12 [Enter]
The total charges are $480.00

Health Club Membership Menu
1. Standard Adult Membership
2. Child Membership
3. Senior Citizen Membership
4. Quit the Program

Enter your choice: 4 [Enter]
```

让我们仔细看看这个程序。首先注意第 71 到 79 行中的 showMenu 函数。此函数显示菜单，并从第 33 行的 main 函数中调用。

showFees 函数出现在第 87 到 91 行。其目的是显示持续指定月数的会员的总费用。该函数接受两个实参：每月会员费（double 类型）和会员月数（int 类型）。函数使用这些值来计算并显示总费用。例如，如果我们希望函数显示持续六个月的成人会员费用，我们将把 ADULT 常量作为第一个实参传递，并将 6 作为第二个实参。

showFees 函数从 main 函数中的 switch 语句的三个不同位置被调用。第一个位置是第 54 行。当用户从菜单中选择项目 1（标准成人会员）时，将执行此语句。showFees 函数以 ADULT 常量和 months 变量作为实参被调用。第二个位置是第 57 行。当用户从菜单中选择项目 2（儿童会员）时，将执行此语句。showFees 函数在此行以 CHILD 常量和 months 变量作为实参被调用。第三个位置是第 60 行。当用户从菜单中选择项目 3（老年公民会员）时，将执行此语句。showFees 函数以 SENIOR 常量和 months 变量作为实参被调用。每次调用 showFees 函数时，它都会显示指定会员类型在指定月数内的总会员费。

## 检查点

5 指出以下哪项是函数原型、函数头和函数调用：

```
void showNum(double num)
void showNum(double);
showNum(45.67);
```

6 编写一个名为 timesTen 的函数。该函数应有一个名为 number 的整型参数。当调用 timesTen 时，它应显示 number 乘以十的乘积。（注意：只编写函数。不要编写完整程序。）

7 为您在第 6 题中编写的 timesTen 函数编写一个函数原型。

8 以下程序的输出是什么？

```
#include <iostream>
using namespace std;
void showDouble(int); // Function prototype
int main()
{
   int num;
   for (num = 0; num < 10; num++)
      showDouble(num);
   return 0;
}
// Definition of function showDouble.
void showDouble(int value)
{
   cout << value << "\t" << (value * 2) << endl;
}
```

9 以下程序的输出是什么？

```
#include <iostream>
using namespace std;
void func(double, int); // Function prototype
int main()
{
   int x = 0;
   double y = 1.5;
   cout << x << " " << y << endl;
   func(y, x);
   cout << x << " " << y << endl;
   return 0;
}
```

## 函数

```cpp
void func1(double a, int b)
{
    cout << a << " " << b << endl;
    a = 0.0;
    b = 10;
    cout << a << " " << b << endl;
}
```

10 以下程序骨架询问您工作的小时数和每小时工资率。然后它计算并显示您的工资。您要编写的函数 showDollars 格式化工资的输出。

```
#include <iostream>
using namespace std;

void showDollars(double); // Function prototype

int main()
{
    double payRate, hoursWorked, wages;

    cout << "How many hours have you worked? ";
    cin >> hoursWorked;
    cout << "What is your hourly pay rate? ";
    cin >> payRate;
    wages = hoursWorked * payRate;
    showDollars(wages);
    return 0;
}
```

// 您必须在此处编写函数 showDollars 的定义
// 它应接受一个 double 类型的参数
// 函数应显示消息 "Your wages are $"
// 后跟参数的值。它应以固定
// 记数法显示小数点后 2 位精度，
// 并且小数点应始终显示。

## 7 return 语句

概念：return 语句会导致函数立即结束。

当 void 函数中的最后一条语句执行完毕时，函数终止，程序返回到函数调用之后的语句。但是，可以在最后一条语句执行之前强制函数返回。当遇到 return 语句时，函数立即终止，程序控制权返回到调用函数的语句。程序 11 演示了这一点。函数 divide 显示 arg1 除以 arg2 的商。如果 arg2 设置为零，则函数返回。

