

与 d2 评估器的大纲相同。唯一的区别是，v 和 g 在 d2 情况中是实标量和实行向量，而在 gf2 情况中现在是实列向量和实矩阵。gf1 和 gf0 也是如此。

gf 类型评估器出现在统计应用中，在这样的应用中，会有数据；也就是说，仅知道 p 不足以计算 v、g 和 H。实际上，在编写 d 类型评估器时也可能出现同样的问题。

你可以向评估器传递额外参数，无论它们是 d0、d1 或 d2，还是 gf0、gf1 或 gf2。无论风格如何，所有评估器的第一行都是

```
void evaluator(todo, p, v, g, H)
```

如果你编写

```
optimize_init_argument(S, 1, X)
```

第一行变为

```
void evaluator(todo, p, X, v, g, H)
```

如果你编写

```
optimize_init_argument(S, 1, X)
optimize_init_argument(S, 2, Y)
```

第一行变为

```
void evaluator(todo, p, X, Y, v, g, H)
```

依此类推，最多可传递九个额外参数。也就是说，你可以指定要传递给函数的额外参数。这些额外参数应紧跟在参数向量之后。

## gf0、gf1 和 gf2 示例

你有以下数据：

|   |   |
|---|---|
| 1 | .35 |
| 2 | .29 |
| 3 | .3 |
| 4 | .55 |
| 5 | .46 |
| 6 | .56 |
| 7 | .37 |
| 8 | .16 |
| 9 | .26 |
| 10 | .19 |

你认为这些数据是具有固定参数 alpha 和 beta 的 beta 分布过程的结果，并希望获得 alpha 和 beta 的最大似然估计（以下为 a 和 b）。beta 分布的密度公式是

```
density(x) = \frac{\Gamma(a+b)}{\Gamma(a)\Gamma(b)} x^{a-1} (1-x)^{b-1}
```

此问题的 gf0 解是

```
: void lnbeta0deno(todo, p, x, lnf, S, H)
{
    a = p(1)
    b = p(2)
    lnf = lngamma(a+b) :- lngamma(a) :- lngamma(b) :+
        (a-1)*log(x) :+ (b-1)*log(1-x)
}
note:  argument todo unused
note:  argument S unused
note:  argument H unused

: S = optimize_init()
: optimize_init_evaluator(S, &lnbeta0deno())
: optimize_init_evaluatortype(S, "gf0")
: optimize_init_params(S, (1,1))
: optimize_init_argument(S, 1, x)
     <-- important
: p = optimize(S)

Iteration 0:   f(p) =     0
Iteration 1:   f(p) =  5.7294728
Iteration 2:   f(p) =  5.7646641
Iteration 3:   f(p) =  5.7647122
Iteration 4:   f(p) =  5.7647122

: p
```

| 1 | 2 |
|---|---|
| 3.714209592 | 7.014926315 |

注意以下几点：

- 1. 我们没有将返回值命名为 v，而是将其命名为 lnf。你可以随意命名参数。
- 2. 我们通过编写 optimize_init_argument(S, 1, x) 安排传递一个额外参数。该额外参数是向量 x，我们之前已为你列出。在我们的函数中，我们将该参数接收为 x，但也可以使用不同的名称，就像我们使用 lnf 而不是 v 一样。
- 3. 我们将评估器类型设置为 "gf0"。

由于这是一个统计问题，我们不仅应关注估计值 p，还应关注其方差。我们可以从负海森矩阵的逆中获取此信息，即观测信息矩阵：

```
: optimize_result_V_coin(S)
[symmetric]
```

| 1 | 2 |
|---|---|
| 2.556301184 | |
| 4.498194785 | 9.716647065 |

此问题的 gf1 解是

```
: void lnbeta1deno(todo, p, x, lnf, S, H)
{
    a = p[1]
    b = p[2]
    lnf = lngamma(a+b) :- lngamma(a) :- lngamma(b) :+
        (a-1)*log(x) :+ (b-1)*log(1-x)
    if (todo >= 1) {
        S = J(rows(x), 2, .)
        S[.,1] = log(x) :+ digamma(a+b) :- digamma(a)
        S[.,2] = log(1-x) :+ digamma(a+b) :- digamma(b)
    }
}
note: argument H unused
: S = optimize_init()
: optimize_init_evaluator(S, &lnbeta1deno())
: optimize_init_evaluatortype(S, "gf1")
: optimize_init_params(S, (1,1))
: optimize_init_argument(S, 1, x)
: p = optimize(S)
Iteration 0:   f(p) =  7.769706
Iteration 1:   f(p) =  8.764398
Iteration 2:   f(p) =  8.7647121
Iteration 3:   f(p) =  8.7647122
: p
```

| | 1 | 2 |
|---|---|---|
| 1 | 3.714209343 | 7.014925751 |

: optimize_result_V_coin(S)

[symmetric]
| | 1 | 2 |
|---|---|---|
| 1 | 2.556299425 | |
| 2 | 4.49819212 | 9.716643068 |

注意以下几点：

