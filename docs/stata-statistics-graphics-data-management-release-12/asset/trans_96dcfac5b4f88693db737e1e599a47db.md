

moptimize_init_eq_offset(M, i, o) 指定第 i 个参数方程中的 oi。o 可以是包含 Stata 变量名的字符串标量，也可以是包含偏移量的 N × 1 实型列向量。默认值为 ""，表示省略项 oi。参数不能同时包含 oi 和 ln(fi) 项。

moptimize_init_eq_exposure(M, i, t) 指定第 i 个参数方程中 ln(ti) 项的 ln(ti)。t 可以是包含 Stata 变量名的字符串标量，也可以是包含曝光值的 N × 1 实型列向量。默认值为 ""，表示省略项 ln(ti)。

moptimize_init_eq_name(M, i, name) 指定用于在输出中标记第 i 个参数的字符串标量 name。默认值为使用自动生成的名称。

moptimize_init_eq_colnames(M, i, names) 指定用于在输出中标记第 i 个参数系数的 1 × k_i 字符串行向量 names。默认值为使用自动生成的名称。

## 指定约束

可以对系数 b 施加线性约束，这些约束可以在方程内部或方程之间。

moptimize_init_constraints(M, Cc) 指定一个 R × K + 1 实型矩阵 Cc，该矩阵对 1 × K 的完整系数集合 b 施加 R 个线性限制。可将 Cc 视为 (Cc, c)：C × R × K 和 c: R × 1。优化将在约束 Cb' = c 下进行。默认值为无约束。

## 指定权重或调查数据

您可以指定权重，一旦指定，一切将自动完成，前提是您使用提供的实用函数实现评估器。

moptimize_init_weight(M, w) 指定权重变量或数据。w 可以是包含 Stata 变量名的字符串标量，也可以是直接包含权重值的实型列向量。默认值为 ""，表示无权重。

moptimize_init_weighttype(M, weighttype) 指定 w 的处理方式。weighttype 可以是 "fweight"、"aweight"、"pweight" 或 "iweight"。您可以先设置 w 再设置 weighttype，或反之亦然。如果设置了 w 但未设置 weighttype，则假定为 "fweight"。如果设置了 weighttype 但未设置 w，则忽略 weighttype。默认 weighttype 为 "fweight"。

或者，您可以通过使用 moptimize_init_svy() 从 Stata 继承完整的调查设置。如果这样做，请勿使用 moptimize_init_weight()、moptimize_init_weighttype() 或 moptimize_init_cluster()。使用调查设置时，一切几乎都是自动的，前提是您使用提供的实用函数实现评估器。条件是您的评估器必须是 lf、lf*、gf 或 q 类型的评估器。

moptimize_init_svy(M, { "off"|"on" }) 指定是否应使用 Stata 的调查设置。默认值为 "off"。使用调查设置会将默认 wtype 更改为 "svy"，这等同于 "robust"。

## 指定簇和面板

聚类是指称为簇的组内观测值可能存在非独立性。簇变量在簇内取相同的值，在簇之间取不同的值。设置簇变量后，您无需做任何特殊操作，但需注意，仅当使用 lf、lf*、gf 或 q 类型的评估器时才允许聚类。moptimize_init_cluster() 允许您设置簇变量。

面板是指只能在面板层面计算且没有逐观测分解的似然函数或其他目标函数。与簇不同，这些面板似然函数计算困难，需要使用 d 或 gf 类型的评估器。面板变量在面板内取相同的值，在面板之间取不同的值。moptimize_init_by() 允许您设置面板变量。

您可以同时设置簇变量和面板变量，但需小心，因为对于大多数似然函数，面板在数学上要求嵌套在簇内。

moptimize_init_cluster(M, c) 指定簇变量。c 可以是包含 Stata 变量名的字符串标量，也可以是直接包含簇值的实型列向量。默认值为 ""，表示无聚类。如果指定了聚类，默认 vce 类型将变为 "robust"。

moptimize_init_by(M, by) 指定面板变量，并指定只有面板层面的计算才有意义。by 可以是包含 Stata 变量名的字符串标量，也可以是直接包含面板 ID 值的实型列向量。默认值为 ""，表示无面板。如果指定了面板，默认 vce 类型保持不变，但如果使用 opg 方差估计器，则会修改 opg 计算，使其在面板层面进行聚类。

