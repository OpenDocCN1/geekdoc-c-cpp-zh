

```cpp
#include <iostream>
using std::cin;
using std::cout;
using std::endl;
int main()
{
   char letter {};
   cout << endl
      << "Enter a small letter: ";
   cin >> letter;
   switch (letter >= 'a' && letter <= 'z')
   {
      case 'a': case 'e': case 'i': case 'o': case 'u':
         cout << endl << "You entered a vowel.";
         break;
      case 0:
         cout << endl << "That is not a small letter.";
         break;
      default: cout << endl << "You entered a consonant.";
   }
   cout << endl;
   return 0;
}
```

### 工作原理

在此示例中，switch 中的表达式更为复杂。如果输入的字符不是小写字母，则表达式

```cpp
(letter >= 'a' && letter <= 'z')
```
的值为 false；否则其值为 true。因为 letter 与此表达式相乘，逻辑表达式的值会被转换为整数——如果逻辑表达式为 false 则为 0，如果为 true 则为 1。因此，如果未输入小写字母，switch 表达式的值为 0；如果输入了，则其值为 letter 的值。每当 letter 中存储的字符代码不表示小写字母时，就会执行 case 0 标签后面的语句。

如果输入了小写字母，switch 表达式的值与 letter 相同；因此，对于所有对应元音的值，会执行紧跟在元音值标签序列之后的输出语句。对于任何元音，都会执行相同的语句，因为一旦选中这些 case 标签之一，后续语句将一直执行直到遇到 break 语句。你可以看到，通过在要执行的语句之前依次编写多个 case 标签，可以为多种不同的情况采取同一操作。如果输入的是小写辅音字母，则会执行 default 分支。

## 无条件分支

if 语句让你可以根据指定条件，灵活地选择执行哪一组语句，因此语句的执行序列会随程序中数据的值而变化。相比之下，goto 语句是一种粗糙的工具。它使你能够无条件地跳转到指定的程序语句。要跳转到的语句必须由语句标签标识，该标签是一个按照与变量名相同的规则定义的标识符。其后跟一个冒号，并放置在需要加标签的语句之前。下面是一个带标签语句的示例：

```cpp
myLabel: cout << "myLabel branch has been activated" << endl;
```

该语句的标签为 myLabel，无条件跳转到该语句可写作：

```cpp
goto myLabel;
```

只要有可能，你应尽量避免在程序中使用 goto。它们往往会鼓励编写晦涩难懂的代码，这类代码极难跟踪。

> **注意** 从理论上讲，程序中 goto 是多余的——总有替代 goto 的方法——因此相当一部分程序员认为你永远不应该使用它。我并不赞同这种极端观点。毕竟，它是一条合法的语句，而且在某些情况下使用它很方便，例如当你需要从深层嵌套的循环中退出时（你将在下一节中学习循环）。不过，我建议你只有在看到它相对于其他可用选项具有明显优势时才使用它；否则，你可能会得到晦涩难懂、容易出错的代码，这种代码难以理解，更难以维护。

## 重复执行语句块

重复执行一组语句的能力是大多数应用程序的基础。如果没有这一能力，组织在每次雇佣新员工时都需要修改工资程序，而你每次想玩自己喜欢的游戏时都需要重新加载它。因此，让我们先了解循环的工作原理。

## 什么是循环？

循环会在给定条件下执行一系列语句。你可以使用目前已学习的语句编写循环。你只需要一个 `if` 和令人生畏的 `goto`。请看下面的示例：

```cpp
// Ex3_07.cpp
// Creating a loop with an if and a goto
#include <iostream>
using std::cout;
using std::endl;

int main()
{
   int i{}, sum{};
   const int max {10};

loop:
   sum += i;                                // Add current value of i to sum
   if(++i <= max)
      goto loop;                            // Go back to loop until i = 11

   cout << endl
      << " sum = " << sum << endl
      << " i = " << i << endl;
   return 0;
}
```

此示例累加 1 到 10 的整数之和。第一次执行语句序列时，i 的初始值为 1，并被加到 sum 中（sum 初始值为零）。在 if 语句中，i 递增为 2，只要 i 小于或等于 max，就会发生无条件跳转到 loop，此时 i（现为 2）的值被加到 sum 中。此过程持续进行，每次 i 都会递增并加到 sum 中，直到最后，当 i 在 if 中递增到 11 时，不再执行返回跳转。如果你运行此示例，将得到以下输出：

```
sum = 55
i = 11
```

这非常清楚地展示了循环的工作原理；然而，它使用了 goto 并在程序中引入了标签，这两者都应尽量避免。你可以使用专门用于编写循环的 for 语句来实现相同的功能，甚至更多。

## 尝试使用 for 循环

你可以使用所谓的 for 循环重写上一个示例：

```cpp
// Ex3_08.cpp
// Summing Integers with a for loop
#include <iostream>

using std::cout;
using std::endl;

int main()
{
    int i (1), sum {};
    const int max (10);

    for (i = 1; i <= max; i++)      // Loop specification
        sum += i;                   // Loop statement

    cout << endl
         << "sum = " << sum << endl
         << "i = " << i << endl;

    return 0;
}
```

### 工作原理

如果你编译并运行此代码，将得到与上一个示例完全相同的输出，但这里的代码简单得多。决定循环运行方式的条件出现在关键字 `for` 后面的括号中。括号内由分号分隔的三个表达式：

- 第一个表达式在开始时只执行一次，用于设置循环的初始条件。在此示例中，它将 `i` 设置为 1。

- 第二个表达式是一个逻辑表达式，用于确定是否应继续执行循环语句（或语句块）。如果第二个表达式为 `true`，则循环继续执行；当其为 `false` 时，循环结束，执行继续转到循环后面的语句。在此示例中，只要 `i` 小于或等于 `max`，就会执行下一行的循环语句。

- 第三个表达式在循环语句（或语句块）执行后求值，在此示例中，它在每次迭代时递增 `i`。求值此表达式后，会再次求值第二个表达式，以查看循环是否应继续。

此循环与 Ex3_07.cpp 中的版本不完全相同。你可以在两个程序中都将 `max` 的值设置为 0 并再次运行来验证这一点；然后，你会发现 Ex3_07.cpp 中 `sum` 的值为 1，而 Ex3_08.cpp 中为 0，且 `i` 的值也不同。原因在于，`if` 版本的程序总是至少执行一次循环，因为你要在最后才检查条件。`for` 循环不会这样做，因为条件在开头就被检查。

`for` 循环的一般形式为：

```cpp
for (initializing_expression ; test_expression ; increment_expression)
    loop_statement;
```

当然，`loop_statement` 可以是单条语句，也可以是花括号之间的语句块。执行 `for` 循环时的事件序列如图 3-3 所示。

