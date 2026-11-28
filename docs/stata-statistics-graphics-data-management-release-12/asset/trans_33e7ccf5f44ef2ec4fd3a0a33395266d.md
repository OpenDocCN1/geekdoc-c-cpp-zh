

## [M-5] cross() — 交叉乘积

### 语法

```
real matrix cross(X, Z)
real matrix cross(X, w, Z)
real matrix cross(X, xc, Z, zc)
real matrix cross(X, xc, w, Z, zc)
```

```
where
X: real matrix X
xc: real scalar xc
w: real vector w
Z: real matrix Z
zc: real scalar zc
```

### 描述

cross() 执行如下形式的计算
X'X
X'Z
X'diag(w)X
X'diag(w)Z

cross() 旨在执行统计公式中经常出现的计算。从某种意义上说，cross() 并非无法使用标准矩阵表示法轻松写出的内容。例如，cross(X, Z) 计算 X'Z。然而，cross() 相对于标准矩阵表示法具有以下差异和优势：

- 1. cross() 会忽略 X 和 Z 中包含缺失值的行，这相当于删除带有缺失值的观测值。
- 2. cross() 占用内存更少，尤其是在与视图（views）一起使用时效率特别高。
- 3. cross() 会留意特殊情况，并在特殊情况下更高效地进行计算。例如，如果你编写 cross(X, Z)，cross() 会发现两个矩阵相同，并针对对称矩阵结果进行计算。

cross(X, Z) 返回 X'Z。通常 rows(X)==rows(Z)，但 X 也可以是标量，此时将其视为指定了 J(rows(Z), 1, 1)。因此 cross(1, Z) 等同于 colsum(Z)。

cross(X, w, Z) 返回 X'diag(w)Z。通常，rows(w)==rows(Z) 或 cols(w)==rows(Z)，但 w 也可以是标量，此时将其视为指定了 J(rows(Z), 1, w)。因此 cross(X, 1, Z) 与 cross(X, Z) 相同。Z 也可以是标量，就像两参数情况一样。

cross(X, w, Z, zc) 与 cross(X, Z) 类似，返回 X'Z。然而，在四参数情况下，如果 zc!=0，X 的右侧会增补一列 1，Z 也会类似地增补。cross(X, 0, Z, 0) 等同于 cross(X, Z)。Z 可以指定为标量。

cross(X, xc, w, Z, zc) 与 cross(X, w, Z) 类似，返回 X'diag(w)Z。与四参数 cross() 一样，如果 zc!=0，X 的右侧会增补一列 1，Z 也会类似地增补。Z 和 w 均可指定为标量。cross(X, 0, 1, Z, 0) 等同于 cross(X, Z)。

### 备注

