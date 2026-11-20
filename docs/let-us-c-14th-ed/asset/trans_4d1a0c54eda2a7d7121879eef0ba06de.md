

![](img/ba4d03fb54edbb0717add6d6c33d7c02_118_0.png)

图 6.1

```
/* Calculation of simple interest for 3 sets of p, n and r */
# include <stdio.h>
int main( )
{
    int p, n, count ;
    float r, si ;

    for ( count = 1 ; count <= 3 ; count = count + 1 )
    {
        printf ( "Enter values of p, n, and r " ) ;
        scanf ( " %d %d %f", &p, &n, &r ) ;

        si = p * n * r / 100 ;
        printf ( "Simple Interest = Rs.%f\n", si ) ;
    }

    return 0 ;
}
```

如果将此程序与使用 **while** 编写的程序进行比较，你可以观察到，循环结构所需的三个步骤——初始化、测试和递增——现在已合并到 **for** 语句中。

让我们现在来看看 **for** 语句是如何执行的：

- 当 **for** 语句第一次执行时，**count** 的值被设置为初始值 1。
- 接下来测试条件 **count <= 3**。由于 **count** 是 1，条件满足，循环体第一次执行。
- 到达 **for** 的右花括号时，控制权返回到 **for** 语句，其中 **count** 的值加 1。
- 再次执行测试，检查 **count** 的新值是否超过 3。
- 如果 **count** 的值小于或等于 3，**for** 花括号内的语句将再次执行。
- **for** 循环体将继续执行，直到 **count** 不超过最终值 3。
- 当 **count** 达到值 4 时，控制权退出循环，并转移到 **for** 循环体后紧随其后的语句（如果有）。

图 6.2 有助于进一步澄清 **for** 循环执行的概念。

![](img/ba4d03fb54edbb0717add6d6c33d7c02_119_0.png)

图 6.2

需要注意的是，**for** 循环的初始化、测试和递增部分可以用任何有效表达式替换。因此，以下 **for** 循环完全没问题。

```
for (i = 10; j; i -= j )
    printf ( "%d", j ) ;
for ( i < 4 ; j <= 5 ; j = 0 )
    printf ( "%d", i );
for ( i = 1; i <= 10; printf ( "%d ", i++ ) )
    ;
for ( scanf ( "%d", &i ) ; i <= 10 ; i++ )
    printf ( "%d", i );
```

让我们现在编写程序，以不同方式打印 1 到 10 的数字。这次我们将使用 **for** 循环而不是 **while** 循环。

(a)
```
# include <stdio.h>
int main()
{
    int i ;
    for ( i = 1 ; i <= 10 ; i = i + 1 )
        printf ( "%d\n", i ) ;
    return 0 ;
}
```

需要注意的是，循环计数器的初始化、测试和递增是在 **for** 语句本身中完成的。除了 i = i + 1，也可以使用 i++ 或 i += 1 语句。

由于 **for** 循环体中只有一条语句，因此省略了花括号。与 **while** 类似，**for** 的默认作用域是 **for** 后紧随其后的语句。

(b)
```
# include <stdio.h>
int main()
{
    int i ;
    for ( i = 1 ; i <= 10 ; )
    {
        printf ( "%d\n", i ) ;
        i = i + 1 ;
    }
    return 0 ;
}
```

这里，递增是在 **for** 循环体内完成的，而不是在 **for** 语句中。需要注意的是，尽管如此，条件后的分号（;）是必要的。

- (c)
```
# include <stdio.h>
int main()
{
    int i = 1 ;
    for ( ; i <= 10 ; i = i + 1 )
        printf ( "%d\n", i ) ;
    return 0 ;
}
```

这里，初始化是在声明语句本身中完成的，但条件前的分号仍然是必要的。

- (d)
```
# include <stdio.h>
int main()
{
    int i = 1 ;
    for ( ; i <= 10 ; )
    {
        printf ( "%d\n", i ) ;
        i = i + 1 ;
    }
    return 0 ;
}
```

这里，初始化和递增都没有在 **for** 语句中完成，但两个分号仍然是必要的。

- (e)
```
# include <stdio.h>
int main()
{
    int i ;
    for ( i = 0 ; i++ < 10 ; )
        printf ( "%d\n", i ) ;
    return 0 ;
}
```

