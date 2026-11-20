

switch 相对于 if 的优势在于它能构建更结构化的程序，且缩进层级可控，尤其是当 switch 的每个 case 中包含多条语句时。

- (g) 我们可以在 switch 中检查任何表达式的值。因此，以下 switch 语句是合法的：

```
switch( i + j * k )
switch( 23 + 45 % 5 * 6 )
switch( j + 45 & 8 + 3 )
```

只要是常量表达式，也可以在 case 中使用表达式。因此，case 3 + 7 是正确的，然而，case a + b 是不正确的。

- (h) 在 switch 中使用 break 语句会将控制权转移到 switch 外部。然而，使用 continue 并不会将控制权转移到 switch 的开头，正如人们可能认为的那样。

- (i) 原则上，switch 可以嵌套在另一个 switch 中，但在实际中很少这样做。这种语句被称为嵌套 switch 语句。

- (j) 在编写菜单驱动程序时，switch 语句非常有用。switch 的这一方面在本章的程序部分有所说明。

## switch 与 if-else 阶梯的比较

有些事情你根本无法用 switch 完成。这些包括：

- (a) 不能使用 switch 来测试浮点表达式。

- (b) case 永远不能包含变量表达式，例如 case a + 3 :。

- (c) 多个 case 不能使用相同的表达式。因此，以下 switch 是非法的：

```
switch( a )
case 3:
case 4:
default:
break;
```

上述 (a)、(b) 和 (c) 可能会让你认为 switch 存在明显的缺点，尤其是 if-else 没有这样的限制。那么为什么还要使用 switch 呢？为了速度——switch 比等效的 if-else 阶梯运行更快。这是因为编译器在编译期间为 switch 生成跳转表。因此，在执行期间，它只需查阅跳转表来决定执行哪个 case，而不是实际检查哪个 case 满足。相比之下，if-else 更慢，因为其中的条件是在执行时求值的。请注意，跳转表的查找比条件求值更快，尤其是当条件复杂时。

## goto 关键字

避免使用 goto 关键字！使用 goto 很少有正当理由。它的使用是程序变得不可靠、难以阅读和难以调试的原因之一。然而，许多程序员仍然觉得 goto 很诱人。

在困难的编程情况下，使用 goto 将控制权转移到你想要的地方似乎很容易。然而，几乎总是有更优雅的方法，使用 if、for、while、do-while 和 switch 来编写相同的程序。这些结构更加合乎逻辑且易于理解。

goto 关键字的大问题是，当我们使用它时，永远无法确定自己是如何到达代码中的某个点的。它模糊了控制流。因此，尽可能避免使用它。你总是可以在不使用它的情况下完成工作。相信我，凭借良好的编程技能，goto 总是可以避免的。这是本书中第一次也是最后一次使用 goto。然而，为了本书的完整性，以下程序展示了如何使用 goto：

```
# include <stdio.h>

int main( )
{
    int goals ;
    printf( "Enter the number of goals scored against India" ) ;
    scanf( "%d", &goals ) ;
    if ( goals <= 5 )
        goto sos ;
printf ("About time soccer players learnt C\n" );
printf ("and said goodbye! adieu! to soccer\n" ) ;
exit ( 0 ) ; /* terminates program execution */
sos :
printf ("To err is human!\n" );
return 0 ;
```

以下是该程序的两个示例运行...

输入对印度队进球数 3
人非圣贤，孰能无过！
输入对印度队进球数？
是时候让足球运动员学习 C 语言了
并说再见！再会！别了足球！

以下关于程序的几点说明将使事情更加清晰。

- 如果条件满足，goto 语句将控制权转移到标签 sos，导致 sos 后面的 printf() 被执行。

- 标签可以单独占一行，也可以与其后的语句在同一行，例如，
    sos : printf ("To err is human!\n") ;

- 任意数量的 goto 都可以将控制权转移到同一个标签。

