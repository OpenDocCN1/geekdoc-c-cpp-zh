

点击此处查看代码图像

```
What triangular number do you want?
12
Triangular number 12 is 78
What triangular number do you want?
25
Triangular number 25 is 325
What triangular number do you want?
50
Triangular number 50 is 1275
What triangular number do you want?
75
Triangular number 75 is 2850
What triangular number do you want?
83
Triangular number 83 is 3486
```

该程序由两层 for 语句组成。最外层的 for 语句如下：

点击此处查看代码图像

```
for ( counter = 1; counter <= 5; ++counter )
```

这指定程序循环将被精确执行五次。counter 的值最初设置为 1，并每次加 1，直到它不再小于或等于 5（换句话说，直到它达到 6）。

与之前的程序示例不同，变量 counter 在程序的其他任何地方都没有被使用。它的功能仅作为 for 语句中的循环计数器。尽管如此，因为它是一个变量，你必须在程序中声明它。

程序循环实际上由所有剩余的程序语句组成，如大括号所示。如果你将其概念化为以下方式，你可能更容易理解该程序的运行方式：

点击此处查看代码图像

```
For 5 times
{
   Get the number from the user.
   Calculate the requested triangular number.
   Display the results.
}
```

前文中称为“计算请求的三角数”的循环部分，实际上包括将变量 triangularNumber 的值设置为 0，加上计算三角数的 for 循环。因此，一个 for 语句实际上包含在另一个 for 语句之中。在 Objective-C 中这是完全有效的，嵌套可以继续到任何所需的层级。

在处理更复杂的程序结构（例如嵌套 for 语句）时，正确使用缩进变得更加关键。乍一看，你可以轻松确定哪些语句包含在每个 `for` 语句中。

## for 循环变体

在结束对 `for` 循环的讨论之前，我们应该提及在形成此循环时允许的一些语法变体。在编写 `for` 循环时，你可能会发现你想在循环开始前初始化多个变量，或者你可能希望在每次循环中求值多个表达式。你可以在 `for` 循环的任何字段中包含多个表达式，只要用逗号分隔这些表达式即可。例如，在以下开始的 `for` 语句中

![](img/5c938370611bc26a999128688b854a97_96_0.png)

```
for ( i = 0, j = 0; i < 10; ++i )
...
```

`i` 的值被设置为 `0`，`j` 的值被设置为 `0`，在循环开始前。两个表达式 `i = 0` 和 `j = 0` 彼此之间用逗号分隔，且两个表达式都被视为循环 `init_expression` 字段的一部分。另一个例子是，以下开始的 `for` 循环

![](img/5c938370611bc26a999128688b854a97_96_1.png)

```
for ( i = 0, j = 100; i < 10; ++i, j -= 10 )
...
```

设置了两个索引变量：`i` 和 `j`，在循环开始前分别被初始化为 `0` 和 `100`。每次循环体执行后，`i` 的值加 `1`，`j` 的值减 `10`。

正如你可能需要在 `for` 语句的特定字段中包含多个表达式一样，你也可能需要从语句中省略一个或多个字段。你可以通过简单地省略所需字段并用分号标记其位置来做到这一点。`for` 语句中省略字段的最常见应用是不需要求值任何初始表达式时。在这种情况下，你可以简单地将 `init_expression` 字段留空，只要仍然包含分号即可：

```
for ( ; j != 100; ++j )
...
```

如果 `j` 在进入循环前已被设置为某个初始值，则可能会使用此语句。

省略 `looping_condition` 字段的 `for` 循环实际上设置了一个无限循环——即理论上将永远执行的循环。只要使用其他手段退出循环（例如执行 `return`、`break` 或 `goto` 语句，如本书后面所述），就可以使用此类循环。

你还可以在 `for` 循环内的初始表达式中定义变量。这是使用我们过去定义变量的典型方式完成的。例如，以下可用于设置一个 `for` 循环，其中整数变量 counter 既被定义又被初始化为值 `1`，如下所示：

