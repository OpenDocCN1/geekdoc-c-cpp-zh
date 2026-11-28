

## 程序 6-14（续）

```cpp
19 int choice,
20 months; // Number of months being paid
21
22 // Set numeric output formatting
23 cout << fixed << showpoint << setprecision(2);
24
25 do
26 { displayMenu();
27 choice = getChoice(); // Assign choice the value returned
28 // by the getChoice function
29 if (choice != 4) // If user does not want to quit, proceed
30 {
31 cout << "For how many months? ";
32 cin >> months;
33
34 switch (choice)
35 {
36 case 1: showFees("Adult", ADULT_RATE, months);
37 break;
38 case 2: showFees("Child", CHILD_RATE, months);
39 break;
40 case 3: showFees("Senior", SENIOR_RATE, months);
41 }
42 }
43 } while (choice != 4);
44 return 0;
45 }
46
47 /**************************************** displayMenu *****************
48 * This function clears the screen and then *
49 * displays the menu choices. *
50 ****************************************************************/
51
52 void displayMenu()
53 {
54 system("cls"); // Clear the screen.
55 cout << "\n Health Club Membership Menu\n\n";
56 cout << "1. Standard Adult Membership\n";
57 cout << "2. Child Membership\n";
58 cout << "3. Senior Citizen Membership\n";
59 cout << "4. Quit the Program\n\n";
60 }
61
62 /**************************************** getChoice
63 * This function inputs, validates, and returns *
64 * the user's menu choice. *
65 ****************************************************************/
66
int getChoice()
{
   int choice;
   cin >> choice;
   while (choice < 1 || choice > 4)
   {
      cout << "The only valid choices are 1-4. Please re-enter. ";
      cin >> choice;
   }
   return choice;
}
/********************************************************************
*                     showFees                                     *
* This function uses the membership type, monthly rate, and        *
* number of months passed to it as arguments to compute and        *
* display a member's total charges. It then holds the screen       *
* until the user presses the ENTER key. It is necessary            *
* because after returning from this function the displayMenu       *
* function will be called, and it will clear the screen.           *
********************************************************************/
void showFees(string memberType, double rate, int months)
{
   cout << endl
      << "Membership Type : " << memberType << " "
      << "Number of months: " << months << endl
      << "Total charges : $" << rate * months << endl;
   // Hold the screen until the user presses the ENTER key.
   cout << "\nPress the Enter key to return to the menu. ";
   cin.get(); // Clear the previous \n out of the input buffer
   cin.get(); // Wait for the user to press ENTER
}
```

### 程序输出，示例输入以粗体显示

```
Health Club Membership Menu
1. Standard Adult Membership
2. Child Membership
3. Senior Citizen Membership
4. Quit the Program

1[Enter]
How many months? 3[Enter]

Membership Type : Adult   Number of months: 3
Total charges : $360.00

Press the Enter key to return to the menu.
```

注意，程序 6-14 中的每个函数或模块都是为执行特定任务而设计的。

- displayMenu，顾名思义，显示选择菜单。
- getChoice 获取用户的菜单选择，并在将其返回给 main 函数之前对其进行验证。然后 main 函数可以使用该值，确信它是有效的，而无需自行验证。
- showFees 计算并显示会员信息和费用。

特别是，请注意 showFees 函数的通用性，它在 switch 语句中的三个不同位置被调用。它接收三个参数：一个保存会员类型的 string、一个保存该会员类型月费的 double，以及一个保存账单月份数的 int。如果没有这些参数，我们需要一整套函数：一个用于计算成人会员费，另一个用于计算儿童会员费，第三个用于计算老年人会员费。然而，由于我们可以更改作为参数传递给函数的信息，因此我们能够创建一个适用于所有三种情况的单一通用函数。

## 清除屏幕

有时在程序中，您希望清除屏幕并将光标移回顶部。在编写菜单驱动程序时，这尤其有用。在用户做出菜单选择并执行执行该选择的函数后，在重新显示菜单之前能够清除屏幕将非常好。这可以通过在程序中插入一个命令来实现，该命令要求操作系统为您清除屏幕。以下是适用于基于 Unix 的操作系统（例如 Linux 和 Mac OS）的命令：

