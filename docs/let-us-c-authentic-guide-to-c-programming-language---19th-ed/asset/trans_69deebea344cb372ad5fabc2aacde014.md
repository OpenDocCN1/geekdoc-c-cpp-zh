

{
auto int i = 1;
static int j = 1;
i = i + 1;
j = j + 1;
printf( "%d %d\n", i, j );
}

程序的输出如下...

```
2 2
2 3
2 4
```

无论我们调用 increment() 多少次，i 每次都会被初始化为 1，而 j 仅在第一次调用 increment() 时被初始化为 1。当控制权从 increment() 返回时，变量 i 会销毁，而 j 作为静态变量，会保留其最新值并继续存在。j 仅在程序执行结束时才会销毁。

## 外部存储类

- 外部存储类变量的特点如下：
- 存储：内存。
- 默认值：零。
- 作用域：全局。
- 生命周期：只要程序执行未结束。

外部变量与我们之前讨论过的变量不同，其作用域是全局的，而非局部的。外部变量在所有函数之外声明，可供所有需要使用它们的语句访问。下面是一个说明此事实的示例。

```c
#include <stdio.h>
int i;
void increment( );
void decrement( );
int main( )
{
 printf( "\n%i = %d", i );
 increment();
 increment();
 decrement();
 decrement();
 return 0;
}
void increment()
{
i = i + 1 ;
printf ( "on incrementing i = %d\n", i ) ;
}
void decrement()
{
i = i - 1 ;
printf ( "on decrementing i = %d\n", i ) ;
}
```

程序的输出如下：

```
i = 0
on incrementing i = 1
on incrementing i = 2
on decrementing i = 1
on decrementing i = 0
```

从上面的输出可以看出，变量 i 可供 increment() 和 decrement() 函数使用，因为 i 已在所有函数之外定义。

请看下面的程序。

```c
#include <stdio.h>
int x = 21 ;
int main( )
{
extern int y ;
printf ( "%d %d\n", x, y ) ;
return 0 ;
}
int y = 31 ;
```

这里，x 和 y 都是全局变量。由于两者都在所有函数之外定义，因此两者都享有外部存储类。请注意下面两条语句之间的区别：

```
extern int y ;
int y = 31 ;
```

这里，第一条语句是声明，而第二条是定义。当我们声明一个变量时，不会为其保留空间；而当我们定义它时，会在内存中为其保留空间。我们必须声明 y，因为它在 printf() 中被使用，此时其定义尚未出现。无需声明 x，因为它在使用之前已定义。还要记住，一个变量可以被多次声明，但只能定义一次。

另一个小问题——下面程序的输出将是什么？

```c
#include <stdio.h>
int x = 10 ;
void display ( ) ;
int main( )
{
    int x = 20 ;
    printf ( "%d\n", x ) ;
    display ( ) ;
    return 0 ;
}
void display( )
{
    printf ( "%d\n", x ) ;
}
```

这里 x 在两个地方被定义，一次在 main() 之外，一次在其内部。当控制权到达 main() 中的 printf() 时，会打印哪个 x？是局部变量 x，因为它优先于全局 x。因此 printf() 输出 20。当调用 display() 且控制权到达其中的 printf() 时，不存在此类冲突，因为局部 x（值为 20）在此不可用。因此，这次将打印全局 x 的值，即 10。

## 何时使用什么

我们可以针对不同编程场景下不同存储类的使用制定一些基本规则，旨在：

- (a) 节省变量占用的内存空间
- (b) 提高程序执行速度

规则如下：

- (a) 仅对程序中使用非常频繁的变量（如循环计数器）使用 register 存储类。
- (b) 仅当希望变量在函数调用之间保持其值时，才使用 static 存储类。
- (c) 仅对程序中几乎所有函数都要使用的变量使用 extern 存储类。这样可以避免在函数调用时不必要地将这些变量作为参数传递。
- (d) 如果不存在上述任何明确需求，请使用 auto 存储类。

## 几个微妙问题

现在让我们来看看关于存储类的一些微妙问题。

