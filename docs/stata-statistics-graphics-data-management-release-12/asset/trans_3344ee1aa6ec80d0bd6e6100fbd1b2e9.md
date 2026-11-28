

## [M-5] display() — 显示解释 SMCL 的文本

### Syntax
```
void display(string colvector s)
void display(string colvector s, real scalar asis)
```

### Description
display(s) 显示 s 中包含的字符串或字符串。

display(s, asis) 作用相同，但允许你控制 SMCL 代码的处理方式。display(s, 0) 等效于 display(s)；任何 SMCL 代码都会被遵循。

当 asis ≠ 0 时，display(s, asis) 将按原样显示 s 的内容。例如，当 asis ≠ 0 时，“{it}”只是字符 {、i、t 和 } 的字符串，这些字符会被显示；{it} 不会被赋予进入斜体模式的 SMCL 解释。

### Remarks
当 s 为标量时，编写 display(s) 与编写 s 的区别在于：

- 1. display(s) 不会缩进 s；单独写 s 会使 s 缩进两个空格。
- 2. display(s) 会遵循 s 中包含的任何 SMCL 代码；单独写 s 等效于 display(s, 1)。例如：s = "this is an {it:example}" : display(s) this is an example : s this is an {it:example}
- 3. 当 s 为向量时，display(s) 仅显示各行，而单独写 s 会添加带行号和列号的行：

```
: s = ("this is line 1" \\ "this is line 2")
: display(s)
this is line 1
this is line 2
:
| 1 |
|-----+-----|
1 | this is line 1 |
2 | this is line 2 |
|-----+-----|
```

`display()` 的另一种替代方案是 `printf()`：参见 [M-5] `printf()`。当 `s` 为标量时，`display()` 和 `printf()` 作用相同：

```
: display("this is an {it:example}")
this is an example
: printf("%s", "this is an {it:example}")
this is an example
```

不过，`printf()` 不允许 `s` 为非标量；它具有其他功能。

### Conformability
| | |
|---|---|
| display(s, asis): | |
| s: | k × 1 |
| asis: | 1 × 1（可选） |
| result: | 无 |

### Diagnostics
无。

### Also see
- [M-5] displayas() — 设置显示级别
- [M-5] displayflush() — 刷新终端输出缓冲区
- [M-5] printf() — 格式化输出
- [M-4] io — I/O 函数

## [M-5] displayas() — 设置显示级别

### Syntax
```
void displayas(string scalar level)
```

其中 level 可以是

| level | 最小缩写 |
|---|---|
| "result" | "res" |
| "text" | "txt" |
| "error" | "err" |
| "input" | "inp" |

### Description
displayas(level) 设置后续输出是否以及如何显示。

### Remarks
如果从未调用此函数，则输出级别为 result。假设 Mata 的调用方式使得除错误消息外的所有输出都被抑制（例如，在 mata 命令前或在调用你的 Mata 函数的 ado-file 前编写了 quietly）。如果输出被抑制，则 Mata 输出被抑制，包括你的程序创建的任何输出。假设你在程序中到达一个希望输出错误消息的点。你编写了

```
printf("err:you made a mistake\n")
```

尽管你编写了 SMCL 指令 (err:)，错误消息仍然会被抑制。SMCL 决定如何呈现内容，而不决定是否呈现。你需要编写的是

```
displayas("err")
printf("err:you made a mistake\n")
```

实际上，你可以编写

```
displayas("err")
printf("you made a mistake\n")
```

因为除了设置输出级别（告诉 Stata 后续所有输出均为指定级别）外，它还将当前 SMCL 呈现设置为适合该类输出的内容。因此，如果你编写了

```
displayas("err")
printf("res:you made a mistake\n")
```

文本 "you made a mistake" 将以结果的样式显示，尽管有任何 quietly 试图抑制输出。编写上述代码被视为不良风格。

### Conformability
| | |
|---|---|
| displayas(level): | |
| level: | 1 × 1 |
| result: | 无 |

### Diagnostics
如果 level 包含不适当的字符串，displayas(level) 会中止并报错。

### Also see
- [M-5] printf() — 格式化输出
- [M-5] display() — 显示解释 SMCL 的文本
- [M-4] io — I/O 函数

## [M-5] displayflush() — 刷新终端输出缓冲区

### Syntax
```
void displayflush()
```

### Description
为获得更好的性能，Stata 会缓冲终端输出，因此在程序中，执行 display() 或 printf() 命令时输出可能不会立即显示。输出可能被保留在缓冲区中并稍后显示。

