

Here is our numerical solution, evaluating the Jacobian at p = (1,2):

```
void eval_t2(p, v)
{
v = (1,2,.)
v[1] = p[1]^2
v[2] = p[1] * p[2]
}
D = deriv_init()
deriv_init_evaluator(D, &eval_t2())
deriv_init_evaluatortype(D, "t*")
deriv_init_params(D, (1,2))
deriv(D, 1)
```

| | 1 | 2 |
|---|---|---|
| 1 | 1.999999998 | 0 |
| 2 | 2 | 1 |

## Functions

### deriv_init()

```
transmorphic deriv_init()
```

deriv_init() 用于开始一个求导问题。将返回的结果存储在你选择的变量名中；本文档中我们使用了 D。你将 D 作为其他 deriv*() 函数的第一个参数传递。

deriv_init() 将所有 deriv_init*() 值设置为默认值。你可以使用 deriv_init*() 的查询形式来确定单个默认值，或者使用 deriv_query() 查看所有默认值。

deriv_init*() 的查询形式可以在调用 deriv() 之前或之后使用。

### deriv_init_evaluator() 和 deriv_init_evaluatortype()

```
void deriv_init_evaluator(D, pointer(function) scalar fptr)
void deriv_init_evaluatortype(D, evaluatortype)
pointer(function) scalar deriv_init_evaluator(D)
string scalar deriv_init_evaluatortype(D)
```

deriv_init_evaluator(D, fptr) 指定用于求值 f(p) 的函数。必须使用此函数。如果你的函数名为 myfcn()，则代码为 deriv_init_evaluator(D, &myfcn())。

deriv_init_evaluatortype(D, evaluatortype) 指定使用 deriv_init_evaluator() 设置的函数的功能。evaluatortype 的可选值为 "d"、"v" 和 "t*"。如果你不调用此函数，默认值为 "d"。

deriv_init_evaluator(D) 返回指向已设置函数的指针。

deriv_init_evaluatortype(D) 返回当前设置的求值器类型。

### deriv_init_argument() 和 deriv_init_narguments()

void deriv_init_argument(D, real scalar k, X)
void deriv_init_narguments(D, real scalar K)
pointer scalar deriv_init_argument(D, real scalar k)
real scalar deriv_init_narguments(D)

deriv_init_argument(D, k, X) 将求值器函数的第 k 个额外参数设置为 X。X 可以是任何东西，包括视图矩阵甚至函数指针。不会复制 X；存储的是 X 的指针，因此在设置 X 和 X 被使用之间对 X 所做的任何更改都将反映在传递给求值器函数的内容中。

deriv_init_narguments(D, K) 设置要传递给求值器函数的额外参数的数量。此函数无用，仅为了完整性而包含。当你使用 deriv_init_argument() 时，额外参数的数量会自动设置。

deriv_init_argument(D, k) 返回先前设置的对象的指针。
deriv_init_narguments(D) 返回传递给求值器函数的额外参数的数量。

### deriv_init_weights()

```
void deriv_init_weights(D, real colvector weights)
pointer scalar deriv_init_weights(D)
```

deriv_init_weights(D, weights) 设置与类型 v 求值器一起用于生成函数值的权重。默认情况下，使用类型 v 求值器的 deriv() 使用 colsum(v) 来计算函数值。使用权重时，deriv() 使用 cross(weights, v)。weights 必须与求值器返回的列向量行兼容。

deriv_init_weights(D) 返回先前设置的权重向量的指针。

### deriv_init_params()

```
void deriv_init_params(D, real rowvector params)
real rowvector deriv_init_params(D)
```

deriv_init_params(D, params) 设置将计算导数的参数值。必须使用此函数。

deriv_init_params(D) 返回计算导数时的参数值。

## 高级初始化函数

其余的 deriv_init_*() 函数提供对数值求导器的更精细控制。

### deriv_init_h(), deriv_init_scale(), deriv_init_bounds(), deriv_init_search()

