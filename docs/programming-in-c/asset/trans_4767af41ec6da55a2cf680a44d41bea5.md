
程序如下：

```c
/*Example E7x5
use of while – You can generate multiplication
tables of your choice using this program.
caution: Don’t exceed maximum limits of integer */
#include <stdio.h>
int main()
{
int a,b,product;
a=1;
b=0;
product=0;
printf("Enter which table you want");
scanf("%d",&b);
while (a <=10)
{
product = a*b;
printf("%2d X %d = %3d\n",a,b,product);
a++;
}
}
```

当程序要求你输入一个表时，如果你输入 12，你将得到第 12 个乘法表。

```
Result of the execution of the program is given below:
Enter which table you want 12
1 X 12= 12
2 X 12= 24
3 X 12= 36
4 X 12= 48
5 X 12= 60
6 X 12= 72
7 X 12= 84
8 X 12= 96
9 X 12= 108
10 X 12= 120
```

请注意，条件是 (a <= 10)；递增在循环内通过 a++ 完成。变量 a 在进入 while 循环前初始化为 1。

如果你想打印到 16 x 12 = 192 的表，只需将条件改为 while (a <= 16)。简单，不是吗？

现在让我们编写一个程序来反转给定的无符号数。例如，如果给定的数字是 345，我们应该得到反转后的数字 543。程序如下。

```c
/*Example E7x6*/
/*program to reverse a number*/
#include<stdio.h>
int main()
{
long unsigned n, reverse;
printf("Enter the number to be reversed\n");
scanf("%lu", &n);
reverse=0;
while (n>0)
{
    reverse=reverse*10+(n%10);
    n=n/10;
}
printf("Reversed number=%lu", reverse);
}
```

程序运行结果
输入要反转的数字
345
反转后的数字=543

程序如何工作？让我们讨论 n = 345 的情况。在进入 while 循环之前，n = 345
reverse = 0
因为 345 > 0，条件为真，进入循环。

### 第 1 次迭代

reverse = 0 * 10 + (345 % 10)
    = 0 + 5 = 5
n = 345 / 10 = 34

### 第 2 次迭代

reverse = 5 * 10 + (34 % 10) 因为 n = 34 现在
    = 50 + 4 = 54
n = 34 / 10 = 3

### 第 3 次迭代

reverse = 54 * 10 + (3 % 10)
    = 540 + 3 = 543
n = 3 / 10 = 0

现在，由于 n 不大于 0，程序将退出循环并打印
Reversed number = 543

### 练习 3：检查程序是否适用于负数。

关于 while 循环需要注意的要点如下：

循环中的语句将继续执行，直到条件变为假。条件可以是关系式或逻辑式。请确保程序在适当的时候退出循环。while 循环中的初始值 exp1 和增量或递减表达式可以以方便的方式分配在方便的位置，这与 for 循环不同。

## do...while

这是 while 语句的一种修改形式。在 while 语句中，在执行 while 后面的一组语句之前，会先检查与 while 关联的条件。如果条件为真或满足，则执行关联的语句。否则，程序会跳过与 while 循环关联的语句。如图 7.1 所示。

![](img/87f4be1ee3faa964aa0d76e3921b5da8_126_0.png)

图 7.1 while 结构

执行语句后，程序会再次检查条件是否为真，然后根据条件继续执行或跳过语句。如果在入口点条件为假，语句甚至可能一次都不执行。然而，do...while 的工作方式不同，如图 7.2 所示。

![](img/87f4be1ee3faa964aa0d76e3921b5da8_126_1.png)

图 7.2 do...while 结构

在这里，`do` 后面的语句会在检查条件之前执行一次。如果执行一次循环后条件为真，则语句会再次执行。否则，程序会跳过语句并继续往下执行。因此，无论条件如何，`do` 后面的语句都会在检查条件之前执行一次。这是 `do...while` 和 `while` 之间的本质区别。`while` 循环在循环顶部测试条件；但 `do...while` 在执行语句后在底部测试条件。`while` 循环在检查条件后执行语句；但 `do...while` 在测试条件之前执行语句。`do...while` 的语法如下：

