

| evaluatortype | Description |
|---|---|
| "lf0" | function() 返回 N × 1 列向量值 |
| "d0" | function() 返回标量值 |
| "d1" | 与 "d0" 相同，并返回梯度行向量 |
| "d2" | 与 "d1" 相同，并返回 Hessian 矩阵 |
| "d1debug" | 与 "d1" 相同，但检查梯度 |
| "d2debug" | 与 "d2" 相同，但检查梯度和 Hessian |
| "lf0" | function() 返回 N × 1 列向量值 |
| "lf1" | 与 "lf0" 相同，并返回方程级得分矩阵 |
| "lf2" | 与 "lf1" 相同，并返回 Hessian 矩阵 |
| "lf1debug" | 与 "lf1" 相同，但检查梯度 |
| "lf2debug" | 与 "lf2" 相同，但检查梯度和 Hessian |
| "gf0" | function() 返回 N × 1 列向量值 |
| "gf1" | 与 "gf0" 相同，并返回得分矩阵 |
| "gf2" | 与 "gf1" 相同，并返回 Hessian 矩阵 |
| "gf1debug" | 与 "gf1" 相同，但检查梯度 |
| "gf2debug" | 与 "gf2" 相同，但检查梯度和 Hessian |
| "q0" | function() 返回列向量值 |
| "q1" | 与 "q0" 相同，并返回得分矩阵 |
| "q1debug" | 与 "q1" 相同，但检查梯度 |

如果未设置，默认值为 "lf"。

"q" 评估器与技术 "gn" 一起使用。

返回的梯度为 1 × K 行向量。

返回的 Hessian 为 K × K 矩阵。

下面概述了每种评估器类型的示例。

您必须使用 moptimize_init_evaluator() 和 moptimize_init_evaluatortype() 函数告诉 moptimize() 评估器的标识和类型。

moptimize_init_evaluator(M, &functionname()) 设置您在 Mata 中编写的评估器函数的标识。

moptimize_init_evaluator(M, "programname") 设置您在 Stata 中编写的评估器程序的标识。

moptimize_init_evaluatortype(M, evaluatortype) 向 moptimize() 告知您编写的评估器样式。evaluatortype 是上表中的字符串标量。默认值为 "lf"。

moptimize_init_negh(M, { "off"|"on" }) 设置您编写的评估器是返回 H 还是 −H（即 Hessian 或 Hessian 的负值），如果它返回 Hessian 的话。这是为了与 Stata ml 命令的早期版本保持向后兼容性（参见 [R] ml）。现代评估器返回 H。默认值为 "off"。

## 类型 lf 评估器的语法

```
lfeval(M, b, fv):
```

```
inputs:
M: problem definition
b: coefficient vector
outputs:
fv: N x 1, N = # of observations
```

### 注意：

- 1. 目标函数为 f() = colsum(fv)。
- 2. 当 f() 为对数似然函数时，对数似然值必须可对观测值求和。
- 3. 适用于除 gn 以外的任何技术。
- 4. 可与 robust、clustering 和 survey 一起使用。
- 5. 如果无法进行评估，则返回包含缺失值的 fv（fv = .）。

## 类型 d 评估器的语法

```
deval(M, todo, b, fv, g, H):
```

```
inputs:
M: problem definition
todo: real scalar containing 0, 1, or 2
b: coefficient vector
outputs:
fv: real scalar
g: 1 x K, gradients, K = # of coefficients
H: K x K, Hessian
```

### 注意：

- 1. 目标函数为 f() = fv。
- 2. 适用于任何对数似然函数或任何函数。
- 3. 适用于除 gn 和 bhhh 以外的任何技术。
- 4. 不可与 robust、clustering 或 survey 一起使用。
- 5. deval() 必须始终填充 fv，如果 todo >= 1 则填充 g，如果 todo = 2 则填充 H。对于类型 d0，todo 始终为 0。对于类型 d1 和 d1debug，todo 为 0 或 1。对于类型 d2 和 d2debug，todo 为 0、1 或 2。
- 6. 如果无法进行评估，则返回 fv = 。

## 类型 lf* 评估器的语法

```
lfeval(M, todo, b, fv, S, H):
```

inputs:
M: 问题定义
todo: 包含 0、1 或 2 的实标量
b: 系数向量

outputs:
fv: N x 1。N = 观测值数量
S: N x m，得分，m = 方程数（参数数）
H: K x K。Hessian，K = 系数数

### 注意：

- 1. 目标函数为 f() = colsum(fv)。
- 2. 类型 lf* 是类型 lf 的一种变体，允许用户提供解析导数。尽管 lf* 可用于任意函数，但其设计初衷是用于 f() 为对数似然函数且对数似然值可对观测值求和的情况。
- 3. 适用于除 gn 以外的任何技术。
- 4. 可与 robust、clustering 和 survey 一起使用。
- 5. 始终返回 fv。如果 todo >= 1 则返回 S，如果 todo = 2 则返回 H。对于类型 lf0，todo 始终为 0。对于类型 lf1 和 lf1debug，todo 为 0 或 1。对于类型 lf2 和 lf2debug，todo 为 0、1 或 2。
- 6. 如果无法进行评估，则返回包含缺失值的 fv（fv = .）。