![](img/5c938370611bc26a999128688b854a97_96_2.png)

```
for ( int counter = 1; counter <= 5; ++counter )
```

变量 `counter` 仅在 `for` 循环执行期间可用（它被称为 `local` 变量），不能在循环外部访问。

最后一个 `for` 循环变体，用于对对象集合执行所谓的 _快速枚举_，将在第 15 章“数字、字符串和集合”中详细描述。

## while 语句

`while` 语句进一步扩展了 Objective-C 语言的循环功能。此常用结构的语法如下：

```
while ( expression )
    program statement
```

括号内指定的 _表达式_ 将被求值。如果 _表达式_ 求值的结果为 true，则紧随其后的 _程序语句_ 将被执行。执行此语句（或语句，如果用大括号括起来）后，_表达式_ 将再次求值。如果求值结果为 true，则 _程序语句_ 将再次执行。此过程将持续，直到 _表达式_ 最终求值为 false，此时循环终止。程序执行随后将继续执行 _程序语句_ 之后的语句。

作为其用法的示例，以下程序设置了一个 `while` 循环，该循环仅从 1 计数到 5。

### 程序 5.6

点击此处查看代码图像

```
// This program introduces the while statement

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int count = 1;

        while ( count <= 5 ) {
            NSLog (@"%i", count);
            ++count;
        }
    }

    return 0;
}
```

### 程序 5.6 输出

```
1
2
3
4
5
```

程序最初将 `count` 的值设置为 1；然后 `while` 循环开始执行。因为 `count` 的值小于或等于 5，所以紧随其后的语句将被执行。大括号将 `NSLog` 语句和递增 `count` 的语句都定义为 `while` 循环的主体。从程序的输出中，你可以看到该循环被执行五次，或者直到 `count` 的值达到 5。

你可能从这个程序中意识到，你可以很容易地使用 `for` 语句来完成相同的任务。事实上，`for` 语句始终可以翻译成等效的 `while` 语句，反之亦然。例如，一般的 `for` 语句

点击此处查看代码图像

```
for ( init_expression; loop_condition; loop_expression )
    program statement
```

可以等价地表示为 `while` 语句的形式，如下所示：

```
init_expression;
while ( loop_condition )
{
    program statement
    loop_expression;
}
```

当你熟悉 `while` 语句的使用后，你将更好地了解在什么情况下使用 `while` 语句更合理，以及在什么情况下应该使用 `for` 语句。一般来说，执行预定次数的循环是实现为 `for` 语句的首选候选。此外，如果初始表达式、循环表达式和循环条件都涉及同一个变量，那么 `for` 语句可能是正确的选择。

下一个程序提供了 `while` 语句用法的另一个示例。该程序计算两个整数值的最大公约数。两个整数的最大公约数（此后我们将其缩写为 gcd）是能均匀整除这两个整数的最大整数值。例如，10 和 15 的 gcd 是 5，因为 5 是均匀整除 10 和 15 的最大整数。

可用于求得两个任意整数最大公约数的过程或算法，基于欧几里得在公元前300年左右最初开发的过程。它可以陈述如下：

- 问题：找出两个非负整数 u 和 v 的最大公约数。
- 步骤 1：如果 v 等于 0，则我们完成，且 gcd 等于 u。
- 步骤 2：计算 temp = u % v，u = v，v = temp，并返回步骤 1。

不要担心之前算法的工作细节；只要相信它即可。我们在这里更关注开发一个查找最大公约数的程序，而不是分析算法的工作原理。

在用算法表达查找最大公约数问题的解决方案后，开发计算机程序变得简单得多。对算法步骤的分析表明，只要 v 的值不等于 0，步骤 2 就会重复执行。这一认识导致使用 `while` 语句在 Objective-C 中自然地实现此算法。

程序 5.7 查找用户输入的两个非负整数值的 gcd。