```
system("clear");
```

以下是适用于 Windows 操作系统的命令。您可能已经注意到，它出现在程序 6-14 的第 54 行，就在菜单显示之前。

```
system("cls");
```

这会在用户选择新报告显示之前从屏幕上删除之前的报告。但是，在报告显示后不要过快清除屏幕很重要，否则在用户有机会查看之前它就会消失。请查看程序 6-14 的第 95 至 98 行。这些行会保留报告屏幕，直到用户按下 [Enter] 键以表明已准备好返回菜单并开始新的操作。

## 6.10 局部变量和全局变量

**概念：** 局部变量在函数内部定义，在函数外部不可访问。全局变量在所有函数外部定义，可被其作用域内的所有函数访问。

### 局部变量

在函数内部定义的变量是该函数的局部变量。它们对其他函数中的语句是隐藏的，其他函数通常无法访问它们。程序 6-15 显示，由于函数中定义的变量是隐藏的，其他函数可能拥有名称相同的独立、不同的变量。

### 程序 6-15

```cpp
// This program shows that variables defined in a function
// are hidden from other functions.
#include <iostream>
using namespace std;

void anotherFunction(); // Function prototype

int main()
{
   int num = 1; // Local variable

   cout << "In main, num is " << num << endl;
   anotherFunction();
   cout << "Back in main, num is still " << num << endl;
   return 0;
}

/*************************************************************
 * anotherFunction                                         *
 * This function displays the value of its local variable num. *
 *************************************************************/
void anotherFunction()
{
   int num = 20; // Local variable

   cout << "In anotherFunction, num is " << num << endl;
}
```

### 程序输出

```
In main, num is 1
In anotherFunction, num is 20
Back in main, num is still 1
```

尽管有两个名为 num 的变量，但程序一次只能“看到”其中一个，因为它们位于不同的函数中。当程序在 main 中执行时，main 中定义的 num 变量是可见的。然而，当调用 anotherFunction 时，只有其内部定义的变量才可见，因此 main 中的 num 变量被隐藏。图 6-13 说明了两个函数的封闭性。方框表示变量的作用域。

### 图 6-13

![](img/9245f44394d422ccff065269d9e9978e_382_0.png)

### 局部变量的生存期

局部变量仅在定义它的函数执行期间存在。这称为局部变量的 *生存期*。当函数开始时，其参数变量和定义的任何局部变量都会在内存中创建，当函数结束时，它们会被销毁。这意味着存储在函数参数或局部变量中的任何值在函数调用之间都会丢失。

### 使用参数值初始化局部变量

可以使用参数变量来初始化局部变量。有时这可以简化函数中的代码。以下是我们之前研究过的 sum 函数的修改版本。在此版本中，函数的参数用于初始化局部变量 result。

```
int sum(int num1, int num2)
{
   int result = num1 + num2;
   return result;
}
```

### 全局变量

全局变量是程序中（包括 main 在内）在所有函数外部定义的任何变量。全局变量的作用域是从变量定义到整个程序结束的部分。这意味着，在定义全局变量之后定义的所有函数都可以访问全局变量。程序 6-16 显示了两个函数，main 和 anotherFunction，它们访问同一个全局变量 num。

### 程序 6-16

```cpp
1 // This program shows that a global variable is visible to all functions
2 // that appear in a program after the variable's definition.
3 #include <iostream>
4 using namespace std;
5
6 void anotherFunction(); // Function prototype
7 int num = 2; // Global variable
8
9 int main()
10 {
11    cout << "In main, num is " << num << endl;
12    anotherFunction();
13    cout << "Back in main, num is " << num << endl;
14    return 0;
15 }
16
17 ************************************************************************
18 * anotherFunction *
19 * This function changes the value of the global variable num. *
20 ************************************************************************
```

（程序继续）