```
void    deriv_init_h(D, real rowvector h)
void    deriv_init_scale(D, real rowvector s)
void    deriv_init_bounds(D, real rowvector minmax)
void    deriv_init_search(D, search)
real rowvector deriv_init_h(D)
real rowvector deriv_init_scale(D)
real rowvector deriv_init_bounds(D)
string scalar deriv_init_search(D)
```

deriv_init_h(D, h) 设置用于计算数值导数的 h 值。

deriv_init_scale(D, s) 设置用于计算数值导数的起始缩放值。

deriv_init_bounds(D, minmax) 设置用于搜索最优缩放值的最小值和最大值。默认值为 minmax = (1e-8, 1e-7)。

deriv_init_search(D, "interpolate") 导致 deriv() 使用线性和二次插值来搜索计算数值导数的最优 delta。这是默认搜索方法。

deriv_init_search(D, "bracket") 导致 deriv() 使用带括号的二次公式来搜索计算数值导数的最优 delta。

deriv_init_search(D, "off") 阻止 deriv() 搜索最优 delta。

deriv_init_h(D) 返回用户指定的 h 值。

deriv_init_scale(D) 返回用户指定的起始缩放值。

deriv_init_bounds(D) 返回用户指定的搜索边界。

deriv_init_search(D) 返回当前设置的搜索方法。

### deriv_init_verbose()

```
void    deriv_init_verbose(D, verbose)
string scalar deriv_init_verbose(D)
```

deriv_init_verbose(D, verbose) 设置在 deriv() 或 _deriv() 执行过程中出现的错误消息是否显示。将 verbose 设置为 "on" 表示显示它们；"off" 表示不显示。默认值为 "on"。将 verbose 设置为 "off" 仅对 _deriv() 的用户有意义。

deriv_init_verbose(D) 返回 verbose 的当前值。

## deriv()

```
(various) deriv(D, todo)
```

deriv(D, todo) 调用求导过程。如果出错，deriv() 会中止并报错。

- deriv(D, 0) 返回函数值而不计算导数。
- deriv(D, 1) 返回梯度向量；不计算 Hessian 矩阵。
- deriv(D, 2) 返回 Hessian 矩阵；也会计算梯度向量。

在调用 deriv() 之前，你必须已定义求值器函数 evaluator()，并且必须已设置 deriv() 计算导数的参数值：

```
D = deriv_init()
deriv_init_evaluator(D, &evaluator())
deriv_init_params(D, ...)
```

以上假设你的求值器函数是类型 d。如果你的求值器函数类型是 v（即，它返回一列值而不是标量值），你还需要编写

```
deriv_init_evaluatortype(D, "v")
```

并且你可能还编写了其他 deriv_init_*() 函数。

deriv() 完成后，你可以使用 deriv_result_*() 函数。你也可以继续使用 deriv_init_*() 函数来访问初始设置，并且如果需要，可以使用它们更改设置并重新计算导数（即再次调用 deriv()）。

## ._deriv()

```
real scalar _deriv(D, todo)
```

._deriv(D) 执行与 deriv(D) 相同的操作，不同之处在于，而不是返回请求的导数，它返回一个实标量；并且，而不是在出现数值问题时中止，它返回非零值。如果一切正常，deriv() 返回 0。返回的值称为错误代码。

deriv() 返回请求的结果。之所以可以这样工作，是因为数值导数计算必须已经成功。否则，deriv() 就会中止执行。

._deriv() 返回一个错误代码。如果它是 0，则数值导数计算成功，你可以使用 deriv_result_gradient() 获取梯度向量。如果事情没有进展顺利，你可以使用错误代码来诊断出了什么问题并采取适当措施。

因此，._deriv(D) 是 deriv(D) 的替代方案。两个函数做同样的事情。区别在于在出现数值困难时会发生什么。

deriv() 和 ._deriv() 可以绕过大多数数值困难。例如，你编写的求值器函数可以返回 v 等于 missing，如果它无法在 p + d 处计算 f()。如果在计算导数时发生这种情况，deriv() 和 ._deriv() 将搜索更好的 d 来求导数，deriv()。但是，不能容忍这种情况发生在 p（你使用 deriv_init_params() 设置的参数值）处，因为在你想要计算导数的点上函数值必须存在。

