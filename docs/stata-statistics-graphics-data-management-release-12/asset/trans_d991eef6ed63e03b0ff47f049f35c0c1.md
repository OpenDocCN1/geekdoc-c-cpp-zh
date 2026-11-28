
"hidden", "historical", 和字符串标量发行版本号，例如 "10"、"10.1"，或任何匹配 "#[#].[#][#]" 的字符串发行版本号。有关 hidden 和 historical 保存结果的说明，请参见 [P] return。

- st_matrix.hcat(name) 返回与 Stata e() 或 r() 矩阵关联的 hcat。
- st_matrixrowstripe() 和 st_matrixcolstripe() 允许查询和重置现有或先前创建的 Stata 矩阵的行和列条带。

## Description

st_matrix(name) 返回 Stata 矩阵 name 的内容，如果矩阵不存在，则返回 J(0,0,.)。

st_matrixrowstripe(name) 返回与矩阵 name 关联的行条带，如果矩阵不存在，则返回 J(0,2,"")。

st_matrixcolstripe(name) 返回与矩阵 name 关联的列条带，如果矩阵不存在，则返回 J(0,2,"")。

st_matrix(name, X) 将 Stata 矩阵 name 的内容设置或重置为 X。如果矩阵之前不存在，则创建一个新矩阵。如果矩阵已存在，则新内容替换旧内容。无论哪种情况，行和列条带也将重置为包含 "r1"、"r2"、... 和 "c1"、"c2"、...。

st_matrix(name, X) 当 X 为 0 x 0 时删除 Stata 矩阵 name：st_matrix(name, J(0,0,.)) 删除 Stata 矩阵 name，如果 name 不存在则不执行任何操作。

st_matrixrowstripe(name, s) 和 st_matrixcolstripe(name, s) 将内容更改为与已存在的 Stata 矩阵 name 关联的行和列条带。在任一情况下，s 必须是 n x 2，其中 n = 基础矩阵的行数（列数）。

st_matrixrowstripe(name, s) 和 st_matrixcolstripe(name, s) 当 s 为 0 x 2（即 J(0,2,"")）时，将行和列条带重置为 "r1"、"r2"、... 和 "c1"、"c2"、...。

st_replacematrix(name, X) 将 Stata 矩阵 name 的内容重置为 X。现有的 Stata 矩阵必须具有与 X 相同的行数和列数。行条带和列条带保持不变。

st_matrix(name, X, hcat) 和 st_matrix.hcat(name) 用于设置和查询与 Stata e() 或 r() 矩阵对应的 hcat。它们也很少使用。有关更多信息，请参见 [R] saved results 和 [P] return。

## Remarks

Remarks 以下标题呈现：

- 处理 Stata 的行和列条带
- Stata 的 matsize 无关紧要

另请参见 [M-5] st_global() 和 [M-5] st_rclear()。

## Processing Stata's row and column stripes

行条带和列条带以相同的方式呈现：s 的每一行表示与基础矩阵的行或列关联的 eq:op. 名称。第一列记录 eq.，第二列记录 op. 名称。例如，给定以下 Stata 矩阵

```
             eq2:       eq2:
             L.         L.
             turn       turn
    mpg      1          2          3          4
    L.mpg    5          6          7          8
    eq2:L.mpg 9         10         11         12
    eq2:L.L.mpg 13      14         15         16
```

st_matrixrowstripe(name) 返回 4 x 2 字符串矩阵

```
"       "mpg"
"       "L.mpg"
"eq2"   "mpg"
"eq2"   "L.mpg"
```

和 st_matrixcolstripe(name) 返回

```
"       "turn"
"       "L.turn"
"eq2"   "turn"
"eq2"   "L.turn"
```

## Stata's matsize is irrelevant

Stata 中的矩阵受 matsize（参见 [R] matsize）限制，该数值在 10 到 11,000 之间。Mata 矩阵没有此类限制。

在获取矩阵时，matsize 限制不起作用。

在放置矩阵时，matsize 限制被忽略；这意味着，要在 Stata 中使用该矩阵，用户可能需要重置 matsize，或者，如果矩阵太大，用户可能根本无法使用该矩阵。

## Conformability

| 参数 | 大小 |
|-----------|------|
| name | 1 x 1 |
| result | m x n (0 x 0 if not found) |

| 参数 | 大小 |
|-----------|------|
| name | 1 x 1 |
| result | m x 2 (0 x 2 if not found) |

| 参数 | 大小 |
|-----------|------|
| name | 1 x 1 |
| result | n x 2 (0 x 2 if not found) |

## Diagnostics

st_matrix(name)、st_matrixrowstripe(name) 和 st_matrixcolstripe(name) 如果 name 格式不正确，则会中止并报错。另外。

- st_matrix(name) 如果 Stata 矩阵 name 不存在，则返回 J(0,0,.)。
- st_matrixrowstripe(name) 和 st_matrixcolstripe(name) 如果 Stata 矩阵 name 不存在，则返回 J(0,2,"")。矩阵 name 可能存在但没有行和列条带的可能性不存在。

st_matrix(name, X)、st_matrixrowstripe(name, s) 和 st_matrixcolstripe(name, s) 如果 name 格式不正确，则会中止并报错。另外。