## 类型 gf 评估器的语法

```
gfeval(M, todo, b, f, S, H):
```

inputs:
M: 问题定义
todo: 包含 0、1 或 2 的实标量
b: 系数向量

outputs:
fv: L x 1，值，L = 独立元素数量
S: L x K，得分，K = 系数数
H: K x K。Hessian

### 注意：

- 1. 目标函数为 f() = colsum(fv)。
- 2. 类型 gf 是类型 lf* 的一种变体，放宽了对数似然函数必须可对观测值求和的要求。gf 特别适用于使用 bhhh 技术拟合面板数据模型。此时 L 为面板数量。
- 3. 适用于除 gn 以外的任何技术。
- 4. 可与 robust、clustering 和 survey 一起使用。
- 5. 始终返回 fv。如果 todo >= 1 则返回 S，如果 todo = 2 则返回 H。对于类型 gf0，todo 始终为 0。对于类型 gf1 和 gf1debug，todo 为 0 或 1。对于类型 gf2 和 gf2debug，todo 为 0、1 或 2。
- 6. 如果无法进行评估，则返回 fv = 。

## 类型 q 评估器的语法

```
qeval(M, todo, b, r, S)
```

inputs:
M: 问题定义
todo: 包含 0 或 1 的实标量
b: 系数向量
outputs:
r: L x 1 的独立元素
S: L x m，得分，m = 参数数

### 注意：

- 1. 类型 q 用于二次优化。目标函数为 f() = r'Wr，其中 r 由 qeval() 返回，W 之前通过 moptimize_init_gnweightmatrix() 设置（如下所述）。
- 2. 仅适用于 gn 和 mm 技术。
- 3. 始终返回 r，如果 todo = 1 则返回 S。对于类型 q0，todo 始终为 0。对于类型 q1 和 q1debug，todo 为 0 或 1。不存在类型 q2。
- 4. 如果无法进行评估，则返回包含缺失值的 r，或 r = 。

在初始化期间使用 moptimize_init_gnweightmatrix() 设置矩阵 W。

moptimize_init_gnweightmatrix(M, W) 设置实矩阵 W：L x L，仅由类型 q 评估器使用。目标函数为 r'Wr。如果未设置 W 且通过 moptimize_init_weight() 设置了观测权重 w，则 W = diag(w)。如果未设置 w，则 W 为单位矩阵。

当您使用 moptimize_init_gnweight() 设置 W 时，moptimize() 不会生成稳健 VCE。

## 向评估器传递额外信息

除评估器接收的参数外，您还可以安排向评估器发送额外信息。使用 `moptimize_init_userinfo()` 指定要发送的额外信息。

moptimize_init_userinfo(M, i, Z) 指定第 i 个额外信息为 Z。i 是实标量。第一个额外信息应为 1；第二个为 2；依此类推。Z 可以是任何内容。不会复制 Z。

moptimize_init_userinfo(M, n_user) 指定要发送的额外信息的总数。设置 n_user 是可选的；它将从您发出的 moptimize_init_userinfo() 调用中自动确定。

在您的评估器内部，您通过 moptimize_util_userinfo() 访问该信息。

moptimize_util_userinfo(M, i) 返回由 moptimize_init_userinfo() 设置的 Z。

## 实用函数

有多种实用函数可帮助编写评估器以及处理 moptimize_result*() 函数返回的结果。

第一组实用函数在编写评估器时很有用，且第一组返回所有评估器都需要的结果。

moptimize_util_depvar(M, j) 返回一个 N x 1 列向量，包含第 j 个因变量的值，即由 moptimize_init_depvar(M, j, ...) 设置的值。

moptimize_util_xb(M, b, i) 返回一个 Ni x 1 列向量，包含第 i 个参数的值，通常为 Xi * b' + b0i，但可能复杂到如 Xi * b' + ot + ln(i) + b0i。

处理评估器的输入后，以下函数有助于进行评估器所需的计算。

moptimize_util_sum(M, v) 返回列向量 v 的“总和”。此函数用于要求返回总体目标函数值而非逐个观测结果的评估器。通常，moptimize_util_sum() 返回 sum(v)，但在您使用 moptimize_init_weight() 指定了权重，或因使用 moptimize_init_svy() 而存在隐含权重的情况下，将返回适当加权后的总和。使用 moptimize_util_sum() 对对数似然值求和。

moptimize_util_vecsum(M, i, s, value) 类似于 moptimize_util_sum()，但用于梯度。梯度定义为 f() 对系数的偏导数向量。某些评估器类型要求您的评估器能够返回此向量。尽管如此，通常以参数而非系数来编写评估器更容易，而此函数处理参数梯度到所需系数梯度的映射。

输入 s 是一个 Ni x 1 列向量，包含每个观测值的 df/dpi。df/dpi 是目标函数的偏导数，但相对于第 i 个参数而非第 i 组系数。moptimize_util_vecsum() 接受 s 并返回 1 x (ki + ci) 的汇总梯度。此外，如果有权重，也会将其计入计算中。

