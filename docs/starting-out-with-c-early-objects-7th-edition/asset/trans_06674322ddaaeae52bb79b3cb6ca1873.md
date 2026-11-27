

注意：默认部分（或如果没有默认部分的最后一个case部分）不需要break语句。一些程序员仍然喜欢在那里放置一个，以保持一致性。

程序 4-24 是对程序 4-23 的修改，演示了如果省略break语句会发生什么。

## 程序 4-24

```cpp
// this program demonstrates how a switch statement
// works if there are no break statements.
#include <iostream>
using namespace std;

int main()
{
   char choice;

   cout << "Enter A, B, or C: ";
   cin >> choice;

   // The following switch statement is missing its break
   // statements.
   switch (choice)
   {
      case 'A': cout << "You entered A.\n";
      case 'B': cout << "You entered B.\n";
      case 'C': cout << "You entered C.\n";
      default: cout << "You did not enter A, B, or C\n";
   }
   return 0;
}
```

### 以粗体显示示例输入的程序输出

```
Enter A, B, or C [Enter]
B [Enter]
You entered B.
You entered C.
You did not enter A, B, or C
```

### 以不同示例输入显示粗体的程序输出

```
Enter A, B, or C [Enter]
C [Enter]
You entered C.
You did not enter A, B, or C
```

没有break语句，程序会“贯穿”匹配case表达式下方的所有语句。有时这正是你想要的。程序 4-25 列出了客户可选择的三种电视机型号的功能。100型号有遥控器。200型号有遥控器和立体声。300型号有遥控器、立体声和内置DVD播放器。该程序使用精心省略break语句的switch语句来打印所选型号的功能。

```cpp
// This program is menu-driven, which uses the "fall through"
// feature of the switch statement.
#include <iostream>
using namespace std;

int main()
{
   int selection;

   // Display available models and get the user's choice
   cout << "Our TVs come in three models:\n";
   cout << "1. The 100, 200, and 300. Which do you want? ";
   cin >> selection;

   // Display the features of the selected model
   cout << "That model has the following features:\n";
   switch (selection)
   {
      case 100: cout << "Picture-in-a-picture.\n";
      case 200: cout << "Stereo sound.\n";
      case 300: cout << "Remote control.\n";
      break;
      default: cout << "You can only choose the 100, 200, or 300.\n";
   }

   return 0;
}
```

### 以粗体显示示例输入的程序输出

```
Our TVs come in three models:
The 100, 200, and 300. Which do you want? 100 [Enter]
That model has the following features:
mono control
remote control
```

### 以不同示例输入显示粗体的程序输出

```
Our TVs come in three models:
The 100, 200, and 300. Which do you want? 200 [Enter]
That model has the following features:
stereo control
remote control
```

### 以不同示例输入显示粗体的程序输出

```
Our TVs come in three models:
The 100, 200, and 300. Which do you want? 300 [Enter]
That model has the following features:
stereo control
remote control
```

### 以不同示例输入显示粗体的程序输出

```
Our TVs come in three models:
The 100, 200, and 300. Which do you want? 500 [Enter]
That model has the following features:
You can only choose the 100, 200, or 300.
```

另一个展示这种“贯穿”能力有多有用的例子是，当你希望程序针对多个表达式分支到同一组语句时。例如，程序 4-25 允许用户选择狗粮等级。有效等级为A、B和C。switch语句将识别大写或小写字母。

## 程序 4-25

```cpp
// The switch statement in this program uses the "fall through" feature
// to catch both uppercase and lowercase letters entered by the user.
// Flexible (loose-style)
#include <iostream>
using namespace std;

int main()
{
   char feedgrade;
   // Get the desired grade of feed
   cout << "Our dog food is available in three grades:\n";
   cout << "A, B, and C\n";
   cout << "Enter the grade you want pricing for: ";
   cin >> feedgrade;
   // Set and display the price
   switch(feedgrade)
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
   default: cout << "That is an invalid choice.\n";
   }
   return 0;
}
```

### 以粗体显示示例输入的程序输出

我们的狗粮有三种等级：
A、B和C，您想查询哪种等级的价格？[b]回车
每磅20美分。

### 以不同示例输入显示粗体的程序输出

我们的狗粮有三种等级：
A、B和C，您想查询哪种等级的价格？[b]回车
每磅20美分。

当用户输入'a'时，对应的case没有关联的语句，因此程序会贯穿到下一个case，该case对应'A'。

```
case 'a':
case 'A': cout << "30 cents per pound.\n";
break;
```

同样的技术用于'b'和'c'。

## 在菜单驱动系统中使用switch

switch语句是构建菜单驱动系统的自然机制，就像我们在程序 4-10 中构建的那样。然而，在那个程序中，一旦用户选择要购买哪个健身俱乐部套餐，程序就会使用if/else if语句来计算费用。程序 4-27 是该程序的修改版，改用switch语句。请注意，该程序还使用逻辑AND运算符来测试提示和输入，月份数的提示和输入只需出现一次。

## 程序 4-27

```cpp
// This menu-driven program uses a switch statement to carry out
// the appropriate set of actions based on the user's menu choice.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
    // Constants for membership rates
    const double ADULT_RATE = 40.0;
    const double CHILD_RATE = 20.0;
    const double SENIOR_RATE = 30.0;

    int choice;      // Menu choice
    int months;      // Number of months
    double charges;  // Monthly charges

    // Display the menu and get the user's choice
    cout << "\n\tHealth Club Membership Menu\n\n"
         << "1. Standard Adult Membership\n"
         << "2. Child Membership\n"
         << "3. Senior Citizen Membership\n"
         << "4. Quit the Program\n"
         << "Enter your choice: ";
    cin >> choice;

    // Set the numeric output formatting.
    cout << fixed << showpoint << setprecision(2);

    // Respond to the user's menu selection
    switch (choice)
    {
    case 1:
        charges = ADULT_RATE * months;
        break;
    case 2:
        charges = CHILD_RATE * months;
        break;
    case 3:
        charges = SENIOR_RATE * months;
        break;
    case 4:
        cout << "Program ending.\n";
        break;
    default:
        cout << "The valid choices are 1 through 4. Run the\n"
             << "program again and select one of those.\n";
    }
    return 0;
}
```

```cpp
// Validate and process the menu choice
if (choice >= 1 && choice <= 3)
{
    // Set the monthly membership rate.
    switch (choice)
    {
        case 1: rate = ADULT_RATE;
        break;
        case 2: rate = CHILD_RATE;
        break;
        case 3: rate = SENIOR_RATE;
        break;
    }
    // Display the monthly charges.
    cout << fixed << showpoint << setprecision(2);
    cout << "The total charges are $ "
         << charges << endl;
}
else if (choice == 4)
{
    cout << "The valid choices are 1 through 4.\n";
    cout << "Run the program again and select one of these.\n";
}
return 0;
}
```

### 以粗体显示示例输入的程序输出

健身俱乐部会员菜单

1. 标准成人会员
2. 儿童会员
3. 老年公民会员
4. 退出程序

请输入您的选择：2 [回车]
为多少个月？4 [回车]
总费用为 $120.00

## 检查点

4.34 解释为什么无法将以下if/else if语句转换为switch语句。

```
if (score == 100)
    grade = 'A';
else if (score >= 90)
    grade = 'B';
else if (score >= 80)
    grade = 'C';
```

