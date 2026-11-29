

## 3.19.2. 三角函数

### acos
```c
gentype acos(gentype x);
```

反余弦函数。返回以弧度表示的角度。

### acosh
```c
gentype acosh(gentype x);
```

反双曲余弦。返回以弧度表示的角度。

### acospi
```c
gentype acospi(gentype x);
```

计算 acos(x) / π。

### asin
```c
gentype asin(gentype x);
```

反正弦函数。返回以弧度表示的角度。

### asinh
```c
gentype asinh(gentype x);
```

反双曲正弦。返回以弧度表示的角度。

### asinpi
```c
gentype asinpi(gentype x);
```

计算 asin(x) / π。

### atan
```c
gentype atan(gentype y_over_x);
```

反正切函数。返回以弧度表示的角度。

### atan2
```c
gentype atan2(gentype y, gentype x);
```

y / x 的反正切。返回以弧度表示的角度。

### atanh
```c
gentype atanh(gentype x);
```

反双曲正切。返回以弧度表示的角度。

### atanpi
```c
gentype atanpi(gentype x);
```

计算 atan(x) / π。

### atan2pi
```c
gentype atan2pi(gentype y, gentype x);
```

计算 atan2(y, x) / π。

### cos
```c
gentype cos(gentype x);
```

计算余弦，其中 x 是以弧度表示的角度。

### cosh
```c
gentype cosh(gentype x);
```

计算双曲余弦，其中 x 是以弧度表示的角度。

### cospi
```c
gentype cospi(gentype x);
```

计算 cos(π x)。

### sin
```c
gentype sin(gentype x);
```

计算正弦，其中 x 是以弧度表示的角度。

### sincos
```c
gentype sincos(gentype x, gentype *cosval);
```

计算 x 的正弦和余弦。计算得到的正弦作为返回值，计算得到的余弦通过 cosval 返回，其中 x 是以弧度表示的角度。

### sinh
```c
gentype sinh(gentype x);
```

计算双曲正弦，其中 x 是以弧度表示的角度。

### sinpi
```c
gentype sinpi(gentype x);
```

计算 sin(π x)。

### tan
```c
gentype tan(gentype x);
```

计算正切，其中 x 是以弧度表示的角度。

### tanh
```c
gentype tanh(gentype x);
```

计算双曲正切，其中 x 是以弧度表示的角度。

### tanpi
```c
gentype tanpi(gentype x);
```

计算 tan(π x)。

## 3.19.3. 幂函数

### cbrt
```c
gentype cbrt(gentype x);
```

计算立方根。

### pow
```c
gentype pow(gentype x, gentype y);
```

计算 x 的 y 次幂。

### pown
```c
floatn pown(gentype x, intn y);
```

计算 x 的 y 次幂，其中 y 是整数。

### powr
```c
gentype powr(gentype x, gentype y);
```

计算 x 的 y 次幂，其中 x >= 0。

### root
```c
gentype powr(gentype x, gentype y);
```

计算 x 的 1/y 次幂。

### rsqr
```c
gentype rsqr(gentype x);
```

计算平方根的倒数。

### sqrt
```c
gentype sqrt(gentype x);
```

计算平方根。

## 3.19.4. 对数函数

### ilogb
```c
intn ilogb(gentype x);
```

返回以整数值表示的指数。

### lgamma
```c
gentype lgamma(gentype x);
gentype lgamma_r(gentype x, intn *signp);
```

对数伽马函数。返回伽马函数绝对值的自然对数。伽马函数的符号通过 lgamma_r 的 signp 参数返回。

### log
```c
gentype log(gentype x);
```

计算自然对数。

### log2
```c
gentype log2(gentype x);
```

计算以 2 为底的对数。

### log10
```c
gentype log10(gentype x);
```

计算以 10 为底的对数。

### log1p
```c
gentype log1p(gentype x);
```

计算 logₑ(1.0 + x)。

### logb
```c
gentype logb(gentype x);
```

计算 x 的指数，即 log₂|x| 的整数部分。

## 3.19.5. 指数函数

### exp
```c
gentype exp(gentype x);
```

计算 x 的以 e 为底的指数。

### exp2
```c
gentype exp2(gentype x);
```

以 2 为底的指数函数。

### exp10
```c
gentype exp10(gentype x);
```

以 10 为底的指数函数。

### expm1
```c
gentype expm1(gentype x);
```

计算 e^x - 1.0。

### ldexp
```c
gentype ldexp(gentype x, intn k);
```

将 x 乘以 2 的 k 次幂。

## 3.19.6. 浮点函数

### ceil
```c
gentype ceil(gentype x);
```

使用向正无穷舍入模式舍入到整数值。

### copysign
```c
gentype copysign(gentype x, gentype y);
```

返回 x，并将其符号改为与 y 的符号相同。

### floor
```c
gentype floor(gentype x);
```

使用向负无穷舍入模式舍入到整数值。

### fma
```c
gentype fma(gentype a, gentype b, gentype c);
```

返回 c 与 a 和 b 的无限精确乘积之和的正确舍入的浮点表示。中间乘积不得发生舍入。边界情况行为遵循 IEEE 754-2008 标准。

### fmod
```c
gentype fmod(gentype x, gentype y);
```

取模。返回 x - y * trunc(x/y)。

### fract
```c
gentype fract(gentype x, gentype *iptr);
```

返回 fmin(x - floor(x), 0x1.ffffeep-1f)。

floor(x) 通过 iptr 返回。

### frexp
```c
gentype frexp(gentype x, int *exp);
```

从 x 中提取尾数和指数。对于每个分量，返回的尾数是一个大小在区间 [1/2, 1) 内的值或 0。x 的每个分量等于返回的尾数 * 2^expo。

### modf
```c
gentype modf(gentype x, gentype *iptr);
```

分解一个浮点数。modf 函数将参数 x 分解为整数部分和小数部分，每部分都与参数具有相同的符号。它将整数部分存储在 iptr 指向的对象中。

### nan
```c
float nan(uint nancode);
double nan(ulong nancode);
half nan(ushort nancode);
```

返回一个静默 NaN。nancode 可以放置在结果 NaN 的尾数中。

### nextafter
```c
gentype nextafter(gentype x, gentype y);
```

计算沿 y 方向在 x 之后的下一个可表示的单精度浮点值。因此，如果 y 小于 x，nextafter() 返回小于 x 的最大可表示浮点数。

### remainder
```c
gentype remainder(gentype x, gentype y);
```

计算值 r，使得 r = x - n*y，其中 n 是最接近 x/y 精确值的整数。如果最接近 x/y 的整数有两个，n 应为偶数。如果 r 为零，则赋予与 x 相同的符号。

### remquo
```c
gentype remquo(gentype x, gentype y, intn *quo);
```

remquo 函数计算值 r，使得 r = x - k*y，其中 k 是最接近 x/y 精确值的整数。如果最接近 x/y 的整数有两个，k 应为偶数。如果 r 为零，则赋予与 x 相同的符号。这与 remainder 函数返回的值相同。remquo 还至少计算 x/y 的整数商的低七位，并赋予该值与 x/y 相同的符号。它将该带符号值存储在 quo 指向的对象中。

### rint
```c
gentype rint(gentype x);
```

以浮点格式舍入到整数值（使用舍入到最近偶数舍入模式）。有关舍入模式的描述，请参阅舍入模式部分。

### round
```c
gentype round(gentype x);
```

返回最接近 x 的整数值，对于恰好位于中间的情况，远离零舍入，而不考虑当前舍入方向。

