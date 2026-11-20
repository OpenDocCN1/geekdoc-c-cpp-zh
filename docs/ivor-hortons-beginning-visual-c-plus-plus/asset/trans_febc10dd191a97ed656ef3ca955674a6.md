

![](img/285328c3dc38864544b261ce1963585c_183_0.png)

图 3-3

如我所述，图 3-3 中所示的循环语句也可以是一组语句。控制 `for` 循环的表达式非常灵活。你甚至可以为每个控制表达式编写两个或多个表达式，并用逗号运算符分隔。这使你在使用 `for` 循环时有很大的发挥空间。

## for 循环的变体

大多数情况下，`for` 循环中的表达式以相当标准的方式使用：第一个用于初始化一个或多个循环计数器，第二个用于测试循环是否应继续，第三个用于递增或递减一个或多个循环计数器。然而，你并非必须以这种方式使用这些表达式，并且有许多变体是可能的。

`for` 循环的初始化表达式还可以包含循环变量的声明。在前面的示例中，你可以将循环计数器 `i` 的声明包含在第一个控制表达式中。

```
for(int i = 1; i <= max; i++)    // Loop specification
    sum += i;                    // Loop statement
```

当然，程序中需要省略 i 的原始声明。如果你对最后一个示例做此更改，你会发现它无法编译，因为循环变量 i 在循环结束后不再存在，因此你无法在输出语句中引用它。循环的作用域从 for 表达式延伸到循环体的末尾，循环体当然可以是花括号之间的代码块，也可以是单个语句。计数器 i 现在在循环作用域内声明，因此你无法在输出语句中引用它，该语句在循环作用域之外。如果你需要在循环执行后使用计数器中的值，则必须在循环作用域之外声明计数器变量。

你可以完全从循环中省略初始化表达式。因为 i 的初始值为 1，你可以这样写循环：

```
for( ; i < max; i++) // Loop specification
sum += i; // Loop statement
```

你仍然需要分隔初始化表达式和循环测试条件的分号。事实上，无论省略了哪个或所有控制表达式，两个分号都必须始终存在。如果你省略第一个分号，编译器无法确定省略了哪个表达式，甚至无法确定缺少哪个分号。

循环语句可以为空。例如，你可以将前面示例中 for 循环的循环语句放在递增表达式内；在这种情况下，循环变为：

```
for( ; i <= max; sum += i++); // The whole loop
```

你仍然需要在右括号后加上分号，以指示循环语句现在为空。如果你省略此分号，则紧随其后的语句会被解释为循环语句。有时你会看到空循环语句写在单独一行上，如下所示：

```
for( ; i <= max; sum += i++) // The whole loop
;
```

## 试用：使用多个计数器

你可以使用逗号运算符在 for 循环中包含多个计数器。你可以在下面的程序中看到其运行情况。

![](img/285328c3dc38864544b261ce1963585c_184_0.png)

```
// Ex3_09.cpp
// Using multiple counters to show powers of 2
#include <iostream>
#include <iomanip>
using std::cin;
using std::cout;
using std::endl;
using std::setw;
int main()
{
   const int max(10);
   for(long i = 0L, power = 1L; i <= max; i++, power *= 2)
      cout << endl
           << setw(10) << i << setw(10) << power; // Loop statement

   cout << endl;
   return 0;
}
```

代码片段 Ex3_09.cpp

## 工作原理

你在 `for` 循环的初始化部分创建并初始化两个变量，并在递增部分递增每个变量。你可以在这里创建任意多个变量，只要它们是相同类型即可。

你还可以在表示 `for` 循环测试部分（用于确定是否应继续）的第二个表达式中指定多个条件，并用逗号分隔，但这通常不太有用，因为只有最右侧的条件会影响循环何时结束。

每次递增 `i` 时，变量 `power` 的值通过将其自身相加而翻倍。这产生了我们要找的 2 的幂，因此程序产生以下输出。

