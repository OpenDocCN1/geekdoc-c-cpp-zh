

```c
(d) #include <stdio.h>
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

在这里，初始化和增量操作都没有在 for 语句中完成，但两个分号仍然是必要的。

```c
(e) #include <stdio.h>
int main()
{
    int i ;
    for ( i = 0 ; i++ < 10 ; )
        printf ( "%d\n", i ) ;
    return 0 ;
}
```

在这里，比较和增量操作都通过同一个表达式 `i++ < 10` 完成。由于 `++` 运算符位于 `i` 之后，先进行比较，再进行增量。请注意，有必要将 `i` 初始化为 0。

```c
(f) #include <stdio.h>
int main()
{
    int i ;
    for ( i = 0 ; ++i <= 10 ; )
        printf ( "%d\n", i ) ;
    return 0 ;
}
```

同样地，比较和增量操作都通过同一个表达式 `++i <= 10` 完成。由于 `++` 位于 `i` 之前，先进行增量，再进行比较。请注意，有必要将 `i` 初始化为 0。

## 循环嵌套

就像 if 语句可以嵌套一样，while 和 for 循环也可以嵌套。下面的程序展示了嵌套循环的工作原理。

```c
/* Demonstration of nested loops */
#include <stdio.h>
int main( )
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

在这里，对于 `r` 的每个值，内层循环都会循环两次，变量 `c` 的取值范围是 1 到 2。当 `c` 的值超过 2 时，内层循环终止；当 `r` 超过 3 时，外层循环终止。

如您所见，外层 for 循环的循环体有缩进，而内层 for 循环的循环体进一步缩进。这些多层缩进使程序更易于理解。

与其使用两条语句（一条用于计算 sum，另一条用于打印它），不如将它们合并为一条语句，如下所示：

```c
printf ( "r = %d c = %d sum = %d\n", r, c, r + c ) ;
```

就像这里嵌套了 **for** 循环一样，两个 **while** 循环也可以嵌套。不仅如此，**for** 循环可以出现在 **while** 循环中，或者 **while** 循环可以出现在 **for** 循环中。

## **for** 循环中的多重初始化

**for** 循环的初始化表达式可以包含多个用逗号分隔的语句。例如，

```c
for (i = 1, j = 2; j < 10; j++)
```

在 **for** 循环中也可以进行多个用逗号分隔的增量操作。同样，测试表达式中允许有多个条件。这些条件应使用逻辑运算符 `&&` 和 `||` 连接，如下所示。

```c
for (i = 1, j = 2; j < 10 && i <= 15; j++, i = i + 2)
```

## **do-while** 循环

**do-while** 循环如下所示：

```
do
{
    this ;
    and this ;
} while ( this condition is true ) ;
```

**while** 和 **do-while** 循环的工作方式存在微小差异。这种差异在于条件测试的位置。**while** 在执行 **while** 循环内的任何语句之前测试条件。相比之下，**do-while** 在执行循环内的语句后测试条件。

这意味着 **do-while** 即使第一次条件不成立，也会至少执行一次其语句。另一方面，**while** 如果第一次条件不成立，则不会执行其语句。以下程序更清楚地说明了这一差异：

```c
#include <stdio.h>
int main( )
{
    while ( 4 < 1 )
    printf ( " Credit is yours, pleasure is mine \n" ) ;
    return 0 ;
}
```

在这里，由于条件第一次就不成立，`printf()` 根本不会被执行。现在让我们使用 do-while 循环编写相同的程序。

```c
#include <stdio.h>
int main( )
{
    do
    {
        printf( "Credit is yours, pleasure is mine\n" );
    } while ( 4 < 1 );
    return 0 ;
}
```

在这个程序中，`printf()` 将被执行一次，因为先执行循环体，然后再测试条件。

## break 语句

