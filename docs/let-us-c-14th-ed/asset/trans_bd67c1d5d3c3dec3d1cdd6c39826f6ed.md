

bonus = 2500 ;
printf ( "Bonus = Rs %d\n", bonus ) ;
}
return 0 ;
}
```

请注意，这里在条件满足时要执行的两条语句已用一对花括号括起来。如果不使用一对花括号，则 C 编译器假设程序员只希望在 if 之后紧跟的下一条语句在条件满足时执行。换句话说，我们可以说 if 语句的默认作用域是它之后紧跟的下一条语句。图 3.4 将帮助你理解程序中的控制流。

![](img/ba4d03fb54edbb0717add6d6c33d7c02_64_0.png)

图 3.4

## if-else 语句

单独使用 if 语句时，当 if 后面的表达式求值为 true 时，它会执行一条语句或一组语句；当表达式求值为 false 时，它什么也不做。我们能否在表达式求值为 true 时执行一组语句，在求值为 false 时执行另一组语句？可以！else 语句的目的正是如此，如下例所示：

示例 3.3：某公司员工的薪资如下：

如果基本工资低于 Rs. 1500，则 HRA = 基本工资的 10%，DA = 基本工资的 90%。如果工资等于或高于 Rs. 1500，则 HRA = Rs. 500，DA = 基本工资的 98%。如果通过键盘输入员工的工资，编写一个程序来计算其总薪资。

```
/* Calculation of gross salary */
# include <stdio.h>
int main( )
{
    float bs, gs, da, hra ;

    printf( "Enter basic salary " ) ;
    scanf( "%f", &bs ) ;

    if ( bs < 1500 )
    {
        hra = bs * 10 / 100 ;
        da = bs * 90 / 100 ;
    }
    else
    {
        hra = 500 ;
        da = bs * 98 / 100 ;
    }
    gs = bs + hra + da ;
    printf( "gross salary = Rs. %f\n", gs ) ;

    return 0 ;
}
```

图 3.5 将帮助你理解程序中的控制流。

![](img/ba4d03fb54edbb0717add6d6c33d7c02_66_0.png)

图 3.5

关于该程序，有几点值得注意...

- (a) if 之后、else 之前（不包括 else）的语句组构成 'if 块'。同样，else 之后的语句构成 'else 块'。

- (b) 注意，else 正好写在 if 的正下方。if 块中 if 下方的语句和 else 块中的语句都向右缩进。全书均遵循此格式惯例，以便你更好地理解程序的工作原理。

- (c) 如果 if 块中只有一条语句要执行，else 块中也只有一条语句，则可以省略这对花括号。

- (d) 与 `if` 语句一样，`else` 的默认作用域也是 `else` 后紧跟的语句。要覆盖此默认作用域，必须使用一对花括号，如上例所示。

## 嵌套的 if-else

在 `if` 语句体或 `else` 语句体内编写完整的 `if-else` 结构完全没问题。这称为 if 的 '嵌套'。如下程序所示：

```
/* A quick demo of nested if-else */
#include <stdio.h>
int main()
{
    int i ;

    printf( "Enter either 1 or 2" ) ;
    scanf( "%d", &i ) ;

    if ( i == 1 )
        printf( "You would go to heaven !\n" ) ;
    else
    {
        if ( i == 2 )
            printf( "Hell was created with you in mind\n" ) ;
        else
            printf( "How about mother earth !\n" ) ;
    }

    return 0 ;
}
```

请注意，第二个 `if-else` 结构嵌套在第一个 `else` 语句中。如果第一个 `if` 语句中的条件为 false，则检查第二个 `if` 语句中的条件。如果它也是 false，则执行最后的 `else` 语句。

你可以在程序中看到，每次将一个 `if-else` 结构嵌套在另一个 `if-else` 结构中时，它也会被缩进，以增加程序的清晰度。养成这种缩进习惯；否则，你将写出后来没有人（包括你自己）能轻松理解的程序。请注意，无论是否缩进程序，都不会改变程序中指令的执行流程。

在上述程序中，if-else 出现在第一个 if 语句的 'else 块' 中。同样，在其他程序中，if-else 也可能出现在 'if 块' 中。if 和 else 的嵌套深度没有限制。

## if 的形式

if 语句可以采用以下任何一种形式：

- (a) if ( condition )
    执行此操作 ;

- (b) if ( condition )
    {
    执行此操作 ;
    执行那个操作 ;
    }

- (c) if ( condition )
    执行此操作 ;
    else
    执行那个操作 ;

- (d) if ( condition )
    {
    执行此操作 ;
    执行那个操作 ;
    }
    else
    {
    执行此操作 ;
    执行那个操作 ;
    }

- (e) if ( condition )
    {
    if ( condition )
        执行此操作 ;
    else
    {
        执行此操作 ;
        执行那个操作 ;
    }
    else
    执行那个操作 ;

- (f) if ( condition )
    执行此操作 ;
else
{
    if ( condition )
        执行此操作 ;
    else
        执行此操作 ;
        执行那个操作 ;
    }
}

## 总结

- (a) 程序中有三种决策方式。第一种是使用 **if-else** 语句，第二种是使用条件运算符，第三种是使用 **switch** 语句。

- (b) 与 if 语句关联的条件是使用关系运算符 `<`、`>`、`>=`、`<=`、`==` 和 `!=` 构建的。

- (c) if 语句的默认作用域仅为下一条语句。因此，要执行多条语句，必须将它们写在一对花括号中。

- (d) 'if 块' 不一定总是与 'else 块' 关联。但是，'else 块' 必须始终与 `if` 关联。

- (e) 一个 **if-else** 语句可以嵌套在另一个 **if-else** 语句中。

## 练习

[A] 以下程序的输出将是什么：

```
(a) # include <stdio.h>
int main()
{
int a = 300, b, c ;
if ( a >= 400 )
b = 300 ;
c = 200 ;
printf ( " %d %d\n", b, c ) ;
return 0 ;
}
```

```
(b) # include <stdio.h>
int main()
{
int a = 500, b, c ;
if ( a >= 400 )
b = 300 ;
c = 200 ;
printf ( " %d %d\n", b, c ) ;
return 0 ;
}
```

```
(c) # include <stdio.h>
int main()
{
int x = 10, y = 20 ;
if ( x == y ) ;
printf ( " %d %d\n", x, y ) ;
return 0 ;
}
```

```
(d) # include <stdio.h>
int main()
{
int x = 3 ;
float y = 3.0 ;
if ( x == y )
printf ( " x and y are equal\n" ) ;
else
printf ( " x and y are not equal\n" ) ;
return 0 ;
}
```

```
(e) # include <stdio.h>
int main()
{
int x = 3, y, z ;
y = x = 10 ;
z = x < 10 ;
printf ( "x = %d y = %d z = %d\n", x, y, z ) ;
return 0 ;
}
```

```
(f) # include <stdio.h>
int main()
{
int i = 65 ;
char j = 'A' ;
if ( i == j )
printf ( "C is WOW\n" ) ;
else
printf ( "C is a headache\n" ) ;
return 0 ;
}
```

## [B] 指出以下程序中的错误（如果有）：

```
(a) # include <stdio.h>
int main()
{
float a = 12.25, b = 12.52 ;
if ( a = b )
printf ( "a and b are equal\n" ) ;
return 0 ;
}
```

```
(b) # include <stdio.h>
int main()
{
int j = 10, k = 12 ;
if ( k >= j )
{
k = j ;
j = k ;
}
return 0 ;
}
```

```
# include <stdio.h>
int main( )
{
    if ( 'X' < 'x' )
        printf ( "ascii value of X is smaller than that of x\n" ) ;
}
```

```
# include <stdio.h>
int main( )
{
    int x = 10 ;
    if ( x >= 2 ) then
        printf ( "%d\n", x ) ;
    return 0 ;
}
```

```
# include <stdio.h>
int main( )
{
    int x = 10, y = 15 ;
    if ( x % 2 == y % 3 )
        printf ( "Carpatians\n" ) ;
}
```

```
# include <stdio.h>
int main( )
{
    int x = 30, y = 40 ;
    if ( x == y )
        printf ( "x is equal to y\n" ) ;
    elseif ( x > y )
        printf ( "x is greater than y\n" ) ;
    elseif ( x < y )
        printf ( "x is less than y\n" ) ;
    return 0 ;
}
```

```
# include <stdio.h>
int main( )
{
    int a, b ;
    scanf ( "%d %d", a, b ) ;
    if ( a > b ) ;
```

