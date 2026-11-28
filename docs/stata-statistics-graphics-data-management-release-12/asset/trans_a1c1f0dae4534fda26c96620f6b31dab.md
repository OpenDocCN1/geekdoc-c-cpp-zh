

迭代输出的目的之一是让用户知道代码确实在运行，但按照上面的代码编写方式，用户可能不会在迭代消息发生时看到它们。相反，一段时间内什么都不会出现，然后，出乎意料地，许多迭代消息会在 Stata 缓冲区已满、决定将等待输出发送到终端时出现。

To force output to be displayed, use [M-5] displayflush():

```
for (n=1; !converged(b, b0); n++) {
    printf("Iteration %4.2f: diff = %12.0g\\n", n, b-b0)
    displayflush()
    b0 = b
    ... new calculation of b ...
}
```

只有在像上面这样的情况下才需要使用 displayflush()。在其他情况下，最好让 Stata 决定何时刷新输出缓冲区。（Ado 文件程序员：您从来不必担心这个问题，因为在 ado 级别，所有输出在创建时都会被刷新。然而，Mata 设计为快速，因此 printf() 直到高效时才会强制刷新输出。）

## sprintf()

sprintf() 与 printf() 的区别在于，printf() 将生成的字符串发送到终端，而 sprintf() 返回它。由于 Mata 显示未赋值给变量的表达式的结果，单独使用 sprintf() 也会显示输出：

```
: sprintf("the result is %4.2f\\n", result)
the result is 5.2130a
```

结果与 printf() 生成的结果略有不同，因为输出未赋值表达式例程会将结果缩进 2 个空格并显示字符串中的所有字符（末尾的 0a 是 \\n 换行符）。另外，输出未赋值表达式例程不遵循 SMCL，而是选择显示代码：

```
: sprintf("%txt\\tthe result is {res}%4.2f", result)
{txt}the result is {res}5.213
```

sprintf() 的目的是创建字符串，这些字符串随后将与 printf()、[M-5] display()、fput()（参见 [M-5] fopen()）或其他某些函数一起使用。

假设我们正在创建一个动态格式化的表格。表格中的一列包含整数，我们想要创建一个宽度正好合适的 %fmt。也就是说，如果表格中要出现的整数是 2、9 和 20，我们想要为该列创建一个 %2.0f 格式。我们假设下面的整数在列向量 dof 中：

```
max = 0
for (i=1; i<=rows(dof); i++) {
    len = strlen(sprintf("%4.2f", dof[i]))
    if (len>max) max = len
}
fmt = sprintf("%%%d.0f", max)
```

在上面的代码中，我们两次使用了 sprintf()。我们首先使用 sprintf() 生成整数 dof[1] 的字符串表示，并使用了 %2f 格式，使长度正好是必要的长度，不多不少。我们在 max 中得到了最大长度。如果 dof 包含 2、9 和 20，到循环结束时，max 将包含 2。最后，我们使用 sprintf() 创建了我们想要的 %#.0f 格式：%2.0f。

最终 sprintf() 中的格式字符串 %2#f.0f 有点难以阅读。前两个百分号相当于一个真正的百分号，因此在输出中我们现在有 %，剩下 %f.0f。%f 是一个格式——它是我们用来格式 max 的方式——因此在输出中我们现在有 %2，剩下 .0f。.0f 只是一个字符串，因此最终输出是 %2.0f。

### 符合性

**printf(fmt, r1, r2, ..., rN)**

| 参数 | 维度 |
|------|------|
| fmt | 1 × 1 |
| r1 | 1 × 1 |
| r2 | 1 × 1 |
| ... | ... |
| rN | 1 × 1 |
| 结果 | void |

**sprintf(fmt, r1, r2, ..., rN)**

| 参数 | 维度 |
|------|------|
| fmt | 1 × 1 |
| r1 | 1 × 1 |
| r2 | 1 × 1 |
| ... | ... |
| rN | 1 × 1 |
| 结果 | 1 × 1 |

### 诊断

如果 %fmt 指定错误，或者数值型 %fmt 对应字符串结果或字符串型 %fmt 对应数值结果，或者 fmt 中的 %fmt 数量与指定的结果数量相比太少或太多，printf() 和 sprintf() 将中止并报错。

### 另请参见

- [M-5] displayas() — 设置显示级别
- [M-5] displayflush() — 刷新终端输出缓冲区
- [M-4] io — I/O 函数

## [M-5] qrd() — QR 分解

### 语法

```
void     qrd(numeric matrix A, Q, R)
void     hqrd(numeric matrix A, H, tau, R1)
void     _hqrd(numeric matrix A, tau, R1)
numeric matrix hqrdmultq(numeric matrix H, rowvector tau, numeric matrix X, real scalar transpose)
numeric matrix hqrdmultq1t(numeric matrix H, rowvector tau, numeric matrix X)
numeric matrix hqrdq(numeric matrix H, numeric matrix tau)
numeric matrix hqrdq1(numeric matrix H, numeric matrix tau)
numeric matrix hqrdr(numeric matrix H)
numeric matrix hqrdr1(numeric matrix H)
void     qrdp(numeric matrix A, Q, R, real rowvector p)
void     hqrdp(numeric matrix A, H, tau, R1, real rowvector p)
void     _hqrdp(numeric matrix A, tau, R1, real rowvector p)
void     _hqrdp_la(numeric matrix A, tau, real rowvector p)
```

### 描述

qrd(A, Q, R) 计算 A 的 QR 分解：m × n，m ≥ n，结果返回在 Q 和 R 中。

