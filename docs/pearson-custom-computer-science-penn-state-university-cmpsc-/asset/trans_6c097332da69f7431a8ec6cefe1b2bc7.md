

```cpp
using namespace std;

int main()
{
   char feedGrade;

   // Get the desired grade of feed.
   cout << "Our pet food is available in three grades:\n";
   cout << "A, B, and C. Which do you want pricing for? ";
   cin >> feedGrade;

   // Display the price.
   switch(feedGrade)
   {
      case 'a':
      case 'A': cout << "30 cents per pound.\n";
                break;
      case 'b':
      case 'B': cout << "20 cents per pound.\n";
                break;
      case 'c':
      case 'C': cout << "15 cents per pound.\n";
                break;
      default:  cout << "That is an invalid choice.\n";
   }

   return 0;
}
```

### 带示例输入的程序输出（输入以粗体显示）

我们的宠物食品有三个等级：
A、B 和 C。您想查询哪个的价格？b [Enter]
每磅 20 美分。

### 带示例输入的程序输出（输入以粗体显示）

我们的宠物食品有三个等级：
A、B 和 C。您想查询哪个的价格？B [Enter]
每磅 20 美分。

当用户输入 'a' 时，对应的 case 没有关联的语句，因此程序会“穿透”到下一个 case，该 case 对应 'A'。

```cpp
case 'a':
case 'A': cout << "30 cents per pound.\n";
          break;
```

同样的技术也用于 'b' 和 'c'。

### 在菜单系统中使用 switch

switch 语句是构建菜单系统的自然机制。回顾一下，程序 18 提供了一个菜单来选择用户希望购买的健身房套餐。该程序使用 if/else if 语句来确定用户选择了哪个套餐，并显示计算出的费用。程序 27 是该程序的修改版，使用 switch 语句代替 if/else if。

### 程序 27

```cpp
// This program uses a switch statement to determine
// the item selected from a menu.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   int choice;       // To hold a menu choice
   int months;       // To hold the number of months
   double charges;   // To hold the monthly charges

   // Constants for membership rates
   const double ADULT = 40.0,
                CHILD = 20.0,
                SENIOR = 30.0;

   // Constants for menu choices
   const int ADULT_CHOICE = 1,
             CHILD_CHOICE = 2,
             SENIOR_CHOICE = 3,
             QUIT_CHOICE = 4;

   // Display the menu and get a choice.
   cout << "\n\tHealth Club Membership Menu\n\n"
        << "1. Standard Adult Membership\n"
        << "2. Child Membership\n"
        << "3. Senior Citizen Membership\n"
        << "4. Quit the Program\n\n"
        << "Enter your choice: ";
   cin >> choice;

   // Set the numeric output formatting.
   cout << fixed << showpoint << setprecision(2);

   // Respond to the user's menu selection.
   switch (choice)
   {
      case ADULT_CHOICE:
         cout << "For how many months? ";
         cin >> months;
         charges = months * ADULT;
         cout << "The total charges are $ " << charges << endl;
         break;

      case CHILD_CHOICE:
         cout << "For how many months? ";
         cin >> months;
         charges = months * CHILD;
         cout << "The total charges are $ " << charges << endl;
         break;

      case SENIOR_CHOICE:
         cout << "For how many months? ";
         cin >> months;
         charges = months * SENIOR;
         cout << "The total charges are $"
              << charges << endl;
         break;

      case QUIT_CHOICE:
         cout << "Program ending.\n";
         break;

      default:
         cout << "The valid choices are 1 through 4. Run the\n"
              << "program again and select one of those.\n";
   }
}
```

### 带示例输入的程序输出（输入以粗体显示）

健身俱乐部会员菜单

1. 标准成人会员
2. 儿童会员
3. 老年公民会员
4. 退出程序

输入您的选择：2 [Enter]
多少个月？6 [Enter]
总费用为 $120.00

### 检查点

27 解释为什么无法将以下 if/else if 语句转换为 switch 语句。

```cpp
if (temp == 100)
   x = 0;
else if (population > 1000)
   x = 1;
else if (rate < .1)
   x = -1;
```

28 以下 switch 语句有什么问题？

```cpp
switch (temp)
{
   case temp < 0 : cout << "Temp is negative.\n";
                    break;
   case temp == 0: cout << "Temp is zero.\n";
                    break;
   case temp > 0 : cout << "Temp is positive.\n";
                    break;
}
```

