

### 解释

在 Program 5.7 中，数字被声明为 int 类型的变量。它用于收集程序所需的输入数字。

我们将一个数字接受到变量 number 中。为了判断输入的数字是正数、负数还是零，我们使用了 else-if 阶梯结构。我们首先检查数字是否大于零。如果是，则显示该数字为正数。如果数字不大于零，则才检查它是否小于零。如果是，则显示该数字为负数。如果数字未被判定为负数，则默认选项显示为零。

### 程序 5.8 查找三个数中的最大值

```
#include <iostream.h>
int main()
{
 int a, b, c, largest;
 cout << "Enter three numbers" << endl;
 cin >> a >> b >> c;
 /* Finding the largest begins */
 if ((a > b) && (a > c))
 largest = a;
 else if ((b > a) && (b > c))
 largest = b;
 else
 largest = c;
 /* Finding the largest ends */
 cout << "a = " << a << " b = " << b << " c = " << endl;
 cout << "Largest = " << largest;
 return 0;
}
```

### 输入-输出：

请输入三个数字
4
5
6
a = 4 b = 5 c = 6
最大值 = 6

### 解释

在 Program 5.8 中，整型变量 a、b 和 c 用于收集三个数字（输入），需要找出其中的最大值。变量 largest 用于收集数字 a、b 和 c 中的最大值。

程序使用 else-if 阶梯结构来完成任务。如果 a 中的值大于 b 和 c 中的值，则将 a 赋给变量 largest；如果 a 不大于 b 和 c，则检查 b 是否大于 a 和 c。如果 b 中的值大于 a 和 c 中的值，则将 b 赋给变量 largest。否则，将 c 赋给变量 largest。然后显示变量 largest 的值。

### 程序 5.9 接受一个数字并以单词形式显示

```
#include <iostream.h>
int main(void)
{
 int digit;
 cout << "Enter a digit" << endl;
 cin >> digit;
 if (digit == 0)
 cout << "Zero";
 else if (digit == 1)
 cout << "one";
 else if (digit == 2)
 cout << "two";
 else if (digit == 3)
 cout << "Three";
 else if (digit == 4)
 cout << "Four";
 else if (digit == 5)
 cout << "Five";
 else if (digit == 6)
 cout << "Six";
 else if (digit == 7)
 cout << "Seven";
 else if (digit == 8)
 cout << "Eight";
 else if (digit == 9)
 cout << "Nine";
 else
 cout << "Not a digit";
 return 0;
}
```

### 输入-输出：

第一次运行：
请输入一个数字
4
四

第二次运行：
请输入一个数字
5
五

### 解释

在 Program 5.9 中，`digit` 被声明为 `int` 类型的变量。它用于收集程序所需的输入数字。

我们将一个数字接受到变量中，并使用一系列条件将其内容与数字（0、1、2 等）进行匹配。如果找到匹配项，则以单词形式显示该数字。请注意，除数字以外的任何接受到变量 `digit` 的内容都会导致程序报告输入的不是数字。（即使是多位数字的情况也是如此）。

### 程序 5.10 为学生评分

```
#include <iostream.h>

int main(void)
{
    int m1, m2, m3, m4, m5, flag;
    float percent;

    cout << "Enter marks in five subjects" << endl;
    cin >> m1 >> m2 >> m3 >> m4 >> m5;

    cout << "m1 = " << m1 << "\n";
    cout << "m2 = " << m2 << "\n";
    cout << "m3 = " << m3 << "\n";
    cout << "m4 = " << m4 << "\n";
    cout << "m5 = " << m5 << "\n";

    flag = 1;

    if (m1 < 35)
    {
        cout << "Failed in subject1";
        flag = 0;
    }

    if (m2 < 35)
    {
        cout << "Failed in subject2";
        flag = 0;
    }

    if (m3 < 35)
    {
        cout << "Failed in subject3";
        flag = 0;
    }

    if (m4 < 35)
    {
        cout << "Failed in subject4";
        flag = 0;
    }

    if (m5 < 35)
    {
        cout << "Failed in subject5";
        flag = 0;
    }
    if (flag)
    {
        percent = (float) (m1 + m2 + m3 + m4 + m5) / 5;
        cout << "Percentage = " << percent << " %" << "\n";
        if (percent < 50)
            cout << "Grade : Just Pass";
        else if (percent < 60)
            cout << "Grade : Second class";
        else if (percent < 70)
            cout << "Grade : First class";
        else
            cout << "Grade : Outstanding";
    }
    return 0;
}
```

### 输入-输出：

请输入五门科目的成绩
67 78 89 98 95
m1 = 67
m2 = 78
m3 = 89
m4 = 98
m5 = 95
百分比 = 85.400002%
等级：优秀

### 解释

在 Program 5.10 中，m1、m2、m3、m4、m5 和 flag 被声明为 int 类型的变量。变量 percent 被声明为 float 类型的变量。m1、m2、m3、m4 和 m5 用于收集学生在五门科目中获得的分数。变量 flag 充当布尔变量，用于判断学生在每门科目中是否获得了最低及格分数。percent 用于计算分数的百分比。

我们将学生在五门科目中获得的分数接受到变量 m1、m2、m3、m4 和 m5 中。在为学生评分之前，我们首先验证他是否在所有五门科目中都获得了及格分数（35）。我们使用变量 flag 为此目的。我们首先假设他在所有科目中都及格，并向 flag 赋值为 1。然后检查每门科目的分数。如果某门科目的分数低于 35，则显示他在该科目不及格的消息，并将 flag 设置为 0。

如果变量 flag 保留为 1，这意味着学生在所有五门科目中都及格，则仅根据分数的百分比将他评为及格、二等班、一等班或优秀。

## 5.6 switch 语句

当我们需要在两个备选方案中选择一段语句时，我们使用 if-else 结构。当我们需要在 n 段语句中选择一段语句执行，并且每段语句都关联一个条件，且所有条件互斥时，我们倾向于使用 else-if 阶梯结构。由于条件互斥，在任一时刻只有一个条件会求值为真，从而选择相应的语句块。尽管编程情况可以使用 else-if 阶梯结构实现，但当条件数量增加时，代码会变得更加复杂，因为可读性降低。幸运的是，C++ 提供了 switch 结构，作为 else-if 阶梯的替代方案，当我们需要实现涉及从多个备选方案中选择一个的问题时，它简化了代码并增强了可读性。

### switch 结构的语法是：

```
switch (expression)
{
    case v1:
        statements-1;
        break;
    case v2:
        statements-2;
        break;
    .
    .
    .
    case vn:
        statements-3;
        break;
    default:
        statements;
        break;
}
```

在这里，expression 是一个整型或字符型表达式。它求值为整型或字符。v1、v2、...、vn 是 case 标签。switch 语句的表达式可以取任何 case 标签。如果它取 v1，则 statements-1 将被执行，随后的 break 语句会导致跳过 switch 结构。控制权转到 switch 结构右花括号之后的语句。如果表达式取 v2，则相应的 statements-2 块将被执行，并退出 switch 语句，以此类推。要执行的语句块取决于表达式取的值。如果表达式未取任何值，则 default 选项之后的语句将被执行。因此，switch 语句充当从多个语句块中选择一个的选择器。

### 要点：

- case 标签不应为浮点值或布尔表达式。
- case 标签 v1、v2、...、vn 应该互不相同。
- 它们出现的顺序无关紧要。
- 每个 case 之后都应该有一个 break 语句。
- default case 是可选的。

| 程序 5.11 接受一个数字并以单词形式显示 |
| :-: |
| #include <iostream.h> |
| |
| int main(void) |
| { |

