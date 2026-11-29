

## 3.19.7. 比较函数

### trunc

```c
gentype trunc(gentype x);
```

使用舍入到零的舍入模式舍入为整数值。

### fdim

```c
gentype fdim(gentype x, gentype y);
```

若 $x > y$，则为 $x - y$；若 $x$ 小于或等于 $y$，则为 $+0$。

### fmax

```c
gentype fmax(gentype x, gentype y);
```

若 $x < y$ 则返回 $y$，否则返回 $x$。若其中一个参数是 NaN，`fmax()` 返回另一个参数。若两个参数都是 NaN，`fmax()` 返回一个 NaN。

### fmin [21]

```c
gentype fmin(gentype x, gentype y);
```

若 $y < x$ 则返回 $y$，否则返回 $x$。若其中一个参数是 NaN，`fmin()` 返回另一个参数。若两个参数都是 NaN，`fmin()` 返回一个 NaN。

### fmod

```c
gentype fmod(gentype x, gentype y);
```

取模。返回 $x - y * trunc(x/y)$。

### maxmag

```c
gentype maxmag(gentype x, gentype y);
```

若 $|x| > |y|$ 则返回 $x$，若 $|y| > |x|$ 则返回 $y$，否则返回 `fmax(x, y)`。

## 3.19.8. 其他函数

### minmag

```c
gentype minmag(gentype x, gentype y);
```

若 |x| < |y| 则返回 x，若 |y| < |x| 则返回 y，否则返回 fmin(x, y)。

### erfc

```c
gentype erfc(gentype x);
```

互补误差函数。

### erf

```c
gentype erf(gentype x);
```

在对[正态分布](normal distribution)进行积分时遇到的误差函数。

### fabs

```c
gentype fabs(gentype x);
```

计算浮点数的绝对值。

### hypot

```c
gentype hypot(gentype x, gentype y);
```

计算 x^2 + y^2 的平方根值，且不产生过度的上溢或下溢。

### mad

```c
gentype mad(gentype a, gentype b, gentype c);
```

mad 计算 a * b + c。在嵌入式配置文件中，该函数可能以降低的精度计算 a * b + c。它既可以作为正确舍入的 fma 实现，也可以作为先乘法后加法实现，两者都是正确舍入的。在某些硬件上，mad 指令可能比展开计算 a * b + c 提供更好的性能。[22]

### tgamma

```cpp
gentype tgamma(gentype x);
```

计算伽马函数。

## 3.19.9. 原生函数

本节描述以下函数：

-   前面各节中定义在 `cl::native_math` 命名空间中的一部分函数。这些函数可能映射到一个或多个原生设备指令，与 *三角函数*、*对数函数*、*指数函数*、*浮点函数*、*比较函数* 和 *其他函数* 各节中描述的相应函数（不带 `native_math` 命名空间）相比，通常具有更好的性能。这些函数的精度（在某些情况下还包括输入范围）由实现定义。
-   用于以下基本运算的原生函数：除法和倒数。
-   对于原生函数，对非规格化值的支持由实现定义。

### native_math::cos

```cpp
floatn native_math::cos(floatn x);
```

在由实现定义的取值范围内计算余弦，其中 *x* 是以弧度表示的角度。最大误差由实现定义。

### native_math::divide

```cpp
floatn native_math::divide(floatn x, floatn y);
```

在由实现定义的取值范围内计算 *x* / *y*。最大误差由实现定义。

### native_math::exp

```cpp
floatn native_math::exp(floatn x);
```

在由实现定义的取值范围内计算 *x* 以 *e* 为底的指数。最大误差由实现定义。

### native_math::exp2

```cpp
floatn native_math::exp2(floatn x);
```

在由实现定义的取值范围内计算 x 以 2 为底的指数。最大误差由实现定义。

### native_math::exp10

```cpp
floatn native_math::exp10(floatn x);
```

在由实现定义的取值范围内计算 x 以 10 为底的指数。最大误差由实现定义。

### native_math::log