hqrd(A, H, tau, R1) 计算 A 的 QR 分解：m × n，m ≥ n，但不返回 Q 和 R，而是将 Householder 向量返回在 H 中，将缩放因子 tau（可从中形成 Q）返回，并将上三角矩阵返回在 R1 中；R1 是 R 的一个子矩阵；其定义见下面的“备注”。这样做节省了计算和内存，其他例程允许您操作这些矩阵：

- hqrdmultq(H, tau, X, transpose) 基于 H 和 tau 隐含的 Q 返回 QX 或 Q′X。如果 transpose = 0，则返回 QX，否则返回 Q′X。
- hqrdmultq1t(H, tau, X) 基于 H 和 tau 隐含的 Q1 返回 Q′X。
- hqrdq(H, tau) 返回 H 和 tau 隐含的 Q 矩阵。此函数很少使用。
- hqrdq1(H, tau) 返回 H 和 tau 隐含的 Q1 矩阵。此函数很少使用。
- hqrdr(H) 返回完整的 R 矩阵。此函数很少使用。（您可能会惊讶于 hqrdr() 是 H 的函数而不是 R1，R1 也碰巧存储在 H 中，那里还有其他有用信息。）
- hqrdr1(R) 返回 R1 矩阵。此函数很少使用。

_hqrd(A, tau, R1) 与 hqrd(A, H, tau, R1) 做同样的事情，只是它将 H 覆盖到 A 中，从而节省更多内存。

qrdp(A, Q, R, p) 与 qrd(A, Q, R) 类似：它在 Q 和 R 中返回 A 的 QR 分解。区别在于此例程允许主元化。新参数 p 指定某列是否可用于主元化，在输出时，p 会被覆盖为一个记录实际执行的主元化的置换向量。在输入时，p 可以指定为 .（缺失值）——表示所有列均可用于主元化——或者 p 可以指定为一个包含 0 和 1 的 n × 1 列向量，其中 1 表示该列固定，因此不可主元化。

hqrdp(A, H, tau, R1, p) 是 hqrd(A, H, tau, R1) 的推广，正如 qrdp() 是 qrd() 的推广。

_hqrdp(A, tau, R1, p) 与 hqrdp(A, H, tau, R1, p) 做同样的事情，只是 _hqrdp() 将 H 覆盖到 A 中。

_hqrdp_la() 是执行 QR 计算的 [M-1] LAPACK 例程的接口；上述所有例程都使用它。不建议直接使用 _hqrdp_la()。

### 备注

备注按以下标题呈现：

- QR 分解
- 避免计算 Q
- 主元化
- 删除列的最小二乘解

#### QR 分解

方阵或非方阵矩阵 A 的分解可以写成

A = QR

其中 Q 是正交矩阵（Q'Q = I），R 是上三角矩阵。qrd(A, Q, R) 将进行此计算：

```
: A =

   1   2
1   7   4
2   9   6
3   9   5
4   7   2
5   3   1

: Q = R = -

: qrd(A, Q, R, B)

: Ahat = Q*R

: mreldif(Ahat, A)

3.55271e-16
```

#### 避免计算 Q

事实上，您可能不想使用 qrd()。计算形成 Q 所需的必要成分并不太困难，但从这些必要成分形成 Q 却极其棘手。通常所需的必要成分就是您需要的全部，即 Householder 向量及其缩放因子，称为 H 和 tau。例如，可以写出一个数学函数 f(H, tau, X)，它会为某个矩阵 X 计算 QX 或 Q'X。

另外，QR 分解通常在形状非常不方阵的矩阵 A 上进行：m × n，m >> n。我们可以写出

```
A_{m \times n} = \left[ \begin{array}{cc} Q_1 & Q_2 \\ m \times n & m \times m-n 
\end{array} \right] \left[ \begin{array}{c} R_1 \\ R_2 
\end{array} \right]_{m \times n \quad n \times n} = Q_1 R_1 + Q_2 R_2
```

R2 为零，因此

```
A_{m \times n} = \left[ \begin{array}{cc} Q_1 & Q_2 \\ m \times n & m \times m-n 
\end{array} \right] \left[ \begin{array}{c} R_1 \\ 0 
\end{array} \right]_{n \times n \quad m-n \times n} = Q_1 R_1_{m \times n}
```

因此，只需知道 Q1 和 R1 即可。与其将 QR 分解定义为

```
A = QR, Q : m x m, R : m x n (1)
```

不如将其定义为

```
A = Q1*R1 Q1 : m x n R1 : n x n (1')
```

为了体会节省的空间，考虑 m = 4,000 且 n = 3 的合理情况：

```
A = QR, Q : 4,000 x 4,000, R : 4,000 x 3
```

与

```
A = Q1*R1 Q1 : 4,000 x 3 R1 : 3 x 3
```

内存消耗从 125,094 千字节减少到 94 千字节，节省了 99.92%！

综合上述论点，我们无需保存 Q，因为 Q1 就足够了；我们无需计算 Q1，因为 H 和 tau 就足够了；我们无需存储 R，因为 R1 就足够了。

这就是 hqrd(A, H, tau, R1) 所做的。使用 hqrd() 后，如果您需要将完整的 Q 与某个矩阵 X 相乘，可以使用 hqrdmultq()。使用 hqrd() 后，如果您需要完整的 Q，可以使用 hqrdq() 获得它，但到那时您将进行试图避免的极其棘手的计算，因此您一开始就可以直接使用 qrd()。如果您想要 Q1，可以使用 hqrdq1()。最后，使用 hqrd() 后，如果您需要 R 或 R1，可以使用 hqrdr() 和 hqrdr1()。