## 指定优化技术

技术是指用于求解优化问题的数值方法。默认值为 Newton-Raphson 最大化。

moptimize_init_which(M, {"max"|"min"}) 设置是查找目标函数的最大值还是最小值。默认值为 "max"。

moptimize_init_technique(M, technique) 指定用于查找最大化或最小化目标函数的系数向量 b 的技术。允许的值为

| technique | Description |
|---|---|
| "nr" | 修正的 Newton-Raphson 方法 |
| "dfps" | Davidon-Fletcher-Powell 方法 |
| "bfgs" | Broyden-Fletcher-Goldfarb-Shanno 方法 |
| "bhhh" | Berndt-Hall-Hall-Hausman 方法 |
| "nm" | Nelder-Mead 方法 |
| "gn" | Gauss-Newton（二次优化） |

默认值为 "nr"。

您可以通过在空格分隔的列表中指定两个或多个技术，在 "nr"、"dfps"、"bfgs" 和 "bhhh" 之间切换。默认情况下，moptimize() 会在切换到下一个算法之前使用某个算法进行五次迭代。要指定不同的迭代次数，请在技术后面包含次数。例如，指定 `moptimize_init_technique(M, "bhhh 10 nr 1000")` 请求 `moptimize()` 使用 Berndt–Hall–Hall–Hausman 算法执行 10 次迭代，然后使用修正的 Newton–Raphson 算法执行 1,000 次迭代，接着再切换回 Berndt–Hall–Hall–Hausman 算法执行 10 次迭代，如此类推。该过程将持续到收敛或超过 `maxiter` 为止。

`moptimize_init_singularHmethod(M, singularHmethod)` 指定在优化过程中如果发现 Hessian 矩阵奇异且 `technique` 要求 Hessian 矩阵为满秩时应采取的操作。允许的值为

| singularHmethod | Description |
|---|---|
| "marquardt" | 修正的 Marquardt 算法 |
| "hybrid" | 最速下降法与 Newton 法的混合 |

默认值为 "marquardt"。
"hybrid" 等同于 `ml` 的 `difficult` 选项；参见 [R] `ml`。

`moptimize_init_nmsimplexdeltas(M, delta)` 用于 Nelder–Mead（也称为技术 `nm`）。此函数设置要使用的 `delta` 值；连同初始参数，用于构建 Nelder–Mead 所需的单纯形。仅在 Nelder–Mead 情况下才需要使用此函数。`delta` 中的值必须至少是 `ptol` 的 10 倍。初始单纯形将为 `{p, p + (d1, 0, ..., 0), p + (0, d2, 0, ..., 0), ..., p + (0, 0, ..., 0, dk)}`。

## 指定初始值

初始值是您可选择指定的值，通过搜索过程得到起始值，然后用作优化技术的第一次迭代。即，

initial values →(searching) starting values →(optimization technique)→ final results

初始值按参数指定。

`moptimize_init_eq_coefs(M, i, b0)` 将第 `i` 个参数的系数初始值设置为 `b0`：`1 × (k_i + c_i)`。默认值为 `(0, 0, ..., 0)`。

以下函数控制是否使用搜索来改进初始值以生成更好的起始值。除了选择一组预设的硬编码起始值外，还有两种其他方法可用于改进初始值：随机和重缩放。默认情况下，随机处于关闭状态，重缩放处于开启状态。您可以使用其中一种、另一种或两者皆用。

`moptimize_init_search(M, {"on"|"off"})` 决定是否尝试通过搜索技术改进初始值。默认值为 `"on"`。如果指定 `"off"`，则初始值即为起始值。

`moptimize_init_random(M, {"off"|"on"})` 决定是否尝试使用随机方法改进初始值。默认值为 `"off"`。当初始值是或可能是不可行时，建议使用随机方法。不可行是指无法计算函数，这在机械上对应于用户编写的评估器返回缺失值。随机方法很少能改进可行的初始值。当初始值是或可能是不可行时，它效果良好。

