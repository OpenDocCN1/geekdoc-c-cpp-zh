

## 第5章. 图像寻址与过滤

设 w、h 和 d 分别为图像以像素为单位的宽度、高度（对于一维图像数组则为图像数组大小）和深度（对于二维图像数组则为图像数组大小）。设指定给 `image::read` 的坐标 coord.xy（也称为 (s,t)）或 coord.xyz（也称为 (s,t,r)）为坐标值。`image::read` 中指定的采样器用于确定如何采样图像并返回相应的颜色值。

### 5.1. 图像坐标

这会影响图像坐标的解释。如果指定给 `image::read` 的图像坐标是经过归一化的（如采样器中所规定），则 s、t 和 r 坐标值分别乘以 w、h 和 d，以生成未归一化的坐标值。对于图像数组，指定给 `image::read` 的图像数组坐标（即一维图像数组中的 t 或二维图像数组中的 r）始终必须是未归一化的图像坐标值。

设 (u,v,w) 表示未归一化的图像坐标值。

### 5.2. 寻址与过滤模式

首先，我们将描述当寻址模式既不是 `addressing_mode::repeat` 也不是 `addressing_mode::mirrored_repeat` 时，如何应用寻址和过滤模式来生成从图像中读取的适当采样位置。

在生成图像坐标 (u,v,w) 之后，我们应用适当的寻址和过滤模式，以生成从图像中读取的适当采样位置。

如果 (u,v,w) 中的值为 INF 或 NaN，则 `image::read` 的行为未定义。

#### 5.2.1. filtering_mode::nearest

当过滤模式为 `filtering_mode::nearest` 时，获取图像中与 (u,v,w) 指定的位置最近（按曼哈顿距离计算）的图像元素。这意味着位置 (i,j,k) 处的图像元素成为图像元素值，其中

```
i = address_mode(int)floor(u)
j = address_mode(int)floor(v)
k = address_mode(int)floor(w)
```

对于三维图像，位置 (i, j, k) 处的图像元素成为颜色值。对于二维图像，位置 (i, j) 处的图像元素成为颜色值。

下表描述了 `address_mode` 函数。

表 40. 用于生成体素位置的寻址模式

| 寻址模式 | address_mode(coord) 的结果 |
|---|---|
| `clamp_to_edge` | `clamp (coord, 0, size - 1)` |
| `clamp` | `clamp (coord, -1, size)` |
| `none` | `Coord` |

“用于生成体素位置的寻址模式”表中的 size 项对于 u 为 w_t，对于 v 为 h_t，对于 w 为 d_t。

“用于生成体素位置的寻址模式”表中使用的 clamp 函数定义如下：

```
clamp(a, b, c) = return(a<b)?b : ((a>c)?c : a)
```

如果选定的体素位置 (i,j,k) 指向图像外部的某个位置，则使用边界颜色作为该体素的值。

#### 5.2.2. filtering_mode::linear

当过滤模式为 `filtering_mode::linear` 时，对于二维图像，选取 2 x 2 的图像元素正方形；对于三维图像，选取 2 x 2 x 2 的图像元素立方体。该 2 x 2 正方形或 2 x 2 x 2 立方体通过以下方式获取。

设

```
i0 = address_mode((int)floor(u - 0.5))
j0 = address_mode((int)floor(v - 0.5))
k0 = address_mode((int)floor(w - 0.5))
i1 = address_mode((int)floor(u - 0.5) + 1)
j1 = address_mode((int)floor(v - 0.5) + 1)
k1 = address_mode((int)floor(w - 0.5) + 1)
a = frac(u - 0.5)
b = frac(v - 0.5)
c = frac(w - 0.5)
```

其中 frac(x) 表示 x 的小数部分，计算方式为 x - floor(x)。

对于三维图像，图像元素值通过以下方式计算

```
T = (1-a)*(1-b)*(1-c)*T_{i0,j0,k0}
  + a*(1-b)*(1-c)*T_{i1,j0,k0}
  + (1-a)*b*(1-c)*T_{i0,j1,k0}
  + a*b*(1-c)*T_{i1,j1,k0}
  + (1-a)*(1-b)*c*T_{i0,j0,k1}
  + a*(1-b)*c*T_{i1,j0,k1}
  + (1-a)*b*c*T_{i0,j1,k1}
  + a*b*c*T_{i1,j1,k1}
```

其中 T_ijk 是三维图像中位置 (i,j,k) 处的图像元素。

对于二维图像，图像元素值通过以下方式计算

```
T = (1-a)*(1-b)*T_{i0,j0}
  + a*(1-b)*T_{i1,j0}
  + (1-a)*b*T_{i0,j1}
  + a*b*T_{i1,j1}
```

其中 T_{ij} 是二维图像中位置 (i,j) 处的图像元素。

如果上述公式中选取的任何 T_{ijk} 或 T_{ij} 指向图像外部的某个位置，则使用边界颜色作为 T_{ijk} 或 T_{ij} 的颜色值。

如果图像通道类型为 `CL_FLOAT` 或 `CL_HALF_FLOAT`，且图像元素 T_{ijk} 或 T_{ij} 中有任何一个为 INF 或 NaN，则内置图像读取函数的行为未定义。