- 1. 我们按照标准统计术语，将 lnbeta1deno() 的倒数第二个参数命名为 S 而不是 g。返回的实际上是观测水平的得分，它们加起来构成梯度向量。
- 2. 我们将倒数第二个参数命名为 S，尽管该名称与程序外部的 S 冲突，在程序外部 S 是问题句柄。也许我们本应重命名外部的 S，但 Mata 方面没有混淆。
- 3. 在我们的程序中，我们自己分配了 S：S = J(rows(x), 2, .)。将此与 d0、d1 和 d2 示例中的 d1 示例进行比较是有价值的，在该示例中我们不需要分配 g。在 d1 中，optimize() 为我们预分配了 g。在 gf1 中，optimize() 无法这样做，因为它不知道我们有多少个“观测”。

此问题的 gf2 解是

```
: void lnbeta2(todo, p, x, lnf, H)
{
    a = p[1]
    b = p[2]
    lnf = lngamma(a+b) :- lngamma(a) :- lngamma(b) :+
        (a-1)*log(x) :+ (b-1)*log(1-x)
    if (todo > 1) {
        S = J(rows(x), 2, .)
        S[.,1] = log(x) :+ digamma(a+b) :- digamma(a)
        S[.,2] = log(1-x) :+ digamma(a+b) :- digamma(b)
        if (todo==2) {
            n = rows(x)
            H[1,1] = n*(trigamma(a+b) - trigamma(a))
            H[2,1] = n*(trigamma(a+b))
            H[1,2] = n*(trigamma(a+b) - trigamma(b))
            H = symmetrize(H)
        }
    }
}
```

```
: S = optimize_init()
: optimize_init_evaluator(S, &lnbeta2())
: optimize_init_evaluatortype(S, "gf2")
: optimize_init_params(S, (1,1))
: optimize_init_argument(S, 1, x)
: p = optimize(S)
: Iteration 0: f(p) = 0
Iteration 1: f(p) = 5.7297061
Iteration 2: f(p) = 5.7641349
Iteration 3: f(p) = 5.7647121
Iteration 4: f(p) = 5.7647122
: p
```

| 1 | 2 |
|---|---|
| 3.714209343 | 7.014925751 |

: optimize_result_V_coin(S)

[symmetric]
| 1 | 2 |
|---|---|
| 2.556299574 | |
| 4.498192412 | 9.716643651 |

## Functions

### optimize_init()

```
transmorphic optimize_init()
```

optimize_init() 用于开始一个优化问题。将返回的结果存储在你选择的变量名中；在本文档中，我们使用了 S。你将 S 作为第一个参数传递给其他 optimize_*() 函数。

optimize_init() 将所有 optimize_init_*() 值设置为其默认值。你可以使用 optimize_init_*() 的查询形式来确定单个默认值，或者可以使用 optimize_query() 来查看所有默认值。optimize_init_*() 的查询形式可以在 optimize() 执行优化之前或之后使用。

### optimize_init_which()

```
void  optimize_init_which(S, {"max"|"min"})
string scalar  optimize_init_which(S)
```

optimize_init_which(S, which) 指定 optimize() 是执行最大化还是最小化。如果你不调用此函数，默认值为最大化。

optimize_init_which(S) 根据当前设置返回 "max" 或 "min"。

### optimize_init_evaluator() 和 optimize_init_evaluatortype()

```
void optimize_init_evaluator(S, pointer(real function) scalar fptr)
void optimize_init_evaluatortype(S, evaluatortype)
pointer(real function) scalar  optimize_init_evaluator(S)
string scalar  optimize_init_evaluatortype(S)
```

optimize_init_evaluator(S, fptr) 指定用于计算 f(p) 的函数。必须使用此函数。如果你的函数名为 myfcn()，则编写 optimize_init_evaluator(S, &myfcn())。

optimize_init_evaluatortype(S, evaluatortype) 指定使用 optimize_init_evaluator() 设置的函数的功能。evaluatortype 的备选项为 "d0"、"d1"、"d2"、"d1debug"、"d2debug"、"gf0"、"gf1"、"gf2"、"gf2debug" 和 "gf2debug"。如果你不调用此函数，默认值为 "d0"。

optimize_init_evaluator(S) 返回指向已设置函数的指针。

optimize_init_evaluatortype(S) 返回当前设置的 evaluatortype。

### optimize_init_negH()

optimize_init_negH(S, {"off"|"on"}) 设置你编写的评估器是返回 H 还是 -H（即海森矩阵或海森矩阵的负值），如果它返回海森矩阵的话。这是为了与 Stata ml 命令的早期版本保持向后兼容性（参见 [R] ml）。现代评估器返回 H。默认值为 "off"。

### optimize_init_params()

```
void  optimize_init_params(S, real rowvector initialvalues)
real rowvector  optimize_init_params(S)
```

optimize_init_params(S, initialvalues) 设置第一次迭代开始时使用的 p 值。必须使用此函数。

optimize_init_params(S) 返回将要（或已）使用的初始值。

