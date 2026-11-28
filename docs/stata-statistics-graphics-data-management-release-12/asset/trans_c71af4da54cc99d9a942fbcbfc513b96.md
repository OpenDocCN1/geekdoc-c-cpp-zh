
下面我们使用这些函数来找到最大化 y = exp(-x^2 + x - 3) 的 x 值：

```
void myeval(todo, x, y, g, H)
{
    y = exp(-x^2 + x - 3)
}
```

注意：参数 todo 未使用
注意：参数 g 未使用
注意：参数 H 未使用

S = optimize_init()
optimize_init_evaluator(S, &myeval())
optimize_init_params(S, 0)
x = optimize(S)

迭代 0: f(p) = 0.04978707
迭代 1: f(p) = 0.04978708
迭代 2: f(p) = 0.06381186
迭代 3: f(p) = 0.06392796
迭代 4: f(p) = 0.06392796

x
-0.8

## 符号说明

我们以上述数学家的思维方式编写，即优化 y = f(x)。而统计学家则倾向于优化 s = f(b)。为了避免偏袒，我们将写成 v = f(p)，并使用以下记法来表述一般问题：

- 最大化或最小化 v = f(p)，
- v：标量
- p：1 x p
- 受约束 Cp' = c，
- C：nc x p（如果没有约束，则 nc = 0）
- c：nc x 1
- 其中 g，梯度向量，为 g = f'(p) = df/dp，
- g：1 x np
- 而 H，黑森矩阵，为 H = f''(p) = d^2f/dpdp'
- H：np x np

## 类型 d 评估器

在使用优化函数之前，必须编写一个评估器函数来计算 f()。我们上面展示的示例就是所谓的类型 d 评估器。我们继续沿用此类型。

我们编写的评估器函数如下

```
void myeval(todo, x, y, g, H)
{
    y = exp(-x^2 + x - 3)
}
```

所有类型 d 评估器的开头方式相同，

```
void evaluator(todo, x, y, g, H)
```

尽管你为参数命名的方式由你决定。我们以数学家的思维方式为参数命名，当然也可以像统计学家那样命名：

```
void evaluator(todo, b, s, g, H)
```

为了避免偏袒，我们将它们写成

```
void evaluator(todo, p, v, g, H)
```

也就是说，我们将从优化 v = f(p) 的角度来思考。

类型 d 评估器的完整定义如下：

```
void evaluator(real scalar todo, real rowvector p, v, g, H)
```

其中 v、g 和 H 是要返回的值：

- v：实标量
- g：实行向量
- H：实矩阵

evaluator() 根据 p 中的值填充 v，并根据 todo 的值可选地填充 g 和 H：

| todo | evaluator() 需要执行的操作 |
|---|---|
| 0 | 计算 v = f(p) 并存储在 v 中 |
| 1 | 计算 v = f(p) 和 g = f'(p) 并存储在 v 和 g 中 |
| 2 | 计算 v = f(p)、g = f'(p) 和 H = f''(p) 并存储在 v、g 和 H 中 |

如果在 p 处无法计算 f()，evaluator() 可以返回 v=.。即使被要求，此时也无需填充 g 和 H。

评估器不必具备所有这些功能。在第一个示例中，myeval() 只能处理 todo = 0。类型 d 评估器有三种：

| d 类型 | 对 evaluator() 期望的功能 |
|---|---|
| d0 | 可以计算 v = f(p) |
| d1 | 可以计算 v = f(p) 和 g = f'(p) |
| d2 | 可以计算 v = f(p)、g = f'(p) 和 H = f''(p) |

myeval() 是一个类型 d0 评估器。类型 d0 评估器永远不会被要求计算 g 或 H。类型 d0 是默认类型，但如果我们担心它不是，可以在调用 optimize() 之前通过编写以下代码来设置评估器类型：

```
optimize_init_evaluatortype(S, "d0")
```

以下是三种评估器的代码轮廓：

