

如果大括号只包含一条语句，则可以省略。例如，以下语句是等价的。

![](img/ee1edca5e149dc7b6a059a942086b278_99_0.png)

清单 3.1 提供了一个程序，提示用户输入一个整数。如果该数是 5 的倍数，则显示 HiFive。如果该数是偶数，则显示 HiEven。

### 清单 3.1 SimpleIfDemo.cpp

```
#include <iostream>
using namespace std;

int main()
{
   // Prompt the user to enter an integer
   int number;

   cout << "Enter an integer: ";
   cin >> number; // enter input

   if (number % 5 == 0) // check 5
      cout << "HiFive" << endl;

   if (number % 2 == 0) // check even
      cout << "HiEven" << endl;

   return 0;
}
```

![](img/ee1edca5e149dc7b6a059a942086b278_99_1.png)

该程序提示用户输入一个整数（第 9 行），如果它是 5 的倍数则显示 HiFive（第 11–12 行），如果它是偶数则显示 HiEven（第 14–15 行）。

- 3.4 编写一个 if 语句，如果 y 大于 0，则将 1 赋值给 x。
- 3.5 编写一个 if 语句，如果 score 大于 90，则将 pay 增加 3%。

- 3.6 以下代码有什么问题？

```
if radius >= 0
{
    area = radius * radius * PI;
    cout << "The area for the circle of " <<
        " radius " << radius << " is " << area;
}
```

## 3.4 双向 if-else 语句

> 关键点
> if-else 语句根据条件是真还是假来决定执行哪些语句。

单向 if 语句在指定条件为真时执行一个操作。如果条件为假，则不执行任何操作。但是，如果你想在条件为假时执行替代操作怎么办？你可以使用双向 if 语句。双向 if-else 语句根据条件是真还是假来指定不同的操作。

双向 if-else 语句的语法如下：

```
if (boolean-expression)
{
    statement(s)-for-the-true-case;
}
else
{
    statement(s)-for-the-false-case;
}
```

该语句的流程图如图 3.2 所示。

![](img/ee1edca5e149dc7b6a059a942086b278_100_0.png)

图 3.2 如果布尔表达式求值为真，if-else 语句执行真情况的语句；否则，执行假情况的语句。

如果布尔表达式求值为真，则执行真情况的语句；否则，执行假情况的语句。例如，考虑以下代码：

- 双向 if-else 语句

```
if (radius >= 0)
{
    area = radius * radius * PI;
    cout << "The area for the circle of radius " <<
     radius << " is " << area;
}
else
{
cout << "Negative radius";
}
```

如果 radius >= 0 为真，则计算并显示 area；如果为假，则显示 "Negative radius"。

通常，如果大括号只包含一条语句，则可以省略。因此，在前面的示例中，包围 cout << "Negative radius" 语句的大括号可以省略。

以下是 if-else 语句的另一个示例。该示例检查一个数字是偶数还是奇数，如下所示：

```
if (number % 2 == 0)
cout << number << " is even.";
else
cout << number << " is odd.";
```

- 3.7 编写一个 if 语句，如果 score 大于 90，则将 pay 增加 3%，否则将 pay 增加 1%。

- 3.8 如果 number 是 30，代码 (a) 和 (b) 的输出是什么？如果 number 是 35 呢？

```
if (number % 2 == 0)
cout << number << " is even." << endl;
cout << number << " is odd." << endl;
```

```
if (number % 2 == 0)
cout << number << " is even." << endl;
else
cout << number << " is odd." << endl;
```

## 3.5 嵌套 if 和多向 if-else 语句

if 语句可以位于另一个 if 语句内部，从而形成嵌套 if 语句。

if 或 if-else 语句中的语句可以是任何合法的 C++ 语句，包括另一个 if 或 if-else 语句。内部 if 语句被认为嵌套在外部 if 语句内部。内部 if 语句可以包含另一个 if 语句；事实上，嵌套深度没有限制。例如，以下是一个嵌套 if 语句：

```
if (i > k)
{
if (j > k)
cout << "i and j are greater than k" << endl;
}
else
cout << "i is less than or equal to k" << endl;
```

if (j > k) 语句嵌套在 if (i > k) 语句内部。

嵌套 if 语句可用于实现多个分支。例如，图 3.3a 中的语句根据分数为变量 grade 分配字母等级，包含多个分支。

```
if (score >= 90.0)
    cout << "Grade is A";
else
    if (score >= 80.0)
        cout << "Grade is B";
    else
        if (score >= 70.0)
            cout << "Grade is C";
        else
            if (score >= 60.0)
                cout << "Grade is D";
            else
                cout << "Grade is F";
```

