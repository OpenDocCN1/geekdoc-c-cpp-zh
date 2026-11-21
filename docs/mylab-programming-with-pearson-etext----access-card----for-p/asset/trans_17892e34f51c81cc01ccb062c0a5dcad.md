

## 自我测试练习

- 5. 当以下代码嵌入到完整程序中时，会产生什么输出？

```cpp
int x = 2;
cout << "Start\n";
if (x <= 3)
    if (x == 3)
        cout << "Hello from the second if.\n";
    else
        cout << "Hello from the else.\n";
cout << "End\n";
cout << "Start again\n";
if (x > 3)
    if (x != 0)
        cout << "Hello from the second if.\n";
    else
        cout << "Hello from the else.\n";
cout << "End again\n";
```

- 6. 当以下代码嵌入到完整程序中时，会产生什么输出？

```cpp
int extra = 2;
if (extra < 0)
    cout << "small";
else if (extra == 0)
    cout << "medium";
else
    cout << "large";
```

- 7. 如果将自我测试练习 6 中的赋值更改为以下内容，输出会是什么？

```cpp
int extra = -37;
```

- 8. 如果将自我测试练习 6 中的赋值更改为以下内容，输出会是什么？

```cpp
int extra = 0;
```

- 9. 当以下代码嵌入到完整程序中时，会产生什么输出？

```cpp
int x = 200;
cout << "Start\n";
if (x < 100)
    cout << "First Output.\n";
else if (x > 10)
    cout << "Second Output.\n";
else
    cout << "Third Output.\n";
cout << "End.\n";
```

- 10. 如果将自我测试练习 9 中的布尔表达式 (x > 10) 更改为 (x > 100)，输出会是什么？

- 11. 当以下代码嵌入到完整程序中时，会产生什么输出？

```cpp
int x = SOME_CONSTANT;
cout << "Start.\n";
if (x < 100)
    cout << "First Output.\n";
else if (x > 100)
    cout << "Second Output.\n";
else
    cout << x << endl;
cout << "End\n";
```

SOME_CONSTANT 是 int 类型的常量。假设既不输出“First Output.”也不输出“Second Output.”。因此，你知道输出的是 x 的值。

- 12. 编写一个多路 if-else 语句，将 int 变量 n 的值分类为以下类别之一，并输出相应的消息：
  - n < 0 或 0 <= n <= 100 或 n > 100

- 13. 给定以下声明和输出语句，假设已嵌入正确程序并运行。输出是什么？

```cpp
enum Direction { N, S, E, W };
//...
cout << W << " " << E << " " << S << " " << endl;
```

- 14. 给定以下声明和输出语句，假设已嵌入正确程序并运行。输出是什么？

```cpp
enum Direction { N = 5, S = 7, E = 1, W };
//...
cout << W << " " << E << " " << S << " " << endl;
```

## switch 语句

你已经看到 if-else 语句用于构建多分支。switch 语句是另一种也实现多分支的 C++ 语句。显示 3.6 展示了一个示例 switch 语句。这个特定的 switch 语句有四个常规分支和一个用于非法输入的第五个分支。变量 grade 决定执行哪个分支。 grades 'A'、'B' 和 'C' 各有一个分支。 grades 'D' 和 'F' 会进入同一个分支，而不是为 'D' 和 'F' 分别设置操作。如果 grade 的值是 'A'、'B'、'C'、'D' 或 'F' 之外的任何字符，则会执行标识符 default 后面的 cout 语句。

### 显示 3.6 switch 语句（第 1 部分，共 2 部分）

```cpp
//Program to illustrate the switch statement.
#include <iostream>
using namespace std;
int main( )
{
   char grade;
   cout << "Enter your midterm grade and press Return: ";
   cin >> grade;
   switch (grade)
   {
      case 'A':
         cout << "Excellent. "
            << "You need not take the final.\n";
      case 'B':
      case 'B':
         cout << "Very good. ";
         grade = 'A';
         cout << "Your midterm grade is now "
            << grade << endl;
      break;
      case 'C':
         cout << "Passing.\n";
      break;
      case 'D':
      case 'F':
         cout << "Not good. "
            << "Go study.\n";
      break;
      default:
         cout << "That is not a possible grade.\n";
   }
   cout << "End of program.\n";
   return 0;
}
```

