

25 以下语句使用条件表达式。将每条重写为 if/else 语句。

- A) j = k > 90 ? 57 : 12;
- B) factor = x >= 10 ? y * 22 : y * 35;
- C) total += count == 1 ? sales : count * sales;
- D) cout << ((num % 2) == 0 ? "Even\n" : "Odd\n");

26 以下程序将显示什么？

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

## 14 switch 语句

**概念：** switch 语句允许变量或表达式的值确定程序将分支到哪里。

当程序的一部分导致另一部分执行时，就会发生分支。if/else if 语句允许您的程序分支到几条可能路径中的一条。它执行一系列测试（通常是关系测试），并在其中一项测试为真时进行分支。switch 语句是一种类似的机制。不过，它测试整数表达式的值，然后使用该值来确定要分支到哪一组语句。以下是 switch 语句的格式：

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

语句的第一行以单词 switch 开头，后跟括号内的整数表达式。这可以是以下任一项：

- 任何整数数据类型（包括 char）的变量
- 值为任何整数数据类型的表达式

下一行是包含多个 case 语句的块的开始。每个 case 语句的格式如下：

```
case ConstantExpression:
    // place one or more
    // statements here
```

单词 case 后面是一个常量表达式（必须是整数类型），后跟一个冒号。常量表达式可以是整数字面量或整数命名常量。case 语句标记语句部分的开始。如果 switch 表达式的值与 case 表达式的值匹配，程序将分支到这些语句。

> 警告！块中每个 case 语句的表达式必须唯一。

> 注意：单词 case 后面的表达式必须是整数字面量或常量。它不能是变量，也不能是 x < 22 或 n == 50 这样的表达式。

所有 case 语句之后是一个可选的 default 部分。如果没有任何 case 表达式与 switch 表达式匹配，程序将分支到此部分。因此，它的作用类似于 if/else if 语句中的尾随 else。

程序 23 展示了简单 switch 语句的工作原理。

## 程序 23

```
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
        default: cout << "You did not enter A, B, or C\n";
    }
    return 0;
}
```

## 程序 23（续）

### 程序输出，示例输入以粗体显示

Enter A, B, or C: B [Enter]
You entered B.

### 程序输出，示例输入以粗体显示

Enter A, B, or C: F [Enter]
You did not enter A, B, or C!

第一个 case 语句是 case 'A'，第二个是 case 'B'，第三个是 case 'C'。这些语句标记了如果变量 choice 包含值 'A'、'B' 或 'C' 时程序应分支到的位置。（字符变量和字面量被视为整数。）如果用户输入除 A、B 或 C 以外的任何内容，则分支到 default 部分。

注意 case 'A'、case 'B' 和 case 'C' 部分中的 break 语句。

```
switch (choice)
{
   case 'A': cout << "You entered A.\n";
             break;
   case 'B': cout << "You entered B.\n";
             break;
   case 'C': cout << "You entered C.\n";
             break;
   default: cout << "You did not enter A, B, or C!\n";
            break;
}
```

case 语句显示程序在块中从哪里开始执行，而 break 语句显示程序在哪里停止。如果没有 break 语句，程序将执行从匹配的 case 语句到块末尾的所有行。

> 注意：default 部分（如果没有 default，则是最后一个 case 部分）不需要 break 语句。一些程序员仍然喜欢在那里放置一个，以保持一致性。

程序 24 是程序 23 的修改版本，去掉了 break 语句。

## 程序 24

```
1 // The switch statement in this program tells the user something
2 // he or she already knows: the data just entered!
3
4 #include <iostream>
5 using namespace std;
6
7 int main()
8 {
9    char choice;
10

cout << "Enter A, B, or C: ";
cin >> choice;
// The following switch is
// missing its break statements!
switch (choice)
{
    case 'A': cout << "You entered A.\n";
    case 'B': cout << "You entered B.\n";
    case 'C': cout << "You entered C.\n";
    default: cout << "You did not enter A, B, or C!\n";
}
return 0;
}
```

### 程序输出，示例输入以粗体显示

Enter A, B, or C: A [Enter]
You entered A.
You entered B.
You entered C.
You did not enter A, B, or C!

### 程序输出，示例输入以粗体显示

Enter A, B, or C: C [Enter]
You entered C.
You did not enter A, B, or C!

如果没有 break 语句，程序将“贯穿”匹配 case 表达式下方的所有语句。有时这正是您想要的。程序 25 列出了客户可选择的三种电视机型号的功能。型号 100 有遥控器。型号 200 有遥控器和立体声。型号 300 有遥控器、立体声和画中画功能。该程序使用 switch 语句，仔细省略了 break 语句，以打印所选型号的功能。

## 程序 25

```
// This program is carefully constructed to use the “fall through”
// feature of the switch statement.
#include <iostream>
using namespace std;
int main()
{
    int modelNum; // Model number
    // Get a model number from the user.
    cout << "Our TVs come in three models:\n";
    cout << "The 100, 200, and 300. Which do you want? ";
    cin >> modelNum;
    (program continues)
15 // Display the model's features.
16 cout << "That model has the following features:\n";
17 switch (modelNum)
18 {
19 case 300: cout << "\tPicture-in-a-picture.\n";
20 case 200: cout << "\tStereo sound.\n";
21 case 100: cout << "\tRemote control.\n";
22 break;
23 default: cout << "You can only choose the 100,\n";
24 cout << "200, or 300.\n";
25 }
26 return 0;
27 }
```

### 程序输出，示例输入以粗体显示

Our TVs come in three models:
The 100, 200, and 300. Which do you want? 100 [Enter]
That model has the following features:
Remote control.

### 程序输出，示例输入以粗体显示

Our TVs come in three models:
The 100, 200, and 300. Which do you want? 200 [Enter]
That model has the following features:
Stereo sound.
Remote control.

### 程序输出，示例输入以粗体显示

Our TVs come in three models:
The 100, 200, and 300. Which do you want? 300 [Enter]
That model has the following features:
Picture-in-a-picture.
Stereo sound.
Remote control.

### 程序输出，示例输入以粗体显示

Our TVs come in three models:
The 100, 200, and 300. Which do you want? 500 [Enter]
That model has the following features:
You can only choose the 100, 200, or 300.

“贯穿”功能的另一个有用示例是，当您希望程序针对多个 case 表达式分支到同一组语句时。例如，程序 26 要求用户选择宠物食品的等级。可用选项为 A、B 和 C。switch 语句将识别大写或小写字母。

## 程序 26

```
1 // The switch statement in this program uses the “fall through”
2 // feature to catch both uppercase and lowercase letters entered
3 // by the user.
4 #include <iostream>
```

