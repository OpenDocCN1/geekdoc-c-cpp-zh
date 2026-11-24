

接下来，对变量 count 应用地址运算符，其效果是创建指向该变量的指针，程序随后将该指针赋给变量 intPtr。

程序中下一条语句的执行过程如下：

```
x = *intPtr;
```

执行过程如下：间接运算符告诉 Objective-C 系统将变量 intPtr 视为包含指向另一个数据项的指针。随后使用该指针访问所需的数据项，其类型由指针变量的声明指定。因为你在声明变量时告诉了编译器 intPtr 指向整数，所以编译器知道表达式 *intPtr 引用的值是整数。另外，因为你在前一条程序语句中将 intPtr 设置为指向整数变量 count，因此该表达式间接访问 count 的值。

程序 13.12 说明了指针变量的一些有趣特性。该程序使用了指向字符的指针。

### 程序 13.12

```objectivec
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    char c = 'Q';
    char *charPtr = &c;

    NSLog (@"%c %c", c, *charPtr);

    c = '/';
    NSLog (@"%c %c", c, *charPtr);

    *charPtr = '(';
    NSLog (@"%c %c", c, *charPtr);

    [pool drain];
    return 0;
}
```

### 程序 13.12 输出

```
Q Q
/ /
( (
```

字符变量 c 已定义并初始化为字符 'Q'。在程序的下一行中，变量 charPtr 被定义为类型 "指向 char 的指针"，这意味着存储在该变量中的任何值都应被视为对字符的间接引用（指针）。请注意，你可以以常规方式为此变量赋初值。你在程序中赋给 charPtr 的值是指向变量 c 的指针，该指针通过对变量 c 应用地址运算符获得。（请注意，如果 c 在此语句之后定义，此初始化会生成编译器错误，因为变量必须始终在其值在表达式中被引用之前声明。）

变量 charPtr 的声明及其初始值的赋值也可以等价地表达为两条独立的语句，如下所示

```c
char *charPtr;
charPtr = &c;
```

（而不是通过以下语句

```c
char *charPtr;
*charPtr = &c;
```

正如单行声明可能暗示的那样）。

请记住，在 Objective-C 中，指针的值在被设置为指向某物之前是没有意义的。

第一个 NSLog 调用仅显示变量 c 的内容以及 charPtr 引用的变量的内容。因为你将 charPtr 设置为指向变量 c，所以显示的值是 c 的内容，这由程序输出的第一行验证。

在程序的下一行中，字符 '/' 被赋给字符变量 c。因为 charPtr 仍然指向变量 c，因此在随后的 NSLog 调用中显示 *charPtr 的值会在终端上正确显示 c 的这个新值。这是一个重要概念。除非 charPtr 的值发生变化，否则表达式 *charPtr 始终访问 c 的值。因此，随着 c 的值变化，*charPtr 的值也随之变化。

前面的讨论可以帮助你理解程序中接下来出现的程序语句的工作原理。我们提到，除非 charPtr 被更改，否则表达式 *charPtr 将始终引用 c 的值。因此，在表达式中

```c
*charPtr = '(';
```

左括号字符正在被赋给 c。更正式地说，字符 '(' 被赋给 charPtr 指向的变量。你知道这个变量是 c，因为你在程序开始时将指向 c 的指针放在了 charPtr 中。

前面的概念是你理解指针操作的关键。如果此时它们仍然有点不清楚，请回顾它们。

## 指针和结构

你已经了解如何定义指向基本数据类型（如 int 或 char）的指针。但你也可以定义指向结构的指针。本章前面，你定义了日期结构，如下所示：

```c
struct date
{
    int month;
    int day;
    int year;
};
```

正如你定义类型为 struct date 的变量，例如 struct date todaysDate；

你可以定义一个变量作为指向 struct date 变量的指针：struct date *datePtr；

然后你可以按预期方式使用刚刚定义的变量 datePtr。例如，你可以使用以下赋值语句将其设置为指向 todaysDate：datePtr = &todaysDate；

进行此类赋值后，你可以通过以下方式间接访问 datePtr 指向的日期结构的任何成员：(*datePtr).day = 21；

