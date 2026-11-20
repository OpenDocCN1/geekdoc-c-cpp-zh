

只有当咖啡测试的结果为真时，才会执行甜甜圈测试，因此消息在每种情况下都反映正确的情况；不过，这很容易让人混淆。如果你用错误的缩进写出几乎相同的代码，就可能陷入错误的结论：

```cpp
if ('y' == coffee)
    if ('y' == donuts)
        cout << "We have coffee and donuts.";
else
    cout << "We have no coffee..."; // Wrong!
```

这里的错误很容易看出来，但对于更复杂的 if 结构，你需要牢记关于哪个 if 拥有哪个 else 的规则。

> 注意 else 总是属于最近的、尚未被另一个 else 占用的前一个 if。

当事情看起来有点复杂时，你可以应用这条规则来理清思路。在编写自己的程序时，你始终可以使用花括号来让情况更清晰。在如此简单的情况下这并非真正必要，但你可以将最后一个示例写成如下形式：

```cpp
if ('y' == coffee)
{
    if ('y' == donuts)
        cout << "We have coffee and donuts.";
    else
        cout << "We have coffee, but not donuts";
}
```

这样应该非常清楚。既然你已经了解了规则，理解 if 嵌套在 if-else 中的情况就变得容易了。

```cpp
if ('y' == coffee)
    if ('y' == donuts)
        cout << "We have coffee and donuts.";
else
    if ('y' == tea)
        cout << "We have tea, but not coffee";
```

在这里，花括号是必不可少的。如果你省略它们，else 将属于第二个 if（即查找甜甜圈的那个 if）。在这种情况下，很容易忘记包含花括号，从而创建一个可能难以发现的错误。带有这种错误的程序可以正常编译，甚至有时会产生正确的结果。

如果在这个示例中移除了花括号，只有当 coffee 和 donuts 都等于 'y' 时才能得到正确的结果，这样 if ('y' == tea) 检查就不会被执行。

在这里，你将看到 if-else 语句嵌套在 if-else 语句中。即使只有一层嵌套，这也可能变得非常混乱。

```cpp
if ('y' == coffee)
    if ('y' == donuts)
        cout << "We have coffee and donuts.";
    else
        cout << "We have coffee, but not donuts";
else
    if ('y' == tea)
        cout << "We have no coffee, but we have tea, and maybe donuts...";
    else
        cout << "No tea or coffee, but maybe donuts...";
```

即使有正确的缩进，这里的逻辑也不那么明显。不需要花括号，因为你之前看到的规则验证了每个 else 都属于正确的 if，但如果你包含它们，看起来会清晰一些。

```cpp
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
        cout << "We have no coffee, but we have tea, and maybe donuts...";
    else
        cout << "No tea or coffee, but maybe donuts...";
    }
```

在程序中处理这种逻辑有更好的方法。如果你把足够多的嵌套 if 放在一起，几乎可以保证某处会出错。接下来的部分将帮助简化事情。

## 逻辑运算符和表达式

正如你刚才看到的，在有两个或多个相关条件时使用 if 语句可能有点麻烦。我们在查找咖啡和甜甜圈时尝试了我们的 if 技巧，但在实际中，你可能想要测试更复杂的条件。

逻辑运算符提供了一个整洁且简单的解决方案。使用逻辑运算符，你可以将一系列比较组合成一个单一的逻辑表达式，因此无论条件集有多复杂，你最终只需要一个 if，只要决定最终归结为两种可能性之一——真或假。

你只有三个逻辑运算符：

| | |
|---|---|
| `&&` | 逻辑 AND |
| `||` | 逻辑 OR |
| `!` | 逻辑否定（NOT） |

## 逻辑 AND

当你有两个条件都必须为 `true` 才能得到真结果时，会使用 AND 运算符 `&&`。你想要既富有又_且_健康。因此，当两个操作数的值都为 `true` 时，`&&` 运算符产生结果 `true`，否则为 `false`。

