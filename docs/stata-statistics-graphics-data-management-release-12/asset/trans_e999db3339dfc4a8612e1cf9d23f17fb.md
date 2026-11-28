

## 兼容性

```
st_addvar(type, name, nofill):
      type:  1 x 1   or   1 x k
      name:  1 x k
      nofill: 1 x 1  (optional)
      result: 1 x k
```

```
_st_addvar(type, name, nofill):
      type:  1 x 1   or   1 x k
      name:  1 x k
      nofill: 1 x 1  (optional)
      result: 1 x k   or, if error, 1 x 1
```

## 诊断

- 1. `type` 不是有效的 Stata 变量类型，也不是能形成有效 `str#` 变量类型的数字；
- 2. `name` 不是有效的变量名；
- 3. 名为 `name` 的变量已存在；
- 4. 内存不足，无法添加另一个变量。

`_st_addvar(type, name, nofill)` 对于上述第 1 个原因会因错误而中止，但否则，它将返回相应的 Stata 返回码的负值。

两个函数在创建多个变量时，要么全部创建，要么全部不创建。无论创建一个变量还是多个变量，如果创建了变量，则会设置 `st_update()`（参见 [M-5] `st_update()`），除非所有变量都是临时变量；参见 [M-5] `st_tempname()`)。

## 参考文献

Gould, W. W. 2006. Mata Matters：创建新变量——听起来无聊，不是吗？*Stata 期刊* 6: 112–123.

## 另请参见

- [M-5] `st_store()` — 修改当前 Stata 数据集中存储的值
- [M-5] `st_tempname()` — 临时 Stata 名称
- [M-4] `stata` — Stata 接口函数

## [M-5] st_data() — 加载当前 Stata 数据集的副本

### 语法

```
real scalar _st_data(real scalar i, real scalar j)
real matrix st_data(real matrix i, rowvector j) (1,2)
real matrix st_data(real matrix i, rowvector j, scalar selectvar) (1,2,3)
string scalar _st_sdata(real scalar i, real scalar j)
string matrix st_sdata(real matrix i, rowvector j) (1,2)
string matrix st_sdata(real matrix i, rowvector j, scalar selectvar) (1,2,3)
```

### 其中

- 1. i 可以指定为 1 × 1 标量、包含缺失值的 1 × 1 标量、观测编号的列向量、指定观测范围的行向量，或同时指定两者的 k × 2 矩阵。
  - a. st_data(1, 2) 返回第二个变量的第一个观测值。
  - b. st_data(., 2) 返回第二个变量的所有观测值。
  - c. st_data((1\2\5), 2) 返回第二个变量的第 1、2 和 5 个观测值。
  - d. st_data((1,5), 2) 返回第二个变量的第 1 到第 5 个观测值。
  - e. st_data((1,5\7,9), 2) 返回第二个变量的第 1 到第 5 个观测值和第 7 到第 9 个观测值。

当指定范围时，范围中的任何元素 (i1, i2) 如果 i2 = i1 − 1，可以指定为贡献零个观测值。

- 2. j 可以指定为实数行向量，或字符串标量或字符串行向量。
  - a. st_data(., .) 返回 Stata 数据集中所有变量、所有观测值的值。
  - b. st_data(., 1) 返回第一个变量的值，所有观测值。
  - c. st_data(., (3,1,9)) 返回所有观测值的第三、第一和第九个变量的值。
  - d. st_data(., ("mpg", "weight")) 返回变量 mpg 和 weight 的值，所有观测值。
  - e. st_data(., ("mpg weight")) 与上述 d 相同。
  - f. st_data(., ("gnp", "1.gnp")) 返回 gnp 和 gnp 的滞后值，所有观测值。
  - g. st_data(., ("gnp1.gnp")) 与上述 f 相同。
  - h. st_data(., ("mpg i.rep78")) 返回 mpg 的值和与 i.rep78 关联的 5 个伪变量。之所以有 5 个伪变量，是因为我们假设 auto.dta 在内存中；实际数量是样本中变量所取值的函数。因变量只能与字符串标量一起指定；指定 ("mpg", "i.rep78") 将不起作用。

- 3. selectvar 可以指定为实数或字符串。对于 selectvar != 0 的观测值将被选中。如果 selectvar 是实数，则将其解释为变量编号。如果是字符串，selectvar 应包含 Stata 变量的名称。

将 selectvar 指定为 "" 或缺失值 (.) 与不指定 selectvar 的结果相同；不会排除任何观测值。

将 selectvar 指定为 0 表示要排除 j 指定的变量具有缺失值的观测值。

### 描述

_st_data(i, j) 返回第 j 个 Stata 变量的第 i 个观测值的数值。观测值编号为 1 到 st_nobs()。变量编号为 1 到 st_nvar()。

st_data(i, j) 与 _st_data(i, j) 类似，但不同之处在于

- 1. i 可以指定为向量或矩阵，以同时获取多个观测值，
- 2. j 可以使用名称或索引指定（索引速度更快），并且
- 3. j 可以指定以同时获取多个变量。

其净效果是 st_data() 可以返回标量（一个观测值中一个变量的值）、行向量（一个观测值中多个变量的值）、列向量（多个观测值中一个变量的值）或矩阵（多个观测值中多个变量的值）。

st_data(i, j, selectvar) 的工作方式与 st_data(i, j) 类似，只不过只返回 selectvar != 0 的观测值。

