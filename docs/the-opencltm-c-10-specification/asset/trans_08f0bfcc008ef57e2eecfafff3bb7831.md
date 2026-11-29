
实现；但是，实现不负责在进入内核之前重新清除标志或将异常掩码重置为默认值。也就是说，不检查标志或启用陷阱的内核可以预期其算术运算不会触发陷阱。检查标志或启用陷阱的内核负责在将控制权返回给实现之前清除标志状态并禁用所有陷阱。底层工作项（以及任何附带的局浮点状态）是否以及何时被重用是由实现定义的。

表达式 math_errorhandling 和 MATH_ERR_EXCEPT 保留供本标准使用，但未定义。使用浮点异常支持扩展本规范的实现应依据 ISO/IEC 9899:TC2 定义 math_errorhandling 和 MATH_ERR_EXCEPT。

## 4.4. 以 ULP 表示的相对误差

本节讨论以 ulp（最后一位单位）定义的最大相对误差。加法、减法、乘法、融合乘加以及整数与单精度浮点格式之间的转换符合 IEEE 754 标准，因此是正确的舍入。浮点格式之间的转换以及*转换库*一节中指定的显式转换必须正确舍入。

ULP 定义如下：

如果 x 是位于两个有限连续浮点数 a 和 b 之间但不等于其中任何一个的实数，则 ulp(x) = |b - a|；否则，ulp(x) 是离 x 最近的两个不相等有限浮点数之间的距离。此外，ulp(NaN) 为 NaN。

*出处：经 Jean-Michel Muller 同意采用此定义，并对零处的行为作了轻微澄清。*

Jean-Michel Muller. 论 ulp(x) 的定义. RR-5504, INRIA. 2005, pp.16. <inria-00070503> 当前托管于 https://hal.inria.fr/inria-00070503/document.

单精度内置数学函数的 ULP 值 [31] 表描述了以 ULP 值给出的单精度浮点运算的最小精度。用于计算算术运算 ULP 值的参考值是无限精确的结果。

表 35. 单精度内置数学函数的 ULP 值

| 函数 | 最小精度 - ULP 值 [32] |
| --- | --- |
| x + y | 正确舍入 |
| x - y | 正确舍入 |
| x * y | 正确舍入 |
| 1.0 / x | <= 2.5 ulp |
| x / y | <= 2.5 ulp |
| acos | <= 4 ulp |
| acospi | <= 5 ulp |
| asin | <= 4 ulp |
| asinpi | <= 5 ulp |
| atan | <= 5 ulp |
| atan2 | <= 6 ulp |
| atanpi | <= 5 ulp |
| atan2pi | <= 6 ulp |
| acosh | <= 4 ulp |
| asinh | <= 4 ulp |
| atanh | <= 5 ulp |
| cbrt | <= 2 ulp |
| ceil | 正确舍入 |
| copysign | 0 ulp |
| cos | <= 4 ulp |
| cosh | <= 4 ulp |
| cospi | <= 4 ulp |
| erfc | <= 16 ulp |
| erf | <= 16 ulp |
| exp | <= 3 ulp |
| exp2 | <= 3 ulp |
| exp10 | <= 3 ulp |
| expm1 | <= 3 ulp |
| fabs | 0 ulp |
| fdim | 正确舍入 |
| floor | 正确舍入 |
| fma | 正确舍入 |
| fmax | 0 ulp |
| fmin | 0 ulp |
| fmod | 0 ulp |
| fract | 正确舍入 |
| frexp | 0 ulp |
| hypot | <= 4 ulp |
| ilogb | 0 ulp |
| ldexp | 正确舍入 |
| log | <= 3 ulp |
| log2 | <= 3 ulp |
| log10 | <= 3 ulp |
| log1p | <= 2 ulp |
| logb | 0 ulp |
| mad | 实现为正确舍入的 fma，或实现为乘法后接加法，两者均为正确舍入 |
| maxmag | 0 ulp |
| minmag | 0 ulp |
| modf | 0 ulp |
| nan | 0 ulp |
| nextafter | 0 ulp |
| pow(x, y) | <= 16 ulp |
| pown(x, y) | <= 16 ulp |
| powr(x, y) | <= 16 ulp |
| remainder | 0 ulp |
| remquo | 0 ulp |
| rint | 正确舍入 |
| rootn | <= 16 ulp |
| round | 正确舍入 |
| rsqrt | <= 2 ulp |
| sin | <= 4 ulp |
| sincos | 正弦和余弦值 <= 4 ulp |
| sinh | <= 4 ulp |
| sinpi | <= 4 ulp |
| sqrt | <= 3 ulp |
| tan | <= 5 ulp |
| tanh | <= 5 ulp |
| tanpi | <= 6 ulp |
| tgamma | <= 16 ulp |
| trunc | 正确舍入 |
| native_math::cos | 实现定义 |
| native_math::divide | 实现定义 |
| native_math::exp | 实现定义 |
| native_math::exp2 | 实现定义 |
| native_math::exp10 | 实现定义 |
| native_math::log | 实现定义 |
| native_math::log2 | 实现定义 |
| native_math::log10 | 实现定义 |
| native_math::powr | 实现定义 |
| native_math::recip | 实现定义 |
| native_math::rsqrt | 实现定义 |
| native_math::sin | 实现定义 |
| native_math::sqrt | 实现定义 |
| native_math::tan | 实现定义 |

