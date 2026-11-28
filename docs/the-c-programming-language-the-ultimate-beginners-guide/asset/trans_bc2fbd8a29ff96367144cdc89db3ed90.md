

case，程序似乎无法正常运行。请调整 case 语句，使其同时处理大写和小写输入，从而解决这个问题。

编辑源代码，为小写字母添加重复的 case 语句，如下所示：

```c
1  #include <stdio.h>
2
3  int main()
4  {
5      char a;
6
7      puts("Vacation options: ");
8      puts("A - Airfare");
9      puts("B - Hotel");
10     puts("C - Rental Car");
11     scanf("%c", &a);
12
13     switch(a)
14     {
15         case 'A':
16             puts("You have selected the airfare");
17             break;
18         case 'a':
19             puts("You have selected the airfare");
20             break;
21         case 'B':
22             puts("You have selected Hotel");
23             break;
24         case 'b':
25             puts("You have selected Hotel");
26             break;
27         case 'C':
28             puts("You have selected Rental Car");
29             break;
30         case 'c':
31             puts("You have selected Rental Car");
32             break;
33         default:
34             puts("That is an invalid choice");
35     }
36     return(0);
37 }
38
39
40
```

保存更改，然后构建并运行代码。现在，无论输入大写还是小写字母，判断都能正常工作。如你所见，代码行数明显增加了。下面是另一种写法，它同样能接受大写和小写字母，并且能稍微减少代码行数。

```c
#include <stdio.h>

int main()
{
        char a;

        puts("Vacation options: ");
        puts("A - Airfare");
        puts("B - Hotel");
        puts("C - Rental Car");
        scanf("%c", &a);

        switch(a)
        {
        case 'A':
        case 'a':
                puts("You have selected the airfare");
                break;
        case 'B':
        case 'b':
                puts("You have selected Hotel");
                break;
        case 'C':
        case 'c':
                puts("You have selected Rental Car");
                break;
        default:
                puts("That is an invalid choice");
        }

        return(0);
}
```

你也可以使用 C 语言中用于修改字符大小写的函数来解决这个问题。该主题将在另一章中介绍。改变程序流程的另一种方式是让一条或多条语句反复重复执行。这个过程称为循环。

## while 循环

C 语言提供了多种循环方式。本节我们将讨论 while 类型的循环。你将学会如何设置循环、如何确定何时停止循环，以及如何在循环结束前跳出循环。

循环是一种通过重复执行来控制程序运行的方式。你必须指定一个使循环重复的条件、一组重复执行的语句，以及一种让循环停止的方式。在下面的代码中，一个 while 循环从 1 数到 10。

```c
1  #include <stdio.h>
2
3  int main()
4  {
5      int x;
6
7      x = 1;
8      while(x <= 10)
9      {
10         printf("%d\n",x);
11         x++;
12     }
13
14     return(0);
15 }
16
17
```

循环条件在第 8 行指定。它的含义是：只要变量 x 的值小于或等于 10——只要该条件为真——第 9 行和第 12 行之间花括号内的循环语句就会重复执行。x 的值在第 7 行初始化。

在第 11 行，变量 x 的值递增。因此只要 x 不断增大，循环就会一直重复，直到 x 大于 10。构建并运行代码，你会看到从 1 到 10 的值依次显示出来。

现在，假设你想数到 20。你能想到需要在源代码的哪个位置做这个修改吗？很简单：把 while 循环中的条件从 10 改为 20。保存该修改，然后构建并运行代码。

```c
1  #include <stdio.h>
2
3  int main()
4  {
5      int x;
6
7      x = 1;
8      while(x <= 20)
9      {
10         printf("%d\n",x);
11         x++;
12     }
13
14     return(0);
15 }
16
17
```

现在，1 到 20 的值都会显示出来。假设你不想每次加 1，而是只想显示 2 到 20 之间的偶数。这需要多思考一下，因为它改变了两个方面：初始化以及变量 x 的值如何递增。

第一个改动是在第 7 行把变量 x 初始化为 2。既然要按 2 来计数，那就从 2 开始。然后，修改第 11 行，使 x 的值每次增加 2，这其实并不是真正的递增；它是一个数学运算。x 等于 x 的值加 2。

```c
1  #include <stdio.h>
2
3  int main()
4  {
5      int x;
6
7      x = 2;
8      while(x <= 20)
9      {
10         printf("%d\n",x);
11         x = x + 2;
12     }
13
14     return(0);
15 }
16
17
```

保存、构建并运行代码。你会看到 2 到 20 之间的偶数。循环也可以倒着计数。如果你要倒着数，比如从 10 数到 1，你能想到该如何修改代码来实现吗？显然，需要做几处改动。

如果你要从 10 开始，就需要把初始值改为 10。然后，条件也需要改变，因为按原来的条件循环就不会重复执行了。条件应该是：while x 大于零。接着第 11 行的语句也需要修改。每次循环时 x 的值都应该递减。

```c
1  #include <stdio.h>
2
3  int main()
4  {
5      int x;
6
7      x = 10;
8      while(x > 0)
9      {
10         printf("%d\n",x);
11         x--;
12     }
13
14     return(0);
15 }
16
17
```

保存、构建并运行代码。这样循环就从 10 数到 1 了。请看下面的代码：

```c
1  #include <stdio.h>
2  #include <stdlib.h>
3  #include <time.h>
4
5  int main()
6  {
7      int x, r;
8
9      srand((unsigned)time(NULL));                     /*Seed randomizer */
10
11     x = 10;
12     while(x > 0)
13     {
14         r = rand();
15         printf("%d\n", r);
16         x--;
17     }
18
19     return(0);
20
21 }
22
23
```

这段代码使用了上一章介绍的 `srand` 和 `rand` 函数。这些函数用于生成随机数。在这里，一个 `while` 循环显示十个随机数。构建并运行代码。现在我们来讨论几个整理这些数字的小技巧。

第一个是求模运算符，也就是百分号 '%'。求模计算的是一个值除以后剩下的余数，就像剩下的东西一样。实际上，请看下面的代码来了解演示：

```c
#include <stdio.h>

int main()
{
        int a, b;

        a = 7;
        while(a < 30)
        {
                b = a % 7;                /* b equals a mod 7 */
                printf("%d %% 7 = %d\n",a,b);
                a++;
        }
        return(0);
}
```

在这里，我们用一个 `C` 程序来教你 `C`。`while` 循环依次遍历 `7` 到 `30` 的值。它向你展示了求模运算符如何影响这些值中的每一个。构建并运行代码。

求模运算符会给你一个余数。例如，`10 % 7` 的结果是 `3`。这是因为 `7` 除进 `10` 一次，还余 `3`。你可以看到，对于模 `7`，无论使用什么初始值，结果总是在 `0` 到 `6` 之间。

现在在下面的代码中，修改第 `15` 行的值，使 `printf` 函数显示 `r % 100` 的值。

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main()
{
        int x, r;

        srand((unsigned)time(NULL));         /*Seed randomizer */
```

