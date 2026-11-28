

## 错误代码

如果使用带下划线的 I/O 函数，如果发生错误，它们将返回负代码。这些代码如下：

| Negative code | Meaning |
|---|---|
| 0 | 一切正常 |
| -1 | 文件结束 |
| -2 | 连接超时 |
| -601 | 文件未找到 |
| -602 | 文件已存在 |
| -603 | 无法打开文件 |
| -608 | 文件为只读 |
| -610 | 文件格式错误 |
| -612 | 意外的文件结束 |
| -630 | 此版本的 Stata 不支持 Web 文件 |
| -631 | 主机未找到 |
| -632 | 在此上下文中不允许 Web 文件 |
| -633 | 在此上下文中不允许 Web 文件 |
| -660 | 代理主机未找到 |
| -661 | 主机或文件未找到 |
| -662 | 代理服务器拒绝发送请求 |
| -663 | 到代理的远程连接失败 |
| -665 | 无法将套接字设置为非阻塞 |
| -669 | 无效 URL |
| -670 | 无效网络端口号 |
| -671 | 未知网络协议 |
| -672 | 服务器拒绝发送文件 |
| -673 | 服务器需要授权 |
| -674 | 来自服务器的意外响应 |
| -675 | 服务器报告服务器错误 |
| -676 | 服务器拒绝发送请求 |
| -677 | 远程连接失败 |
| -678 | 无法打开本地网络套接字 |
| -679 | 意外 Web 错误 |
| -691 | I/O 错误 |
| -699 | 磁盘空间不足 |
| -3601 | 无效文件句柄 |
| -3602 | 无效文件名 |
| -3603 | 无效文件模式 |
| -3611 | 打开的文件过多 |
| -3621 | 尝试写入只读文件 |
| -3622 | 尝试读取只写文件 |
| -3623 | 尝试定位仅追加文件 |
| -3698 | 文件定位错误 |

-600 到 -699 范围内还可能出现其他代码。此范围内的代码对应相应 Stata 返回代码的负值；请参阅 [P] 错误。

如果发生错误，返回实标量的带下划线函数将返回上述代码之一。

如果带下划线函数不返回实标量，则可使用 fstatus() 获取结果状态。例如，读取字符串的函数在文件结束时返回字符串标量或 J(0,0,"")。带下划线的变体也如此，并且在出错时也会返回 J(0,0,"")，这意味着错误看起来像文件结束。您可以使用以下函数确定错误代码：

```
fstatus(fh)
```

fstatus() 返回 0（无先前错误）或上述负代码之一。

可在任何带下划线的 I/O 命令后使用 fstatus() 来获取当前错误状态。

fstatus() 也可在非带下划线的 I/O 命令后使用：此时 fstatus() 将返回 -1 或 0，因为所有其他问题都会导致执行停止。

## 符合性

```
fopen(fh, mode, public), _fopen(fh, mode, public):
  fh:  1 × 1
  mode:  1 × 1
  public:  1 × 1 (optional)
  result:  1 × 1
```

```
fclose(fh):
  fh:  1 × 1
  result: void
```

```
_fclose(fh):
  fh:  1 × 1
  result:  1 × 1
```

```
fget(fh), _fget(fh), fgetn(fh), _fgetn1(fh):
  fh:  1 × 1
  result:  1 × 1 or 0 × 0 if end of file
```

```
fread(fh, len), _fread(fh, len):
  fh:  1 × 1
  len:  1 × 1
  result:  1 × 1 or 0 × 0 if end of file
```

```
fput(fh, s), fwrite(fh, s):
  fh:  1 × 1
  s:  1 × 1
  result: void
```

```
_fput(fh, s), _fwrite(fh, s):
  fh:  1 × 1
  s:  1 × 1
  result:  1 × 1
```

```
fgetmatrix(fh), _fgetmatrix(fh):
  fh:  1 × 1
  result:  r × c or 0 × 0 if end of file
```

```
fputmatrix(fh, X):
    fh:     1 × 1
    X:      r × c
    result: void
```

```
_fputmatrix(fh, X):
    fh:     1 × 1
    X:      r × c
    result: 1 × 1
```

```
fstatus(fh):
    fh:     1 × 1
    result: 1 × 1
```

```
ftell(fh), _ftell(fh):
    fh:     1 × 1
    result: 1 × 1
```

```
fseek(fh, offset, whence):
    fh:     1 × 1
    offset: 1 × 1
    whence: 1 × 1
    result: void
```

```
_fseek(fh, offset, whence):
    fh:     1 × 1
    offset: 1 × 1
    whence: 1 × 1
    result: 1 × 1
```

```
ftruncate(fh):
    fh:     1 × 1
    result: void
```

```
_ftruncate(fh):
    fh:     1 × 1
    result: 1 × 1
```

## 诊断

如果 mode 无效、无法打开 fh 或尝试同时打开过多文件，fopen(fh, mode) 将因错误而中止。

如果 mode 无效或尝试同时打开过多文件，_fopen(fh, mode) 将因错误而中止。如果无法打开 fh，_fopen() 将返回相应的负错误代码。

