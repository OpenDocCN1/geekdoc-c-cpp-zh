

你可以观察到，循环结构所需的三个步骤——初始化、测试和递增——现在已全部合并在一条 for 语句中。

让我们来看看 for 语句是如何执行的：

- 当 for 语句第一次执行时，count 的值被设置为初始值 1。
- 接下来测试条件 count <= 3。由于 count 是 1，条件满足，循环体第一次执行。
- 当到达 for 的右花括号时，控制权返回到 for 语句，其中 count 的值加 1。
- 再次执行测试，以检查 count 的新值是否超过 3。
- 如果 count 的值小于或等于 3，则 for 花括号内的语句再次执行。
- for 循环体继续执行，直到 count 不再超过最终值 3。
- 当 count 达到值 4 时，控制权退出循环，并转移到 for 循环体之后的语句（如果有的话）。

需要注意的是，for 循环的初始化、测试和递增部分可以被任何有效表达式替换。因此，以下 for 循环都是完全正确的。

```
for (i = 0; i <= 9; i++)
printf("%d", i);
for (i = 4; i != 0; i--)
printf("%d", i);
for (i = 1; i <= 10; printf("%d", i++))
for (scanf("%d", &i); i <= 10; i++)
printf("%d", i);
```

让我们现在编写程序，以不同的方式打印 1 到 10 的数字。这次我们将使用 for 循环而不是 while 循环。

```
#include <stdio.h>
int main()
{
 int i;
 for ( i = 1 ; i <= 10 ; i = i + 1 )
   printf ( "%d\n", i );
 return 0 ;
}
```

除了 i = i + 1，也可以使用语句 i++ 或 i += 1。由于 for 循环体中只有一条语句，因此省略了一对花括号。与 while 一样，for 的默认作用域是 for 之后的紧邻语句。

```
#include <stdio.h>
int main()
{
 int i;
 for ( i = 1 ; i <= 10 ; )
 {
   printf ( "%d\n", i );
   i = i + 1 ;
 }
 return 0 ;
}
```

在这里，递增是在 for 循环体内完成的。尽管如此，条件后面的分号（;）是必要的。

```
#include <stdio.h>
int main()
{
 int i = 1 ;
 for ( ; i <= 10 ; i = i + 1 )
   printf ( "%d\n", i );
 return 0 ;
}
```

在这里，初始化是在声明语句本身中完成的，但条件前面的分号仍然是必要的。

