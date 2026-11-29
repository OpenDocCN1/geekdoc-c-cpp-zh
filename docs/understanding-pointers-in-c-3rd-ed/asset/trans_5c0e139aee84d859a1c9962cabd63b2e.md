

## 指针与字符串

假设我们想要存储 "Hello"。我们可以将其存储在字符串中，也可以请求 C 编译器将其存储在内存的某个位置，并将字符串的地址赋给一个 char 指针。如下所示：

```c
char str[] = "Hello";
char *p = "Hello";
```

这两种形式的使用存在微妙的差别。例如，我们不能将一个字符串赋给另一个字符串，而可以将一个 char 指针赋给另一个 char 指针。如下程序所示。

```c
/* Program 39 */
main()
{
 char str1[] = "Hello";
 char str2[10];
 char *s = "Good Morning";
 char *q;
 str2 = str1 ; /* error */
 q = s ; /* works */
}
```

另外，一旦字符串被定义，就不能将其初始化为另一组字符。与字符串不同，这种操作对 char 指针来说是完全有效的。

```c
/* Program 40 */
main()
{
 char str1[] = "Hello";
 char *p = "Hello";
 str1 = "Bye" ; /* error */
 p = "Bye" ; /* works */
}
```

## const 限定符

关键字 **const**（表示常量），如果存在，位于变量类型之前。它指定该变量的值在整个程序中不会改变。任何试图修改使用此限定符定义的变量的值的行为都会导致编译器报错。**const** 通常用于替换 #define 定义的常量。

**const** 限定符确保你的程序不会意外修改你打算设为常量的变量。它也提醒阅读程序清单的任何人，该变量不打算更改。带有此限定符的变量通常全大写命名，以提醒它们是常量。以下程序展示了 **const** 的用法。

```c
/* Program 41 */
main()
{
 float r, a;
 const float PI = 3.14 ;
 printf ( "\nEnter radius: " );
 scanf ( "%f", &r );
 a = PI * r * r ;
 printf ( "Area of circle = %f", a );
}
```

与 #define 相比，const 是一个更好的主意，因为通过将其适当地放置在函数内部或所有函数外部，可以控制其作用域。如果 const 放在函数内部，其效果将局限于该函数；而如果放在所有函数外部，其效果则是全局的。使用 #define 时无法进行如此精细的控制。

## const 指针

请看以下程序：

```c
/* Program 42 */
main( )
{
    char str1[] = "Nagpur" ;
    char str2[10] ;

    xstrcpy ( str2, str1 ) ;
    printf ( "\n%s", str2 ) ;
}
xstrcpy ( char *t, char *s )
{
    while ( *t != '\0' )
    {
        *t = *s ;
        t++ ;
        s++ ;
    }
    *t = '\0' ;
}
```

该程序只是使用函数 xstrcpy() 将 str1[] 的内容复制到 str2[] 中。如果我们在 xstrcpy() 的最后一条语句之后添加以下行，会发生什么？

```c
s = s - 6 ;
```

```c
*s = 'K' ;
```

这将把源字符串改为 "Kagpur"。我们不能确保源字符串在 xstrcpy() 中甚至不会意外更改吗？我们可以，通过将函数原型更改为

```c
void xstrcpy ( char*, const char* ) ;
```

相应地，定义将更改为：

```c
void xstrcpy ( char *t, const char* s )
{
    /* code */
}
```

以下代码片段将帮助你进一步巩固对 const 的认识。

```c
char *p = "Hello" ; /* 指针是变量，字符串也是 */
*p = 'M' ; /* 可行 */
p = "Bye" ; /* 可行 */
```

```c
const char *q = "Hello" ; /* 字符串是常量，指针不是 */
*q = 'M' ; /* 错误 */
q = "Bye" ; /* 可行 */
```

```c
char const *s = "Hello" ; /* 字符串是常量，指针不是 */
*s = 'M' ; /* 错误 */
s = "Bye" ; /* 可行 */
```

```c
char * const t = "Hello" ; /* 指针是常量，字符串不是 */
*t = 'M' ; /* 可行 */
t = "Bye" ; /* 错误 */
```

```c
const char * const u = "Hello" ; /* 字符串是常量，指针也是 */
*u = 'M' ; /* 错误 */
u = "Bye" ; /* 错误 */
```

