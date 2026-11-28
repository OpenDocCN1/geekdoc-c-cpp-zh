
## 4.35 将以下条件表达式重写为 if/else 语句。

- A) j = k > 90 ? 57 : 12;
- B) factor = x >= 10 ? y * 22 : y * 35;
- C) total += count == 1 ? sales : count * sales;
- D) cout << ((num % 2) == 0 ? "Even\n" : "Odd\n");

## 4.36 以下程序段将显示什么？

```
const int UPPER = 8, LOWER = 2;
int num1, num2, num3 = 12, num4 = 3;

num1 = num3 < num4 ? UPPER : LOWER;
num2 = num4 > UPPER ? num3 : LOWER;
cout << num1 << " " << num2 << endl;
```

## 4.12 switch 语句

> **概念：** switch 语句使用变量或表达式的值来确定程序将分支到哪里。

当程序的一部分导致另一部分执行时，就会发生分支。本章前面介绍的 if/else if 语句允许您的程序分支到几条可能路径中的一条。它执行一系列测试（通常是关系测试），并在其中一项测试为真时进行分支。switch 语句是一种类似的机制。不过，它测试整数表达式的值，然后使用该值来确定要分支到哪一组语句。以下是 switch 语句的格式：

```
switch (IntegerExpression)
{
   case ConstantExpression: // Place one or more
                              // statements here

   case ConstantExpression: // Place one or more
                              // statements here

   // case statements may be repeated
   // as many times as necessary

   default:                 // Place one or more
                              // statements here
}
```

语句的第一行以单词 switch 开头，后跟括号内的整数表达式。这可以是以下两者之一：

- 任何整数数据类型（包括 char）的变量。
- 值为任何整数数据类型的表达式。

下一行是包含多个 case 语句的块的开始。每个 case 语句的格式如下：

```
case ConstantExpression: // Place one or more
                             // statements here
```

单词 case 后面是一个常量表达式（必须是 int 或 char 等整数类型），后跟一个冒号。常量表达式可以是整数字面量或整数命名常量。该表达式不能是变量，也不能是 x < 22 或 n == 25 这样的布尔表达式。case 语句标记了一组语句的开始，如果 switch 表达式的值与 case 表达式的值匹配，程序将分支到这组语句。请注意，与大多数语句块不同，这组语句周围不需要花括号。

> **警告！** 块中每个 case 语句的表达式必须是唯一的。

所有 case 语句之后可以跟一个可选的 default 部分。如果没有任何 case 表达式与 switch 表达式匹配，则分支到该部分。因此，它的作用类似于 if/else if 语句中的尾随 else。

程序 4-23 展示了简单 switch 语句的工作原理。

### 程序 4-23

```
// This program demonstrates the use of a switch statement.
// The program simply tells the user what character they entered.
#include <iostream>
using namespace std;

int main()
{
    char choice;

    cout << "Enter A, B, or C: ";
    cin >> choice;

    switch (choice)
    {
        case 'A':cout << "You entered A.\n";
                 break;
        case 'B':cout << "You entered B.\n";
                 break;
        case 'C':cout << "You entered C.\n";
                 break;
        default: cout << "You did not enter A, B, or C!\n";
    }
    return 0;
}
```

### 以粗体显示示例输入的程序输出

输入 A、B 或 C：B **[回车]**
你输入了 B。

### 以粗体显示不同示例输入的程序输出

输入 A、B 或 C：F **[回车]**
你没有输入 A、B 或 C！

第一个 case 语句是 case 'A'，第二个是 case 'B'，第三个是 case 'C'。这些语句标记了如果变量 choice 包含值 'A'、'B' 或 'C' 时程序应分支到的位置。（请记住，字符变量和字面量被视为整数。）如果用户输入的不是 A、B 或 C，则分支到 default 部分。

请注意 case 'A'、case 'B' 和 case 'C' 部分末尾的 break 语句。

```
switch (choice)
{
    case 'A':cout << "You entered A.\n";
             break; // <———
    case 'B':cout << "You entered B.\n";
             break;
    case 'C':cout << "You entered C.\n";
             break;
    default:cout << "You did not enter A, B, or C!\n";
             break;
}
```