29 以下程序将显示什么？

```cpp
#include <iostream>
using namespace std;
int main()
{
    int funny = 7, serious = 15;
    funny = serious * 2;
    switch (funny)
    {
        case 0 : cout << "That is funny.\n";
        break;
        case 30: cout << "That is serious.\n";
        break;
        case 32: cout << "That is seriously funny.\n";
        break;
        default: cout << funny << endl;
    }
    return 0;
}
```

30 通过编写一个 switch 语句来完成以下程序骨架，该语句在用户输入 1 时显示 “one”，输入 2 时显示 “two”，输入 3 时显示 “three”。如果输入的数字不是 1、2 或 3，程序应显示一条错误消息。

```cpp
#include <iostream>
using namespace std;
int main()
{
    int userNum;
    cout << "Enter one of the numbers 1, 2, or 3: ";
    cin >> userNum;
    //
    // Write the switch statement here.
    //
    return 0;
}
```

31 重写以下程序。使用 switch 语句代替 if/else if 语句。

```cpp
#include <iostream>
using namespace std;
int main()
{
    int selection;
    cout << "Which formula do you want to see?\n";
    cout << "1. Area of a circle\n";
    cout << "2. Area of a rectangle\n";
    cout << "3. Area of a cylinder\n";
    cin >> selection;
    if (selection == 1)
    cout << "*PI times radius squared\n";
else if (selection == 2)
    cout << "Length times width\n";
else if (selection == 3)
    cout << "PI times radius squared times height\n";
else if (selection == 4)
    cout << "Well okay then, good bye!\n";
else
    cout << "Not good with numbers, eh?\n";
return 0;
}
```

## 15 关于块和变量作用域的更多内容

概念：变量的作用域仅限于定义它的块。

C++ 允许你在程序中几乎任何位置创建变量。程序 28 是程序 17 的修改版，用于确定用户是否符合贷款资格。变量 income 和 years 的定义已移至程序中的后面位置。

### 程序 28

```cpp
// This program demonstrates late variable definition
#include <iostream>
using namespace std;

int main()
{
   // Constants for minimum income and years
   const double MIN_INCOME = 35000.0;
   const int MIN_YEARS = 5;

   // Get the annual income.
   cout << "What is your annual income? ";
   double income; // Variable definition
   cin >> income;

   // Get the number of years at the current job.
   cout << "How many years have you worked at "
        << "your current job? ";
   int years; // Variable definition
   cin >> years;

   // Determine the user's loan qualifications.
   if (income >= MIN_INCOME || years > MIN_YEARS)
      cout << "You qualify.\n";
   else
   {
      cout << "You must earn at least $"
           << MIN_INCOME << " or have been "
           << "employed more than " << MIN_YEARS
           << " years.\n";
   }
   return 0;
}
```

将函数的所有变量都定义在函数顶部是一种常见做法。有时，尤其是在较长的程序中，在程序使用变量的附近定义变量是个好主意。这使得变量的用途更加明显。

变量的作用域定义为可以使用该变量的程序部分。

在程序 28 中，income 变量的作用域是程序第 13 行到第 32 行的部分。years 变量的作用域是程序第 19 行到第 32 行的部分。

变量 income 和 years 定义在函数 main 的花括号内。在一组花括号内定义的变量具有局部作用域或块作用域。它们只能在从定义处到块的右花括号之间的程序部分中使用。

你可以在任何块内定义变量。例如，请看程序 29。这个贷款程序的版本将变量 years 定义在 if 语句的块内。years 的作用域是程序第 21 行到第 31 行的部分。

### 程序 29

```cpp
// This program demonstrates a variable defined in an inner block.
#include <iostream>
using namespace std;

int main()
{
   // Constants for minimum income and years
   const double MIN_INCOME = 35000.0;
   const int MIN_YEARS = 5;

   // Get the annual income.
   cout << "What is your annual income? ";
   double income; // Variable definition
   cin >> income;

   if (income >= MIN_INCOME)
   {
      // Get the number of years at the current job.
      cout << "How many years have you worked at "
           << "your current job? ";
      int years; // Variable definition
      cin >> years;

      if (years > MIN_YEARS)
         cout << "You qualify.\n";
      else
      {
         cout << "You must have been employed for\n"
              << "more than " << MIN_YEARS
              << " years to qualify.\n";
      }
   }
   else
```