```
#include <stdio.h>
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

在这里，初始化和递增都没有在 for 语句中完成，但两个分号仍然是必要的。

```
#include <stdio.h>
int main()
{
    int i ;
    for ( i = 0 ; i++ < 10 ; )
        printf ( "%d\n", i ) ;
    return 0 ;
}
```

在这里，比较和递增都是通过同一个表达式 i++ < 10 完成的。由于 ++ 运算符在 i 之后，先进行比较，然后进行递增。请注意，有必要将 i 初始化为 0。

```
#include <stdio.h>
int main()
{
    int i ;
    for ( i = 0 ; ++i <= 10 ; )
        printf ( "%d\n", i ) ;
    return 0 ;
}
```

在这里，比较和递增同样是通过同一个表达式 ++i <= 10 完成的。由于 ++ 在 i 之前，首先

## 循环嵌套

就像 if 语句可以嵌套一样，while 和 for 也可以嵌套。以下程序展示了嵌套循环的工作原理。

```
/* Demonstration of nested loops */
#include <stdio.h>
int main()
{
int r, c, sum ;
for ( r = 1 ; r <= 3 ; r++ ) /* outer loop */
{
for ( c = 1 ; c <= 2 ; c++ ) /* inner loop */
{
sum = r + c ;
printf ( "\nr = %d c = %d sum = %d\n", r, c, sum ) ;
}
}
return 0 ;
}
```

当你运行这个程序时，将得到以下输出：

```
r = 1 c = 1 sum = 2
r = 1 c = 2 sum = 3
r = 2 c = 1 sum = 3
r = 2 c = 2 sum = 4
r = 3 c = 1 sum = 4
r = 3 c = 2 sum = 5
```

在这里，对于 r 的每个值，内层循环都会循环两次，变量 c 取值从 1 到 2。当 c 的值超过 2 时，内层循环终止；当 r 的值超过 3 时，外层循环终止。

如你所见，外层 for 循环的循环体有缩进，内层 for 循环的循环体进一步缩进。这些多层缩进使程序更易于理解。

与其使用两条语句，一条用于计算 sum，另一条用于打印它，不如将它们合并为一条语句，如下所示：

```
printf ( "r = %d c = %d sum = %d\n", r, c, i = c );
```

就像这里嵌套了 for 循环一样，两个 while 循环也可以嵌套。不仅如此，for 循环可以出现在 while 循环中，或者 while 循环可以出现在 for 循环中。

## for 循环中的多重初始化

for 循环中的初始化表达式可以包含多个用逗号分隔的语句。例如，

```
for ( i = 1, j = 2; j <= 10; j++ )
```

for 循环中也可以进行多重递增。同样，测试表达式中允许有多个条件。这些条件应使用逻辑运算符 && 和/或 || 连接在一起。

## break 语句

我们经常会遇到这种情况：想要立即跳出循环，而不必等到回到条件判断处。关键字 break 允许我们做到这一点。当在任何循环中遇到 break 时，控制权会自动转移到循环后的第一条语句。break 通常与 if 一起使用。让我们考虑以下示例来理解它：

## 示例 6.1：编写一个程序来判断一个数是否为质数。如果一个数只能被 1 或它本身整除，则称为质数。

要测试一个数是否为质数，我们只需用从 2 到该数减一的所有数依次除它。如果这些除法中任何一个的余数为零，则该数不是质数。如果没有任何除法得到零余数，则该数是质数。以下程序实现了此逻辑：

```
#include <stdio.h>
#include <conio.h>
void main()
{
    int num, i ;
    printf ( "Enter a number" ) ;
    scanf ( "%d", &num ) ;

while ( i <= num - 1 )
{
    if ( num % i == 0 )
    {
        printf( "Not a prime number\n" );
        break ;
    }
    ++i ;
}
if ( i == num )
{
    printf( "Prime number\n" ) ;
}
```

在这个程序中，一旦 num % i 为零（即 num 能被 i 整除），就会打印消息“Not a prime number”，并且控制权跳出 while 循环。为什么程序在 while 循环后还需要一个 if 语句呢？嗯，控制权到达 while 循环外部有两种可能性：

- (a) 它跳出是因为该数被证明不是质数。
- (b) 循环结束是因为 i 的值变得等于 num。

在第二种情况下，当循环终止时，这意味着在 2 到 num - 1 之间没有数能整除 num。也就是说，num 确实是一个质数。如果为真，程序应打印消息“Prime number”。

关键字 break 只会从其所在的 while 循环中跳出控制权。考虑以下程序，它说明了这一事实：

```
#include <stdio.h>
int main()
{
    int i = 1, j = 1 ;
    while ( i++ <= 100 )
    {
        while ( j++ <= 200 )
        {
            if ( j == 150 )
                break ;
            else
printf ( "%d %d\n", i, j );
}
return 0 ;
```

在这个程序中，当 j 等于 150 时，**break** 只将控制权带出内层 **while**，因为它位于内层 **while** 内部。

## continue 语句

在某些编程场景中，我们希望将控制权转移到循环开头，跳过循环内尚未执行的语句。关键字 continue 允许我们做到这一点。当在任何循环中遇到 continue 时，控制权会自动转移到循环开头。

continue 通常与 if 一起使用。例如，让我们考虑以下程序：

```
#include <stdio.h>
int main()
{
    int i, j ;
    for ( i = 1 ; i <= 2 ; i++ )
    {
        for ( j = 1 ; j <= 5 ; j++ )
        {
            if ( j == i )
                continue ;
            printf ( "%d %d\n", i, j ) ;
        }
    }
    return 0 ;
}
```

上述程序的输出将是...

- 1 2
- 2 1