嵌入式配置下单精度内置数学函数的 ULP 值表描述了以 ULP 值给出的嵌入式配置下单精度浮点运算的最小精度。用于计算算术运算 ULP 值的参考值是无限精确的结果。

*表 36. 嵌入式配置下单精度内置数学函数的 ULP 值*

| 函数 | 最小精度 - ULP 值 [32] |
| --- | --- |
| x + y | 正确舍入 |
| x - y | 正确舍入 |
| x * y | 正确舍入 |
| 1.0 / x | <= 3 ulp |
| x / y | <= 3 ulp |
| acos | <= 4 ulp |
| acospi | <= 5 ulp |
| asin | <= 4 ulp |
| asinpi | <= 5 ulp |
| atan | <= 5 ulp |
| atan2 | <= 6 ulp |
| atanpi | <= 5 ulp |
| atan2pi | <= 6 ulp |
| acosh | <= 4 ulp |
| asinh | <= 4 ulp |
| atanh | <= 5 ulp |
| cbrt | <= 4 ulp |
| ceil | 正确舍入 |
| copysign | 0 ulp |
| cos | <= 4 ulp |
| cosh | <= 4 ulp |
| cospi | <= 4 ulp |
| erfc | <= 16 ulp |
| erf | <= 16 ulp |
| exp | <= 4 ulp |
| exp2 | <= 4 ulp |
| exp10 | <= 4 ulp |
| expm1 | <= 4 ulp |
| fabs | 0 ulp |
| fdim | 正确舍入 |
| floor | 正确舍入 |
| fma | 正确舍入 |
| fmax | 0 ulp |
| fmin | 0 ulp |
| fmod | 0 ulp |
| fract | 正确舍入 |
| frexp | 0 ulp |
| hypot | <= 4 ulp |
| ilogb | 0 ulp |
| ldexp | 正确舍入 |
| log | <= 4 ulp |
| log2 | <= 4 ulp |
| log10 | <= 4 ulp |
| log1p | <= 4 ulp |
| logb | 0 ulp |
| mad | 允许任意值（无限 ulp） |
| maxmag | 0 ulp |
| minmag | 0 ulp |
| modf | 0 ulp |
| nan | 0 ulp |
| nextafter | 0 ulp |
| pow(x, y) | <= 16 ulp |
| pown(x, y) | <= 16 ulp |
| powr(x, y) | <= 16 ulp |
| remainder | 0 ulp |
| remquo | 0 ulp |
| rint | 正确舍入 |
| rootn | <= 16 ulp |
| round | 正确舍入 |
| rsqrt | <= 4 ulp |
| sin | <= 4 ulp |
| sincos | 正弦和余弦值 <= 4 ulp |
| sinh | <= 4 ulp |
| sinpi | <= 4 ulp |
| sqrt | <= 4 ulp |
| tan | <= 5 ulp |
| tanh | <= 5 ulp |
| tanpi | <= 6 ulp |
| tgamma | <= 16 ulp |
| trunc | 正确舍入 |
| half_cos | <= 8192 ulp |
| half_divide | <= 8192 ulp |
| half_exp | <= 8192 ulp |
| half_exp2 | <= 8192 ulp |
| half_exp10 | <= 8192 ulp |
| half_log | <= 8192 ulp |
| half_log2 | <= 8192 ulp |
| half_log10 | <= 8192 ulp |
| half_powr | <= 8192 ulp |
| half_recip | <= 8192 ulp |
| half_rsqrt | <= 8192 ulp |
| half_sin | <= 8192 ulp |
| half_sqrt | <= 8192 ulp |
| half_tan | <= 8192 ulp |
| native_math::cos | 实现定义 |
| native_math::divide | 实现定义 |
| native_math::exp | 实现定义 |
| native_math::exp2 | 实现定义 |
| native_math::exp10 | 实现定义 |
| native_math::log | 实现定义 |
| native_math::log2 | 实现定义 |
| native_math::log10 | 实现定义 |
| native_math::powr | 实现定义 |
| native_math::recip | 实现定义 |
| native_math::rsqrt | 实现定义 |
| native_math::sin | 实现定义 |
| native_math::sqrt | 实现定义 |
| native_math::tan | 实现定义 |