当你测试一个字符以确定它是否为大写字母时，可以使用 `&&` 运算符；被测试的值必须既大于或等于 `'A'` 且小于或等于 `'Z'`。两个条件都必须返回 `true`，该值才是大写字母。

**注意** 与之前一样，你使用逻辑运算符组合的条件可能返回数值。请记住，在这种情况下，非零值转换为 `true`；零转换为 `false`。

以存储在 `char` 变量 `letter` 中的值为例，你可以将使用两个 `if` 的测试替换为仅使用一个 `if` 和 `&&` 运算符的测试：

```cpp
if((letter >= 'A') && (letter <= 'Z'))
    cout << "This is a capital letter.";
```

`if` 条件表达式内部的括号确保比较操作首先执行，没有任何疑问，这使得语句更清晰。这里，输出语句仅在由 `&&` 运算符组合的 _两个_ 条件都为 `true` 时才会执行。

**注意** 如果 `&&` 运算符的左操作数为 `false`，则不会对右操作数求值。如果右操作数是可以改变某些内容的表达式（例如涉及 `++` 或 `--` 运算符的表达式），这一点就很重要。例如，在表达式 `x>=5 && ++n<10` 中，如果 `x` 小于 5，则 `n` 不会递增。

## 逻辑 OR

当你有两个条件，并且希望只要其中一个或两个都为真就得到 `true` 结果时，适用 OR 运算符 `||`。例如，如果你的年收入至少为 100,000 美元，或者你持有 1,000,000 美元现金，可能会被银行认为有资格获得贷款。可以使用以下 `if` 来测试：

```cpp
if((income >= 100000.00) || (capital >= 1000000.00))
    cout << "How much would you like to borrow, Sir (grovel, grovel)?";
```

当其中一个或两个条件为真时，就会出现这个讨好的回复。（更好的回复可能是，“你_为什么_想要借款？”银行只有在你不需要钱的时候才借钱给你，这很奇怪。）

只有当两个操作数都为 `false` 时，使用 `||` 运算符才会得到 `false` 结果。

**注意** 如果 `||` 运算符的左操作数为 true，则不会对右操作数求值。例如，在表达式 `x>5 || ++n<10` 中，如果 `x` 大于或等于 5，则变量 `n` 不会递增。

## 逻辑 NOT

第三个逻辑运算符 `!` 采用一个类型为 `bool` 的操作数并反转其值。因此，如果变量 `test` 的值为 true，则 `!test` 为 false；如果 `test` 为 false，则 `!test` 为 true。以简单表达式为例，如果 `x` 的值为 10，请考虑表达式

```cpp
!(x > 5)
```

结果是 false，因为 `x > 5` 为 true。

你也可以在查尔斯·狄更斯喜爱的表达式中应用 `!` 运算符：

```cpp
!(income > expenditure)
```

如果这个表达式为 true，结果就是痛苦，至少在银行开始拒付你的支票时是这样。

最后，你可以将 `!` 运算符应用于其他基本数据类型。假设你有一个名为 `rate` 的变量，类型为 `float`，值为 3.2。出于某种原因，你可能想要验证 `rate` 的值非零，在这种情况下，你可以使用表达式：

```cpp
!(rate)
```

值 3.2 非零，因此转换为 `bool` 值 `true`，所以这个表达式的结果是 `false`。

## 试一试：组合逻辑运算符

你可以随心所欲地组合条件表达式和逻辑运算符，程度由你决定。例如，仅使用一个 `if`，你就可以构建一个测试，以判断变量是否包含一个字母。让我们将其作为一个可运行的示例来编写：

```cpp
// Ex3_03.cpp
// Testing for a letter using logical operators
#include <iostream>
using std::cin;
using std::cout;
using std::endl;

int main()
{
   char letter[0];      // Store input in here
```

![](img/cd2ccde59e96c04ece6f9813fb59cffa_173_0.png)

