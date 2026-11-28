

为最大化定义，

```
C_ptol:   mreldif(b, b_prior) <= ptol
C_vtol:   reldif(v, v_prior) <= vtol
C_nrtol:  g * invsym(-H) * g' < nrtol
C_concave: -H is positive semidefinite
```

对于最小化，请考虑 -f(j) 的最大化。当以下条件满足时，即判定收敛：

```
(C_ptol | C_vtol) & C_nrtol & C_concave
```

上述内容适用于基于导数的优化，目前除 "nm"（Nelder-Mead）外的所有技术均适用。在 Nelder-Mead 情况下，准则为

```
C_ptol:   mreldif(vertices of R) <= ptol
C_vtol:   reldif(R) <= vtol
```

其中 R 是单纯形上的最小值和最大值。当 C_ptol | C_vtol 时，即判定收敛。

ptol、vtol 和 nrtol 的值由以下函数设置：

- moptimize_init_conv_ptol(M, ptol) 设置 ptol。默认值为 1e-6。
- moptimize_init_conv_vtol(M, vtol) 设置 vtol。默认值为 1e-7。
- moptimize_init_conv_nrtol(M, nrtol) 设置 nrtol。默认值为 1e-5。
- moptimize_init_conv_ignorentol(M, {"off"|"on"}) 设置是否始终将 C_nrtol 视为 true，这实际上会从收敛规则中移除 nrtol 准则。默认值为 "off"。

## 访问结果

成功执行优化或成功执行单次函数求值后，您可以显示结果、将结果发布到 Stata 或访问单个结果。

要显示结果，请使用 moptimize_result_display()。

```
moptimize_result_display(M) displays estimation results. Standard errors are shown using the default vctype.
```

```
moptimize_result_display(M, vctype) displays estimation results. Standard errors are shown using the specified vctype.
```

此外，还有一种语法用于在结果发布到 Stata 后使用，我们将在下文讨论。

```
moptimize_result_display() without arguments (not even M) displays the estimation results currently posted in Stata.
```

vctype 指定如何计算估计量的方差-协方差矩阵（VCE）。允许的值为

| vctype | Description |
|---|---|
| "" | 使用技术的默认值 |
| "oim" | 观测信息矩阵 |
| "opg" | 梯度外积 |
| "robust" | Huber/White/三明治估计量 |
| "svy" | 调查估计量；等效于 robust |

默认 vctype 为 oim，但对于 bhhh 技术除外，此时为 opg。如果使用了 survey、pweights 或 clusters，默认值将变为 robust 或 svy。

顺便说一句：如果在初始化期间设置了 moptimize_init_vctype()，则会更改默认值。

```
moptimize_init_vctype(M, vctype), vctype being a string scalar, resets the default vctype.
```

要将结果发布到 Stata，请使用 moptimize_result_post()。

moptimize_result_post(M) 将估计结果发布到 Stata，其中可以使用 Mata 函数 moptimize_result_post()（不带参数）或 Stata 命令 ereturn display（参见 [P] ereturn）进行显示。发布的 VCE 将使用默认 vctype。

moptimize_result_post(M, vctype) 执行相同操作，但 VCE 将使用指定的 vctype。

其余的 moptimize_result*() 函数仅返回请求的结果。无论结果是否已发布或之前显示过，均无影响。

moptimize_result_value(M) 返回目标函数的实标量值。

moptimize_result_value0(M) 返回起始值处目标函数的实标量值。

moptimize_result_eq_coefs(M [, i]) 返回第 i 个方程的 1 × (ki + ci) 系数行向量。如果 i ≥ . 或省略参数 i，则返回 1 × K 的完整系数集。

moptimize_result_coefs(M) 返回 1 × K 的完整系数集。

moptimize_result_colstripe(M [, i]) 返回一个 (ki + ci) × 2 的字符串矩阵，对于第 i 个方程，第一列包含方程名，第二列包含系数名。如果 i ≥ . 或省略参数 i，则结果为 K × 2。

moptimize_result_scores(M) 返回一个 N × M（评估器类型 lf 和 lf*）、N × K（评估器类型 gf）或 L × K（评估器类型 q）的实矩阵，包含逐观测得分。对于所有其他评估器类型，返回 J(0,...,)。对于评估器类型 lf 和 lf*，得分定义为目标函数对参数的导数。对于评估器类型 gf，得分定义为目标函数对系数的导数。对于评估器类型 q，得分定义为 L 个独立元素对系数的导数。

moptimize_result_gradient(M [, i]) 返回第 i 个方程的 1 × (ki + ci) 梯度行向量。如果 i ≥ . 或省略参数 i，则返回与完整系数集对应的 1 × K 梯度。梯度定义为目标函数对系数的导数。

