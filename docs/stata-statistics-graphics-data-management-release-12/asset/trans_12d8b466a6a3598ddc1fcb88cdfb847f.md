

deconvolve(r, sm):
  r: 1 x n 或 n x 1, n > 0, n 为奇数
  sm: 1 x 2k + n 或 2k + n x 1
  result: 1 x 2k + 1 或 2k + 1 x 1

Corr(g, h, k):
  g: 1 x n 或 n x 1, n > 0
  h: 1 x n 或 n x 1
  k: 1 x 1 或 1 x 1, k > 0
  result: 1 x 2k + 1 或 2k + 1 x 1

ftperiodogram(H):
  H: 1 x n 或 n x 1, n 为偶数
  result: n/2 x 1 或 1 x n/2

ftpad(h):
  h: 1 x n 或 n x 1
  result: 1 x N 或 N x 1, N = n 向上取整至 2 的幂

ftwrap(r, n):
  r: 1 x m 或 m x 1, m > 0, m 为奇数
  n: 1 x 1 或 1 x 1, n >= m
  result: 1 x n 或 n x 1

ftunwrap(H):
  H: 1 x n 或 n x 1
  result: 1 x n 或 n x 1

ftrealtime(r, s):
  r: 1 x n 或 n x 1, n > 0, n 为奇数
  s: 1 x 2k + 1 或 2k + 1 x 1, 即 s 的长度为奇数
  result: 1 x 2k + n 或 2k + n x 1

ftfreqs(H, delta):
  H: 1 x n 或 n x 1, n 为偶数
  delta: 1 x 1
  result: 1 x n 或 n x 1

### Diagnostics

如果不符合一致性要求，所有函数都会因错误而中止。当然，这始终成立，但请特别关注上文 Conformability 下列出的要求。

fft(), fft(), invfft(), invfft(), convolve(r, s), deconvolve(r, sm), 和 Corr(g, h, k) 如果任何参数包含缺失值，则返回缺失值。

ftwrap(r, n) 如果 n 包含缺失值，则因错误而中止。

### Also see

[M-4] 数学 — 重要的数学函数

## [M-5] fileexists() -- 文件是否存在

### Syntax

```
real scalar fileexists(string scalar fn)
```

### Description

如果文件 fn 存在且可读，fileexists(fn) 返回 1，否则返回 0。

### Conformability

fileexists(fn):
   fn:      1 x 1
   result:  1 x 1

### Diagnostics

无。

### Also see

[M-4] io — I/O 函数

## [M-5] _fillmissing() — 用缺失值填充矩阵

### Syntax

```
void _fillmissing(transmorphic matrix A)
```

### Description

_fillmissing(transmorphic matrix A) 将 A 的内容更改为缺失值。

### Remarks

缺失值的定义取决于 A 的存储类型：

| 存储类型 | 内容 |
|---|---|
| real | . |
| complex | C(.) |
| string | "" |
| pointer | NULL |

### Conformability

- _fillmissing(A):
  - input: A: r × c
  - output: A: r × c

### Diagnostics

无。

### Also see

[M-4] 操作 — 矩阵操作

## [M-5] findexternal() — 查找、创建和删除外部全局量

### Syntax

```
pointer() scalar  findexternal(string scalar name)
pointer() scalar  crexternal(string scalar name)
void              rmexternal(string scalar name)
string scalar     nameexternal(pointer() scalar p)
```

### Description

findexternal(name) 返回一个指针（参见 [M-2] 指针），指向由 name 指定名称的外部全局矩阵、向量或标量，或者如果 name 的内容以 () 结尾，则指向外部全局函数。如果未找到外部全局量，findexternal() 返回 NULL。

crexternal(name) 使用指定名称创建一个新的 0 × 0 实型外部全局矩阵，并返回指向它的指针；如果该名称的外部全局量已存在，则返回 NULL。

rmexternal(name) 删除指定的外部全局量，如果不存在这样的外部全局量，则不执行任何操作。

nameexternal(p) 返回 *p 的名称。

### Remarks

备注按以下标题组织：

- 全局量的定义
- 全局量的使用

另请参见 [M-2] 声明中的链接到外部全局量。

### 全局量的定义

在交互式使用 Mata 时，您创建的任何变量都被称为外部量、全局量或外部全局量。

```
: myvar = x
```

此类变量可用于随后运行的函数，并且有两种方式可以实现：

```
function example1(...)
{
    external real myvar
    ... myvar ...
}
```

```
function example2(...)
{
    pointer(real) p
    p = findexternal("myvar")
    ... *p ...
}
```

