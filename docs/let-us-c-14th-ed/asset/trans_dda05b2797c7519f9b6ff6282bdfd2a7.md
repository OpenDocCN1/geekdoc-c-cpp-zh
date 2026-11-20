

(b) 循环结束是因为 i 的值变得等于 num。

在第二种情况下，当循环终止时，这意味着在 2 到 num - 1 之间没有任何数字能整除 num。也就是说，num 确实是一个质数。如果为真，程序应打印出消息“Prime number”。

关键字 break 仅跳出其所在的 while 循环。请看下面的程序，它说明了这一点：

```
# include <stdio.h>
int main( )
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

在这个程序中，当 j 等于 150 时，break 仅将控制权转移到内层 while 之外，因为它位于内层 while 内部。

## continue 语句

在某些编程场景中，我们希望将控制权转移到循环开头，跳过循环内尚未执行的语句。关键字 continue 允许我们做到这一点。当在任何循环中遇到 continue 时，控制权会自动传递到循环开头。

continue 通常与 if 一起使用。例如，让我们考虑下面的程序：

```
# include <stdio.h>
int main()
{
    int i, j;
    for (i = 1; i <= 2; i++)
    {
        for (j = 1; j <= 2 ; j++)
        {
            if (i == j)
                continue ;
            printf ( "%d %d\n", i, j ) ;
        }
    }
    return 0 ;
}
```

上面程序的输出将是...

```
1 2
2 1
```

请注意，当 i 的值等于 j 的值时，continue 语句将控制权转移到内层 for 循环，跳过内层 for 循环中其余待执行的语句。

## do-while 循环

do-while 循环如下所示：

```
do
{
    this ;
    and this ;
    and this ;
    and this ;
} while ( this condition is true ) ;
```

while 和 do-while 循环的工作方式存在微小差异。这种差异在于条件测试的位置。while 在执行 while 循环内的任何语句之前测试条件。相比之下，do-while 在执行循环内的语句后测试条件。图 6.3 将进一步澄清 do-while 循环的执行过程。

![](img/ba4d03fb54edbb0717add6d6c33d7c02_127_0.png)

### 图 6.3

这意味着，**do-while** 即使在条件第一次不成立时，也会至少执行一次其语句。而另一方面，**while** 如果条件第一次不成立，则不会执行其语句。下面的程序更清楚地说明了这一差异：

```
# include <stdio.h>
int main()
{
    while ( 4 < 1 )
        printf( "Hello there \n" );
    return 0 ;
}
```

在这里，由于条件第一次就不成立，**printf()** 根本不会被执行。现在让我们使用 **do-while** 循环编写相同的程序。

```
# include <stdio.h>
int main()
{
    do
    {
        printf ( "Hello there \n" ) ;
    } while ( 4 < 1 ) ;
    return 0 ;
}
```

在这个程序中，**printf( )** 会被执行一次，因为首先执行循环体，然后测试条件。

## 不定循环

迄今为止我们使用的循环都在其中执行有限次语句。然而，在实际编程中，会遇到这种情况：事先不知道循环中的语句需要执行多少次。这种情况可以按如下方式编程。

```
/* Execution of a loop an unknown number of times */
# include <stdio.h>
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

下面是示例输出...

```
Enter a number 5
square of 5 is 25
Want to enter another number y/n y
Enter a number 7
square of 7 is 49
Want to enter another number y/n n
```

在这个程序中，do-while 循环会一直执行，直到用户继续回答 y。一旦用户回答 n，循环就会终止，因为条件 ( another == 'y' ) 不成立。请注意，即使第一次就输入 n，这个循环也能确保其中的语句至少执行一次。

你可能在想我们为什么使用 fflush( ) 函数。原因是为了消除 scanf( ) 的一个特性。在输入一个数字并按下回车键后，scanf( ) 将数字赋值给变量 num，并将回车键留在键盘缓冲区中未读取。因此，当需要为问题 'Want to enter another number (y/n)' 提供 Y 或 N 时，scanf( ) 会从缓冲区读取回车键，以为用户输入了回车键。为了避免这个问题，我们使用 fflush( ) 函数。它旨在移除或“冲出”缓冲区中剩余的任何数据。传递给 fflush( ) 的参数必须是我们要冲出的缓冲区。这里我们使用了 'stdin'，即与标准输入设备（键盘）相关的缓冲区。

虽然使用 do-while 循环编程此类需求更简单，但如果需要，也可以使用 for 和 while 循环实现相同的功能，如下所示。

```
/* odd loop using a for loop */
#include <stdio.h>
int main( )
{
   char another = 'y' ;
   int num ;
   for ( ; another == 'y' ; )
   {
      printf( "Enter a number " ) ;
      scanf( "%d", &num ) ;
      printf( "square of %d is %d\n", num, num * num ) ;
      printf( "Want to enter another number y/n " ) ;
      fflush( stdin ) ;
      scanf( "%c", &another ) ;
   }
   return 0 ;
}

/* odd loop using a while loop */
# include <stdio.h>
int main()
{
    char another = 'y' ;
    int num ;

    while ( another == 'y' )
    {
        printf ( "Enter a number " ) ;
        scanf ( "%d", &num ) ;
        printf ( "square of %d is %d\n", num, num * num ) ;
        printf ( "Want to enter another number y/n " ) ;
        fflush ( stdin ) ;
        scanf ( " %c", &another ) ;
    }

    return 0 ;
}
```

break 和 continue 与 do-while 一起使用，就像在 while 或 for 循环中一样。break 会跳过条件测试，直接跳出 do-while。continue 会直接跳转到循环末尾的测试处。

## 摘要

- (a) 与 while 循环不同，在 for 循环中，初始化、测试和增量都写在同一行。
- (b) break 语句将执行控制权移出循环。
- (c) continue 语句跳过其后语句的执行，并将控制权传递到循环的下一轮。
- (d) do-while 循环用于确保循环内的语句至少执行一次。
- (e) 运算符 +=、-=、*=、/=、%= 是复合赋值运算符。它们修改其左侧操作数的值。

## Exercise

### [A] 下列程序的输出将是什么：

```
(a) # include <stdio.h>
int main()
{
    int i = 0 ;
    for ( ; ; )
    {
        printf ( "Here is some mail for you\n" ) ;
        return 0 ;
    }
}
```

```
(b) # include <stdio.h>
int main()
{
    int i ;
    for ( i = 1 ; i <= 5 ; printf ( " %d\n", i ) )
        i++ ;
    return 0 ;
}
```

```
(c) # include <stdio.h>
int main()
{
    int i = 1, j = 1 ;
    for ( ; ; )
    {
        if ( i > 5 )
            break ;
        else
            j += i ;
        printf ( " %d\n", j ) ;
        i += j ;
        return 0 ;
    }
}
```

### [B] 回答以下问题：

(a) for 循环的循环表达式包含三个部分：
i _______________ 表达式
t _______________ 表达式