```
void d0_evaluator(todo, p, v, g, H)
{
    v = ...
}

void d1_evaluator(todo, p, v, g, H)
{
    v = ...
    if (todo>=1) {
        g = ...
    }
}

void d2_evaluator(todo, p, v, g, H)
{
    v = ...
    if (todo>=1) {
        g = ...
        if (todo==2) {
            H = ...
        }
    }
}
```

以下是评估器中有三个额外用户参数的代码轮廓：

```
void d0_user3_eval(todo, p, u1, u2, u3, v, g, H)
{
    v = ...
}
```

## d0、d1 和 d2 示例

我们希望找到使以下表达式达到最大值的 p1 和 p2：

```
v = exp(-p_1^2 - p_2^2 - p_1,p_2 + p_1 - p_2 - 3)
```

## 问题的 d0 解法如下

```
void eval0(todo, p, v, g, H)
{
    v = exp(-p[1]^2 - p[2]^2 - p[1]*p[2] + p[1] - p[2] - 3)
}

注意：参数 todo 未使用
注意：参数 g 未使用
注意：参数 H 未使用

S = optimize_init()
optimize_init_evaluator(S, &eval0())
optimize_init_params(S, (0,0))
p = optimize(S)

迭代 0:   f(p) = 0.04978707   (非凹)
迭代 1:   f(p) = 0.12813024
迭代 2:   f(p) = 0.13495896
迭代 3:   f(p) = 0.13533527
迭代 4:   f(p) = 0.13533528

p       1    2
    1   1   -1
```

## 问题的 d1 解法如下

```
void eval1(todo, p, v, g, H)
{
    v = exp(-p[1]^2 - p[2]^2 - p[1]*p[2] + p[1] - p[2] - 3)
    if (todo==1) {
        g[1] = (-2*p[1] - p[2] + 1)*v
        g[2] = (-2*p[2] - p[1] - 1)*v
    }
}

注意：参数 H 未使用

S = optimize_init()
optimize_init_evaluator(S, &eval1())
optimize_init_evaluatortype(S, "d1")      <- 重要
optimize_init_params(S, (0,0))
p = optimize(S)

迭代 0:   f(p) = 0.04978707   (非凹)
迭代 1:   f(p) = 0.12813024
迭代 2:   f(p) = 0.13495896
迭代 3:   f(p) = 0.13533527
迭代 4:   f(p) = 0.13533528

p       1    2
    1   1   -1
```

d1 解法优于 d0 解法，因为它运行更快且通常更准确。然而，类型 d1 评估器需要更多代码，并且推导解析导数并不总是可行。

## 问题的 d2 解法如下

```
void eval2(todo, p, v, g, H)
{
    v = exp(-p[1]^2 - p[2]^2 - p[1]*p[2] + p[1] - p[2] - 3)
    if (todo==1) {
        g[1] = (-2*p[1] - p[2] + 1)*v
        g[2] = (-2*p[2] - p[1] - 1)*v
        if (todo==2) {
            H[1,1] = -2*v + (-2*p[1]-p[2]+1)^2*g[1]
            H[2,1] = -4*v + (-2*p[2]-p[1]-1)*g[1]
            H[2,2] = -2*v + (-2*p[2]-p[1]-1)^2*g[2]
            _makesymmetric(H)
        }
    }
}
```

```
S = optimize_init()
optimize_init_evaluator(S, &eval2())
optimize_init_evaluatortype(S, "d2") <- 重要
optimize_init_params(S, (0,0))
p = optimize(S)
```

```
迭代 0: f(p) = 0.04978707 (非凹)
迭代 1: f(p) = 0.12513026
迭代 2: f(p) = 0.29505705
迭代 3: f(p) = 0.13533527
迭代 4: f(p) = 0.13533528

p
```

| 1 | 2 |
|---|---|
| 1 | -1 |

d2 解法最佳，因为它运行最快且通常最准确。类型 d2 评估器需要最多的代码，并且推导解析导数并不总是可行。

