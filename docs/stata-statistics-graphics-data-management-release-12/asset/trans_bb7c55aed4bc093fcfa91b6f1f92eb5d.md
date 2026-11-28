

其中

z = (y - p1)/s
s = exp(p2)

此问题的 d2 评估器函数为

```
function linregval2(transmorphic M, real scalar todo,
>         real rowvector b, fv, g, H)
{
        y1 = moptimize_calc_depvar(M, 1)
        p1 = moptimize_calc_xb(M, b, 1)
        p2 = moptimize_calc_xb(M, b, 2)
        s = exp(p2)
        z = (y1-p1)/s
        fv = moptimize_util_sum(M, ln(normalden(y1-p1, 0, s)))
        if (todo==1) {
                s1 = z/s
                s2 = z^2 - 1
                g1 = moptimize_util_vecsum(M, 1, s1, fv)
                g2 = moptimize_util_vecsum(M, 2, s2, fv)
                g = (g1, g2)
                if (todo==2) {
                        h11 = -1/s:^2
                        h22 = -2*z:^2
                        h12 = -2*z/s
                        H11 = moptimize_util_matsum(M, 1,1, h11, fv)
                        H22 = moptimize_util_matsum(M, 2,2, h22, fv)
                        H12 = moptimize_util_matsum(M, 1,2, h12, fv)
                        H = (H11, H12 \\ H12', H22)
                }
        }
}
```

用于对 mpg 关于 weight 和 foreign 进行建模的代码如下

```
: M = moptimize_init()
: moptimize_init_evaluator(M, &linregvald2())
: moptimize_init_evaluatortype(M, "d2")
: moptimize_init_depvar(M, 1, "mpg")
: moptimize_init_indepvars(M, 1, "weight foreign")
: moptimize_init_eq_indepvars(M, 2, "")
: moptimize(M)
: moptimize_result_display(M)
```

顺便说一下，函数 linregvald2() 不仅适用于类型 d2，也适用于类型 d1 和 d0。我们的函数包含计算一阶和二阶导数的代码，但如果使用类型 d1，todo 永远不会为 2，因此我们代码中的二阶导数部分将被忽略。如果使用类型 d0，todo 永远不会为 1 或 2，因此我们代码中的一阶和二阶导数部分都将被忽略。如果需要，可以删除不必要的代码块。

另外，也可以尝试使用类型 didebug 和 d2debug 运行上述代码。类型 didebug 类似于 d1；二阶导数代码将不会被使用。另外，类型 didebug 几乎会忽略一阶导数代码。我们的程序将被要求进行计算，但 moptimize() 不会使用结果，除非是为了报告我们计算的导数与数值计算的导数之间的比较。这样，我们可以检查程序是否正确。完成此步骤后，我们将转到类型 d2debug，它将检查我们的二阶导数计算。

## 使用类型 lf* 的示例

线性回归问题的 lf2 评估器函数与类型 d2 评估器几乎相同。其区别在于，我们返回的是观测值级别的对数似然，而不是求和后的对数似然。并且，我们返回的是方程级别的得分，这些得分在与链式法则一起使用时可以求和以生成梯度，而不是直接返回梯度向量。从 d2 到 lf2 的转换之所以成为可能，是因为线性回归问题具有逐观测值的特性：如果评估器不打算实现为 lf，则本应始终实现为 lf1 或 lf2，而不是 d1 或 d2。在上面的 d2 评估器中，我们进行了额外工作——对得分求和——其结果是消除了 moptimize() 的某些功能，例如能够自动调整聚类和调查数据。在更合适的类型 d 问题中——即无法实现类型 lf* 评估器的问题——那些得分本就不会首先可用。

lf2 评估器如下

```
function linregrevalIf2(transmorphic M, real scalar todo,
        real rowvector b, fv, S, H)
{
        y1 = moptimize_calc_depvar(M, 1)
        p1 = moptimize_calc_xb(M, b, 1)
        p2 = moptimize_calc_xb(M, b, 2)

        s = exp(p2)
        z = (y1-p1)/s
        fv = ln(normalden(y1-p1, 0, s))
        if (todo>1) {
                s1 = z:s
                s2 = z^2 :- 1
                S = (s1, s2)
                if (todo==2) {
                        h11 = -1/s:^2
                        h22 = -2*z:^2
                        h12 = -2*z:/s
                        mis = 0
                        H11 = moptimize_util_matsum(M, 1,1, h11, mis)
                        H22 = moptimize_util_matsum(M, 2,2, h22, mis)
                        H12 = moptimize_util_matsum(M, 1,2, h12, mis)
                        H = (H11, H12 \\ H12', H22)
                }
        }
}
```

