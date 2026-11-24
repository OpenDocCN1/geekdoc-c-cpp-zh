

这表示找到 p 指向的变量并将其改为 3。如前所述，这行代码等价于代码 a = 3；对应的图片如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_380_0.png)

由于这个变量是 a，如果我们打印出 a 的值，你会看到：

```
printf("a = %d\n", a)
```

输出将是 a = 3。因此，我们能够在不直接使用标识符 a 的情况下改变 a 的值。这是因为 p 指向存储 a 的位置。这些基本上就是我们使用按引用传递变量所需的全部机制。

## 更准确的图片

显然，在计算机内存中并没有绘制任何箭头。相反，每个变量（甚至指针）内部都存储着数字。因此，代码段的更准确图片如下：

```
int* p;    // line 1
int a = 7; // line 2
p = &a;    // line 3
*p = 3;    // line 4
```

使用一个框表示 p，而不是箭头。现在第 1 行的图片如下所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_380_1.png)

请注意，放在 p 中的数字完全是任意的，因为 p 当前未初始化。（注：这是代码段执行过程中指针 p 中存储的实际值。）

执行第 2 行后，我们的图片如下所示。这次，a 的框也标记了其内存地址：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_380_2.png)

当我们求值 &a 时，得到 2293616。因此，第 3 行有以下效果：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_380_3.png)

最后，当我们使用表达式 *p 时，它指的是 p 指向的内存地址的内容。第 4 行只是将这些内容更改为 3：

p [2293616] a [3] 2293616

## 14.2 使用按引用传递的参数

### 允许函数修改另一个函数中的变量

如前一节所述，按引用传递的参数使我们能够从一个函数更改另一个函数中变量的值。因此，为了正确重写我们的 swap 函数，我们希望该函数有两个指针作为参数。这两个指针将指向 main（或任何其他函数）中需要交换的变量。通过解引用这些指针，我们将能够更改所需变量的值。

我们的函数原型将更改为以下内容：

```
void swap(int* ptrA, int* ptrB);
```

因此，ptrA 和 ptrB 不会有存储值的自己的框，而是将指向其他框并交换这些框中的值。

### 修正后的 Swap 函数

以下是修正后的 swap 函数：

```
void swap(int* ptrA, int* ptrB) {
    int temp = *ptrA;
    *ptrA = *ptrB;
    *ptrB = temp;
}
```

虽然这不是必需的，请注意两个形式参数的名称都以前缀 "ptr" 开头。这是为了指示这些变量是指针，以便其他人阅读代码时可以轻松判断它们不是常规整数。

还要注意，swap 函数中的局部变量是一个常规整数。我们需要第三个位置来存储整数值，而不是内存地址。我们想要存储在 temp 中的值是 ptrA 指向的变量的值。在第三行，我们将此值赋回 ptrB 指向的变量。

由于函数已更改，我们对函数的调用也必须更改。既然 swap 函数接收两个内存地址，我们必须将有效的内存地址传递给函数。我们不再可以传递任何求值为整数的任意表达式。

请考虑以下调整为调用此修正版本的 swap 的 main 函数：

```
int main() {
    int x = 3, y = 7;
    swap(&x, &y);
    printf("x = %d, y = %d\n", x, y);
    return 0;
}
```

x 和 y 不是内存地址，但 &x 和 &y 分别表示存储 x 和 y 的内存地址。

### Swap 函数的跟踪

现在，让我们跟踪此调整后代码的图片。

实际参数值复制到 swap 的形式参数后立即的图片如下所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_382_0.png)

当我们将 main 中 &x 的值复制到 swap 中的 ptrA 时，这会使 swap 中的 ptrA 指向 main 中的变量 x。同样，swap 中的 ptrB 将指向 main 中的变量 y。

现在，我们准备开始运行 swap 函数。第一步是为变量 temp 设置空间。然后我们将把它赋值为 *ptrA 的值。这表示 ptrA 指向的变量的值，即 3：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_382_1.png)

接下来求值的行是

