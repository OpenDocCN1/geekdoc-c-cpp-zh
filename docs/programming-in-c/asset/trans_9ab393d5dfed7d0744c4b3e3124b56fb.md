

calloc，两个函数都可在 <stdlib.h> 库中使用。此概念对商业产品设计很有用。与指向指针的指针相比，使用指针数组在易用性和内存分配方面更可取。本章还讨论了声明指向函数的指针。虽然指针主题已一次详细讲解，但读者可以分步学习，并在足够的时间间隔后吸收指针的概念。

main 函数可以通过由 argc 和 argv 表示的命令行参数接收传递给它的参数。标识符 argc 包含命令行参数的数量，而 argv[] 是指向字符串数组的指针。每个字符串包含传递给 main 函数的命令行参数。argv[0] 包含第一个参数，argv[1] 包含第二个参数，依此类推。如果 argc = 1，则没有命令行参数，因为 argv[0] 包含要执行的程序文件名。由于参数要从 DOS 模式下的 C> 提示符传递给 main，第一个参数必须是带 .exe 扩展名的文件名。这意味着程序将首先执行以调用 main，然后传递其他参数。已开发了一个打印命令行参数的程序。

## 复习问题

1. 判断正误：
  - (a) 按值调用时，参数的值被实际传递。
  - (b) 按引用调用时，参数通过变量地址的引用传递。
  - (c) 指针包含变量的地址。
  - (d) 指针始终是整型变量。
  - (e) 指针只能指向整数。
  - (f) 浮点指针的类型为 float。
  - (g) *var = 100; 将 100 赋值给 *var。
  - (h) 带有前置一元运算符的变量会在执行其他任何操作之前先执行一元运算。
  - (i) char (*fun)(); 不是有效的声明。
  - (j) 指向数组的指针通过赋予数组中最后一个元素的地址来赋值。
  - (k) argc 是保留字。
  - (l) argv 是指向包含命令行参数的字符串数组的指针。
  - (m) 按引用调用允许返回多个值。
  - (n) 指针可以乘以一个整数。
  - (o) 指针可以赋值给另一个指针。
  - (p) 在调用函数的函数定义中声明的变量可以在以后使用。
  - (q) 仅在使用指针时，函数才能返回引用。
  - (r) * (p2 + 0) 是有效的。
  - (s) (* (r+2) + b) 返回一个值而不是地址。
  - (t) str1 (s) 返回数组 s 的顶部索引。
  - (u) 如果 c 不是十进制数字，isdigit (c) 返回非零值。
  - (v) malloc 最初在分配的内存位置中存储零。
  - (w) calloc 只接收一个参数。
  - (x) 指向函数的指针表示函数的地址。

2. 如果下面给出的打印语句依次执行，每个打印语句会输出什么？求值后，通过在程序中尝试来确认你的答案。

声明

```c
int *np = 10;
```

printf 语句参数

- (a) np
- (b) np++
- (c) np
- (d) np.
- (e) *np
- (f) *(np--)
- (g) np
- (h) *np
- (i) *(++ np)
- (j) ++np
- (k) np++
- (l) np = np - 2
- (m) *np
- (n) (* np) ++
- (o) np
- (p) np++
- (q) * (--np)
- (r) np
- (s) np++
- (t) *np++
- (u) *np
- (v) np--
- (w) ++*np
- (x) np = np + 2
- (y) *np.

3. 以下程序段有什么作用？

(a) /* Exercise15a*/

```c
/* Exercise15a*/
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
int leng(char *str1, char *str2);
void main()
{
    char *str1, *str2;
    str1 = (char *)(malloc(20));
    str2 = (char *)(malloc(20));
    printf("Enter String 1:");
    gets(str1);
    printf("Enter String 2:");
    gets(str2);
    printf("Length Is %d\n", leng(str1, str2));
}
int leng(char *str1, char *str2)
{
    int found, cnt, i, j, p, q, lg, lr;
    p = strlen(str1);
    q = strlen(str2);
    if (p > q)
        lg = p, lr = q;
    else
        lg = q, lr = p;
    cnt = 0;
    found = 0;
    if (p > q)
    {
        for (i = 0; i < lg && found == 0; i++)
            for (j = 0; j < lr; j++)
            {
                if (*(str1 + i + j) == *(str2 + j))
                    found = 1;
                if (found)
                    cnt++;
            }
    }
    else
    {
        for (i = 0; i < lg && found == 0; i++)
            for (j = 0; j < lr; j++)
            {
                if (*(str2 + i + j) == *(str1 + j))
                    found = 1;
                if (found)
                    cnt++;
            }
    }
    return cnt;
}
```