该语句将 datePtr 指向的日期结构的 day 设置为 21。需要括号，因为结构成员运算符 . 的优先级高于间接运算符 *。

要测试 datePtr 指向的日期结构中存储的 month 的值，你可以使用类似以下的语句：if ( (*datePtr).month == 12 ) ...

指向结构的指针使用非常频繁，以至于语言有一个特殊的运算符。结构指针运算符 ->（即连字符后跟大于号）允许原本应写为 (*x).y 的表达式更清晰地表示为 x->y

因此你可以方便地将前面的 if 语句写成如下形式：if ( datePtr->month == 12 ) ...

我们使用结构指针的概念重写了程序 13.10（即第一个说明结构的程序）。程序 13.13 展示了该程序。

### 程序 13.13

```objectivec
// Program to illustrate structure pointers
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

struct date
{
    int month;
    int day;
    int year;
};

struct date today, *datePtr;

datePtr = &today;
datePtr->month = 9;
datePtr->day = 25;
datePtr->year = 2011;

NSLog(@"Today's date is %i/%i.%i.",
      datePtr->month, datePtr->day, datePtr->year % 100);

[pool drain];
return 0;
}
```

### 程序 13.13 输出

今天的日期是 9/25/11。

## 指针、方法和函数

你可以以常规方式将指针作为参数传递给方法或函数，并且可以让函数或方法将指针作为其结果返回。仔细想想，你的 `alloc` 和 `init` 方法一直在做这件事——返回指针。我们将在本章末尾更详细地介绍这一点。

### 程序 13.14

```objectivec
// Pointers as arguments to functions
#import <Foundation/Foundation.h>

void exchange (int *pint1, int *pint2)
{
    int temp;

    temp = *pint1;
    *pint1 = *pint2;
    *pint2 = temp;
}

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    void exchange (int *pint1, int *pint2);
    int i1 = -5, i2 = 66, *p1 = &i1, *p2 = &i2;

    NSLog (@"i1 = %i, i2 = %i", i1, i2);

    exchange (p1, p2);
    NSLog (@"i1 = %i, i2 = %i", i1, i2);

    exchange (&i1, &i2);
    NSLog (@"i1 = %i, i2 = %i", i1, i2);

    [pool drain];
    return 0;
}
```

### 程序 13.14 输出

| 程序 13.14 输出 |
| :--- |
| i1 = -5, i2 = 66 |
| i1 = 66, i2 = -5 |
| i1 = -5, i2 = 66 |

exchange 函数的目的是交换其两个参数所指向的两个整数值。局部整数变量 temp 用于在交换过程中保存其中一个整数值。其值设置为等于 pint1 指向的整数。然后将 pint2 指向的整数复制到 pint1 指向的整数中，并将 temp 的值存储在 pint2 指向的整数中，从而完成交换。

main 例程定义了值分别为 -5 和 66 的整数 i1 和 i2。然后定义两个整数指针 p1 和 p2，并分别将其设置为指向 i1 和 i2。接下来，程序显示 i1 和 i2 的值并调用 exchange 函数，将两个指针（p1 和 p2）作为参数传递。exchange 函数交换 p1 指向的整数所包含的值与 p2 指向的整数所包含的值。因为 p1 指向 i1，p2 指向 i2，所以该函数交换了 i1 和 i2 的值。第二个 NSLog 调用的输出验证了交换工作正常。

第二次调用 exchange 稍微有趣一些。这次，传递给函数的参数是通过对这两个变量应用地址运算符即时生成的指向 i1 和 i2 的指针。因为表达式 &i1 生成指向整数变量 i1 的指针，这与你的函数对第一个参数所期望的类型（指向整数的指针）一致。第二个参数也是如此。正如你从程序输出中所见，exchange 函数完成了它的工作，并将 i1 和 i2 的值切换回了它们的原始值。

详细研究程序 13.14。它通过一个小示例说明了在处理 Objective-C 中的指针时的关键概念。

## 指针和数组

如果你有一个名为 values 的 100 个整数的数组，你可以定义一个名为 valuesPtr 的指针，并使用以下语句访问该数组中包含的整数：

```c
int *valuesPtr;
```

