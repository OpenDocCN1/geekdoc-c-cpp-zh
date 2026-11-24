

该程序。

请务必理解前面程序中函数调用的层次结构：main() 函数调用 dateUpdate()，而 dateUpdate() 又调用 numberOfDays()，numberOfDays() 本身又调用 isLeapYear() 函数。

## 用于存储时间的结构

假设你需要在程序中存储表示各种时间（以小时、分钟和秒表示）的值。由于你已经看到我们的日期结构在帮助你逻辑地分组日、月、年方面有多么有用，因此使用一个你可以恰当地称之为 time 的结构来分组小时、分钟和秒似乎是很自然的。结构定义很简单，如下：

```
struct time
{
    int  hour;
    int  minutes;
    int  seconds;
};
```

大多数计算机系统选择使用24小时制来表示时间，即军用时间。这种表示方式避免了需要用 a.m. 或 p.m. 来限定时间的麻烦。小时从午夜12点的0开始，每次增加1，直到达到23，即表示晚上11:00。例如，4:30表示凌晨4:30，而16:30表示下午4:30；12:00表示中午，而00:01表示午夜过1分钟。

几乎所有计算机系统内部都有一个始终运行的时钟。这个时钟用于多种用途，例如向用户报告当前时间、在特定时间触发某些事件或执行某些程序，或记录特定事件发生的时间。通常有一个或多个计算机程序与时钟相关联。例如，其中一个程序可能每秒执行一次，以更新存储在计算机内存某处的当前时间。

假设你想模仿前面描述的程序的功能——也就是说，开发一个每秒更新一次时间的程序。如果你想一想（此处双关语），你会发现这个问题与将日期更新一天的问题非常相似。

正如寻找下一天有一些特殊要求一样，更新时间的过程也有特殊要求。特别是，必须处理以下特殊情况：

- 1. 如果秒数达到60，则必须将秒数重置为0并将分钟数增加1。
- 2. 如果分钟数达到60，则必须将分钟数重置为0并将小时数增加1。
- 3. 如果小时数达到24，则必须将小时数、分钟数和秒数都重置为0。

## 程序8.5 每秒更新一次时间

点击此处查看代码图像

```
// Program to update the time by one second

#include <stdio.h>

struct time
{
    int hour;
    int minutes;
    int seconds;
};

int main (void)
{
    struct time  timeUpdate (struct time  now);
    struct time  currentTime, nextTime;

    printf ("Enter the time (hh:mm:ss): ");
    scanf ("%i:%i:%i", &currentTime.hour,
           &currentTime.minutes, &currentTime.seconds);

    nextTime = timeUpdate (currentTime);

    printf ("Updated time is %.2i:%.2i:%.2i\n",
            nextTime.hour, nextTime.minutes, nextTime.seconds );

    return 0;
}

// Function to update the time by one second

struct time  timeUpdate (struct time  now)
{
    ++now.seconds;

    if ( now.seconds == 60 ) {  // next minute
        now.seconds = 0;
        ++now.minutes;
    }

    if ( now.minutes == 60 ) {  // next hour
        now.minutes = 0;
        ++now.hour;

        if ( now.hour == 24 ) // midnight
            now.hour = 0;
    }

    return now;
}
```

点击此处查看代码图像

## 程序8.5 输出

点击此处查看代码图像

```
Enter the time (hh:mm:ss): 12:23:55
Updated time is 12:23:56
```

## 程序8.5 输出（重新运行）

点击此处查看代码图像

```
Enter the time (hh:mm:ss): 16:12:59
Updated time is 16:13:00
```

## 程序8.5 输出（第二次重新运行）

点击此处查看代码图像

```
Enter the time (hh:mm:ss): 23:59:59
Updated time is 00:00:00
```

main() 例程提示用户输入时间。scanf() 调用使用格式字符串

"%i:%i:%i"

来读取数据。在格式字符串中指定非格式字符（例如 ':'）会向 scanf() 函数表明该特定字符预期作为输入。因此，程序8.5中列出的格式字符串指定要输入三个整数值——第一个由冒号与第二个分隔，第二个由冒号与第三个分隔。在第15章“C语言中的输入和输出操作”中，你将学习 scanf() 函数如何返回一个值，该值可以被测试以确定输入的值是否格式正确。

输入时间后，程序调用 timeUpdate() 函数，并将 currentTime 作为参数传递。函数返回的结果被赋给 struct time 变量 nextTime，然后通过适当的 printf() 调用显示。timeUpdate() 函数开始执行时，先将 now 中的时间“加一秒”。然后进行测试，以确定秒数是否达到60。如果达到，则将秒数重置为0并将分钟数增加1。接着进行另一项测试，以查看分钟数是否现在达到60，如果达到，则将分钟数重置为0并将小时数增加1。最后，如果满足上述两个条件，则进行测试以查看小时数是否等于24；也就是说，是否正好是午夜。如果是，则将小时数重置为0。然后函数将 now 的值（包含更新后的时间）返回给调用例程。

## 初始化结构

初始化结构与初始化数组类似——元素简单地列在一对花括号内，每个元素之间用逗号分隔。

可以使用下面的语句将日期结构变量 today 初始化为2015年7月2日：

点击此处查看代码图像

```
struct date today = { 7, 2, 2015 };
```

下面的语句

点击此处查看代码图像

```
struct time this_time = { 3, 29, 55 };
```

定义 struct time 变量 this_time 并将其值设置为凌晨3:29:55。与其他变量一样，如果 this_time 是局部结构变量，则每次进入函数时都会对其进行初始化。如果将结构变量设为 static（在其前面放置关键字 static），则它仅在程序执行开始时初始化一次。无论哪种情况，花括号内列出的初始值都必须是常量表达式。

与数组初始化一样，列出的值可能少于结构中包含的值。因此，下面的语句

点击此处查看代码图像

```
struct time time1 = { 12, 10 };
```

将 time1.hour 设置为12，将 time1.minutes 设置为10，但不为 time1.seconds 提供初始值。在这种情况下，其默认初始值是未定义的。

你也可以在初始化列表中指定成员名称。在这种情况下，一般格式是

```
.member = value
```

这种方法使你可以按任何顺序初始化成员，或仅初始化指定成员。例如，

点击此处查看代码图像

```
struct time time1 = { .hour = 12, .minutes = 10 };
```

将 time1 变量设置为与前面示例中相同的初始值。下面的语句

点击此处查看代码图像

```
struct date today = { .year = 2015 };
```

仅将日期结构变量 today 的 year 成员设置为2015。

## 复合字面量

你可以使用所谓的复合字面量在单个语句中向结构赋一个或多个值。例如，假设 today 之前已声明为 struct date 变量，那么程序8.1中所示的 today 成员赋值也可以用单个语句完成，如下所示：

点击此处查看代码图像

```
today = (struct date) { 9, 25, 2015 };
```

请注意，此语句可以出现在程序中的任何位置；它不是声明语句。类型转换运算符用于告诉编译器表达式的类型（在此例中为 struct date），后面跟着要按顺序赋给结构成员的值列表。这些值的列出方式与初始化结构变量时相同。

你也可以使用 .member 表示法来指定值，如下所示：

点击此处查看代码图像

```
today = (struct date) { .month = 9, .day = 25, .year = 2015 };
```

使用这种方法的优点是参数可以按任何顺序出现。如果不显式指定成员名称，则必须按它们在结构中定义的顺序提供。

下面的示例展示了程序8.4中的 dateUpdate() 函数，重写以利用复合字面量：

点击此处查看代码图像

```
// Function to calculate tomorrow's date - using compound literals
```