```
*ptrA = *ptrB;
```

此时 *ptrB 的值为 7，因为这是 ptrB 指向的变量的值。ptrA 指向的变量被赋予此值：

main       swap
x [7] ------> ptrA temp [3]
y [7] -------> ptrB

函数的第三行将 *ptrB 赋为 3，即 temp 中存储的值：

main       swap
x [7] ------> ptrA temp [3]
y [3] -------> ptrB

此行之后，swap 函数完成并其内存消失，留给我们如下内容：

main
x [7]
y [3]

### 银行账户示例

想象一下，main 中的一个变量存储了银行账户的余额，我们想要编写一个函数来更新账户余额，以反映年底赚取的利息金额。我们可能会设计函数以获取两个信息：

- 1) 指向存储余额的变量的指针，以便函数可以修改它。
- 2) 表示银行账户利率的值，以百分比表示。

我们的函数的工作是适当修改余额。如果 balance 和 rate 是分别存储余额和利率的变量，那么我们用来调整余额的单条语句将是

```
balance = balance*(1 + rate/100.0);
```

但是，由于我们的函数将接收一个指针，它将如下所示：

```
void accrue_interest(double* ptrBal, double rate) {
 *ptrBal = *ptrBal*(1 + rate/100.0);
}
```

让我们看看使用此函数的简短程序：

```
#include <stdio.h>

void accrue_interest(double* ptrBal, double rate);

int main() {
    double money, perc;
    int years, i;
    printf("How much money do you want to invest?\n");
    scanf("%lf", &money);
    printf("What is the interest rate it accrues, as a percent?\n");
    scanf("%lf", &perc);
    printf("How many years do you want to invest?\n");
    scanf("%d", &years);

    for (i=1; i<= years; i++) {
        accrue_interest(&money, perc);
        printf("After %d years, you will have $%.2f.\n", i, money);
    }

    return 0;
}
```

```
void accrue_interest(double* ptrBal, double rate) {
    *ptrBal = *ptrBal*(1 + rate/100.0);
}
```

在此示例中，我们从用户那里获取有关其投资的信息。为了模拟投资资金，我们只需在每年年底调用 accrue_interest 函数，然后在此时打印结果。每次函数运行时，指针 ptrBal 都指向 main 中的变量 money，因为我们将此变量的地址传递给函数 accrue_interest。

从图片来看，当函数第一次被调用时，（如果用户输入 1000 作为金额，10 作为账户的百分比），我们有：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_384_0.png)

以这种方式，当我们执行行

```
*ptrBal = *ptrBal*(1 + rate/100.0);
```

我们实际上是在更改 main 中变量 money 的值。当用户分别输入 1000、10 和 8 时，程序运行的输出如下：

第 1 年后，你有 $1100.00。
第 2 年后，你有 $1210.00。
第 3 年后，你有 $1331.00。
第 4 年后，你有 $1464.10。
第 5 年后，你有 $1610.51。
第 6 年后，你有 $1771.56。
第 7 年后，你有 $1948.72。
第 8 年后，你有 $2143.59。

请注意，此银行账户的利率纯属虚构。典型的银行账户利率大约是示例中所示的十分之一！

## 14.3 更详细的银行示例

### 银行账户操作

标准银行账户允许取款和存款，此外还可以赚取利息。在以下示例中，编写了函数来执行取款和存款。用户只需输入初始银行余额和利率以启动程序。

### 程序

```
// Arup Guha
// 11/6/2005
// Example from Fall 2005 COP 3223 Lecture: Bank Account Program
// Illustrates pass-by-reference parameters.
// Edited for C Book on 4/10/2010

#include <stdio.h>

#define DEPOSIT 1
#define WITHDRAW 2
#define GETBAL 3
#define INTEREST 4
#define QUIT 5

void deposit(double* ptrBal);
void withdrawal(double* ptrBal);
void accrue_interest(double* ptrBal, double rate);
void menu();

int main() {
    double balance, perc;
    int ans;

