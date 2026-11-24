

块可以作为参数传递给函数和方法，在第二部分“Foundation Framework”中，你将了解一些期望将块作为参数的方法。块的一个优势是，它们可以由系统调度，由其他处理器或应用程序中的其他线程执行。

让我们从一个简单的示例开始。回顾本章中编写的第一个名为 printMessage 的函数：

```
void printMessage (void)
{
    NSLog (@"Programming is fun.");
}
```

下面是一个完成相同任务的块：

```
^(void)
{
    NSLog (@"Programming is fun.");
}
```

块由前导插入符 ^ 字符标识。其后跟随块接受的带括号的参数列表。在我们的例子中，块不接受任何参数，因此我们像在函数定义中一样编写 void。

只要变量声明正确，就可以将此块分配给名为 printMessage 的变量（语法在这里变得棘手）：

```
void (^printMessage)(void) =
    ^(void) {
        NSLog (@"Programming is fun.");
    };
```

在等号左侧，我们指定 printMessage 是指向不接受参数且不返回值的块的指针。请注意，赋值语句以分号结束。

执行由变量引用的块的方式与调用函数相同：

```
printMessage ();
```

程序 13.6 将所有这些整合到一个示例中。

### 程序 13.6

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    void (^print_message)(void) =
        ^(void) {
            NSLog (@"Programming is fun.");
        };

    printMessage ();
    [pool drain];
    return 0;
}
```

### 程序 13.6 输出

```
Programming is fun.
```

程序 13.7 是程序 13.4 的重写版本，使用块而不是函数。块可以定义为全局或局部。在此示例中，我们将在 main 之外定义块，使其具有外部和全局作用域。

### 程序 13.7

```
#import <Foundation/Foundation.h>

// Block to calculate the nth triangular number
void (^calculateTriangularNumber) (int) =
    ^(int n) {
        int i, triangularNumber = 0;

        for ( i = 1; i <= n; ++i )
            triangularNumber += i;

        NSLog (@"Triangular number %i is %i.", n, triangularNumber);
    };

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    calculateTriangularNumber (10);
    calculateTriangularNumber (20);
    calculateTriangularNumber (50);

    [pool drain];

    return 0;
}
```

### 程序 13.7 输出

```
Triangular number 10 is 55
Triangular number 20 is 210
Triangular number 50 is 1275
```

比较程序 13.4 中函数的语法与程序 13.7 中定义的块的语法。块指针变量 calculateTriangularNumber 被定义为接受一个 int 参数且不返回值。

如前所述，块可以返回一个值。下面是程序 13.5 中 gcd 函数的块形式重写：

```
int (^gcd)(int, int) =
^(int u, int v) {
    int temp;

    while ( v != 0 ) {
        temp = u % v;
        u = v;
        v = temp;
    }

    return u;
};
```

块可以访问其定义所在作用域内的变量。该变量的值是块*定义时*的值。程序 13.8 说明了这一点。

### 程序 13.8

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int foo = 10;

    void (^printFoo)(void) =
    ^(void) {
        NSLog (@"foo = %i", foo);
    };

    foo = 15;

    printFoo ();

    [pool drain];
    return 0;
}
```

### 程序 13.8 输出

```
foo = 10
```

printFoo 块可以访问局部变量 foo 的值。请注意，显示的值是 10，而不是 15。这是因为该值是块定义时的值，而不是执行时的值。

默认情况下，你无法修改块外部定义的变量的值。因此，如果你尝试在块内更改 foo 的值（参见程序 13.9），编译器会报出以下错误消息：Assignment of read-only variable 'foo'。

### 程序 13.9

```
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int foo = 10;

    void (^printFoo) (void) =
    ^(void) {
        NSLog (@"foo = %i", foo);

        foo = 20; // ** THIS LINE GENERATES A COMPILER ERROR
    };

    foo = 15;

    printFoo ();
    NSLog (@"foo = %i", foo);

    [pool drain];
    return 0;
}
```

如果你在程序 13.9 中局部变量 foo 的定义前插入 __block 修饰符，使其读起来如下：

```
__block int foo = 10;
```

并运行程序，你将得到以下两行输出：

```
foo = 10
foo = 20
```

第一行验证传递给块的 foo 的值仍然是块定义时的值。第二行验证块能够将 foo 的值更改为 20。

这结束了我们对块的介绍。在第 15 章中，你将找到更多关于块用法的示例。

## 结构

Objective-C 语言除了数组之外，还提供了另一种对元素进行分组的工具。你也可以使用结构，结构是本节讨论的基础。

假设你想在程序中存储一个日期——例如 7/18/11——也许用于某些程序输出的标题，甚至用于计算目的。存储日期的自然方法是简单地将月份分配给名为 month 的整数变量，将日期分配给名为 day 的整数变量，将年份分配给名为 year 的整数变量。

因此，语句

```
int month = 7, day = 18, year = 2011;
```

将工作得很好。这是一种完全可接受的方法。但是，如果你的程序还需要存储多个日期怎么办？最好能以某种方式将这些三变量组分组。

你可以在 Objective-C 语言中定义一个名为 date 的结构，它由表示月份、日期和年份的三个组件组成。此类定义的语法相当简单：

```
struct date
{
    int month;
    int day;
    int year;
};
```

刚才定义的 date 结构包含三个名为 month、day 和 year 的整数成员。本质上，date 的定义在语言中定义了一个新类型，之后可以声明变量为 struct date 类型，如下面的定义所示：

```
struct date today;
```

你也可以通过单独的定义将名为 purchaseDate 的变量定义为相同类型：

```
struct date purchaseDate;
```

或者你可以简单地将两个定义放在同一行上：

```
struct date today, purchaseDate;
```

与 int、float 或 char 类型的变量不同，处理结构变量时需要特殊语法。结构成员通过指定变量名，后跟句点和成员名来访问。例如，要将变量 today 中 day 的值设置为 21，你会写：

```
today.day = 21;
```

请注意，变量名、句点和成员名之间不允许有空格。

等等！这不是我们用来访问对象属性的同一个运算符吗？回顾一下，我们可以写这样的语句

```
myRect.width = 12;
```

以调用 Rectangle 对象的 setter 方法（名为 setWidth:），并将参数值 12 传递给它。这里不会产生混淆：编译器会确定点运算符左侧是结构还是对象，并妥善处理情况。

回到 struct date 示例，要将 today 中的 year 设置为 2011，可以使用此表达式：

```
today.year = 2011;
```