```cpp
floatn native_math::log(floatn x);
```

在由实现定义的取值范围内计算自然对数。最大误差由实现定义。

### native_math::log2

```cpp
floatn native_math::log2(floatn x);
```

在由实现定义的取值范围内计算以 2 为底的对数。最大误差由实现定义。

### native_math::log10

```cpp
floatn native_math::log10(floatn x);
```

在由实现定义的取值范围内计算以 10 为底的对数。最大误差由实现定义。

### native_math::powr

```cpp
floatn native_math::powr(floatn x, floatn y);
```

计算 x 的 y 次幂，其中 x >= 0。x 和 y 的范围由实现定义。最大误差由实现定义。

### native_math::recip

```cpp
floatn native_math::recip(floatn x);
```

在由实现定义的取值范围内计算倒数。最大误差由实现定义。

### native_math::rsqrt

```cpp
floatn native_math::rsqrt(floatn x);
```

在由实现定义的取值范围内计算平方根的倒数。最大误差由实现定义。

### native_math::sin

```cpp
floatn native_math::sin(floatn x);
```

在由实现定义的取值范围内计算正弦，其中 $x$ 是以弧度表示的角度。最大误差由实现定义。

### native_math::sqrt

```cpp
floatn native_math::sqrt(floatn x);
```

在由实现定义的取值范围内计算平方根。最大误差由实现定义。

### native_math::tan

```cpp
floatn native_math::tan(floatn x);
```

在由实现定义的取值范围内计算正切，其中 $x$ 是以弧度表示的角度。最大误差由实现定义。

## 3.19.10. 半精度函数

本节描述以下函数：

-   前面各节中定义在 `cl::half_math` 命名空间中的一部分函数。这些函数以至少 10 位的精度实现，即 ULP 值 <= 8192 ulp。
-   用于以下基本运算的半精度函数：除法和倒数。
-   对于 `half_math::` 函数，对非规格化值的支持是可选的。即使 `-cl-denorms-are-zero` 未生效，`half_math::` 函数也可能返回 *舍入至零模式下的边界情况行为* 一节所允许的任何结果。

### half_math::cos

```cpp
floatn half_math::cos(floatn x);
```

计算余弦。x 是以弧度表示的角度，其取值必须在 -2¹⁶ ... +2¹⁶ 范围内。

### half_math::divide

```cpp
floatn half_math::divide(floatn x, floatn y);
```

计算 x / y。

### half_math::exp

```cpp
floatn half_math::exp(floatn x);
```

计算 x 以 e 为底的指数。

### half_math::exp2

```cpp
floatn half_math::exp2(floatn x);
```

计算 x 以 2 为底的指数。

### half_math::exp10

```cpp
floatn half_math::exp10(floatn x);
```

计算 x 以 10 为底的指数。

### half_math::log

```cpp
floatn half_math::log(floatn x);
```

计算自然对数。

### half_math::log2

```cpp
floatn half_math::log2(floatn x);
```

计算以 2 为底的对数。

### half_math::log10

```cpp
floatn half_math::log10(floatn x);
```

计算以 10 为底的对数。

### half_math::powr

```cpp
floatn half_math::powr(floatn x, floatn y);
```

计算 $x$ 的 $y$ 次幂，其中 $x$ 为 $>= 0$。

### half_math::recip

```cpp
floatn half_math::recip(floatn x);
```

计算倒数。

### half_math::rsqrt

```cpp
floatn half_math::rsqrt(floatn x);
```

计算平方根的倒数。

### half_math::sin

```cpp
floatn half_math::sin(floatn x);
```

计算正弦。$x$ 是以弧度表示的角度，其取值必须在 $-2^{16}$ … $+2^{16}$ 范围内。

### half_math::sqrt

```cpp
floatn half_math::sqrt(floatn x);
```

计算平方根。

### half_math::tan

```cpp
floatn half_math::tan(floatn x);
```

计算正切。$x$ 是以弧度表示的角度，其取值必须在 $-2^{16}$ … $+2^{16}$ 范围内。