其余所有 I/O 函数（即使是带前导下划线的函数）如果 fh 不是当前打开文件的句柄，都将因错误而中止。

另外，对于以非下划线开头的函数，如果文件以只读方式打开且发出需要读取访问权限的请求等，也会因错误而中止。请参见上文“错误代码”；除代码 -1（文件结束）外的所有问题都会导致非带下划线的函数因错误而中止。

最后，以下函数也会出于以下特定原因因错误而中止：

在 32 位计算机上，如果 offset 超出 ±2,147,483,647 的范围；在 64 位计算机上，如果 offset 超出 ±9,007,199,254,740,991 的范围；或者在所有计算机上，如果 whence 不是 -1、0 或 1，则 fseek(fh, offset, whence) 和 _fseek(fh, offset, whence) 将因错误而中止。

## 另请参见

- [M-5 cat()] — 将文件加载到字符串矩阵 sprintf() 中
- [M-5 printf()] — 格式化输出
- [M-5 bufio()] — 缓冲（二进制）I/O
- [M-4] io — I/O 函数

## [M-5] fullsvd() — 全奇异值分解

### 语法

```
void    fullsvd(numeric matrix A, U, s, Vt)
numeric matrix    fullsdiag(numeric colvector s, real scalar k)

void    _fullsvd(numeric matrix A, U, s, Vt)
real scalar    _svd_la(numeric matrix A, U, s, Vt)
```

### 描述

fullsvd(A, U, s, Vt) 计算 m × n 矩阵 A 的奇异值分解，并将结果返回在 U、s 和 Vt 中。s 中的奇异值按从大到小排序。

fullsdiag(s, k) 将 fullsvd() 返回的列向量 s 转换为矩阵 S。在所有情况下，此函数的适当调用为
S = fullsdiag(s, rows(A)-cols(A))

_fullsvd(A, U, s, Vt) 与 fullsvd() 的作用相同，但过程中会销毁 A。用 _fullsvd() 代替 fullsvd() 可以节省内存。

_svd_la() 是 [M-1] LAPACK SVD 例程的接口，并用于前面函数的实现。您没有理由要使用它。_svd_la() 与 fullsvd() 类似。它的区别在于，如果数值例程无法收敛，则返回等于 1 的实标量，否则返回 0。在不太可能发生这种情况时，前面的 SVD 例程会将 s 设置为包含缺失值。

### 注释

注释按以下标题呈现：

- 简介
- 全 SVD 与精简 SVD 之间的关系
- s 的内容
- 收敛问题的可能性

此处记录的是全 SVD，适用于所有情况，但主要在 A: m × n 且 m < n 时感兴趣。当 m ≥ n 时，有一种可节省内存的精简 SVD；请参见 [M-5] svd()。两者之间的关系将在下文“全 SVD 与精简 SVD 之间的关系”中讨论。

### 简介

奇异值分解用于计算线性系统和最小二乘问题的精确解、计算 2-范数以及确定矩阵的数值秩。

A: m × n 的奇异值分解（SVD）由以下公式给出：

```
A = USV'
```

其中

- U: m × m 且正交（酉）
- S: m × n 且对角
- V: n × n 且正交（酉）

当 A 为复数时，转置运算符 ' 被理解为共轭转置运算符。

对角矩阵 S 包含奇异值，这些奇异值即使在 A 为复数时也是实数。通常（但非必须）将 S 排列为最大奇异值首先出现，然后是次大奇异值，依此类推。此处记录的 SVD 例程就是这样做的。

全 SVD 例程返回 U 和 V = V'。S 作为列向量 s 返回，S 可通过以下方式获得：

```
S = fullsdiag(s, rows(A)-cols(A))
```

因此我们将 SVD 写为

```
A = U * fullsdiag(s, rows(A)-cols(A)) * Vt
```

函数 fullsvd(A, U, s, Vt) 返回与 A 对应的 U、s 和 Vt。

### 全 SVD 与精简 SVD 之间的关系

SVD 的一种流行变体称为精简 SVD，适用于 m ≥ n 的情况。两种 SVD 具有相同的公式：

```
A = USV'
```

但在精简版本中，U 和 S 的维度有所减小：

| 矩阵 | 全 SVD | 精简 SVD |
| :--- | :--- | :--- |
| U: | m × m | m × n |
| S: | m × n | n × n |
| V: | n × n | n × n |

当 m = n 时，两种变体相同。

当 m > n 时，精简 SVD 很有用，因为此时只有 S 的前 m 个对角元素非零，因此在 A = USV' 中只有 U 的前 m 列是相关的。当 m >> n 时，计算精简 SVD 可以节省大量内存。

因此，许多人将精简 SVD 称为 SVD，并完全忽略全 SVD。如果您处理的矩阵满足 m ≥ n，您也会希望这样做。要获取精简 SVD，请参见 [M-5] svd()。

无论您的矩阵维度如何，您可能只想获取奇异值。在这种情况下，请参见 [M-5] svd() 中记录的 svdsv()。该函数适用于所有情况。