### 显示 3.6 switch 语句（第 2 部分，共 2 部分）

### 示例对话 1

```
Enter your midterm grade and press Return: A
Excellent. You need not take the final.
End of program.
```

### 示例对话 2

```
Enter your midterm grade and press Return: B
Very good. Your midterm grade is now A.
End of program.
```

### 示例对话 3

```
Enter your midterm grade and press Return: D
Not good. Go study.
End of program.
```

### 示例对话 4

```
Enter your midterm grade and press Return: E
That is not a possible grade.
End of program.
```

![](img/5a11fc34633840a56950175c34ea4b9c_160_0.png)

`switch` 语句的语法和首选缩进模式在显示 3.6 中的 `switch` 语句以及标题为“switch 语句”的方框中显示。

执行 `switch` 语句时，会执行多个不同分支中的一个。要执行哪个分支的选择由关键字 `switch` 后括号中给出的 **控制表达式** 决定。显示 3.6 中所示示例 `switch` 语句的控制表达式类型为 `char`。`switch` 语句的控制表达式必须始终返回 `bool` 值、`enum` 常量、整数类型之一或字符。执行 `switch` 语句时，会对该控制表达式求值，计算机会查看各个 `case` 标识符后给出的常量值。如果找到等于控制表达式值的常量，则执行该 `case` 的代码。例如，如果表达式求值为 `'B'`，则它会查找以下内容并执行该行后面的语句：

```
case 'B':
```

注意，常量后面跟着一个冒号。还要注意，不能有两个带有相同常量值的 case 出现，因为这将是一条歧义指令。

break 语句由关键字 break 和分号组成。当计算机执行 case 标签后面的语句时，会一直执行直到遇到 break 语句。当计算机遇到 break 语句时，switch 语句结束。如果省略 break 语句，则在执行完一个 case 的代码后，计算机将继续执行下一个 case 的代码。

请注意，可以为同一段代码设置两个 case 标签。在显示 3.6 的 switch 语句中，值 'D' 和 'F' 会采取相同的操作。此技术也可用于同时允许大写和小写字母。例如，要在显示 3.6 的程序中同时允许小写 'a' 和大写 'A'，可以将

```
case 'A':
    cout << "Excellent. "
         << "You need not take the final.\n";
    break;
```

替换为以下内容：

```
case 'A':
case 'a':
    cout << "Excellent. "
         << "You need not take the final.\n";
    break;
```

当然，其他所有字母也可以这样做。

如果没有 case 标签的常量与控制表达式的值匹配，则会执行 default 标签后面的语句。你不需要有 default 部分。如果没有 default 部分且未找到控制表达式值的匹配项，则执行 switch 语句时什么也不会发生。但是，始终设置 default 部分是最安全的。如果你认为 case 标签列出了所有可能的结果，则可以在 default 部分中放置一条错误消息。我们在显示 3.6 中就是这样做的。

![](img/5a11fc34633840a56950175c34ea4b9c_161_0.png)

```
case Constant_2:
    Statement_Sequence_2
    break;
    .
    .
    .
case Constant_n:
    Statement_Sequence_n
    break;
default:
    Default_Statement_Sequence
}
```

### 示例

```cpp
int vehicle_class;
cout << "Enter vehicle class: ";
cin >> vehicle_class;

switch (vehicle_class)
{
    case 1:
        cout << "Passenger car.";
        toll = 0.50;     if you forget this break,
        break; ----------> then passenger cars will
                           pay $1.50
    case 2:
        cout << "Bus.";
        toll = 1.50;
        break;

    case 3:
        cout << "Truck.";
        toll = 2.00;
        break;

default:
    cout << "Unknown vehicle class!";
}
```

### 陷阱：在 switch 语句中忘记 break

如果在 switch 语句中忘记 break，编译器不会发出错误消息。你会编写一个语法正确的 switch 语句，但它不会按你的意图工作。考虑标题为“switch 语句”的方框中的 switch 语句。如果如箭头所示省略了 break 语句，那么当变量 vehicle_class 的值为 1 时，标记为

```
case 1:
```