moptimize_result_Hessian(M[, i]) 返回第 i 个方程的 (k+i)×(k+i) 黑森矩阵。如果 i ≥ . 或省略参数 i，则返回与完整系数集对应的 K×K 黑森矩阵。黑森矩阵定义为目标函数对系数的二阶导数。

moptimize_result_V(M[, i]) 返回根据默认 vctype 计算的完整方差矩阵的相应 (k+i)×(k+i) 子矩阵。如果 i ≥ . 或省略参数 i，则返回与完整系数集对应的完整 K×K 方差矩阵。

moptimize_result_Vtype(M) 返回包含默认 vctype 的字符串标量。

moptimize_result_Vown(M[, i]) 返回作为负黑森矩阵（观测信息矩阵）的逆计算的完整方差矩阵的相应 (k+i)×(k+i) 子矩阵。如果 i ≥ . 或省略参数 i，则返回与完整系数集对应的完整 K×K 方差矩阵。

moptimize_result_Vopg(M[, i]) 返回作为梯度外积的逆计算的完整方差矩阵的相应 (k+i)×(k+i) 子矩阵。如果 i ≥ . 或省略参数 i，则返回与完整系数集对应的完整 K×K 方差矩阵。如果与 lf、lf*、gf 或 q 以外的评估器类型一起使用 moptimize_result_Vopg()，则返回适当维度的零矩阵。

moptimize_result_Vrobust(M[, i]) 返回通过三明治估计量计算的完整方差矩阵的相应 (k+i)×(k+i) 子矩阵。如果 i ≥ . 或省略参数 i，则返回与完整系数集对应的完整 K×K 方差矩阵。如果与 lf、lf*、gf 或 q 以外的评估器类型一起使用 moptimize_result_Vrobust()，则返回适当维度的零矩阵。

moptimize_result_iterations(M) 返回包含已执行迭代次数的实标量。

moptimize_result_converged(M) 如果已实现收敛，则返回包含 1 的实标量，否则返回 0。

moptimize_result_iterationlog(M) 返回一个实列向量，包含每次迭代结束时的目标函数值。最多返回最后 20 次迭代，每行一个。

moptimize_result_errorcode(M) 返回包含最近一次运行的优化或函数求值的错误代码的实标量。如果没有错误，错误代码为 0。此函数仅在 moptimize() 或 moptimize_evaluate() 之后有用，因为非下划线版本在出现问题时会中止并报错。

moptimize_result_errortext(M) 返回包含与 moptimize_result_errorcode() 对应的错误文本的字符串标量。

moptimize_result_returncode(M) 返回包含与 moptimize_result_errorcode() 对应的 Stata 返回代码的实标量。

以下错误代码及其对应的 Stata 返回代码仅适用于 moptimize()。要查看其他错误代码及其对应的 Stata 返回代码，请参见 [M-5] optimize()。

| Error code | Return code | Error text |
| :--- | :--- | :--- |
| 400 | 1400 | 无法找到可行值 |
| 401 | 491 | Stata 程序评估器返回错误 |
| 402 | 198 | 当评估器为 Stata 程序时，需要视图 |
| 403 | 198 | Stata 程序评估器需要 touse 变量 |

## Stata 评估器

以下函数仅在您的评估器为 Stata 程序而非 Mata 函数时有用。

moptimize_ado_cleanup(M) 删除所有带有 ML_ 前缀的全局宏。如果指定了权重，还会删除临时权重变量。

## 高级函数

这些函数并非真正高级，只是很少使用。

moptimize_init_verbose(M, { "on" | "off" }) 指定是否显示错误消息。默认值为 "on"。

moptimize_init_evaluations(M, { "off" | "on" }) 指定系统是否计算评估器被调用的次数。默认值为 "off"。

moptimize_result_evaluations(M) 返回一个 1 × 3 的实行向量，包含评估器被调用的次数，前提是 moptimize_init_evaluations() 已设置为 on。内容分别为以下目的的调用次数：1) 计算目标函数，2) 计算目标函数及其第一阶导数，3) 计算目标函数及其第一阶和第二阶导数。如果 moptimize_init_evaluations() 已设置为 off，则返回 (0,0,0)。

## 评估器语法

评估器是您编写的一个程序，用于计算正在优化的函数的值，并可选地计算该函数的第一阶和第二阶导数。您编写的评估器由 moptimize() 函数调用。

评估器可以采用五种编写风格，称为类型 lf、d、lf*、gf 和 q。evaluatortype（可在 moptimize_init_evaluatortype() 中可选指定）指定评估器的编写风格。允许的值为

