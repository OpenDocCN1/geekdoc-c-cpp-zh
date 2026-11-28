

## 总结。

- 1. 在统计应用中，我们认为平衡消耗了过多的计算机时间，并为其提供的额外精度增加了过多的代码复杂性。这是一个判断问题，如果平衡在计算上是免费的，我们可能会建议使用平衡。

- 2. 如果你打算使用平衡，在所有情况下（包括不需要平衡的情况）简单地对矩阵进行平衡在数值上没有任何问题。这样做的优点是，你可以获得平衡带来的精度，同时仍然保持代码相当简单。

- 3. 如果你希望最小化执行时间，那么你希望尽可能少地进行平衡，并编写代码以高效处理每种情况：(1) 不进行平衡，(2) 行平衡，(3) 列平衡，以及 (4) 行和列平衡。LAPACK 使用的默认值，并已纳入 Mata 的 `_perhapsequil*()` 例程中的是

  - a. 如果 min(r)/max(r) < .1，或 min(abs(A)) < epsilon(100)，或 min(abs(A)) > 1/epsilon(100)，则执行行平衡。

  - b. 执行行平衡后，如果 min(c)/max(c) < .1，则执行列平衡，其中 c 是在 r*A（即行平衡后的 A）上计算的，如果执行了行平衡的话。

## _equil*() 函数族

_equil*() 函数族按以下方式执行平衡：

_equilrc(A, r, c) 执行行平衡，随后执行列平衡；它在 r 和 c 中返回行和列缩放因子，并将 A 修改为完全平衡的矩阵 r*A*c。

_equilr(A, r) 仅执行行平衡；它在 r 中返回行缩放因子，并将 A 修改为行平衡矩阵 r*A。

_equilc(A, c) 仅执行列平衡；它在 c 中返回行缩放因子，并将 A 修改为行平衡矩阵 A*c。

以下是使用完全平衡形式求解 Ax = b 的代码，此过程会损坏 A：

```
_equilrc(A, r, c)
x = c:*lusolve(A, r:*b)
```

## _perhapsequil*() 函数族

_perhapsequil*() 函数族与 _equil*() 类似，只不过这些函数应用上述规则来判断是否需要平衡。

以下是求解 Ax = b 的代码，此过程可能会损坏 A：

```
result = _perhapsequilr(A, r, c)
if (result==0) x = lusolve(A, b)
else if (result==1) x = lusolve(A, r:*b)
else if (result==2) x = c:*lusolve(A, b)
else if (result==3) x = c:*lusolve(A, r:*b)
```

事实上，当不执行平衡时，_perhapsequil*() 函数族返回一个全为 1 的向量，因此你可以编写

```
(void) _perhapsequilrc(A, r, c)
x = c:*lusolve(A, r:*b)
```

但这效率较低。

## rowscalefactors() 和 colscalefactors()

rowscalefactors(A) 和 colscalefactors(A) 返回用于执行行和列平衡的缩放因子（行和列最大值的倒数）。上述其他函数使用这些函数，并为那些希望编写自己的平衡例程的人提供这些函数。

## 符合性

| 函数 | 输入 | 输出 |
|---|---|---|
| _equilrc(A, r, c) | A: m × n | A: m × n (已修改), r: m × 1, c: 1 × n |
| _equilr(A, r) | A: m × n | A: m × n (已修改), r: m × 1 |
| _equilc(A, c) | A: m × n | A: m × n (已修改), c: 1 × n |
| _perhapsequilrc(A, r, c) | A: m × n | A: m × n (已修改), r: m × 1 (若 result = 0 则未修改), c: 1 × n, result: 1 × 1 |
| _perhapsequilr(A, r) | A: m × n | A: m × n (已修改), r: m × 1 (若 result = 0 则未修改), result: 1 × 1 |
| _perhapsequilc(A, c) | A: m × n | A: m × n (若 result = 0 则未修改), c: 1 × n, result: 1 × 1 |
| rowscalefactors(A) | A: m × n | result: m × 1 |
| colscalefactors(A) | A: m × n | result: 1 × n |

## 诊断

所有函数使用和返回的缩放因子均由 rowscalefactors() 和 colscalefactors(A) 计算。这些函数定义为 1:/rowmaxabs(A) 和 1:/colmaxabs(A)，并将缺失值更改为 1。因此，包含缺失值或全为零的行或列被定义为缩放因子为 1。