| 0 | 1 |
| 1 | 2 |
| 2 | 4 |
| 3 | 8 |
| 4 | 16 |
| 5 | 32 |
| 6 | 64 |
| 7 | 128 |
| 8 | 256 |
| 9 | 512 |
| 10 | 1024 |

你使用在前一章中看到的 `setw()` 操纵器来整齐地对齐输出。你已包含 `iomanip` 头文件，并为 `std` 命名空间中的名称添加了 using 声明，因此可以在不限定名称的情况下使用 `setw()`。

## 试用：无限 for 循环

如果你省略指定 `for` 循环测试条件的第二个控制表达式，则该值被假定为 `true`，因此除非你提供其他退出方式，否则循环将无限期继续。事实上，如果你愿意，可以省略 `for` 后面括号中的所有表达式。这可能看起来不太有用，但事实恰恰相反。你经常会遇到这种情况：你想执行循环若干次，但事先不知道需要多少次迭代。

请看下面的示例：

```
// Ex3_10.cpp
// Using an infinite for loop to compute an average
#include <iostream>
using std::cin;
using std::cout;
using std::endl;

int main()
{
   double value(0.0);     // Value entered stored here
   double sum(0.0);       // Total of values accumulated here
   int i(0);              // Count of number of values
   char indicator('n');   // Continue or not?

   for(;;)                // Indefinite loop
   {
      cout << endl
           << "Enter a value: ";  // Read a value
      cin >> value;              // Increment count
      ++i;                       // Add current input to total
      sum += value;

      cout << endl
           << "Do you want to enter another value (enter y or n)? ";
      cin >> indicator;          // Read indicator
      if ((indicator == 'n') || ((indicator == 'N'))) // Exit from loop
         break;
   }

   cout << endl
        << "The average of the " << i
        << " values you entered is " << sum/i << "."
        << endl;
   return 0;
}
```

## 工作原理

该程序计算任意数量值的平均值。输入每个值后，你需要输入单个字符 y 或 n 来指示是否要输入另一个值。执行此示例的典型输出如下：

+   输入一个值：10
+   你想输入另一个值吗（输入 y 或 n）？y
+   输入一个值：20
+   你想输入另一个值吗（输入 y 或 n）？y
+   输入一个值：30
+   你想输入另一个值吗（输入 y 或 n）？n
+   你输入的 3 个值的平均值是 20。

在声明并初始化将要使用的变量后，你启动一个未指定任何表达式的 for 循环，因此这里没有结束循环的机制。紧随其后的块是要重复的循环体。

循环块执行三个基本操作：

- 读取一个值。
- 将从 cin 读取的值添加到 sum。
- 检查你是否要继续输入值。

块中的第一个操作是提示你输入，然后将一个值读入变量 value。你输入的值被添加到 sum，值的计数 i 递增。在 sum 中累加该值后，系统会询问你是否要输入另一个值，并提示你输入 'y' —— 如果已完成，则输入 'n'。你输入的字符存储在变量 indicator 中，用于在 if 语句中与 'n' 或 'N' 进行测试。如果都未找到，则循环继续；否则，执行 break。循环中 break 的效果类似于其在 switch 语句上下文中的效果。在此示例中，它通过将控制权转移到循环块右花括号之后的语句，立即退出循环。

最后，你输出输入的值的数量及其平均值，平均值通过 sum 除以 i 计算得出。当然，在计算之前，i 会被提升为 double 类型，正如你在第 2 章的类型转换讨论中所记得的那样。

## 使用 continue 语句

除了 break 之外，还有另一种语句可以用来影响循环的操作：continue 语句。它只需写成：

```
continue;
```

在循环中执行 continue 会立即开始下一次循环迭代，跳过循环体中剩余的任何语句。我可以用以下代码展示其工作原理：

```
#include <iostream>
using std::cin;
using std::cout;
using std::endl;
int main()
{
   int value(0), product(1);
   for(int i = 1; i <= 10; i++)
   {
      cout << "* Enter an integer: ";
      cin >> value;
      if(0 == value)
         continue;   // skip to next iteration
      product *= value;
}
```