```
do
{
    statements
}
while (expression);
```

在第 6 章的示例 6E5x 中，我们将小写字母转换为大写字母。如果我们想转换更多字母，就需要反复运行程序。可以使用 `while` 循环来避免这种情况。只要我们想转换更多字母，程序就会继续运行。该程序已使用 `while` 重写，用于将大写字母转换为小写字母。我们可以随意转换。当我们想停止时，输入 1。使用 `while` 将大写字符转换为小写字符的程序如下。

```c
/*Example E7x7
Conversion of upper-case to lower-case alphabet*/
#include <stdio.h>
#include<conio.h>
int main()
{
    int alpha=0;
    while (alpha!='1')
    {
        printf ("\nenter upper-case alphabet- enter 1 to quit\n") ;
        alpha=getche();
        if ( alpha>='A' && alpha<='Z' )
        {
            alpha= (alpha+32);
            putch(alpha);
        }
        else
        {
            if(alpha=='1')
            printf("\ninvalid entry; retry") ;
            else
            printf("End of session");
        }
    }
}
```

程序运行结果
输入大写字母 - 输入 1 退出
Pp
输入大写字母 - 输入 1 退出
p
无效输入；重试
输入大写字母 - 输入 1 退出
Qq
输入大写字母 - 输入 1 退出
1End of session

上述程序在按下 1 之前一直工作。它会持续将大写字母转换为小写字母，直到按下 1。该程序的设计方式是，它至少会执行一次 while 后面的语句迭代。可以使用 do..while 重写。重写后的程序如下：

```c
/*Example E7x8
Conversion of upper-case to a lower-case alphabet*/
#include <stdio.h>
#include<conio.h>
int main()
{
int alpha=0;
do
{
printf ( "\nenter upper-case alphabet- enter 1 to quit\n" );
alpha=getche();
if ( alpha>='A' && alpha<='Z' )
{
alpha=(alpha+32);
putchar(alpha);
}
else
{
if(alpha=='1')
printf("End of Session");
else
printf("\ninvalid entry; retry");
}
}while(alpha!='1');
}
```

程序运行结果
输入大写字母 - 输入 1 退出
Gg
输入大写字母 - 输入 1 退出
o
无效输入；重试
输入大写字母 - 输入 1 退出
Dd
输入大写字母 - 输入 1 退出
1End of Session

它有什么不同？同样，程序在终止前会尝试转换一个字符。假设第一个字符是 1，在退出之前程序仍会尝试转换它并打印消息“End of Session”。

假设第一个字符是有效的，并且连续转换了若干个字符，当我们想要终止程序时，必须按 1，即使如此程序也可能不会立即停止。只有在执行完语句后才会停止。由于问题相同，详细查看两个示例将体现两种结构在操作上的相似性。然而，在某些情况下，它非常合适，如本章末尾的案例研究所示。

让我们看一个示例来理解 do.. while 的用法。我们将编写一个程序来判断给定数字是否为质数。检查数字是否为质数的算法在第 1 章中给出。在那里我们使用了 while。我们现在将使用 do.. while 修改该算法。修订后的算法如下：

## 使用 do.. while 测试数字是否为质数

```
Algorithm
Step 1: int num, div, prime ;
Step 2: Read num ;
Step 3: div = 2 ;
Step 4: prime = 1 ;
Step 5: do
{ if (num % div == 0)
{
print ("num is divisible by div") ;
prime = 0 ;
}
else
div = div + 1 ;
} while ((div * div <= num) && (prime != 0));
Step 6: if (prime == 1)
print ("num is prime");
Step 7: End
```

我们在循环开始处给出 do。while 及其关联条件在循环的右花括号之后给出，并以分号结束。这是第 1 章算法与上述算法之间的区别。实现上述算法的程序如下：
