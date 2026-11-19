

(line 13). 将十进制数除以16，从数字中移除一个十六进制数字（第25行）。当剩余的十进制数变为0时，循环结束。该循环将0到15之间的hexValue转换为十六进制字符。如果hexValue在0到9之间，则将其转换为static_cast<char>(hexValue + '0')（第21行）。回顾一下，当将字符与整数相加时，计算中使用字符的ASCII码。例如，如果hexValue是5，static_cast<char>(hexValue + '0')返回字符5（第21行）。同样，如果hexValue在10到15之间，则将其转换为static_cast<char>(hexValue - 10 + 'A')（第22行）。例如，如果hexValue是11，static_cast<char>(hexValue - 10 + 'A')返回字符B。

- 5.23 如果在第17行的清单5.10中将n1和n2替换为n1 / 2和n2 / 2，程序还能正常工作吗？
- 5.24 在清单5.13中，如果在第21行将代码static_cast<char>(hexValue + '0')更改为hexValue + '0'，是否正确？
- 5.25 在清单5.13中，对于十进制数245，循环体执行多少次？对于十进制数3245，循环体执行多少次？

## 5.9 关键字break和continue

break和continue关键字在循环中提供额外的控制。

**教学提示** break和continue两个关键字可以用于循环语句中，以提供额外的控制。在某些情况下，使用break和continue可以简化编程。然而，过度使用或不当使用它们会使程序难以阅读和调试。（给教师的提示：你可以跳过本节，而不会影响学生对本书其余部分的理解。）

你已在switch语句中使用了break关键字。你也可以在循环中使用break来立即终止循环。清单5.14展示了一个程序，以演示在循环中使用break的效果。

### 清单 5.14 TestBreak.cpp

```cpp
#include <iostream>

using namespace std;

int main()
{
   int sum = 0;
   int number = 0;

while (number < 20)
{
   number++;
   sum += number;
   if (sum >= 100)
      break;
}

   cout << "The number is " << number << endl;
   cout << "The sum is " << sum << endl;

   return 0;
}
```

![](img/ee1edca5e149dc7b6a059a942086b278_210_0.png)

该程序按顺序将1到20的整数添加到sum中，直到sum大于或等于100。如果没有第13-14行，该程序将计算1到20的数字之和。但有了第13-14行，当sum变为大于或等于100时，循环终止。如果没有第13-14行，输出将是

![](img/ee1edca5e149dc7b6a059a942086b278_210_1.png)

你也可以在循环中使用continue关键字。遇到continue时，它结束当前迭代。程序控制转到循环体的末尾。换句话说，continue跳出一次迭代，而break关键字跳出一个循环。清单5.15中的程序展示了在循环中使用continue的效果。

### 清单 5.15 TestContinue.cpp

```cpp
#include <iostream>
using namespace std;
int main()
{
   int sum = 0;
   int number = 0;
   while (number < 20)
   {
      number++;
      if (number == 10 || number == 11)
         continue;
      sum += number;
   }
   cout << "The sum is " << sum << endl;
   return 0;
}
```

![](img/ee1edca5e149dc7b6a059a942086b278_210_2.png)

该程序将1到20的整数（除了10和11）添加到sum中。当number变为10或11时，执行continue语句。continue语句结束当前迭代，因此循环体中其余的语句不会被执行；因此，当number为10或11时，它不会被添加到sum中。如果没有第12-13行，输出将如下：

![](img/ee1edca5e149dc7b6a059a942086b278_210_3.png)

在这种情况下，所有数字都被添加到`sum`中，即使`number`是10或11。因此，结果是210。

**注意**
`continue`语句始终位于循环内部。在`while`和`do-while`循环中，循环继续条件在`continue`语句之后立即求值。在`for`循环中，每次迭代后的操作先执行，然后在`continue`语句之后立即求值循环继续条件。

你始终可以编写一个不在循环中使用`break`或`continue`的程序。参见检查点5.28。一般来说，如果使用`break`和`continue`能简化编码并使程序易于阅读，那么使用它们是合适的。

假设你需要编写一个程序，找出整数`n`（假设`n >= 2`）除了1之外的最小因子。你可以使用`break`语句编写简单直观的代码，如下所示：

```cpp
int factor = 2;
while (factor < n) {
    if (n % factor == 0)
        break;
    factor++;
}
cout << "The smallest factor other than 1 for "
     << n << " is " << factor << endl;
```

你可以不使用`break`重写代码，如下所示：

```cpp
bool found = false;
int factor = 2;
while (factor < n && !found) {
    if (n % factor == 0)
        found = true;
    else
        factor++;
}
cout << "The smallest factor other than 1 for "
     << n << " is " << factor << endl;
```

显然，`break`语句使这个程序更简单、更易于阅读。但是，你应谨慎使用`break`和`continue`。过多的`break`和`continue`语句会产生具有多个退出点的循环，并使程序难以阅读。

**注意**
包括C++在内的一些编程语言具有`goto`语句。`goto`语句会不加区分地将控制转移到程序中的任何语句并执行它。这会使你的程序容易出错。C++中的`break`和`continue`语句与`goto`语句不同。它们只在循环或switch语句中操作。`break`语句跳出循环，而`continue`语句跳出循环中的当前迭代。

5.26 关键字`break`的用途是什么？关键字`continue`的用途是什么？以下程序会终止吗？如果会，给出输出。

```cpp
int balance = 1000;
while (true)
{
   if (balance < 9)
      break;
   balance = balance - 9;
}

cout << "Balance is " <<
   balance << endl;
```

```cpp
int balance = 1000;
while (true)
{
   if (balance < 9)
      continue;
   balance = balance - 9;
}

cout << "Balance is " <<
   balance << endl;
```

5.27 左侧的for循环被转换为右侧的while循环。哪里出错了？请纠正。

```cpp
for (int i = 0; i < 4; i++)
{
   if (i % 3 == 0) continue;
   sum += i;
}
```

```cpp
int i = 0;
while (i < 4)
{
   if (i % 3 == 0) continue;
   sum += i;
   i++;
}
```

5.28 不使用break和continue，重写清单5.14和5.15中的程序TestBreak和TestContinue。

5.29 在以下循环中执行(a)中的break语句后，哪条语句会被执行？显示输出。在以下循环中执行(b)中的continue语句后，哪条语句会被执行？显示输出。

```cpp
for (int i = 1; i < 4; i++)
{
   for (int j = 1; j < 4; j++)
   {
      if (i * j > 2)
         break;
      cout << i * j << endl;
   }
   cout << i << endl;
}
```

```cpp
for (int i = 1; i < 4; i++)
{
   for (int j = 1; j < 4; j++)
   {
      if (i * j > 2)
         continue;
      cout << i * j << endl;
   }
   cout << i << endl;
}
```

## 5.10 案例研究：检查回文

本节介绍一个测试字符串是否为回文的程序。

如果一个字符串正向和反向读取都相同，则它是回文。例如，单词"mom"、"dad"和"noon"都是回文。

如何编写程序来检查字符串是否为回文？一种解决方案是检查字符串中的第一个字符是否与最后一个字符相同。如果是，则检查第二个字符是否与倒数第二个字符相同。此过程持续进行，直到发现不匹配或检查了字符串中的所有字符（如果字符串具有奇数个字符，则中间字符除外）。