使用第一种方法，您必须在编写源代码时知道全局量的名称，并且在运行程序时，如果全局量不存在，程序将因找不到 myvar 而拒绝运行。使用第二种方法，全局量的名称可以在运行时指定，当全局量不存在时的处理方式由您决定。

在第二个示例中，尽管我们将 p 声明为指向实数的指针，但 myvar 不需要包含实数。在 p = findexternal("myvar") 之后，p 将指向 myvar 包含的任何内容，无论是实数、复数、字符串还是另一个指针。（您可以使用 eltype(*p) 和 orgtype(*p) 诊断 *p 的内容；参见 [M-5] eltype().）

### 全局量的使用

当函数必须记住一次调用到下一次调用的某些内容时，全局量非常有用：

```
function example3(real scalar x)
{
    pointer() scalar p
    if ( (p = findexternal("myprivatevar")) == NULL ) {
        printf("you haven't called me previously")
        p = crexternal("myprivatevar")
    }
    else {
        printf("last time, you said "%g", *p)
    }
    *p = x
}
```

```
: example3(2)
you haven't called me previously
: example3(31)
: last time, you said 2
: example3(9)
: last time, you said 31
```

请注意我们使用的名称 myprivatevar。它实际上并不是私有变量；它是全局变量，如果您描述 Mata 内存的内容，就会看到该变量被列出。由于全局变量暴露程度很高，最好为它们起长长的、不太可能的名称。

一般来说，程序不需要全局变量。例外情况是程序必须记住一次调用到下一次调用的某些内容，尤其是如果该内容必须在一次 Mata 调用到下一次 Mata 调用之间记住时。

当您确实需要全局变量时，您可能需要回忆不止一件事。有两种方法可供选择。一种方法是为每个需要记住的事项创建单独的全局变量。另一种方法是创建一个全局指针向量并将所有内容存储在其中。在以下示例中，我们记住一个标量和一个矩阵：

```
function example4()
{
    pointer(pointer() vector) scalar p
    scalar s
    real matrix X
    pointer() scalar pX

    if ( (p = findexternal("mycollection")) == NULL ) {
        ... calculate scalar s and X from nothing ...
        ... and save them:
        p = crexternal("mycollection")
        *p = (&s, &X)
    }
    else {
        ps = (*p)[1]
        pX = (*p)[2]
        ... calculate using *ps and *pX ...
    }
}
```

在上述示例中，尽管 `findexternal()` 创建了一个 0 x 0 实型全局量，但我们将其转换为一个 1 x 2 指针向量：

```
p = pointer("mycollection")       *p is 0 x 0 real
*p = (&s, &X)                     *p is 1 x 2 vector
```

这与我们对任何非指针对象所能做的一样。

在程序的 else 部分中，我们使用之前的值，但不使用变量 s 和 X，而是使用 ps 和 pX。实际上，我们并不真正需要它们，也可以直接使用 `*(*p)[1]` 和 `*(*p)[2]`，但引入 `*ps` 和 `*pX` 会使代码更易于理解。

实际上，我们可以通过将程序的 else 部分更改为以下内容来使用变量 s 和 X：

```
else {
    s = (*p)[1]
    X = (*p)[2]
    ... calculate using s and X ...
    *p = (&s, &X)    <- remember to put them back
}
```

这样做效率低下，因为 s 和 X 包含全局值的副本。显然，效率低下的程度取决于被复制元素的大小。对于 s，几乎没有效率低下的问题，因为 s 只是一个标量。对于 X，效率低下的程度取决于 X 的维度。复制一个小的 X 矩阵只会引入一点点效率低下。

效率与可读性之间的最佳平衡是通过引入子程序来实现的：

```
function example5()
{
        pointer(pointer() vector) scalar      p
        scalar                                s
        real matrix                           X

        if ( (p = findexternal("mycollection")) == NULL ) {
                example5_sub(1, s, J(0,0,.))
                p = crexternal("mycollection")
                *p = (&s, &X)
        }
        else {
                example5_sub(0, (*p)[1], (*p)[2])
        }
}

function example5_sub(scalar firstcall, scalar x, matrix X)
{
        ...
}
```

在未找到的情况下的最后两行

```
p = crexternal("mycollection")
*p = (&s, &X)
```

也可以编码为

```
*crexternal("mycollection") = (&s, &X)
```

### Conformability

findexternal(name), crexternal(name):
        name:         1 x 1
        result:       1 x 1

rmexternal(name):
        name:         1 x 1
        result:       void

nameexternal(p):
        p:            1 x 1
        result:       1 x 1

### Diagnostics

如果 name 包含无效名称，findexternal(name)、crexternal(name) 和 rmexternal(name) 将因错误而中止。

如果 name 不存在，findexternal(name) 返回 NULL。