在编译或构建 OpenCL 程序时指定 -cl-unsafe-math-optimizations 编译器选项的情况下，带有不安全数学优化的单精度内置数学函数的 ULP 值表描述了常用单精度浮点运算以 ULP 值给出的最小精度。对于派生实现，推导中使用的运算本身可以根据带有不安全数学优化的单精度内置数学函数的 ULP 值表进行放宽。指定 -cl-unsafe-math-optimizations 编译器选项时，带有不安全数学优化的单精度内置数学函数的 ULP 值表中未定义的数学函数的最小精度，在完整配置下运行时如单精度内置数学函数的 ULP 值表所定义，在嵌入式配置下运行时如嵌入式配置下单精度内置数学函数的 ULP 值表所定义。用于计算算术运算 ULP 值的参考值是无限精确的结果。

表 37. 完整配置和嵌入式配置下带有不安全数学优化的单精度内置数学函数的 ULP 值

| 函数 | 最小精度 - ULP 值 [32] |
| --- | --- |
| 1.0 / x | 完整配置下，x 在 2^-126 到 2^126 的范围内时 <= 2.5 ulp；嵌入式配置下 <= 3 ulp。 |
| x / y | 完整配置下，x 在 2^-62 到 2^62 的范围内且 y 在 2^-62 到 2^62 的范围内时 <= 2.5 ulp；嵌入式配置下 <= 3 ulp。 |
| acos(x) | <= 4096 ulp |
| acospi(x) | 实现为 acos(x) * M_PI_F。对于非派生实现，误差 <= 8192 ulp。 |
| asin(x) | <= 4096 ulp |
| asinpi(x) | 实现为 asin(x) * M_PI_F。对于非派生实现，误差 <= 8192 ulp。 |
| atan(x) | <= 4096 ulp |
| atan2(y, x) | 当 x > 0 时实现为 atan(y/x)，当 x < 0 且 y > 0 时实现为 atan(y/x) + M_PI_F，当 x < 0 且 y < 0 时实现为 atan(y/x) - M_PI_F。 |
| atanpi(x) | 实现为 atan(x) * M_1_PI_F。对于非派生实现，误差 <= 8192 ulp。 |