这里，比较和递增都通过同一个表达式 i++ < 10 完成。由于 ++ 运算符在 i 之后，先进行比较，然后进行递增。需要注意的是，必须将 i 初始化为 0。

- (f)
```
# include <stdio.h>
int main()
{
    int i ;
    for(i = 0 ; i++ <= 10 ; )
        printf ( "%d\n", i ) ;
    return 0 ;
}
```

这里同样，比较和递增都通过同一个表达式 ++i <= 10 完成。由于 ++ 在 i 之前，先进行递增，然后进行比较。需要注意的是，必须将 i 初始化为 0。

## 循环嵌套

就像 if 语句可以嵌套一样，while 和 for 也可以嵌套。要了解嵌套循环的工作原理，请查看下面的程序。

```
/* Demonstration of nested loops */
# include <stdio.h>
int main()
{
    int r, c, sum ;
    for ( r = 1 ; r <= 3 ; r++ ) /* outer loop */
    {
        for ( c = 1 ; c <= 2 ; c++ ) /* inner loop */
        {
            sum = r + c ;
            printf ( "r = %d c = %d sum = %d\n", r, c, sum ) ;
        }
    }
    return 0 ;
}
```

运行此程序时，您将得到以下输出：

```
r = 1 c = 1 sum = 2
r = 1 c = 2 sum = 3
r = 2 c = 1 sum = 3
r = 2 c = 2 sum = 4
r = 3 c = 1 sum = 4
r = 3 c = 2 sum = 5
```

这里，对于 `r` 的每个值，内层循环都会循环两次，变量 `c` 取值从 1 到 2。当 `c` 的值超过 2 时，内层循环终止；当 `r` 的值超过 3 时，外层循环终止。

如您所见，外层 `for` 循环体有缩进，内层 `for` 循环体进一步缩进。这些多级缩进使程序更易于理解。

与其使用两条语句（一条计算 `sum`，另一条打印它），不如将它们合并为一条语句：

```
printf ( "r = %d c = %d sum = %d\n", r, c, r + c ) ;
```

就像这里嵌套了 `for` 循环一样，两个 `while` 循环也可以嵌套。不仅如此，`for` 循环可以出现在 `while` 循环中，或者 `while` 循环可以出现在 `for` 循环中。

## for 循环中的多重初始化

`for` 循环中的初始化表达式可以包含多个用逗号分隔的语句。例如，

```
for ( i = 1, j = 2 ; j <= 10 ; j++ )
```

`for` 循环的递增表达式中也可以使用多条语句；也就是说，您可以同时递增（或递减）两个或多个变量。同样，测试表达式中允许使用多个条件。这些条件必须使用逻辑运算符 && 和/或 || 链接在一起。

## break 语句

我们经常会遇到这种情况：想要立即跳出循环，而不必等到回到条件判断。关键字 `break` 允许我们做到这一点。当在任何循环中遇到 `break` 时，控制权会自动传递给循环后的第一条语句。**break** 通常与 **if** 关联。让我们考虑以下示例：

**示例 6.1：** 编写一个程序来判断一个数是否为质数。质数是指只能被 1 或它本身整除的数。

要测试一个数是否为质数，我们需要做的就是用从 2 到该数减 1 的所有数依次除它。如果这些除法中任何一个的余数为零，则该数不是质数。如果没有任何除法得到零余数，则该数是质数。以下程序实现了此逻辑：

```
# include <stdio.h>
int main()
{
 int num, i ;

 printf ( "Enter a number " ) ;
 scanf ( "%d", &num ) ;

 i = 2 ;
 while ( i <= num - 1 )
 {
 if ( num % i == 0 )
 {
 printf ( "Not a prime number\n" ) ;
 break ;
 }
 i++ ;
 }

 if ( i == num )
 printf ( "Prime number\n" ) ;
}
```

在这个程序中，一旦 **num % i** 为零（即 **num** 能被 i 整除），就会打印消息“Not a prime number”，并且控制权跳出 **while** 循环。为什么程序在 **while** 循环后还需要 **if** 语句呢？嗯，控制权可能到达 **while** 循环外部有两种可能性：

- (a) 它跳出是因为该数被证明不是质数。