- st_matrixrowstripe(name, s) 如果 rows(s) 不等于 Stata 矩阵 name 的行数且 rows(s) != 0，或 cols(s) != 2，则会中止并报错。
- st_matrixcolstripe(name, s) 如果 cols(s) 不等于 Stata 矩阵 name 的列数且 cols(s) != 0，或 cols(s) != 2，则会中止并报错。

st_replacematrix(name, X) 如果 Stata 矩阵 name 的行数和列数与 X 不相同，则会中止并报错。st_replacematrix() 如果 Stata 矩阵 name 不存在且 X != J(0,0,.)，也会中止并报错。如果矩阵不存在且 X = J(0,0,.)，st_replacematrix() 不执行任何操作。st_replacematrix() 如果 name 格式不正确，则会中止并报错。

st_matrix(name, X, hcat) 如果 hcat 不是允许的值，则会中止并报错。
st_matrix.hcat(name) 当 name 不是 Stata e() 或 r() 矩阵时返回 "visible"，当 name 是不存在的 e() 或 r() 值时返回 ""。

## Also see

- [M-5] st_rclass() — 清除 r(), e(), 或 s()
- [M-4] stata — Stata 接口函数

## [M-5] st.numscalar() — 从 Stata 标量获取值并向其中放入值

## Syntax

```
real  st_numscalar(string scalar name)
void  st_numscalar(string scalar name, real value)
void  st_numscalar(string scalar name, real value, string scalar hcat)
string  st_numscalar_hcat(string scalar name)
string  st_strscalar(string scalar name)
void  st_strscalar(string scalar name, string value)
```

where

- 所有函数允许 name 为
  - 全局标量，例如 "myname"，
  - r() 标量，例如 "r(mean)"，
  - e() 标量，例如 "e(N)"，或
  - c() 标量，例如 "c(namen)"。
- st_numscalar(name) 和 st_strscalar(name) 返回指定 Stata 标量的值。如果指定的 Stata 标量存在，则返回 1 × 1 结果，否则返回 0 × 0 结果。
- st_numscalar(name, value) 和 st_strscalar(name, value) 设置或重置指定 Stata 标量的内容。
- st_numscalar(name, value) 和 st_strscalar(name, value) 如果 value == J(0,0,.)（即 value 为 0 × 0），则删除指定的 Stata 标量。
- st_numscalar(name, value, hcat) 设置或重置指定的 Stata 标量，并在 name 为 e() 或 r() 值时设置或重置 hidden 或 historical 状态。允许的 hcat 值为 "visible"、"hidden"、"historical"，以及字符串标量发行版本号，例如 "10.1"。字符串标量发行版本号，例如 "#[#].[#]...[#]"，如 "10"、"10.1"，或任何匹配 "#[#].[#]...[#]" 的字符串发行版本号。有关 hidden 和 historical 保存结果的说明，请参见 [P] return。

当 st_numscalar(name, value) 用于设置 e() 或 r() 值时，其 hcat 设置为 "visible"。

st_strscalar() 没有三参数形式，因为不存在 r() 或 e() 字符串标量值。

## Description

st_numscalar(name) 返回指定 Stata 数值标量的值，如果标量不存在，则返回 J(0,0,.)。

st_numscalar(name, value) 设置或重置指定数值标量的值，假设 value != J(0,0,.)。st_numscalar(name, value) 如果 value == J(0,0,.)，则删除指定的标量。st_numscalar("x", J(0,0,.)) 擦除标量 x，如果标量 x 不存在，则不执行任何操作。

st_strscalar(name) 返回指定 Stata 字符串标量的值，如果标量不存在，则返回 J(0,0,"")。

st_strscalar(name, value) 设置或重置指定标量的值，假设 value != J(0,0,"")。st_strscalar(name, value) 如果 value == J(0,0,"")，则删除指定的标量。st_strscalar("x", J(0,0,"")) 擦除标量 x，如果标量 x 不存在，则不执行任何操作。

关于删除标量，无论你编写 st_numscalar(name, J(0,0,.)) 还是 st_strscalar(name, J(0,0,"")) 都无关紧要；两者产生相同的结果。

st_numscalar(name, value, hcat) 和 st_numscalar_hcat(name) 用于设置和查询与 e() 或 r() 值对应的 hcat。它们也很少使用。有关更多信息，请参见 [R] saved results 和 [P] return。

## Remarks

另请参见 [M-5] st_global() 和 [M-5] st_clear()。

## Conformability

| 参数 | 大小 |
|-----------|------|
| name | 1 x 1 |
| result | 1 x 1 or 0 x 0 |

| 参数 | 大小 |
|-----------|------|
| name | 1 x 1 |
| value | 1 x 1 or 0 x 0 |
| result | void |

| 参数 | 大小 |
|-----------|------|
| name | 1 x 1 |
| value | 1 x 1 |
| hcat | 1 x 1 |
| result | void |

| 参数 | 大小 |
|-----------|------|
| name | 1 x 1 |
| result | 1 x 1 |

## Diagnostics

如果 name 格式不正确，所有函数都会中止并报错。