在以下示例中，我们将使用 b = (X'X)^-1X'y 计算线性回归系数，这意味着使用 sum(x/n 和方差使用 n/(n-1) × (sum x^2/n - mean^2)。有关以更数值稳定的方式进行相同计算的示例，请参见 [M-5] crossdev()。

示例使用汽车数据。由于我们使用计算方程的绝对形式，最好所有变量的值都接近 1（在这种情况下，计算方程的绝对形式完全足够）。因此我们建议

- sysuse auto
- replace weight = weight/1000

部分示例使用权重 w。为此，你可以尝试

- gen w = int(4*runiform())+1

### 示例 1：线性回归，传统方法

```
: y = .
: X = .
: st_view(y, ., "mpg")
: st_view(X, ., "weight foreign")
:
: X = X, J(rows(X),1,1)
: b = invsym(X'*X)*X'y
```

注释：不处理缺失值，如果 X 很大，则占用大量内存。

### 示例 2：使用 cross() 进行线性回归

```
: y = .
: X = .
: st_view(y, ., "mpg")
: st_view(X, ., "weight foreign")
:
: XX = cross(X,1 , X,1)
: Xy = cross(X,1 , y,0)
: b = invsym(XX)*Xy
```

注释：缺失值问题仍然存在：mpg 可能并非在 weight 和 foreign 缺失的所有地方都缺失。

### 示例 3：使用 cross() 和单个视图进行线性回归

```
: // We will form
: //
: // (y'X)'(yX) = (y'y, y'X \\ X'y, X'X)
: //
: M = .
: st_view(M, ., "mpg weight foreign", 0)
: CP = cross(M[., 1], M)
: XX = CP[1,2 \\ . , 1]
: Xy = CP[1,2 \\ . , 1]
: b = invsym(X'X)X'y
```

注释：使用单个视图可处理所有缺失值问题（我们将 st_view() 的第四个参数指定为 0）；请参见 [M-5] st_view()。

### 示例 4：使用 cross() 和子视图进行线性回归

```
: M = X = y = .
: st_view(M, ., "mpg weight foreign", 0)
: st_subview(y, M, ., 1)
: st_subview(X, M, ., (2\\...))
: st_subview(X, 1, ., 1)
: XX = cross(X, X, 1)
: Xy = cross(X, 1, y, 0)
: b = invsym(XX)X'y
```

注释：使用子视图也可处理所有缺失值问题：请参见 [M-5] st_subview()。子视图方法比前一种解决方案效率稍低，但可能更易于理解。效率问题仅涉及子视图 y 和 X 所需的额外内存，这并不大。

此外，此子视图解决方案可用于处理示例 1 中所示的传统方式计算线性回归系数时的缺失值问题：

```
: M = X = y = .
: st_view(M, ., "mpg weight foreign", 0)
: st_subview(y, M, ., 1)
: st_subview(X, M, ., (2\\...))
: st_subview(X, 1, ., 1)
: X = X, J(rows(X), 1, 1)
: b = invsym(X'X)X'y
```

### 示例 5：加权线性回归，传统方法

```
: M = u = y = X = .
: st_view(M, ., "mpg weight foreign", 0)
: st_subview(u, M, ., 1)
: st_subview(y, M, ., 2)
: st_subview(X, M, ., (3\\...))
: st_subview(X, 1, ., 1)
: X = X, J(rows(X), 1, 1)
: b = invsym(X'diag(u)*X)*X'diag(u)*y
```

注释：现在内存需求非常惊人，因为 diag(w) 是一个 N × N 矩阵！也就是说，当 N 很大时，内存需求非常惊人。Mata 的强大之处在于，你可以编写类似 invsym(X'diag(w)*X)*X'diag(w)*y 的内容并获得解。我们并非贬低传统方法；我们只是想强调其内存需求，并指出存在替代方案。

### 示例 6：使用 cross() 进行加权线性回归

```
: M = w = y = X = .
: st_view(M, ., "w mpg weight foreign", 0)
: st_subview(M, ., ., 1)
: st_subview(y, M, ., 2)
: st_subview(X, M, ., (3..))
:
: XX = cross(X, X, w, X, 1)
: Xy = cross(X, 1, w, y, 0)
: b = invsym(XX)*Xy
```

注释：此处的内存需求不大于示例 4，本示例与示例 4 非常相似。我们也可以模仿示例 3 的逻辑：

```
: M = w = y = X = .
: st_view(M, ., "w mpg weight foreign", 0)
: st_subview(M, ., ., 1)
: st_subview(y, M, ., 2)
: st_subview(X, M, ., (3..))
:
: CP = cross(X, 1, w, M, 1)
: X = CP[1..3, ., ., 1]
: Xy = CP[3..1, ., ., 21]
: b = invsym(XX)*Xy
```

请注意，这些解决方案与其未加权的对应方案非常相似。唯一的重要区别是 w 作为 cross() 的中间参数出现。由于将中间参数指定为标量 1 也是允许的，并且会生成未加权估计，因此上述代码可以根据 w 的定义进行修改，以生成未加权或加权估计。

### 示例 7：单个变量的均值

```
: X = .
: st_view(X, ., "mpg", 0)
: CP = cross(1, 0, X, 1)
: mean = CP[1]/CP[2]
```

注释：一个更简单且同样好的解决方案是

```
: X = .
: st_view(X, ., "mpg", 0)
: mean = mean(X, 1)
```

mean()（请参见 [M-5] mean()）是通过 cross() 实现的。实际上，mean() 是使用 cross() 的四倍精度版本实现的：请参见 [M-5] quadcross()。我们可以使用 quadcross() 实现我们的解决方案：

```
: x = .
: st_view(x, ., "mpg", 0)
:
: CP = quadcross(1.0, x, 1)
: mean = CP[1]/CP[2]
```

quadcross() 返回双精度结果，与 cross() 相同。区别在于 quadcross() 在内部计算求和时使用四倍精度。

### 示例 8：多个变量的均值

```
: X = .
: st_view(X, ., "mpg weight displ", 0)
:
: CP = cross(1,0 , X,1)
: n = cols(CP)
: means = CP[|1\1|] :/ CP[n]
```

注释：上述逻辑对单个变量也适用。使用 mean()，解决方案将是

```
: X = .
: st_view(X, ., "mpg weight displ", 0)
:
: means = mean(X, 1)
```

### 示例 9：多个变量的加权均值

```
: M = w = X = .
: st_view(M, ., "w mpg weight displ", 0)
: st_subview(w, M, ., 1)
: st_subview(X, M, ., (2..))
:
: CP = cross(1,0, w, X,1)
: n = cols(CP)
: means = CP[|1\1|] :/ CP[n]
```

注释：请注意，此解决方案与未加权解决方案非常相似：w 现在作为 cross() 的中间参数出现。行 CP = cross(1,0, w, X,1) 也可以编写为 CP = cross(w,0, X,1)；这不会有任何区别。

该问题的 mean() 解决方案是

```
: M = w = X = .
: st_view(M, ., "w mpg weight displ", 0)
: st_subview(w, M, ., 1)
: st_subview(X, M, ., (2..))
:
: means = mean(X, w)
```

