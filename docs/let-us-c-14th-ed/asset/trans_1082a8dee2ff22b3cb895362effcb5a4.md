

int main()
{
    int i = 2;
    switch (i)
    {
    case 1:
        printf("I am in case 1\n");
        break;
    case 2:
        printf("I am in case 2\n");
        break;
    case 3:
        printf("I am in case 3\n");
        break;
    default:
        printf("I am in default\n");
    }
    return 0;
}

该程序的输出为：

我在 case 2 中

为了更好地理解，switch 的操作以流程图的形式在图 7.1 中显示。

![](img/ba4d03fb54edbb0717add6d6c33d7c02_143_0.png)

图 7.1

## 技巧与陷阱

关于 **switch** 用法的一些有用技巧以及一些应避免的陷阱：

- (a) 早先使用 **switch** 的程序可能会给你错误的印象，即只能使用按升序排列的 case，如 1、2、3 和 default。事实上，你可以随意排列 case 的顺序。下面是一个 case 顺序打乱的示例：

```
#include <stdio.h>
int main()
{
   int i = 22;
   switch (i)
   {
       case 121:
           printf("I am in case 121\n");
           break;
       case 7:
           printf("I am in case 7\n");
           break;
       case 22:
           printf("I am in case 22\n");
           break;
       default:
           printf("I am in default\n");
   }
   return 0;
}
```

该程序的输出为：

```
I am in case 22
```

- (b) 你也可以在 case 和 switch 中使用 char 值，如下面的程序所示：

```
#include <stdio.h>
int main()
{
    char c = 'x';

    switch (c)
    {
        case 'v':
            printf("I am in case v\n");
            break;
        case 'a':
            printf("I am in case a\n");
            break;
        case 'x':
            printf("I am in case x\n");
            break;
        default:
            printf("I am in default\n");
    }
    return 0;
}
```

该程序的输出为：

```
I am in case x
```

事实上，在这里当我们使用 'v'、'a'、'x' 时，它们实际上被替换为这些字符常量的 ASCII 值（118、97、120）。

- (c) 有时我们可能希望为多个 case 执行一组相同的语句。下面的示例展示了如何实现这一点：

```
#include <stdio.h>
int main()
{
    char ch;
    printf("Enter any one of the alphabets a, b, or c ");
    scanf("%c", &ch);
    switch (ch)
    {
        case 'a':
        case 'A':
            printf("a as in ashar\n");
            break;
        case 'B':
        case 'b':
            printf("b as in brain\n");
            break;
        case 'c':
        case 'C':
            printf("c as in cookie\n");
            break;
        default:
            printf("wish you knew what are alphabets\n");
    }
    return 0;
}
```

这里，我们利用了这样一个事实：一旦某个 case 满足，控制流就会直接穿过 switch，直到遇到 break 语句为止。这就是为什么如果输入字母 a，case 'a' 会被满足，并且由于在这个 case 中没有要执行的语句，控制流会自动到达下一个 case，即 case 'A'，并执行这个 case 中的所有语句。

- (d) 即使每个 case 中有多条语句要执行，也不需要将它们括在一对花括号内（与 if 和 else 不同）。

- (e) switch 中的每条语句都必须属于某个 case。如果一条语句不属于任何 case，编译器不会报错。但是，该语句永远不会被执行。例如，在下面的程序中，printf() 永远不会执行：

```
#include <stdio.h>
int main()
{
    int i, j;
    printf("Enter value of i");
    scanf("%d", &i);
    switch (i)
    {
        printf("Hello\n");
        case 1:
            j = 10;
            break;
        case 2:
            j = 20;
            break;
    }
    return 0;
}
```

- (f) 如果没有 default case，程序会直接穿过整个 switch，并继续执行 switch 闭合花括号之后的下一条指令（如果有的话）。

- (g) switch 是 if 的替代品吗？是的，也不是。是的，因为与 if 相比，它提供了一种更好的编写程序的方式；不是，因为在某些情况下，我们别无选择，只能使用 if。switch 的缺点在于，switch 中不能有一个如下形式的 case：