st_sdata() 和 _st_sdata() 是 _st_data() 和 st_data() 的字符串变体。_st_data() 和 st_data() 用于数值变量；与字符串变量一起使用时，它们返回缺失值 (.)。_st_sdata() 和 st_sdata() 用于字符串变量；与数值变量一起使用时，它们返回空字符串 ("")。

### 注释

- 注释按以下标题呈现：

  - _st_data() 和 st_data() 的描述
  - st_sdata() 和 _st_sdata() 的描述
  - 使用 st_data() 和 st_sdata() 的观测值下标详情

### _st_data() 和 _st_sdata() 的描述

_st_data() 在一个观测值中返回一个变量的值。您通过编号引用变量和观测值。Stata 数据集中的第一个变量是 1；第一个观测值是 1。

| 命令 | 描述 |
|---|---|
| . _st_data(1, 1) | 第 1 个观测值，第 1 个变量的值 |
| . _st_data(1, 2) | 第 1 个观测值，第 2 个变量的值 |
| . _st_data(2, 1) | 第 2 个观测值，第 1 个变量的值 |

_st_sdata() 的工作方式与 _st_data() 相同，_st_data() 用于数值变量，而 _st_sdata() 用于字符串变量。

_st_data() 和 _st_sdata() 是获取一个观测值中变量值的最快方式。

### st_data() 和 st_sdata() 的描述

st_data() 可以像 _st_data() 一样使用，并以这种方式使用时，它会产生相同的结果。但是，变量可以通过名称或编号引用：

| 命令 | 描述 |
|---|---|
| st_data(1, 1) | 第 1 个观测值，第 1 个变量的值 |
| st_data(1, 2) | 第 1 个观测值，第 2 个变量的值 |
| st_data(2, 1) | 第 2 个观测值，第 1 个变量的值 |
| st_data(1, "mpg") | 第 1 个观测值，变量 mpg 的值 |
| st_data(2, "mpg") | 第 2 个观测值，变量 mpg 的值 |

此外，您可以指定多个变量：

| 命令 | 描述 |
|---|---|
| st_data(2, (1,2,3)) | 第 2 个观测值，变量 1、2 和 3 的值 |
| st_data(2, "mpg","weight","displ") | 第 2 个观测值，变量 mpg、weight 和 displ 的值 |
| st_data(2, "mpg weight displ") | (与上述相同) |

以这种方式使用时，st_data() 返回一个行向量。

同样，您可以获取多个观测值：

| 命令 | 描述 |
|---|---|
| st_data((1\\2\\3), 10) | 变量 10 的观测值 1、2 和 3 的值 |
| st_data((1,5), 10) | 变量 10 的观测值 1 到 5 的值 |
| st_data((1,5)\\(7,9), 10) | 变量 10 的观测值 1 到 5 和 7 到 9 的值 |

_st_sdata() 的工作方式与 st_data() 相同。

### 使用 st_data() 和 st_sdata() 的观测值下标详情

- 1. i 可以指定为标量：返回指定的单个观测值。i 必须介于 1 和 st_nobs() 之间；参见 [M-5] st_nvar()。

- 2. i 可以指定为包含缺失值的标量：返回所有观测值。

- 3. i 可以指定为列向量：返回指定的观测值。i 的每个元素必须介于 1 和 st_nobs() 之间，也可以是缺失值。缺失值被解释为 st_nobs()。

- 4. i 可以指定为 1 × 2 行向量：返回指定范围的观测值：(c1, c2) 返回 c2 - c1 + 1 个观测值 c1 到 c2。
  c2 - c1 + 1 必须计算为大于或等于 0 的数。一般来说，c1 和 c2 必须介于 1 和 st_nobs() 之间，但如果 c2 - c1 + 1 = 0，则 c1 可以介于 1 和 st_nobs() + 1 之间，c2 可以介于 0 和 st_nobs() 之间。无论如何，c1 == . 或 c2 == . 被解释为 st_nobs()。

- 5. i 可以指定为 k × 2 矩阵：((1, 5) \\ (7, 7) \\ (20, 30)) 指定观测值 1 到 5、7 和 20 到 30。

### 兼容性

```
_st_data(i, j), _st_sdata(i, j):
        i:  1 x 1
        j:  1 x 1
    result:  1 x 1

st_data(i, j), st_sdata(i, j):
        i:  n x 1       or  n2 x 2
        j:  1 x k       or  1 x 1 containing k elements when expanded
    result:  n x k

st_data(i, j, selectvar), st_sdata(i, j, selectvar):
        i:  n x 1       or  n2 x 2
        j:  1 x k       or  1 x 1 containing k elements when expanded
    selectvar:  1 x 1
    result:  (n - e) x k,  where e is number of observations excluded by selectvar
```

### 诊断

_st_data(i, j) 如果 i 或 j 超出范围，则返回缺失值 (.)；它不会因错误而中止。

_st_sdata(i, j) 如果 i 或 j 超出范围，则返回 ""；它不会因错误而中止。

st_data(i, j) 和 st_sdata(i, j) 如果 i 或 j 的任何元素超出范围，则因错误而中止。j 可以指定为变量名称或变量索引。如果指定名称，允许使用缩写。如果您不希望这样，并且未指定因变量或时间序列算子变量，请使用 st_varindex()（参见 [M-5] st_varindex()）将变量名称转换为变量索引。