## 返回 const 值

函数可以返回指向常量字符串的指针，如下所示。

```c
/* Program 43 */
main( )
{
    const char *fun( ) ;
    const char *p ;

    p = fun( ) ;
    *p = 'A' ; /* error */
    printf ( "\n%s", p ) ;
}

const char * fun( )
{
    return "Rain" ;
}
```

这里，由于函数 fun() 返回一个常量字符串，我们不能使用指针 p 来修改它。不仅如此，以下操作也是无效的：

- (a) main() 不能将返回值赋给指向非 const 字符串的指针。
- (b) main() 不能将返回值传递给期望指向非 const 字符串的指针的函数。

## 字符的二维数组

在前一章中，我们看到了几个二维数值数组的示例。现在让我们看一个类似的现象，但涉及字符。理解这一概念的最佳方法是通过一个程序。我们的示例程序要求你输入姓名。当你这样做时，它会将你的姓名与主列表进行核对，以查看你是否有资格进入宫殿。以下是该程序...

```c
/* Program 44 */
#include <string.h>
#define FOUND 1
#define NOTFOUND 0
main( )
{
    char masterlist[6][10] = {
        "akshay",
        "parag",
        "raman",
        "srinivas",
        "gopal",
        "rajesh"
    };

    int i, flag, a ;
    char yourname[10] ;

    printf ( "\nEnter your name : " ) ;
    scanf ( "%s", yourname ) ;

    flag = NOTFOUND ;
    for ( i = 0 ; i < 5 ; i++ )
    {
        a = strcmp ( &masterlist[i][0], yourname ) ;
        if ( a == 0 )
        {
            printf ( "Welcome, you can enter the palace" ) ;
            flag = FOUND ;
            break ;
        }
    }
    if ( flag == NOTFOUND )
        printf ( "Sorry, you are a trespasser" ) ;
}
```

以下是该程序两次示例运行的输出...

```
Enter your name: dinesh
Sorry, you are a trespasser
Enter your name: raman
Welcome, you can enter the palace
```

请注意二维字符数组是如何初始化的。数组声明中下标的顺序很重要。第一个下标给出数组中的名称数量，而第二个下标给出数组中每个项目的长度。

如果不是初始化名称，而是从键盘提供这些名称，程序片段将如下所示...

```c
for ( i = 0 ; i <= 5 ; ++i )
    scanf ( "%s", &masterlist[i][0] ) ;
```

在通过 strcmp() 比较字符串时，请注意字符串的地址正在被传递给 strcmp()。如上一节所示，如果两个字符串匹配，strcmp() 将返回值 0，否则将返回非零值。

变量 flag 用于记录控制是否进入了 if 内部。一开始，我们将此标志设置为 NOTFOUND。随后在循环中，如果名称匹配，此标志将设置为 FOUND。当控制到达 for 循环之外时，如果 flag 仍设置为 NOTFOUND，则意味着 masterlist[][] 中的任何名称都与从键盘提供的名称不匹配。

名称将按图 3.2 所示存储在内存中。请注意，每个字符串以 '\0' 结尾。如你所见，这种排列类似于二维数值数组。

| akshay\0 | parag\0 | raman\0 | srinivas\0 | gopal\0 | rajesh\0 |
|---|---|---|---|---|---|
| 1001 | 1011 | 1021 | 1031 | 1041 | 1051 |

图 3.2

这里，1001、1011、1021 等是连续名称的基地址。从上图可以看出，有些名称并未占用为其保留的所有字节。例如，尽管为存储名称 "akshay" 保留了 10 个字节，但它只占用 7 个字节。因此，3 个字节被浪费。同样，每个名称都有一定量的浪费。事实上，名称越多，浪费就越多。这不能避免吗？可以避免……通过使用一种称为指向字符串的指针数组的数据类型，这是我们下一个讨论的话题。

## 指向字符串的指针数组

众所周知，指针变量始终包含一个地址。因此，如果我们构建一个指针数组，它将包含若干地址。让我们看看先前示例中的名称如何存储在指针数组中。

```c
char *names[] = {
    "akshay",
    "parag",
    "raman",
    "srinivas",
    "gopal",
    "rajesh"
};
```

