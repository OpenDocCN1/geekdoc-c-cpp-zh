

赋给变量 a 的值将是 0 或 1，具体取决于 x 是否大于 100。该语句可以表示为以下 if/else 语句：

```
if (x > 100)
    a = 0;
else
    a = 1;
```

程序 4-27 可用于帮助顾问计算她的费用。她的费率为每小时 50.00 美元，但最低收费为五个小时。条件运算符用于一条语句中，以确保工作小时数不会低于五个小时。

## 程序 4-27

```
// This program calculates a consultant's charges at $50
// per hour, for a minimum of 5 hours. The ?: operator
// adjusts hours to 5 if less than 5 hours were worked.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   const double PAY_RATE = 50.00;
   double hours, charges;

   cout << "How many hours were worked? ";
   cin >> hours;
   hours = hours < 5 ? 5 : hours; //conditional operator
   charges = PAY_RATE * hours;
   cout << fixed << showpoint << setprecision(2);
   cout << "The charges are $ " << charges << endl;
   return 0;
}
```

### 程序输出，示例输入以粗体显示
工作了多少小时？10 [Enter]
费用为 $500.00

### 程序输出，示例输入以粗体显示
工作了多少小时？2 [Enter]
费用为 $250.00

以下是第 15 行中的语句，包含条件表达式：

```
hours = hours < 5 ? 5 : hours;
```

如果 hours 中的值小于 5，则 5 将存储在 hours 中。否则，hours 被赋予其原有的值。hours 在用于下一条语句（该语句计算顾问的费用）时，其值不会小于 5。

如你所见，条件运算符让你能够将决策能力封装在一行简洁的代码中。稍加想象，它可以应用于许多其他编程问题。例如，请考虑以下语句：

```
cout << "Your grade is: " << (score < 60 ? "Fail." : "Pass.");
```

如果使用 if/else 语句，上述语句将写作如下：

```
if (score < 60)
    cout << "Your grade is: Fail.";
else
    cout << "Your grade is: Pass.";
```

> 注意：条件表达式周围加上括号是因为 << 运算符的优先级高于 ?: 运算符。如果没有括号，仅表达式 score < 60 的值会被发送到 cout。

## 检查点

- 4.30 将以下 if/else 语句改写为条件表达式：
    - A) if (x > y)
      z = 1;
      else
      z = 20;
    - B) if (temp > 45)
      population = base * 10;
      else
      population = base * 2;
    - C) if (hours > 40)
      wages *= 1.5;
      else
      wages *= 1;
    - D) if (result > 0)
      cout << "The result is positive\n";
      else
      cout << "The result is negative.\n";

- 4.31 以下语句使用了条件表达式。请将每条改写为 if/else 语句。
    - A) j = k > 90 ? 57 : 12;
    - B) factor = x > 10 ? y * 22 : y * 35;
    - C) total += count == 1 ? sales : count * sales;
    - D) cout << (((num % 2) == 0) ? "Even\n" : "Odd\n");

4.32 以下程序将显示什么？

```
#include <iostream>
using namespace std;
int main()
{
    const int UPPER = 8, LOWER = 2;
    int num1, num2, num3 = 12, num4 = 3;

    num1 = num3 < num4 ? UPPER : LOWER;
    num2 = num4 > UPPER ? num3 : LOWER;
    cout << num1 << " " << num2 << endl;
    return 0;
}
```

## 4.15 switch 语句

**概念：** switch 语句允许变量或表达式的值决定程序将分支到哪里。

当程序的一部分导致另一部分执行时，就会发生分支。if/else if 语句允许你的程序分支到几条可能路径中的一条。它执行一系列测试（通常是关系测试），并在其中一项测试为真时进行分支。switch 语句是一种类似的机制。不过，它测试整数表达式的值，然后使用该值来确定要分支到哪一组语句。以下是 switch 语句的格式：