在 d2 评估器 eval2() 中，请注意我们使用了 :makesymmetric()。类型 d2 评估器要求将 H 作为对称矩阵返回；仅填充下三角或上三角是不够的。最简单的方法是先填充下三角，然后使用 _makesymmetric() 反射下三角非对角元素；请参见 [M-5] makesymmetric()。

## d1debug 和 d2debug

除了在 optimize_init_evaluatortype(S, "evaluatortype()") 中指定的评估器类型 "d0"、"d1" 和 "d2" 之外，还有两种："d1debug" 和 "d2debug"。它们有助于编写 d1 和 d2 评估器。

在上面的 d0、d1 和 d2 示例中，我们承认在最初并未正确编写函数 eval1() 和 eval2()，在看到它们之前也是如此。在这两种情况下，都是因为我们对导数求错了。问题不在于我们的代码，而在于我们的数学。d1debug 和 d2debug 帮助我们找到了问题。

d1debug 是 d1 的替代方案。当你编写 optimize_init_evaluatortype(S, "d1debug") 时，你计算的导数不会被当真。相反，optimize() 会计算其自身的数值导数并使用它们。不过，每次 optimize() 这样做时，它都会将你的导数与其计算的导数进行比较，并给出一份关于两者差异的报告。如果你编写正确，它们不应相差太多。

d2debug 对 d2 评估器做同样的事情。当你编写 optimize_init_evaluatortype(S, "d2debug") 时，optimize() 使用数值导数，但每次 optimize() 都会给出一份关于你的梯度和黑森矩阵结果与数值计算结果之间差异的报告。

对于每次比较，optimize() 只报告一个数字：你的结果与数值结果之间的 mreldif()（请参见 [M-5] reldif()）。当你做得对时，梯度向量将相差约 1e-12 或更少，黑森矩阵将相差 1e-7 或更少。

当差异较大时，你不仅想看到汇总比较，还想看到完整的向量和矩阵，以便你可以将你的结果与数值计算结果逐元素比较。有时错误只出现在一个元素中，而不在其他元素中。为此，在调用 optimize() 之前，使用 optimize_init_tracelevel(S, tracelevel) 设置跟踪级别。编写 optimize_init_tracelevel(S, "gradient") 以获取梯度比较的完整报告，或设置 optimize_init_tracelevel(S, "hessian") 以获取梯度比较和黑森矩阵比较的完整报告。

## 类型 gf 评估器

在某些统计应用中，你会发现 gf0、gf1 和 gf2 比 d0、d1 和 d2 更方便编码。gf 代表通用形式。

在统计应用中，人们倾向于将数据视为排列在矩阵 X 中的值，其行是观测值。可以为每一行单独计算函数 h(p, X[i, .])，而这些结果值的总和构成了要最大化或最小化的函数 f(p)。

gf0、gf1 和 gf2 方法适用于此类情况。

在类型 d0 评估器中，你返回标量 v = f(p)。

在类型 gf0 评估器中，你返回一个列向量 v，使得 colsum(v) = f(p)。

在类型 d1 评估器中，你返回 v = f(p) 并返回一个行向量 g = f'(p)。

在类型 gf1 评估器中，你返回 v 使得 colsum(v) = f(p)，并返回矩阵 g 使得 colsum(g) = f'(p)。

在类型 d2 评估器中，你返回 v = f(p)、g = f'(p) 和 H = f''(p)。

在类型 gf2 评估器中，你返回 v 使得 colsum(v) = f(p)，g 使得 colsum(g) = f'(p)，并返回 H = f''(p)。这与 d2 返回的 H 相同。

类型 gf 评估器的代码轮廓与 d 评估器相同。例如，gf2 评估器的轮廓如下：

```
void gf2_evaluator(todo, p, v, g, H)
{
    v = ...
    if (todo>=1) {
        g = ...
        if (todo==2) {
            H = ...
        }
    }
}
```