```
if (score >= 90.0)
    cout << "Grade is A";
else if (score >= 80.0)
    cout << "Grade is B";
else if (score >= 70.0)
    cout << "Grade is C";
else if (score >= 60.0)
    cout << "Grade is D";
else
    cout << "Grade is F";
```

等价

这是更好的

图 3.3 使用多向 if-else 语句在 (b) 中显示了多个分支的首选格式。

此 if 语句的执行过程如图 3.4 所示。首先测试第一个条件 (score >= 90.0)。如果为真，则等级为 A。如果为假，则测试第二个条件 (score >= 80.0)。如果第二个条件为真，则等级为 B。如果该条件为假，则测试第三个条件和其余条件（如有必要），直到满足某个条件或所有条件均为假。在后一种情况下，等级为 F。请注意，只有当其前面的所有条件均为假时，才会测试某个条件。

![](img/ee1edca5e149dc7b6a059a942086b278_102_0.png)

图 3.4 你可以使用多向 if-else 语句来分配等级。

图 3.3a 中的 if 语句与图 3.3b 中的 if 语句等价。事实上，图 3.3b 是多个分支 if 语句的首选编码风格。这种风格称为多向 if-else 语句，避免了深层缩进，使程序易于阅读。

- 3.9 假设 x = 3 且 y = 2；显示以下代码的输出（如果有）。如果 x = 3 且 y = 4，输出是什么？如果 x = 2 且 y = 2，输出是什么？绘制代码的流程图。

```
if (x > 2)
{
    if (y > 2)
    {
    int z = x + y;
    cout << "z is " << z << endl;
    }
}
else
cout << "x is " << x << endl;
```

- 3.10 假设 x = 2 且 y = 3。显示以下代码的输出（如果有）。如果 x = 3 且 y = 2，输出是什么？如果 x = 3 且 y = 3，输出是什么？

```
if (x > 2)
if (y > 2)
{
int z = x + y;
cout << "z is " << z << endl;
}
else
cout << "x is " << x << endl;
```

- 3.11 以下代码有什么问题？

```
if (score >= 60.0)
cout << "Grade is D";
else if (score >= 70.0)
cout << "Grade is C";
else if (score >= 80.0)
cout << "Grade is B";
else if (score >= 90.0)
cout << "Grade is A";
else
cout << "Grade is F";
```

## 3.6 常见错误和陷阱

遗漏必要的大括号、if 语句中分号位置错误、将 == 错误为 = 以及悬挂的 else 子句是选择语句中的常见错误。if-else 语句中的重复语句和测试 double 值的相等性是常见的陷阱。

### 常见错误 1：遗漏必要的大括号

如果块只包含一条语句，则可以省略大括号。但是，当需要大括号来分组多条语句时却忘记添加，是一种常见的编程错误。如果你通过在没有大括号的 if 语句中添加新语句来修改代码，则需要插入大括号。例如，(a) 中的代码是错误的。应该使用大括号来分组多条语句，如 (b) 所示。

```
if (radius >= 0)
area = radius * radius * PI;
cout << "The area "
<< " is " << area;
```

```
if (radius >= 0) {
area = radius * radius * PI;
cout << "The area "
<< " is " << area;
}
```

在 (a) 中，控制台输出语句不是 if 语句的一部分。它与以下代码相同：

```
if (radius >= 0)
area = radius * radius * PI;
cout << "The area "
<< " is " << area;
```

无论 if 语句中的条件如何，控制台输出语句始终会被执行。

### 常见错误 2：if 行上的错误分号

在 if 行末尾添加分号，如下面的 (a) 所示，是一种常见错误。

```
if (radius >= 0);
{
area = radius * radius * PI;
cout << "The area "
<< " is " << area;
}
```

```
if (radius >= 0);
{
area = radius * radius * PI;
cout << "The area "
<< " is " << area;
}
```

这个错误很难发现，因为它既不是编译错误也不是运行时错误；它是一个逻辑错误。(a) 中的代码等同于 (b) 中带有空体的代码。

### 常见错误 3：错误地将 = 用作 ==

相等性测试运算符是两个等号 (==)。在 C++ 中，如果错误地将 = 用作 ==，会导致逻辑错误。考虑以下代码：

```
if (count = 3)
cout << "count is zero" << endl;
else
cout << "count is not zero" << endl;
```

它始终显示 "count is zero"，因为 count = 3 将 3 赋值给 count，并且赋值表达式求值为 3。由于 3 是非零值，if 语句将其解释为真条件。请记住，任何非零值都求值为真，零值求值为假。

