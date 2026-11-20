

```c
printf( "About time soccer players learn C\n" );
printf( "and said goodbye to soccer\n" );
exit( 1 ); /* terminates program execution */
}
sos :
printf( "To err is human!\n" );
return 0;
}
```

下面是该程序的两个运行示例...

```
Enter the number of goals scored against India 3
To err is human!
Enter the number of goals scored against India 7
About time soccer players learn C
and said goodbye to soccer
```

下面的说明有助于更清晰地理解程序的工作原理。

- 如果条件满足，`goto` 语句将控制权转移到标签 `sos`，导致 `sos` 之后的 `printf()` 被执行。

- 标签可以单独占一行，也可以与其后的语句在同一行，如，

```c
sos : printf( "To err is human!\n" );
```

- 任意数量的 `goto` 都可以将控制权转移到同一个标签。

- `exit()` 是标准库函数，用于终止程序的执行。有必要使用此函数，因为我们不希望在 else 块执行后，下面的语句

```c
printf( "To err is human!\n" );
```

被执行。

- `exit()` 中使用的参数 1 表示终止的原因。如果程序中有多个退出点，可以使用此参数来找出是哪个退出点终止了执行。

- 为了让 `exit()` 函数正常工作，我们需要 `#include` 文件 'stdlib.h'。

避免使用 `goto` 关键字！它会模糊控制流程，使程序不可靠、难以阅读且难以调试。在困难的编程场景中，使用 **goto** 将控制权转移到你想要的地方似乎很容易。然而，几乎总是可以使用 **if, if, while, do-while** 和 **switch** 以更优雅的方式编写同一个程序。这些结构更加合乎逻辑，也更容易理解。

使用 **goto** 的唯一编程场景是，当我们希望将控制权从包含在多个其他循环中的循环中取出时。下面的程序说明了这一点：

```c
#include <stdio.h>
int main()
{
    int i, j, k;
    for (i = 1; i <= 3; i++)
    {
        for (j = 1; j <= 3; j++)
        {
            for (k = 1; k <= 3; k++)
            {
                if (i == 3 && j == 3 && k == 3)
                    goto out;
                else
                    printf("%d %d %d\n", i, j, k);
            }
        }
    }
    out:
    printf("Out of the loops at last\n");
    return 0;
}
```

请仔细阅读该程序并找出其工作原理。另外，编写一个不使用 **goto** 来实现相同逻辑的程序。

![](img/514a0dd9e574c2180d1bdfd5c1b238ae_133_0.png)

## 问题 7.1

编写一个菜单驱动程序，包含以下选项：

- 1. 数字的阶乘
- 2. 判断是否为质数
- 3. 判断奇偶
- 4. 退出

选择菜单项后，应执行相应操作，操作完成后菜单应重新出现。除非用户选择 '退出' 选项，否则程序应继续运行。

## 程序

```c
/* Menu driven program */
#include <stdio.h>
#include <stdlib.h>
int main()
{
    int choice, num, i, fact;
    while (1)
    {
        printf("\n1. Factorial\n");
        printf("\n2. Prime\n");
        printf("\n3. Odd / Even\n");
        printf("\n4. Exit\n");
        printf("Your choice");
        scanf("%d", &choice);
        switch (choice)
        {
            case 1:
                printf("\nEnter number: ");
                scanf("%d", &num);
                fact = 1;
                for (i = 1; i <= num; i++)
                    fact = fact * i;
                printf("Factorial value = %d\n", fact);
                break;
            case 2:
                printf("\nEnter number: ");
                scanf("%d", &num);
                for (i = 2; i < num; i++)
                {
                    if (num % i == 0)
                    {
                        printf("Not a prime number\n");
                        break;
                    }
                }
                if (i == num)
                    printf("Prime number\n");
                break;
            case 3:
                printf("\nEnter number: ");
                scanf("%d", &num);
                if (num % 2 == 0)
                    printf("Even number\n");
                else
                    printf("Odd number\n");
                break;
            case 4:
                exit(0); /* Terminates program execution */
            default:
                printf("Wrong choice!\n");
        }
    }
    return 0;
}
```

## 输出

```
1. Factorial
2. Prime
3. Odd / Even
4. Exit
Your choice?
1
Enter number: 5
Factorial value = 120
1. Factorial
2. Prime
3. Odd / Even
4. Exit
Your choice? 2
Enter number: 13
Prime number
1. Factorial
2. Prime
3. Odd / Even
4. Exit
Your choice ? 3
Enter number: 13
Odd number
1. Factorial
2. Prime
3. Odd / Even
4. Exit
Your choice ? 4
```