我们经常会遇到这种情况：想要立即跳出循环，而不必等到回到条件判断。关键字 `break` 允许我们做到这一点。当在 `while`、`for` 或 `do-while` 循环中遇到 `break` 时，控制权会自动转移到循环后的第一条语句。`break` 通常与 `if` 一起使用。让我们通过以下示例来理解它：

## 示例 6.1：编写一个程序来判断一个数是否为质数。如果一个数只能被 1 或它本身整除，则称为质数。

要测试一个数是否为质数，我们只需用从 2 到该数减 1 的所有数依次除以它。如果这些除法中任何一个的余数为零，则该数不是质数。如果没有任何除法得到零余数，则该数是质数。下面的程序实现了这一逻辑：

```c
#include <stdio.h>
int main( )
{
    int num, i ;
    printf( "Enter a number " );
    scanf( "%d", &num );
    i = 2;
    while ( i <= num - 1 )
    {
        if ( num % i == 0 )
        {
            printf( "Not a prime number\n" );
            break ;
        }
        i++ ;
    }
    if ( i == num )
        printf( "Prime number\n" );
}
```

在这个程序中，一旦 `num % i` 为零（即 `num` 能被 `i` 整除），就会打印消息 "Not a prime number"，并且控制权跳出 `while` 循环。为什么程序在 `while` 循环后还需要 `if` 语句呢？嗯，控制权可能到达 `while` 循环外部有两种可能性：

- (a) 它跳出是因为 `num` 结果不是质数。
- (b) 循环结束是因为 `i` 的值变得等于 `num`。

在第二种情况下循环终止时，意味着在 2 到 `num - 1` 之间没有数能整除 `num`。也就是说，`num` 确实是质数。如果为真，程序应打印消息 "Prime number"。

关键字 `break` 仅从其所在的 `while` 循环中跳出控制权。请考虑以下程序，它说明了这一事实：

```c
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
               printf ( "%d %d\n", i, j ) ;
        }
    }
    return 0 ;
}
```

在这个程序中，当 `j` 等于 150 时，`break` 仅将控制权带到内层 `while` 之外，因为它位于内层 `while` 内部。

## continue 语句

在某些编程场景中，我们希望将控制权转移到循环开头，跳过循环内尚未执行的语句。关键字 `continue` 允许我们做到这一点。当在循环中遇到 `continue` 时，控制权会跳转到循环开头以执行下一次迭代。

`continue` 通常与 `if` 一起使用。例如，让我们考虑以下程序：

```c
#include <stdio.h>
int main( )
{
int i, j ;
for ( i = 1 ; i <= 2 ; i++ )
{
for ( j = 1 ; j <= 2 ; j++ )
{
if ( i == j )
continue ;
printf ( "%d %d\n", i, j ) ;
}
}
return 0 ;
}
```

上述程序的输出将是...

```
1 2
2 1
```

请注意，当 `i` 的值等于 `j` 的值时，`continue` 语句将控制权转移到内层 `for` 循环的增量部分，跳过内层 `for` 循环中其余待执行的语句。

一个小特点——当在 `while` 或 `do-while` 中遇到 `continue` 时，控制权跳转到条件处；而在 `for` 循环中，它将控制权转移到 `for` 循环的增量部分。

## 不定循环

迄今使用过的循环都在其中执行语句有限次数。然而，有时会遇到这种情况：事先不知道循环中的语句要执行多少次。这种情况可以按如下方式编程。

```c
/* Execution of a loop an unknown number of times */
#include <stdio.h>
int main( )
{
    char another ;
    int num ;
    do
    {
        printf ( "Enter a number " ) ;
        scanf ( "%d", &num ) ;
        printf ( "square of %d is %d\n", num, num * num ) ;
        printf ( "Want to enter another number y/n " ) ;
        fflush ( stdin ) ;
        scanf ( "%c", &another ) ;
    } while ( another == 'y' ) ;
    return 0 ;
}
```

以下是示例输出...

```
Enter a number 5
square of 5 is 25
Want to enter another number y/n y
Enter a number 7
square of 7 is 49
Want to enter another number y/n n
```

