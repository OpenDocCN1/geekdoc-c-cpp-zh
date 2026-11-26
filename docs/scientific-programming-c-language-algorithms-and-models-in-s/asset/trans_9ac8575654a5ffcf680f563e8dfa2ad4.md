

#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#define MAX_NUM 10000
#define MAX_BINS 100
int defineInput(double buf[], int max);
void fillDist(double *data, int *bin, double min, double max,
              int n, int nData);
main()
{
    int k, bins, entries, content[MAX_BINS] = {0};
    int seed;
    double xmin, xmax;
    double average = 0., chi2, data[MAX_NUM];
    double expected[MAX_BINS] = {0.};
    seed = time(0);
    srand48(seed);
    entries = defineInput(data, MAX_NUM);
    printf("Give the limits of the distribution\n xmin = ");
    scanf("%lf", &xmin);
    printf("xmax = ");
    scanf("%lf", &xmax);
    do {
        printf("Give the number of intervals\n bins = ");
        scanf("%d", &bins);
    } while ((bins < 0) || (bins > MAX_BINS));
    fillDist(data, content, xmin, xmax, bins, entries);
    for (k = 0; k < bins; k++) {
        average += (double)content[k];
    }
    average /= (double)bins;
    for (k = 0; k < bins; k++) {
        expected[k] = average;
    }
    chi2 = chiSquare(content, expected, bins);
    printf("Chi2 = %f\n", chi2);
    exit(EXIT_SUCCESS);
}
double chiSquare(int *obs, double *exp, int n) {
    int k;
    double S = 0., t1, t2;
    for (k = 0; k < n; k++) {
        t1 = (double)obs[k];
        t2 = exp[k];
        S += (t1 - t2) * (t1 - t2) / t2;
    }
    return S;
}

假设分布更复杂，则适宜包含一个单独的函数来计算 \( E_k \)。为优化 chiSquare 中的运算次数，我们使用了两个辅助变量 t1 和 t2。此外，按定义，我们假设 t2 永不为零，因此第 45 行的商始终有定义。

## 实践 7.3 - 以区间数为函数计算 \(\chi^2\)

![](img/570d1241c963f2cc16893c13be889b10_231_0.png)

使用清单 7.11 在变化区间数的同时计算均匀分布的 \(\chi^2\)。固定 \( N \)，即观测次数，如前常，可随机生成。将区间数 \( K \) 在最小值 4 和最大值 \( \frac{N}{10} \) 之间变化。研究 \(\chi^2\) 及比值 \(\chi^2/d\) 的变化情况。考虑自由度数 \( d \)。对于均匀分布，自由度上只有一个约束，即归一化条件 \(\sum_k O_k = N\)。因此，对于该分布，我们有 \( d = K - 1 \)。观察对于单个观测分布，当区间过少或过多时（因此每个区间包含的结果过少或过多），检验结果会越差。

## 7.4.3 编程风格与可重用性

在清单 7.10 和 7.11 中，我们给出了编程风格的一个小示例：问题被分解为独立的子问题，每个子问题都委托给一个函数，函数名称指明其执行的任务，变量名称反映其所代表的含义。此外，函数的编写方式使其可以在不同情境中重用。当然，不必以这种方式编程，而且坚持下去甚至可能非常累人。然而，在可重用性方面它提供了巨大的优势。我们想强调，付出这种努力至关重要，因为从长远来看和在大型项目中它会有所回报。不仅在逻辑上分离独立操作以逐步构建更好的代码版本很重要（例如，仅通过更改 `printHisto` 函数就能打印出越来越完整的直方图），而且缓慢但稳步地创建常用函数库以减轻我们的工作也是必不可少的。这就是为什么编写代码时预见所有可能的错误并防范意外输入至关重要（chiSquare 函数中的一个经典示例是发现 \( E_k \) 等于零）。我们邀请读者不要忽视编程的这一方面，并在学习编程时积极应用。尽管如此，在本文中有时会故意省略这一点，以偏重算法和效率方面。

## 7.5 函数指针

我们现在讨论将指针类型变量与函数相关联的主题。我们已经多次提到，分配给程序的内存不仅包含变量，还包含程序语句本身。每条语句占用一个或多个内存地址，特别是，存在一个作为函数入口点的内存地址。在 C 语言中，这个内存地址与函数名本身相关联，就像数组的基地址与数组名相关联一样。

我们可以将*指向函数的指针*定义为指针类型变量，其中包含其所指向函数的地址。函数指针的一个声明示例是

```
int (*pf)();
```

其中 `pf` 是指向当前尚未定义的、返回整数的函数的指针变量。请注意特殊的语法：字符 `*` 将 `pf` 定义为指针，第二对括号 `()` 将 `pf` 与函数关联，第一对括号括住 `*pf` 是为了避免与下面的声明产生任何歧义

```
int *pf();
```

指的是名为 `pf`、返回整数指针的函数。函数指针采用与任何其他类型变量的指针相同的值。例如，在以下代码片段中

```
int defineInput(double *, int);
main(){
    int (*pf)();
    pf = &defineInput;
}
```

函数指针 `pf` 包含加载函数 `defineInput` 的内存空间的基地址；该地址使用间接运算符 `&` 定义，与任何其他变量一样。一旦将函数的地址赋给指针，我们就可以不加区别地使用任意一个，即，

```
entries = defineInput(data, MAX_NUM);
```

与以下内容相同

```
pf = &defineInput;
entries = pf(data, MAX_NUM);
```

引入函数指针可能看起来非常技术化且不太重要。恰恰相反，如果没有这种指针，就不可能编写在尚未预先定义的其他函数上执行算法的函数。我们将在第 7.6 节讨论这个有趣的情况。

## 7.6 函数的函数

存在许多情况，将函数作为输入参数传递给另一个函数是有用的，有时甚至是必要的。例如，假设我们想将基本数学算子（如积分、导数、求和、序列乘积算子等）转化为代码。如第 7.5 节所述，我们可以通过函数指针将一个函数传递给另一个函数。一旦理解了语法规则，构建此类应用就非常容易。

例如，让我们考虑函数导数的数值计算。函数 \(f(x)\) 的导数定义为

\(f'(x) \equiv \frac{df(x)}{dx} \equiv \lim_{\epsilon \to 0} \frac{f(x+\epsilon) - f(x)}{\epsilon}.\) (7.2)

在公式 (7.2) 中，我们需要计算增量比 \(\frac{f(x+\epsilon)-f(x)}{\epsilon}\) 的极限。我们可以编写一个函数，以可变参数 \(\epsilon\) 为函数来数值计算该比值，并将数值导数定义为该增量比。对于足够小的 \(\epsilon\)，该比值应与 \(f'(x)\) 重合。计算数值导数的函数的输入参数之一必然是指向我们要求导数的函数的指针。

清单 7.12 包含创建此类函数的一种可能方法，应用于计算平方根 \(\sqrt{x}\) 的库函数 `sqrt(x)`。

在清单 7.12 中，我们定义了一个通用函数 `func(double x)`，表示要求导数的函数。在这个特定示例中，函数 `func` 仅返回 `sqrt(x)`。然而，很明显它可以包含任何可能的复杂函数。