- (a) 函数中定义的所有 auto 变量在每次调用函数时都会在栈上创建。当控制权从函数返回时，这些变量会销毁。但是，如果函数内的变量定义为 static，则它们不会在栈上创建。相反，它们会在内存中称为“数据段”的位置创建。此类变量仅在程序执行结束时才会销毁。
- (b) 静态变量也可以在所有函数之外定义。此变量的作用域仅限于其声明所在的同一文件。这意味着该变量不可用于在其他文件中定义的任何函数。
- (c) 如果变量在所有函数之外定义，那么它不仅可用于定义它的文件中的所有其他函数，还可用于在其他文件中定义的函数。在其他文件中，该变量应声明为 extern。下面的程序展示了这一点：

```c
/* PR1.C */
#include <stdio.h>
int i = 35 ;
int fun1( ) ;
int fun2( ) ;
int main( )
{
    printf( "%d\n", i ) ;
    fun1( ) ;
    fun2( ) ;
    return 0 ;
}
```

```c
/* FUNCTIONS.C */
#include <stdio.h>
extern int i ;
int fun1( )
{
    i++ ;
    printf( "%d\n", i ) ;
    return 0 ;
}
int fun2( )
{
    i-- ;
    printf( "%d\n", i ) ;
    return 0 ;
}
```

程序的输出将是

```
35
36
35
```

- (d) 在以下语句中，前三个是定义，最后一个是声明。

```
auto int i ; static int j ; register int k ; extern int l ;
```

当你吸收了本章介绍的存储类内容后，请务必查看第 24 章，以获取更详细的解释。

## 练习

### [A] 下列程序的输出将是什么？

```c
#include <stdio.h>
int i = 0;
void val();
int main()
{
    printf ( "main's i = %d\n", i ) ;
    i++ ;
    val () ;
    printf ( "main's i = %d\n", i ) ;
    val () ;
    return 0 ;
}
void val()
{
    i = 100 ;
    printf ( "val's i = %d\n", i ) ;
    i++ ;
}
```

```c
#include <stdio.h>
int main()
{
    static int count = 5 ;
    printf ( "count = %d\n", count-- ) ;
    if ( count == 0 )
    {
        main() ;
    }
    return 0 ;
}
```

```c
#include <stdio.h>
void func( ) ;
int main( )
{
    func( ) ;
    func( ) ;
    return 0 ;
}
void func( )
{
    auto int i = 0 ;
    register int j = 0 ;
    static int k = 0 ;
    i++ ; j++ ; k++ ;
    printf ( "%d %d %d\n", i, j, k ) ;
}
```

```c
#include <stdio.h>
int x = 10 ;
int main( )
{
    int x = 20 ;
    {
        int x = 30 ;
        printf ( "%d\n", x ) ;
    }
    printf ( "%d\n", x ) ;
    return 0 ;
}
```

### [B] 指出下列程序中的错误（如有）：

```c
#include <stdio.h>
int main( )
{
    long num = 2 ;
    printf ( "%d\n", num ) ;
    return 0 ;
}
```

```c
int main()
{
    char ch = 200 ;
    printf ( "%d\n", ch ) ;
    return 0 ;
}
```

```c
(c) #include <stdio.h>
int main()
{
    long float a = 25.345e454 ;
    unsigned double b = 25 ;
    printf ( "%lf %d\n", a, b ) ;
    return 0 ;
}
```

```c
(d) #include <stdio.h>
static int y ;
int main()
{
    static int z ;
    printf ( "%d %d\n", y, z ) ;
    return 0 ;
}
```

### [C] 判断下列陈述是真是假：

- (a) 自动存储类变量的值在各次函数调用之间保持不变。
- (b) 如果 CPU 寄存器不可用，register 存储类变量将被视为 static 存储类变量。
- (c) 如果尝试对 float 变量使用 register 存储类，编译器将报告错误消息。
- (d) 自动变量的默认值为零。
- (e) 静态变量的生命周期持续到控制权留在其定义所在的块内为止。
- (f) 如果要定义全局变量，则其声明中需要 extern 关键字。
- (g) 寄存器变量的地址不可访问。