现在，我们将讨论当寻址模式为 `addressing_mode::repeat` 时，如何应用寻址和过滤模式来生成从图像中读取的适当采样位置。

#### 5.2.3. filtering_mode::nearest

当过滤模式为 `filtering_mode::nearest` 时，位置 (i,j,k) 处的图像元素成为图像元素值，其中 i、j 和 k 计算如下

```
u = (s - floor(s)) * w_t
i = ((int) floor(u))
if (i > w_t - 1)
    i = i - w_t
v = (t - floor(t)) * h_t
j = ((int) floor(v))
if (j > h_t - 1)
    j = j - h_t
w = (r - floor(r)) * d_t
k = ((int) floor(w))
if (k > d_t - 1)
    k = k - d_t
```

对于三维图像，位置 (i, j, k) 处的图像元素成为颜色值。对于二维图像，位置 (i, j) 处的图像元素成为颜色值。

#### 5.2.4. filtering_mode::linear

当过滤模式为 `filtering_mode::linear` 时，对于二维图像，选取 2 x 2 的图像元素正方形；对于三维图像，选取 2 x 2 x 2 的图像元素立方体。该 2 x 2 正方形或 2 x 2 x 2 立方体通过以下方式获取。

设

```
u = (s - floor(s)) * w_t
i0 = (int)floor(u - 0.5)
i1 = i0 + 1
if(i0<0)
    i0 = w_t + i0
if(i1>w_t - 1)
    i1 = i1 - w_t
v = (t - floor(t)) * h_t
j0 = (int)floor(v - 0.5)
j1 = j0 + 1
if(j0<0)
    j0 = h_t + j0
if(j1>h_t - 1)
    j1 = j1 - h_t
w = (r - floor(r)) * d_t
k0 = (int)floor(w - 0.5)
k1 = k0 + 1
if(k0<0)
    k0 = d_t + k0
if(k1>d_t - 1)
    k1 = k1 - d_t
a = frac(u - 0.5)
b = frac(v - 0.5)
c = frac(w - 0.5)
```

其中 frac(x) 表示 x 的小数部分，计算方式为 x - floor(x)。

对于三维图像，图像元素值通过以下方式计算

```
T = (1-a)*(1-b)*(1-c)*T_{i0j0k0}
  + a*(1-b)*(1-c)*T_{i1j0k0}
  + (1-a)*b*(1-c)*T_{i0j1k0}
  + a*b*(1-c)*T_{i1j1k0}
  + (1-a)*(1-b)*c*T_{i0j0k1}
  + a*(1-b)*c*T_{i1j0k1}
  + (1-a)*b*c*T_{i0j1k1}
  + a*b*c*T_{i1j1k1}
```

其中 T_{ijk} 是三维图像中位置 (i,j,k) 处的图像元素。

对于二维图像，图像元素值通过以下方式计算

```
T = (1-a)*(1-b)*T_{i0j0}
  + a*(1-b)*T_{i1j0}
  + (1-a)*b*T_{i0j1}
  + a*b*T_{i1j1}
```

其中 T_{ij} 是二维图像中位置 (i,j) 处的图像元素。

如果图像通道类型为 `CL_FLOAT` 或 `CL_HALF_FLOAT`，且图像元素 T_{ijk} 或 T_{ij} 中有任何一个为 INF 或 NaN，则内置图像读取函数的行为未定义。

现在，我们将讨论当寻址模式为 `addressing_mode::mirrored_repeat` 时，如何应用寻址和过滤模式来生成从图像中读取的适当采样位置。`addressing_mode::mirrored_repeat` 寻址模式会导致图像被读取，仿佛它在每个整数接缝处都进行了平铺，并且在每个整数交叉点处翻转图像数据的解释。例如，2 到 3 之间的 (s,t,r) 坐标作为从 1 到 0 的坐标寻址到图像中。如果 (s,t,r) 中的值为 INF 或 NaN，则内置图像读取函数的行为未定义。

#### 5.2.5. filtering_mode::nearest

当过滤模式为 `filtering_mode::nearest` 时，位置 (i,j,k) 处的图像元素成为图像元素值，其中 i、j 和 k 计算如下

```
s' = 2.0f * rint(0.5f * s)
s' = fabs(s - s')
u = s' * w_t
i = (int)floor(u)
i = min(i, w_t - 1)
t' = 2.0f * rint(0.5f * t)
t' = fabs(t - t')
v = t' * h_t
j = (int)floor(v)
j = min(j, h_t - 1)
r' = 2.0f * rint(0.5f * r)
r' = fabs(r - r')
w = r' * d_t
k = (int)floor(w)
k = min(k, d_t - 1)
```

对于三维图像，位置 (i, j, k) 处的图像元素成为颜色值。对于二维图像，位置 (i, j) 处的图像元素成为颜色值。

#### 5.2.6. filtering_mode::linear

当过滤模式为 `filtering_mode::linear` 时，对于二维图像，选取 2 x 2 的图像元素正方形；对于三维图像，选取 2 x 2 x 2 的图像元素立方体。该 2 x 2 正方形或 2 x 2 x 2 立方体通过以下方式获取。

设