平衡函数不会平衡包含缺失值或全为零的行或列。

如果 A 是视图，_equil*() 函数会将 A 转换为数组。Stata 数据集不会更改。

如果 A 是视图且返回值非零，_perhapsequil*() 函数会将 A 转换为数组。Stata 数据集不会更改。

## 另请参见

[M-4] matrix — 矩阵函数

## 标题

## [M-5] error( ) — 发出错误消息

### 语法

```
real scalar    error(real scalar rc)
void           _error(real scalar errnum)
void           _error(string scalar errtxt)
void           _error(real scalar errnum, string scalar errtxt)
```

### 描述

error(rc) 显示与返回代码 rc 关联的标准 Stata 错误消息并返回 rc；有关返回代码列表，请参见 [P] error。error() 不会中止执行；标准用法是 exit(error(rc))。

_error() 中止执行并生成回溯日志。

_error(errnum) 生成带有标准 Mata 错误消息 errnum 的回溯日志；有关标准 Mata 错误代码列表，请参见 [M-2] errors。

_error(errtxt) 生成带有错误编号 3498 和自定义文本 errtxt 的回溯日志。

_error(errnum, errtxt) 生成带有错误编号 errnum 和自定义文本 errtxt 的回溯日志。

如果指定了 errtxt，则应包含纯文本；SMCL 代码不会被解释。

### 注释

注释按以下标题呈现：
_error() 的使用
error() 的使用

### _error() 的使用

_error() 中止执行并生成回溯日志：

```
: myfunction(A,B)
   mysub():
      3200  conformability error
   myfunction():
      -  function returned error
<istmt>:     -  function returned error
r(3200);
```

上述输出是因为函数 mysub() 包含以下行而生成的

```
_error(3200)
```

并且 3200 是与标准消息“conformability error”关联的错误编号；请参见 [M-2] errors。可能的代码如下

```
if (rows(A)==rows(B) | cols(A)==cols(B)) {
    _error(3200)
}
```

另一种错误可能会生成

```
: myfunction(A,B)
  mysub():  3498  zeros on diagonal not allowed
          -  function returned error
  myfunction(): <istmt>:  -  function returned error
r(3498);
```

并且这可能由以下代码生成

```
if (diagCnt(A)==0) {
    _error("zeros on diagonal not allowed")
}
```

如果我们想要生成相同的文本，但将错误编号更改为 3300，我们可以编写

```
if (diagCnt(A)==0) {
    _error(3300, "zeros on diagonal not allowed")
}
```

编写 _error() 并非总是必要。在我们的符合性错误示例中，假设更多的代码如下

```
...
if (rows(A)==rows(B) | cols(A)==cols(B)) {
    _error(3200)
}
C = A + B
...
```

如果我们将代码简化为

```
...
C = A + B
...
```

符合性错误仍然会被检测到，因为 + 要求 p-符合性：

```
: myfunction(A,B)
          +:  3200  conformability error
  mysub():  -  conformability error
  myfunction():  -  function returned error
          <istmt>:  -  function returned error
r(3200);
```

然而，有时你必须自己检测错误。例如，

```
...
if (rows(A)!=rows(B) | cols(A)!=cols(B) | rows(A)!=2*cols(A)) {
    _error(3200)
}
C = A + B
...
```

我们假设有充分理由要求 A 的行数是列数的两倍。然而，+ 不会要求这一点，也许我们将进行的其他计算也不会要求这一点。或者，也许随后会被检测到，但以一种会给调用者带来令人困惑的错误消息的方式。

### error() 的使用

error(r) 不会导致程序终止。标准用法是

```
exit(error(r))
```

例如

```
exit(error(503))
```

无论如何，error() 不会生成回溯日志：

```
: myfunction(A,B)
conformability error
r(503);
```

error() 旨在用作 ado 文件子例程的函数：

```
program example
    version 12
    ...
    mata: nfunction("mat1", "mat2")
    ...
end

version 12
mata:
void nfunction(string scalar matname1, string scalar matname2)
{
    ...
    A = st_matrix(matname1)
    B = st_matrix(matname2)
    if (rows(A)!=rows(B) | cols(A)!=cols(B) | rows(A)!=2*cols(A)) {
        exit(error(503))
    }
    C = A + B
    ...
}
end
```

这样，当 example 命令使用不当时，用户将看到

```
. example
...
conformability error
r(503);
```