- exit() 是一个标准库函数，用于终止程序的执行。有必要使用此函数，因为我们不希望在 else 块执行后执行语句
    printf ("To err is human!\n" ) ;
    为了使 exit() 工作，我们需要 #include 文件 'stdlib.h'。

- 使用 goto 唯一有利的编程情况是，当我们想要将控制权从包含在多个其他循环中的循环中取出时。以下程序说明了这一点：

```
# include <stdio.h>
int main( )
{
    int i, j, k ;
    for ( i = 1 ; i <= 3 ; i++ )
    {
        for ( j = 1 ; j <= 3 ; j++ )
        {
            if ( i == 3 && j == 3 && k == 3 )
                goto out ;
            else
                printf ( "%d %d %d\n", i, j, k ) ;
        }
    }
    out :
        printf ( "Out of the loops at last!\n" ) ;
    return 0 ;
}
```

仔细阅读程序并找出它的工作原理。另外，编写一个不使用 goto 来实现相同逻辑的程序。

![](img/b89c7894022dcee44acd869c71d258b6_134_0.png)

## 问题 7.1

编写一个具有以下选项的菜单驱动程序：

- 1. 数的阶乘
- 2. 是否为质数
- 3. 奇数或偶数
- 4. 退出

选择菜单项后应执行相应操作，操作完成后菜单应重新出现。除非用户选择“退出”选项，否则程序应继续运行。

## 程序

```
/* Menu driven program */
# include <stdio.h>
# include <stdlib.h>
int main()
{
    int choice, num, i, fact ;
    while ( 1 )
    {
        printf ( "\n1. Factorial\n" ) ;
        printf ( "2. Prime\n" ) ;
        printf ( "3. Odd / Even\n" ) ;
        printf ( "4. Exit\n" ) ;
        printf ( "Your choice? " ) ;
        scanf ( "%d", &choice ) ;
        switch ( choice )
        {
            case 1 :
                printf ( "\nEnter number: " ) ;
                scanf ( "%d", &num ) ;
                fact = 1 ;
                for ( i = 1 ; i <= num ; i++ )
                    fact = fact * i ;
                printf ( "Factorial value = %d\n", fact ) ;
                break ;
            case 2 :
                printf ( "\nEnter number: " ) ;
                scanf ( "%d", &num ) ;
                for ( i = 2 ; i < num ; i++ )
                {
                    if ( num % i == 0 )
                    {
                        printf ( "Not a prime number\n" ) ;
                        break ;
                    }
                }
                if ( i == num )
                    printf ( "Prime number\n" ) ;
                break ;
            case 3 :
                printf ( "\nEnter number: " );
                scanf ( " %d", &num ) ;
                if ( num % 2 == 0 )
                    printf ( "Even number\n" ) ;
                else
                    printf ( "Odd number\n" ) ;
                    break ;
            case 4 :
                exit ( 0 ) ; /* Terminates program execution */
            default :
                printf ( "Wrong choice!\n" ) ;
        }
    }
    return 0 ;
}
```

## 输出

1. 阶乘
2. 质数
3. 奇数 / 偶数
4. 退出
你的选择？
1
输入数字：5
阶乘值 = 120

1. 阶乘
2. 质数
3. 奇数 / 偶数
4. 退出
你的选择？ 2
输入数字：13
质数

1. 阶乘
2. 质数
3. 奇数 / 偶数
4. 退出
你的选择？ 3
输入数字：13
奇数
1. 阶乘
2. 质数
3. 奇数 / 偶数
4. 退出
你的选择？ 4

## [A] 以下程序的输出将是什么：

```
# include <stdio.h>
int main()
{
    char suit = 3 ;
    switch ( suit )
    {
        case 1 :
            printf( "Diamond\n" ) ;
        case 2 :
            printf( "Spade\n" ) ;
        default :
            printf( "Heart\n" ) ;
    }
    printf( "I thought one wears a suit\n" ) ;
    return 0 ;
}
```

```
# include <stdio.h>
int main()
{
    int c = 3 ;
    switch ( c )
    {
        case '3' :
            printf( "You never win the silver prize\n" ) ;
            break ;
```