(b) #include<stdio.h>
int main()
{
int a, b, sum, dif;
a=4; b=5;
int fad(int *a, int *b);
int fsub(int *a, int *b);
sum=fad(&a,&b);
dif=fsub(&a, &b);
printf("sum=%d difference=%d",sum, dif);
}
int fad(int *a, int *b)
{
int s;
s=*a + *b;
return s;
}
int fsub(int *a, int *b)
{
int d;
d = *a-*b;
return d;
}
```

4. 用示例描述以下内容？

- (a) 指针运算
- (b) 指针和字符串
- (c) 指针和二维数组
- (d) 优点和操作：
  - (i) malloc
  - (ii) calloc
- (e) 字符串函数
- (f) 返回指针的函数
- (g) 按引用调用及其与全局变量的相似性

5. 为以下内容编写程序：

- (a) 一个函数 nstrcmp - 用于比较字符串 cs 和字符串 ct；如果 cs < ct 则返回 <0，如果 cs == ct 则返回 0，如果 cs > ct 则返回 >0。
- (b) 一个函数，用于检查字符串中是否存在字符 +、-、*、/、%。
- (c) 一个使用按引用调用交换两个浮点变量的函数。
- (d) 使用指针在数组中查找第 k 小的元素。
- (e) 在字符串数组中查找第 k 大的元素。
- (f) 检查字符串是否为回文。
- (g) 使用指针的快速排序。
- (h) 使用指针的二分查找。
- (i) 使用指针反转一个数字。

## 第13章 递归

### 章节目标

在本章中我们将学习以下内容：

- 递归的基本概念
- 汉诺塔问题
- 欧几里得最大公约数算法的实现
- 案例研究 – 递归快速排序

### 递归的基本概念

第9章讨论了函数调用另一个函数的概念，以及调用多个函数、被多个函数调用的情况。还有一种有趣的函数调用类型，即函数调用自身。函数调用自身称为递归，函数可以直接或间接地调用自身。除非通过示例解释，否则这个概念很难理解。每个程序都可以不使用递归来编写，但反之则不然。然而，有些问题适合使用递归。例如，阶乘问题之前是通过使用 for 循环而不使用递归来解决的。下面的程序展示了如何使用递归来解决该问题：

```c
/* Example E13x1
to find the factorial of a given number*/
#include <stdio.h>
int main()
{
 int n;
 long int result;
 long int fact(int n);
 printf("Enter the number whose ");
 printf("factorial is to be found\n");
 scanf("%d", &n);
 result=fact (n);
 printf("result=%ld", result);
}

long int fact(int n)
{
 if (n<0) return 0;
 else
 if ((n==1)||(n==0)) return 1;
 else
 return (n*fact(n-1));
}
```

**程序输出**
Enter the number whose factorial is to be found
10
result=3628800

现在让我们分析程序是如何执行的。我们从键盘获取一个整数 n。为了求 n 的阶乘，我们调用 fact(n)，其中 fact 是求数字 n 阶乘的函数。递归发生在函数 fact 中。假设 n=1。main 函数调用 fact(1)，函数返回后，结果将被赋给 main 函数中的 result。在函数中，由于 n 等于 1，返回 1 并在 main() 中打印。

接下来，假设我们想求比如 2 的阶乘，并调用 fact(2)。在函数 fact 中，由于 n 不等于 1，返回 n * fact(n-1)，即 2 * fact(1) 被返回给 result。Result = 2 * fact(1)。这个中间结果被存储在某个地方，称为栈。栈是一个存储值并后进先出的数组。写入栈的操作通常称为 push，从栈中获取信息称为 pop。我们没有定义任何栈，因此可以假设系统为我们完成此操作。将中间结果压入栈后，程序调用 fact(1)，它返回 1。现在弹出中间结果，并将 fact 1 的值代入，得到 2 的阶乘为 2。

现在让我们求 5 的阶乘。我们调用 fact 并得到
result = 5 * fact(4)
- [1]
现在调用 fact(4) 以获得 4 * fact(3)。将其代入 [1]，我们得到
result = 5 * 4 * fact(3)。

fact(3) 再次被调用以获得 3 * fact(2)，依此类推，直到得到 fact(1)，它将作为 1 返回。因此，我们得到 5 的阶乘为 5 x 4 x 3 x 2 x 1。这种重复调用同一函数的过程称为递归。这些调用是递归调用。result 和函数 fact 已被声明为 long 类型，以便处理大数字。如果 fact 函数不被反复调用，程序大小将变得非常大。因此，递归使程序大小保持较小，但理解递归并不容易。如果程序可以被可视化为递归，将产生紧凑的代码。递归函数很容易变成无限循环。因此，函数应包含一个 if 语句，以确保程序一定会终止。在阶乘程序中，假设 fact 函数中的第一条语句不存在。那么我们只有在 n 变为 1 时才能结束程序。如果偶然输入了负数会怎样？程序将陷入无限循环。因此，为了避免此类情况，我们可以使用如下语句：

