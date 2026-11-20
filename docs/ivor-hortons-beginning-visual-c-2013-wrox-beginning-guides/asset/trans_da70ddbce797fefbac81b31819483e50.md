

else
    cout << "We have coffee, but not donuts";
else
if ('y' == tea)
    cout << "We have no coffee, but we have tea, and maybe donuts... ";
else
    cout << "No tea or coffee, but maybe donuts... ";
```

这里的逻辑即使在正确缩进的情况下也不那么明显。不需要花括号。你之前看到的规则验证了每个 else 都属于正确的 if，但如果你包含它们，会清晰得多：

```
if ('y' == coffee)
{
    if ('y' == donuts)
        cout << "We have coffee and donuts.";
    else
        cout << "We have coffee, but not donuts";
}
else
{
    if ('y' == tea)
        cout << "We have no coffee, but we have tea, and maybe donuts... ";
    else
        cout << "No tea or coffee, but maybe donuts... ";
}
```

在程序中处理这种逻辑有更好的方法。如果你把足够多的嵌套 if 放在一起，几乎可以保证某处会出错。下一节将帮助简化事情。

## 逻辑运算符和表达式

正如你刚才看到的，在有两个或多个相关条件时使用 if 可能有点麻烦。我们在查找咖啡和甜甜圈时尝试了我们的 if 技巧，但在实际中，你可能想要测试更复杂的条件。

逻辑运算符提供了一种简洁而简单的解决方案。使用逻辑运算符，你可以将一系列比较组合成一个逻辑表达式，因此无论条件集有多复杂，你几乎只需要一个 if，只要最终决定归结为两种可能性之一——真或假。

你只有三个逻辑运算符：

| 运算符 | 描述 |
| :--- | :--- |
| `&&` | 逻辑与 |
| `||` | 逻辑或 |
| `!` | 逻辑非（NOT） |

## 逻辑与

当你有两个条件都必须为真才能得到真结果时，会使用 AND 运算符 &&。你想要既富有又健康。因此，当两个操作数的值都为 true 时，&& 运算符产生 true 结果，否则产生 false。

当你测试一个字符以确定它是否为大写字母时，可以使用 && 运算符；被测试的值必须同时大于等于 'A' 且小于等于 'Z'。两个条件都必须返回 true，该值才是大写字母。

> 注意 与之前一样，使用逻辑运算符组合的条件可能返回数值。请记住，非零值转换为 true；零转换为 false。

以存储在 char 变量 letter 中的值为例，你可以用只包含一个 if 和 && 运算符的测试来替代使用两个 if 的测试：

```
if((letter >= 'A') && (letter <= 'Z'))
    cout << "This is a capital letter.";
```

if 条件表达式内部的括号确保比较操作首先执行，从而使语句更清晰。在这里，只有当由 && 运算符组合的两个条件都为 true 时，才会执行输出语句。

> 注意 如果 && 运算符的左操作数为 false，则不会对右操作数求值。如果右操作数是可以改变某些内容的表达式（例如涉及 ++ 或 -- 运算符的表达式），则这一点非常重要。例如，在表达式 x>=5 && ++n<10 中，如果 x 小于 5，则 n 不会递增。

## 逻辑或

当你有两个条件，只要其中一个或两个都为真就希望得到 true 结果时，适用 OR 运算符 ||。例如，如果你的年收入至少为 100,000 美元，或者你持有 1,000,000 美元现金，银行可能会认为你有资格获得贷款。可以使用以下 if 进行测试：

```
if((income >= 100000.00) || (capital >= 1000000))
    cout << "How much would you like to borrow, Sir?";
```

当其中一个或两个条件都为真时，会出现这个讨好的回应。（更好的回应可能是，“你为什么想要借钱？”银行只有在你不需要钱的时候才借钱给你，这很奇怪。）

只有当两个操作数都为 false 时，|| 运算符才会产生 false 结果。

> **注意** 如果 || 运算符的左操作数为 true，则不会对右操作数求值。例如，在表达式 x >= 5 || ++n<10 中，如果 x 大于或等于 5，则变量 n 不会递增。

## 逻辑非

第三个逻辑运算符 ! 接受一个 bool 类型的操作数并反转其值。因此，如果变量 test 的值为 true，则 !test 为 false；如果 test 为 false，则 !test 为 true。以简单表达式为例，如果 x 的值为 10，则表达式 !(x > 5) 的求值结果为 false，因为 x > 5 为 true。

你也可以将 ! 运算符应用于查尔斯·狄更斯喜爱的一个表达式中：

```
!(income > expenditure)
```

如果此表达式为 true，结果就是悲惨的，至少在银行开始拒付你的支票时是这样。

最后，你可以将 ! 运算符应用于其他基本数据类型。假设你有一个名为 rate 的 float 类型变量，其值为 3.2。出于某种原因，你可能想要验证 rate 的值非零，在这种情况下，可以使用表达式：

```
!(rate)
```

## 尝试一下：组合逻辑运算符

你可以随心所欲地组合条件表达式和逻辑运算符，程度任你掌握。例如，只需一个 if，你就可以构建一个测试，用于判断变量是否包含一个字母。让我们将其作为一个可运行的示例：

```
// Ex3_03.cpp
// Testing for a letter using logical operators
#include <iostream>
using std::cin;
using std::cout;
using std::endl;

int main()
{
   char letter {};                                  // Store input in here
   cout << endl
        << "Enter a character: ";
   cin >> letter;

   if(((letter >= 'A') && (letter <= 'Z')) ||
      ((letter >= 'a') && (letter <= 'z')))         // Test for alphabetic
      cout << endl
       << "You entered a letter." << endl;
   else
```

```
cout << endl
<< "You didn't enter a letter." << endl;
return 0;
}
```

## 工作原理

这与 Ex3_01.cpp 的开始方式相同，在提示输入后读取一个字符。程序有趣的部分在于 `if` 语句的条件。它由两个用 `||`（OR）运算符组合的逻辑表达式组成，因此如果其中任何一个为 `true`，条件就返回 `true` 并显示以下消息：

你输入了一个字母。

如果两个逻辑表达式都为 false，则执行 `else` 语句，显示此消息：

你没有输入字母。

每个逻辑表达式使用 `&&`（AND）运算符组合一对比较，因此如果表达式要为 `true`，两个比较都必须返回 `true`。如果输入是大写字母，第一个逻辑表达式返回 `true`；如果输入是小写字母，第二个逻辑表达式返回 `true`。

## 条件运算符

条件运算符有时被称为三元运算符，因为它涉及三个操作数。通过查看示例来最好地理解它。假设你有两个变量 `a` 和 `b`，并想将 `a` 和 `b` 中的最大值赋给第三个变量 `c`。你可以使用以下语句：

```
c = a > b ? a : b; // Set c to the maximum of a or b
```

条件运算符的第一个操作数必须是一个结果为 `bool` 值（`true` 或 `false`）的表达式，在此例中为 `a > b`。如果该表达式返回 `true`，则选择第二个操作数（在此例中为 `a`）作为操作结果的值。如果第一个参数返回 `false`，则选择第三个操作数（在此例中为 `b`）作为操作结果的值。因此，`a > b ? a : b` 的结果是：如果 `a` 大于 `b`，则为 `a`；否则为 `b`。此值通过赋值操作存储在 `c` 中。在此赋值语句中使用条件运算符相当于以下 `if` 语句：

```
if(a > b)
    c = a;
else
    c = b;
```

条件运算符可以一般地写为：

```
condition ? expression1 : expression2
```