break 语句会导致程序退出 switch 语句。遇到 break 语句后执行的下一条语句将是终止整个 switch 语句的右花括号之后的语句。每当您希望“跳出”switch 语句时，都需要 break 语句，因为它在执行完一组语句后不会像 if/else 语句那样自动退出。

case 语句显示程序在块中从哪里开始执行，break 语句显示程序在哪里停止。如果没有 break 语句，程序将执行从匹配的 case 语句到块末尾的所有行。

注意：default 部分（如果没有 default 则是最后一个 case 部分）不需要 break 语句。一些程序员仍然喜欢在那里放置一个，以保持一致性。

程序 4-24 是程序 4-23 的修改版，演示了如果省略 break 语句会发生什么。

### 程序 4-24

```
1 // This program demonstrates how a switch statement
2 // works if there are no break statements.
3
4 #include <iostream>
5 using namespace std;
6
7 int main()
8 {
9     char choice;
10
11    cout << "Enter A, B, or C: ";
12    cin >> choice;
```

### 程序 4-24（续）

```
13 // The following switch statement is missing its break statements!
14 switch (choice)
15 {
16 case 'A':cout << "You entered A.\n";
17 case 'B':cout << "You entered B.\n";
18 case 'C':cout << "You entered C.\n";
19 default :cout << "You did not enter A, B, or C!\n";
20 }
21 return 0;
22 }
```

### 以粗体显示示例输入的程序输出

```
Enter A, B, or C: A[Enter]
You entered A.
You entered B.
You entered C.
You did not enter A, B, or C!
```

### 以粗体显示不同示例输入的程序输出

```
Enter A, B, or C: C[Enter]
You entered C.
You did not enter A, B, or C!
```

如果没有 break 语句，程序 4-24 将“贯穿”匹配 case 表达式下方的所有语句。有时这正是您想要的。程序 4-25 列出了客户可选择的三种电视型号的功能。型号 100 包含 42 英寸 LCD 平板屏幕。型号 200 包含 1080p 高清画质以及 42 英寸 LCD 平板屏幕。型号 300 除此以外还包含内置数字录像机（DVR）。该程序使用 switch 语句，精心省略了 break 语句，以打印所选型号的功能。

### 程序 4-25

```
1 // This program is carefully constructed to use the
2 // "fall through" feature of the switch statement.
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8 int modelNum;
9
10 // Display available models and get the user's choice
11 cout << "Our TVs come in three models: The 100, 200, and 300.\n";
12 cout << "Which do you want? ";
13 cin >> modelNum;
14
```

### 程序 4-25（续）

```
15 // Display the features of the selected model
16 cout << "\nThat model has the following features:\n";
17
18 switch (modelNum)
19 {
20   case 300: cout << " Built-in DVR \n";
21   case 200: cout << " 1080p high definition picture \n";
22   case 100: cout << " 42\" LCD flat screen \n";
23      break;
24
25   default : cout << "You can only choose the 100, 200, or 300. \n ";
26
27   return 0;
28 }
```

### 以粗体显示示例输入的程序输出

```
Our TVs come in three models: The 100, 200, and 300.
Which do you want? 100[Enter]
That model has the following features:
42" LCD flat screen
```

### 以粗体显示不同示例输入的程序输出

```
Our TVs come in three models: The 100, 200, and 300.
Which do you want? 200[Enter]
That model has the following features:
1080p high definition picture
42" LCD flat screen
```

### 以粗体显示不同示例输入的程序输出

```
Our TVs come in three models: The 100, 200, and 300.
Which do you want? 300[Enter]
That model has the following features:
Built-in DVR
1080p high definition picture
42" LCD flat screen
```

### 以粗体显示不同示例输入的程序输出

```
Our TVs come in three models: The 100, 200, and 300.
Which do you want? 500[Enter]
That model has the following features:
You can only choose the 100, 200, or 300.
```

这种“贯穿”功能的另一个有用示例是，当您希望程序针对多个 case 表达式分支到同一组语句时。例如，程序 4-26 要求用户选择狗粮等级。可用选项为 A、B 和 C。switch 语句将识别大写或小写字母。