```
case i <= 20:
```

在 case 之后，我们只能有一个 int 常量、一个 char 常量，或一个求值为这些常量之一的表达式。即使是 float 也不允许。

switch 相对于 if 的优势在于，它能导致更结构化的程序，并且缩进层级易于管理，尤其是当 switch 中的每个 case 包含多条语句时。

- (h) 我们可以在 switch 中检查任何表达式的值。因此，下面的 switch 语句是合法的：

```
switch(i + j * k)
switch(23 + 45 % 4 * k)
switch(a < 4 && b > 7)
```

表达式也可以用于 case，前提是它们是常量表达式。因此，case 3 + 7 是正确的，而 case a + b 是不正确的。

- (i) break 语句在 switch 中使用时，会将控制流移出 switch。然而，使用 continue 并不会像人们可能认为的那样将控制流带回 switch 的开头。这是因为 switch 不是循环语句，不像 while、for 或 do-while。

- (j) 原则上，switch 可以嵌套在另一个 switch 中，但在实践中很少这样做。这样的语句称为嵌套 switch 语句。

- (k) switch 语句在编写菜单驱动程序时非常有用。switch 的这一方面在本章末尾的练习中有所讨论。

## switch 与 if-else 阶梯的对比

有一些事情你根本无法用 **switch** 完成。这些是：

- (a) 不能使用 **switch** 来测试 float 表达式。

- (b) case 永远不能有变量表达式（例如，说 case a + 3: 是错误的）。

- (c) 多个 case 不能使用相同的表达式。因此，下面的 switch 是非法的：

```
switch (a)
{
   case 3:
   ...
   case 1 + 2:
   ...
}
```

上述 (a)、(b) 和 (c) 可能会让你认为这些是 **switch** 的明显缺点，尤其是因为 **if-else** 没有这样的限制。那为什么还要使用 **switch** 呢？为了速度——**switch** 的工作速度比等效的 **if-else** 阶梯快。为什么呢？这是因为编译器在编译期间为 **switch** 生成一个跳转表。因此，在执行期间，它只需查阅跳转表来决定执行哪个 case，而不是实际检查哪个 case 被满足。与此相反，**if-else** 速度较慢，因为其中的条件是在执行时求值的。因此，一个有 10 个 case 的 **switch** 会比等效的 **if-else** 阶梯工作得更快。如果第 10 个 case 被满足，则会查阅跳转表并执行第 10 个 case 的语句。与此相反，在 **if-else** 阶梯中，执行时会求值 10 个条件，这使得它变慢。请注意，查找跳转表比求值条件更快，尤其是当条件复杂时。

## goto 关键字

避免使用 **goto** 关键字！它会让 C 程序员的生活变得痛苦。几乎没有正当理由使用 **goto**，而它的使用是程序变得不可靠、难以阅读和难以调试的原因之一。然而，许多程序员发现 **goto** 很诱人。

在困难的编程情况下，使用 goto 将控制流带到你想要的地方似乎非常容易。然而，几乎总是有一种更优雅的方法来编写相同的程序，使用 if、for、while、do-while 和 switch。这些结构更加合乎逻辑且易于理解。

goto 的大问题是，当我们使用它们时，我们永远无法确定自己是如何到达代码中的某个点的。它们模糊了控制流。因此，尽可能跳过它们。你总是可以在不使用它们的情况下完成工作。相信我，凭借良好的编程技能，goto 总是可以避免的。这是本书中第一次也是最后一次使用 goto。但是，为了本书的完整性，下面的程序展示了如何使用 goto：

```
#include <stdio.h>
#include <stdlib.h>

int main()
{
    int goals;

    printf("Enter the number of goals scored against India");
    scanf("%d", &goals);

    if (goals <= 5)
        goto sos;
    else
    {
        printf("About time soccer players learnt C\n");
        printf("and said goodbye! adieu! to soccer\n");
        exit(1); /* terminates program execution */
    }

sos:
    printf("To err is human!\n");

    return 0;
}
```

以下是该程序的两个示例运行...

输入对印度队进球数 3