用于对 mpg 关于 weight 和 foreign 进行建模的代码与我们在类型 d2 情况中使用的代码几乎相同。我们必须指定类型 lf2 评估器的名称，并指定其类型为 lf2：

```
: M = moptimize_init()
: moptimize_init_evaluator(M, &linregrevalIf2())
: moptimize_init_evaluatortype(M, "lf2")
: moptimize_init_depvar(M, 1, "mpg")
: moptimize_init_eq_indepvars(M, 1, "weight foreign")
: moptimize_init_eq_indepvars(M, 2, "")
: moptimize(M)
: moptimize_result_display(M)
```

## 符合性

请参见上文的语法。

## 诊断

所有函数在使用不当时都会中止并报错。

如果 moptimize() 遇到数值困难，它会中止并报错。_moptimize() 不会；相反，它返回一个非零错误代码。

moptimize_result() 函数在调用 moptimize() 或 moptimize_evaluate() 后遇到数值困难时会中止并报错。在 _moptimize() 或 _moptimize_evaluate() 之后运行时，它们不会中止。相反，它们返回一个维度正确的缺失结果，并设置 moptimize_result_errorcode() 和 moptimize_result_errortext()。

> Ludwig Otto Hesse (1811–1874) 出生于普鲁士的柯尼斯堡（现俄罗斯加里宁格勒），并在当地大学学习数学和自然科学，雅可比是他的老师之一，也是他的博士生导师。短期从事学校教学后，他的职业生涯包括在柯尼斯堡、哈雷、海德堡，最后在慕尼黑的各种大学职位，并在那里去世。Hesse 的主要工作在于代数，包括几何、行列式的使用以及变分法。黑森矩阵以他的名字命名，线性和平面方程的 Hesse 标准形式也是如此。
>
> Donald Wesley Marquardt (1929–1997) 出生于纽约，在哥伦比亚大学和特拉华大学获得物理学、数学和统计学学位。39 年来，他在杜邦公司担任统计学家和质量管理与技术中心的创始经理。退休后，Marquardt 创办了自己的咨询公司，并继续在建立质量管理和质量保证标准方面保持国际领导地位。他关于非线性估计的研究被广泛引用。Marquardt 还在岭回归和广义逆回归、混合设计以及不等间距时间序列分析方面做出了重大贡献。

## 参考文献

Gould, W. W., J. S. Pitblado, 和 B. P. Poi. 2010. 《使用 Stata 进行最大似然估计》. 第 4 版. College Station, TX: Stata Press.

Huz, K. 1972. Ludwig Otto Hesse. 载于 C. C. Gillispie (编), 《科学传记词典》第 6 卷, 第 356–358 页. New York: Charles Scribner’s Sons.

Hahn, G. J. 1995. 与 Donald Marquardt 的对话. 《统计科学》 10: 377–393.

## 另请参见

- [M-5] optimize() — 函数优化
- [M-4] mathematical — 重要数学函数
- [M-4] statistical — 统计函数

## [M-5] more() — 创建 --more-- 条件

### 语法

```
void    more()
real scalar   setmore()
void    setmore(real scalar onoff)
void    setmoreonexit(real scalar onoff)
```

### 描述

more() 显示 --more-- 并等待按键。也就是说，如果 more 已打开（通常如此），more() 会执行此操作；否则不执行任何操作。more 可以通过 Stata 的 set more 命令（参见 [R] more）或以下函数打开和关闭。

setmore() 返回 more 是开还是关，编码为 1 和 0。

setmore(onoff) 在 onoff != 0 时将 more 打开，否则将其关闭。

setmoreonexit(onoff) 在当前执行结束时设置 more 为开或关。它对当前设置没有影响。指定的设置将在控制权交回给 Mata 提示符、调用的 ado-file 或 Stata 本身时生效，无论执行是因为 return、exit()、错误还是中止而结束，该设置都将生效。只有第一次调用 setmoreonexit() 具有该效果。后续调用完全没有效果。

### 注释

setmoreonexit() 用于确保如果程序想要临时重置 more 设置，则可以恢复该设置：

```
setmoreonexit(setmore())
setmore(0)
```

只有第一次调用 setmoreonexit() 才有任何效果。这样一来，在各种上下文中使用的子程序也可能包含

```
setmoreonexit(setmore())
setmore(0)
```

如果之前的例程已经执行过此操作，这不会导致恢复错误的 more 设置；但如果子程序是第一个发出 setmoreonexit() 的，它仍会导致恢复正确的设置。