```
switch (IntegerExpression)
{
    case ConstantExpression:
        // place one or more
        // statements here

    case ConstantExpression:
        // place one or more
        // statements here

    // case statements may be repeated as many
    // times as necessary

    default:
        // place one or more
        // statements here
}
```

语句的第一行以单词 switch 开头，后跟括号内的整数表达式。这可以是以下两者之一：

- 一种整数数据类型（包括 char）的变量
- 值为任意整数数据类型的表达式

下一行是包含多个 case 语句的块的开始。每个 case 语句的格式如下：

```
case ConstantExpression:
    // place one or more
    // statements here
```

在单词 case 之后是一个常量表达式（必须是整数类型），后跟一个冒号。常量表达式可以是整数字面量或整数命名常量。case 语句标志着一组语句的开始。如果 switch 表达式的值与 case 表达式的值匹配，程序将分支到这些语句。

**警告！** 块中每个 case 语句的表达式必须是唯一的。

**注意：** case 单词后面的表达式必须是整数字面量或常量。它不能是变量，也不能是 x < 22 或 n == 50 之类的表达式。

可选的 default 部分位于所有 case 语句之后。如果没有任何 case 表达式与 switch 表达式匹配，程序将分支到此部分。因此，它的作用类似于 if/else if 语句中的尾随 else。

程序 4-28 展示了简单 switch 语句的工作原理。

## 程序 4-28

```cpp
// The switch statement in this program tells the user something
// he or she already knows: the data just entered!
#include <iostream>
using namespace std;

int main()
{
   char choice;

   cout << "Enter A, B, or C: ";
   cin >> choice;

   switch (choice)
   {
      case 'A': cout << "You entered A.\n";
                break;
      case 'B': cout << "You entered B.\n";
                break;
      case 'C': cout << "You entered C.\n";
                break;
      default: cout << "You did not enter A, B, or C!\n";
   }
   return 0;
}
```

### 程序输出，示例输入以粗体显示
输入 A、B 或 C：**B [Enter]**
你输入了 B。

### 程序输出，示例输入以粗体显示
输入 A、B 或 C：**F [Enter]**
你没有输入 A、B 或 C！

第一个 case 语句是 case 'A':，第二个是 case 'B':，第三个是 case 'C':。这些语句标记了如果变量 choice 包含值 'A'、'B' 或 'C' 时程序应分支到的位置。（请记住，字符变量和字面量被视为整数。）如果用户输入的不是 A、B 或 C，则分支到 default 部分。

请注意 case 'A'、case 'B' 和 case 'C' 部分中的 break 语句。

```
switch (choice)
{
    case 'A': cout << "You entered A.\n";
              break;
    case 'B': cout << "You entered B.\n";
              break;
    case 'C': cout << "You entered C.\n";
              break;
    default:  cout << "You did not enter A, B, or C!\n";
              break;
}
```

case 语句显示程序在块中从哪里开始执行，而 break 语句显示程序在哪里停止。如果没有 break 语句，程序将执行从匹配的 case 语句到块末尾的所有行。

> 注意：default 部分（如果没有 default，则是最后一个 case 部分）不需要 break 语句。一些程序员仍然喜欢在那里放置一个，以保持一致性。

程序 4-29 是程序 4-28 的修改版，去掉了 break 语句。

## 程序 4-29

```
1 // The switch statement in this program tells the user something
2 // he or she already knows: the data just entered!
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8     char choice;
9
10    cout << "Enter A, B, or C: ";
11    cin >> choice;
12    // The following switch is
13    // missing its break statements!
14    switch (choice)
15    {
16        case 'A': cout << "You entered A.\n";
17        case 'B': cout << "You entered B.\n";
18        case 'C': cout << "You entered C.\n";
19        default:  cout << "You did not enter A, B, or C!\n";
20    }
21    return 0;
22 }
```

### 程序输出，示例输入以粗体显示
输入 A、B 或 C：A [Enter]
你输入了 A。
你输入了 B。
你输入了 C。
你没有输入 A、B 或 C！

