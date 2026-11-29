

## C++ 语言教程

输入数字
你输入了：
(0 结束): 12345
12345
(0 结束): 160277
160277
(0 结束): 0
0

do-while 循环通常用于循环结束条件在循环语句内部确定的情况，就像前面的例子一样，其中块内的用户输入用于确定循环是否结束。事实上，如果在前面的例子中你从不输入值 0，你可能会被无限期地提示输入更多数字。

## for 循环

其格式是：
for (initialization; condition; increase)
statement;

## C++ 语言教程

它的主要功能是在条件保持为真时重复执行语句，类似于 while 循环。但除此之外，for 循环提供了特定位置来包含初始化语句和增量语句。因此，这个循环专门设计用于执行带有计数器的重复操作，该计数器在每次迭代中初始化和增加。

它的工作方式如下：

1. 执行 initialization。通常它是计数器变量的初始值设置。这只执行一次。
2. 检查 condition。如果为真，循环继续；否则循环结束并跳过 statement（不执行）。
3. 执行 statement。像往常一样，它可以是单个语句，也可以是用花括号 { } 包围的块。
4. 最后，执行 increase 字段中指定的内容，循环返回到步骤 2。

下面是使用 for 循环的倒计时示例：

```
// countdown using a for loop

#include <iostream>
using namespace std;
int main ()
{
for (int n=10; n>0; n--) {
cout << n << ", ";
}
cout << "FIRE!\n";
return 0;
}
```

10, 9, 8, 7, 6, 5, 4, 3, 2, 1, FIRE!

初始化和增量字段是可选的。它们可以保持为空，但在所有情况下，它们之间的分号必须写出。例如，如果我们想指定无初始化和无增量，可以写：for (;n<10;)；或者如果我们想包含增量字段但无初始化（可能是因为变量之前已经初始化），可以写：for (;n<10;n++)。

可选地，使用逗号运算符 (,) 我们可以在 for 循环包含的任何字段中指定多个表达式，例如在初始化中。逗号运算符 (,) 是表达式分隔符，它用于在通常只期望一个表达式的地方分隔多个表达式。例如，假设我们想在循环中初始化多个变量：

```
for ( n=0, i=100 ; n!=i ; n++, i--
)
{
// whatever here...
}
```

如果 n 和 i 在循环内都未被修改，此循环将执行 50 次：n 从 0 开始，i 从 100 开始，条件是 n!=i（即 n 不等于 i）。因为 n 每次增加 1，i 每次减少 1，所以循环条件在第 50 次循环后变为假，此时 n 和 i 都将等于 50。

## C++ 语言教程

## 跳转语句。

## break 语句

使用 break 我们可以退出循环，即使其结束条件未满足。它可以用于结束无限循环，或强制在自然结束前结束循环。例如，我们将在自然结束前停止倒计时（也许是因为发动机检查失败？）：

```
// break loop example
#include <iostream>
using namespace std;
int main ()
{
  int n;
  for (n=10; n>0; n--)
  {
    cout << n << ", ";
    if (n==3)
    {
      cout << "countdown aborted!";
      break;
    }
  }
  return 0;
}
```

10, 9, 8, 7, 6, 5, 4, 3, countdown aborted!

## continue 语句

continue 语句会导致程序跳过当前迭代中循环的其余部分，仿佛已到达语句块的末尾，从而跳转到下一次迭代的开始。

例如，我们将在倒计时中跳过数字 5：

```
// continue loop example
#include <iostream>
using namespace std;
int main ()
{
for (int n=10; n>0; n--) {
if (n==5) continue;
cout << n << ", ";
}
cout << "FIRE!\n";
return 0;
}
```

10, 9, 8, 7, 6, 4, 3, 2, 1, FIRE!

## goto 语句

goto 允许对程序中的另一个点进行绝对跳转。应谨慎使用此功能，因为其执行会导致无条件跳转，忽略任何类型的嵌套限制。

目标点由标签标识，然后用作 goto 语句的参数。标签由有效标识符后跟冒号 (:) 组成。

一般来说，除了低级编程爱好者可能为其找到的用途外，此指令在结构化或面向对象编程中没有具体用途。例如，这是我们使用 goto 的倒计时循环：

## C++ 语言教程

```
// goto loop example
#include <iostream>
using namespace std;
int main ()
{
  int n=10;
  loop:
  cout << n << ", ";
  n--;
  if (n>0) goto loop;
  cout << "FIRE!\n";
  return 0;
}
```

10, 9, 8, 7, 6, 5, 4, 3, 2, 1, FIRE!

## exit 函数

exit 是在 cstdlib 库中定义的函数。

exit 的目的是使用特定退出代码终止当前程序。其原型是：

```
void exit (int exitcode);
```

exitcode 由某些操作系统使用，并可能被调用程序使用。按照惯例，退出代码 0 表示程序正常结束，任何其他值都表示发生了某些错误或意外结果。

## 选择结构：switch。

switch 语句的语法有点特殊。其目的是检查表达式的几个可能常量值。这与本节开头使用多个 if 和 else if 指令的串联所做的类似。其形式如下：

```
switch (expression)
{
case constant1:
group of statements 1;
break;
case constant2:
group of statements 2;
break;
.
.
.
default:
default group of statements
}
```

它的工作方式如下：switch 计算 expression 并检查它是否等同于 constant1，如果是，它将执行语句组 1，直到找到 break 语句。当找到此 break 语句时，程序将跳转到 switch 选择结构的末尾。

如果 expression 不等于 constant1，则将其与 constant2 进行检查。如果等于此，它将执行语句组 2，直到找到 break 关键字，然后跳转到 switch 选择结构的末尾。

最后，如果 expression 的值与之前指定的任何常量都不匹配（你可以包含任意数量的 case 标签来检查值），程序将执行 default: 标签后包含的语句（如果存在，因为它是可选的）。

© Ajay Kumar Tiwari 2015. 版权所有

## C++ 语言教程

以下两个代码片段的行为相同：

- switch 示例
- if-else 等效

**switch 示例：**
```
switch (x) {
case 1:
cout << "x is 1";
break;
case 2:
cout << "x is 2";
break;
default:
cout << "value of x unknown";
}
```

**if-else 等效：**
```
if (x == 1) {
cout << "x is 1";
}
else if (x == 2) {
cout << "x is 2";
}
else {
cout << "value of x unknown";
}
```

switch 语句在 C++ 语言中有点特殊，因为它使用标签而不是块。这迫使我们在希望为特定条件执行的语句组后放置 break 语句。否则，其余语句（包括对应其他标签的语句）也将执行，直到到达 switch 选择块的末尾或遇到 break 语句。

例如，如果我们在 case one 的第一组后没有包含 break 语句，程序不会自动跳转到 switch 选择块的末尾，而是会继续执行其余语句，直到遇到 break 指令或 switch 选择块的末尾。这使得为每个 case 的语句周围包含花括号 { } 变得不必要，并且对于表达式被评估的不同可能值，也可以有用地执行相同的指令块。例如：

```
switch (x) {
case 1:
case 2:
case 3:
cout << "x is 1, 2 or 3";
break;
default:
cout << "x is not 1, 2 nor 3";
}
```

请注意，switch 只能用于将表达式与常量进行比较。因此，我们不能将变量作为标签（例如 case n:，其中 n 是变量）或范围（case 1...3:），因为它们不是有效的 C++ 常量。

如果需要检查范围或非常量值，请使用 if 和 else if 语句的串联。