displayflush() 强制 Stata 在终端显示所有待处理的输出。displayflush() 很少使用。

### Remarks
有关 displayflush() 用法的示例，请参见 [M-5] printf()。

使用 displayflush() 会减慢执行速度。仅在需要立即在终端显示输出时才使用 displayflush()，例如在提供指示程序正在执行的操作的消息时。

### Diagnostics
无。

### Also see
- [M-5] printf() — 格式化输出
- [M-5] display() — 显示解释 SMCL 的文本
- [M-4] io — I/O 函数

## [M-5] Dmatrix() — 复制矩阵

### Syntax
```
real matrix Dmatrix(real scalar n)
```

### Description
Dmatrix(n) 返回 n^2 × n(n+1)/2 的复制矩阵 D，满足 D*vech(X) = vec(X)，其中 X 是任意 n × n 对称矩阵。

### Remarks
复制矩阵常用于计算对称矩阵函数的导数。Lütkepohl (1996) 第 9.5 节列出了复制矩阵的许多有用属性。

### Conformability
| | |
|---|---|
| Dmatrix(n): | |
| n: | 1 × 1 |
| result: | n^2 × n(n+1)/2 |

### Diagnostics
如果 n 小于 0 或缺失，Dmatrix(n) 会中止并报错。n 被解释为 trunc(n)。

### Reference
Lütkepohl, H. 1996. Handbook of Matrices. New York: Wiley.

### Also see
- [M-5] Kmatrix() — 交换矩阵
- [M-5] Lmatrix() — 消元矩阵
- [M-5] vec() — 堆叠矩阵列
- [M-4] standard — 创建标准矩阵的函数

## [M-5] dsign() — 类 FORTRAN 的 DSIGN() 函数

### Syntax
```
real scalar dsign(real scalar a, real scalar b)
```

### Description
dsign(a, b) 返回带有 b 符号的 a，定义为：如果 b >= 0 则为 |a|，否则为 -|a|。

在翻译 FORTRAN 程序时，此函数很有用。

内联构造

```
(b >= 0 ? abs(a) : -abs(a))
```

更清晰。此外，要仔细区分 dsign() 返回的内容（与上述构造等效）和 signum(b)*abs(a)，后者几乎等效，但在 b 为 0 时返回 0 而不是 abs(a)。（提示：dsign() 不是我们喜欢的函数之一。）

### Conformability
| | |
|---|---|
| dsign(a, b): | |
| a: | 1 × 1 |
| b: | 1 × 1 |
| result: | 1 × 1 |

### Diagnostics
- dsign(., b) 对所有 b 返回 .。
- dsign(a, .) 对所有 a 返回 abs(a)。

### Also see
- [M-5] sign() — 符号和复数二次函数
- [M-4] scalar — 标量数学函数

## [M-5] e() — 单位向量

### Syntax
real rowvector e(real scalar i, real scalar n)

### Description
e(i, n) 返回一个 1 × n 单位向量，即所有元素等于零，除了第 i 个元素设置为一的向量。

### Conformability
| | |
|---|---|
| e(i, n): | |
| i: | 1 × 1 |
| n: | 1 × 1 |
| result: | 1 × n |

### Diagnostics
如果 n < 1 或 i < 1 或 i > n，e(i, n) 会中止并报错。参数 i 和 n 被解释为 trunc(i) 和 trunc(n)。

### Also see
[M-4] standard — 创建标准矩阵的函数

## [M-5] editmissing() — 编辑缺失值的矩阵

### Syntax
numeric matrix  editmissing(numeric matrix A, numeric scalar v)
void       _editmissing(numeric matrix a, numeric scalar v)

### Description
editmissing(A, v) 返回将 A 中任何缺失值更改为 v 后的 A。
_editmissing(A, v) 将 A 中所有缺失值替换为 v。

### Remarks
editmissing() 和 _editmissing() 速度非常快。
如果要将非缺失值更改为其他值（包括缺失值），请参见 [M-5] editvalue()。

### Conformability
| | |
|---|---|
| editmissing(A, v): | |
| A: | r × c |
| v: | 1 × 1 |
| result: | r × c |
| _editmissing(A, v): | |
| 输入： | |
| A: | r × c |
| v: | 1 × 1 |
| 输出： | |
| A: | r × c |

### Diagnostics
editmissing(A, v) 和 _editmissing(A, v) 将所有缺失元素更改为 v，包括不仅 . 而且 .a、.b、...、.z。

### Also see
[M-5] editvalue() — 编辑（更改）矩阵中的值
[M-4] manipulation — 矩阵操作