## 练习

### [A] 以下程序的输出将是什么？

```c
(a) #include <stdio.h>
int main()
{
    char suite = 3;
    switch (suite)
    {
        case 1:
            printf("Diamond\n");
        case 2:
            printf("Spade\n");
        default:
            printf("Heart\n");
    }
    printf("I thought one wears a suite\n");
    return 0;
}
```

```c
(b) #include <stdio.h>
int main()
{
    int c = 3;
    switch (c)
    {
        case '3':
            printf("You never win the silver prize\n");
            break;
        case 3:
            printf("You always lose the gold prize\n");
            break;
        default:
            printf("Of course provided you win a prize\n");
    }
    return 0;
}
```

```c
(c) #include <stdio.h>
int main()
{
    int i = 3;
    switch (i)
    {
        case 0:
            printf("Customers are dicey\n");
        case 1 + 2:
            printf("Markets are pricey\n");
        case 4 / 2:
            printf("Investors are moody\n");
    }
    return 0;
}
```

```c
(d) #include <stdio.h>
int main()
{
    int k;
    float j = 2.0;
    switch (k = j + 1)
    {
        case 3:
            printf("Trapped\n");
            break;
        default:
            printf("Caught!\n");
    }
    return 0;
}
```

```c
(e) #include <stdio.h>
int main()
{
    int ch = 'a' + 'b';
    switch (ch)
    {
        case 'a':
        case 'b':
            printf("Look at 10 ideas, 11th will occur to you\n");
        case 'A':
            printf("If you have a good idea, project it\n");
        case 'b' + 'a':
            printf("Have ideas, will fly\n");
    }
    return 0;
}
```

### [B] 指出以下程序中的错误（如果有）：

```c
(a) #include <stdio.h>
int main()
{
    int suite = 1;
    switch (suite)
    {
        case 0;
        printf("Club\n");
        case 1;
        printf("Diamond\n");
    }
    return 0;
}
```

```c
(b) #include <stdio.h>
int main()
{
    int temp;
    scanf("%d", &temp);
    switch (temp)
    {
        case (temp < 20):
            printf("Oooooooohhhh! Damn cool!\n");
        case (temp > 20 && temp < 30):
            printf("Rain rain here again!\n");
        case (temp > 30 && temp <= 40):
            printf("Wish I am on Everest!\n");
        default:
            printf("Good old Nagpur weather!\n");
    }
    return 0;
}
```

```c
(c) #include <stdio.h>
int main()
{
    float a = 3.5;
    switch (a)
    {
        case 0.5:
            printf("The art of C\n"); break;
        case 1.5:
            printf("The spirit of C\n"); break;
        case 2.5
            printf("See through C\n"); break;
    }
    return 0;
}
```

```c
(d) #include <stdio.h>
int main()
{
    int a = 3, b = 4, c;
    c = b - a;
    switch (c)
    {
        case 1 | 2:
            printf("God give me a chance to change things\n");
            break;
        case a | b:
            printf("God give me a chance to run my show\n");
            break;
    }
    return 0;
}
```

### [C] 编写一个使用 switch 查找学生宽恕分数的程序。用户应输入学生获得的班级和他不及格的科目数量。使用以下逻辑：

- 如果学生获得一等班级且不及格科目超过 3 门，则不获得任何宽恕分数。否则，每门科目获得 5 分的宽恕分数。
- 如果学生获得二等班级且不及格科目超过 2 门，则不获得任何宽恕分数。否则，每门科目获得 4 分的宽恕分数。
- 如果学生获得三等班级且不及格科目超过 1 门，则不获得任何宽恕分数。否则，获得 5 分的宽恕分数。

![](img/514a0dd9e574c2180d1bdfd5c1b238ae_140_0.png)

- 程序中做决策的三种方式：
  - 1) 使用 if-else 语句
  - 2) 使用条件运算符
  - 3) 使用 switch 语句

- 当需要判断变量或表达式是否等于几个可能值之一时，应使用 switch

- switch 不应用于检查范围或是非问题

- 一般形式：
  switch ( expression ) → 使用常量或变量表达式
  {
    case constant expression : → 仅使用常量表达式
    ...
    case constant expression :

