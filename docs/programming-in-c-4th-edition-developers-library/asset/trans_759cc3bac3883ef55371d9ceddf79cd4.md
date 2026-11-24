

```
int atoi (s)
```

将 s 指向的字符串转换为 int，并返回结果。

```
int atol (s)
```

将 s 指向的字符串转换为 long int，并返回结果。

```
int atoll (s)
```

将 s 指向的字符串转换为 long long int，并返回结果。

```
double strtod (s, end)
```

将 s 转换为 double，并返回结果。一个指向终止扫描的字符的指针将存储在 end 所指向的字符指针中，前提是 end 不是空指针。

例如，代码

单击此处查看代码图像

```
#include <stdlib.h>
...
char   buffer[] = " 123.456xyz", *end;
double value;
...
value = strtod (buffer, &end);
```

其效果是将值 123.456 存储在 value 中。字符指针变量 end 被 strtod 设置为指向 buffer 中终止扫描的字符。在此示例中，它被设置为指向字符 'x'。

```
float strtof (s, end)
```

与 strtod 类似，但将其参数转换为 float。

单击此处查看代码图像

```
long int strtol (s, end, base)
```

将 s 转换为 long int，并返回结果。base 是介于 2 和 36 之间（包含）的整数基数。整数根据指定的基数进行解释。如果 base 为 0，则整数可以表示为基数 10、八进制（前导 0）或十六进制（前导 0x 或 0X）。如果 base 为 16，则值可以可选地带有前导 0x 或 0X。

一个指向终止扫描的字符的指针将存储在 end 所指向的字符指针中，前提是 end 不是空指针。

```
long double strtold (s, end)
```

与 strtod 类似，但将其参数转换为 long double。

单击此处查看代码图像

```
long long int strtoll (s, end, base)
```

与 strtol 类似，但返回 long long int。

单击此处查看代码图像

```
unsigned long int strtoul (s, end, base)
```

将 s 转换为 unsigned long int，并返回结果。其余参数的解释与 strtol 相同。

单击此处查看代码图像

```
unsigned long long int strtoull (s, end, base)
```

将 s 转换为 unsigned long long int，并返回结果。其余参数的解释与 strtol 相同。

## 动态内存分配函数

以下函数可用于动态分配和释放内存。对于这些函数中的每一个，n 和 size 表示 size_t 类型的整数，pointer 表示 void 指针。要使用这些函数，请在程序中包含以下行：

```
#include <stdlib.h>
```

```
void *calloc (n, size)
```

为 n 个数据项分配连续空间，每个数据项的长度为 size 字节。分配的空间最初全部设置为零。成功时，返回指向分配空间的指针；失败时，返回空指针。

```
void free (pointer)
```

释放由 pointer 指向的内存块，该内存块之前由 calloc()、malloc() 或 realloc() 调用分配。

```
void *malloc (size)
```

分配 size 字节的连续空间，如果成功，则返回指向分配块开头的指针，否则返回空指针。

单击此处查看代码图像

```
void *realloc (pointer, size)
```

将先前分配的块的大小更改为 size 字节，返回指向新块（可能已移动）的指针，如果发生错误则返回空指针。

## 数学函数

以下列表标识了数学函数。要使用这些例程，请在程序中包含以下语句：

```
#include <math.h>
```

标准头文件 <tgmath.h> 定义了类型泛型宏，可用于调用数学或复数数学库中的函数，而无需担心参数类型。例如，您可以根据参数类型和返回类型使用六个不同的平方根函数：

- double sqrt (double x)
- float sqrtf (float x)
- long double sqrtl (long double x)
- double complex csqrt (double complex x)
- float complex csqrtf (float complex f)
- long double complex csqrtl (long double complex)

无需担心所有六个函数，您可以包含 <tgmath.h> 而不是 <math.h> 和 <complex.h>，只需使用名为 sqrt 的函数的“泛型”版本。<tgmath.h> 中定义的相应宏可确保调用正确的函数。

回到 <math.h>，以下宏可用于测试作为参数给出的浮点值的特定属性：

```
int fpclassify (x)
```

将 x 分类为 NaN (FP_NAN)、无穷大 (FP_INFINITE)、正常 (FP_NORMAL)、次正常 (FP_SUBNORMAL)、零 (FP_ZERO) 或其他实现定义的类别；每个 FP_... 值在 math.h 中定义。

```
int isfinite (x)
```

x 是否表示有限值？

```
int isinf (x)
```

x 是否表示无穷大值？

```
int isgreater (x, y)
```

x > y 吗？

```
int isgreaterequal (x, y)
```

x >= y 吗？

```
int islessequal (x, y)
```

x <= y 吗？

```
int islessgreater (x, y)
```

x < y 还是 x > y？

```
int isnan (x)
```

x 是否为 NaN（即不是数字）？

```
int isnormal (x)
```

x 是否为正常值？

```
int isunordered (x, y)
```

x 和 y 是否无序（例如，其中一个或两个可能是 NaN）？

```
int signbit (x)
```

x 的符号是否为负？

在以下函数列表中，x、y 和 z 的类型为 double，r 是以弧度表示的角度且类型为 double，n 为 int。

有关这些函数如何报告错误的更多信息，请查阅您的文档。

- 数学库包含接受并返回 float、double 和 long double 值的数学函数的 float、double 和 long double 版本。此处总结了 double 版本。float 版本的名称相同，末尾带有 f（例如 acosf）。long double 版本的末尾带有 l（例如 acosl）。

```
double acos (x)
```

返回 x 的反余弦，作为以弧度表示的角度，范围为 [0, π]。x 的范围为 [-1, 1]。

```
double acosh (x)
```

返回 x 的双曲反余弦，x >= 1。

```
double asin (x)
```

返回 x 的反正弦，作为以弧度表示的角度，范围为 [-π/2, π/2]。x 的范围为 [-1, 1]。

```
double asinh (x)
```

返回 x 的双曲反正弦。

```
double atan (x)
```

返回 x 的反正切，作为以弧度表示的角度，范围为 [-π/2, π/2]。

```
double atanh (x)
```

返回 x 的双曲反正切，|x| ≤ 1。

```
double atan2 (y, x)
```

返回 y/x 的反正切，作为以弧度表示的角度，范围为 [-π, π]。

```
double ceil (x)
```

返回大于或等于 x 的最小整数值。注意，该值作为 double 返回。

```
double copysign (x, y)
```

返回一个值，其大小为 x 的大小，其符号为 y 的符号。

```
double cos (r)
```

返回 r 的余弦。

```
double cosh (x)
```

返回 x 的双曲余弦。

```
double erf (x)
```

计算并返回 x 的误差函数。

```
double erfc (x)
```

计算并返回 x 的互补误差函数。

```
double exp (x)
```

返回 e^x。

```
double expm1 (x)
```

返回 e^x - 1。

```
double fabs (x)
```

返回 x 的绝对值。

```
double fdim (x, y)
```

如果 x > y，则返回 x - y；否则返回 0。

```
double floor (x)
```

返回小于或等于 x 的最大整数值。注意，该值作为 double 返回。

```
double fma (x, y, z)
```

返回 (x * y) + z。

```
double fmax (x, y)
```

返回 x 和 y 的最大值。

```
double fmin (x, y)
```

返回 x 和 y 的最小值。

```
double fmod (x, y)
```

返回 x 除以 y 的浮点余数。结果的符号为 x 的符号。

```
double frexp (x, exp)
```

将 x 分解为归一化分数和 2 的幂。返回范围为 [1/2, 1] 的分数，并将指数存储在 exp 指向的整数中。如果 x 为零，则返回的值和存储的指数均为零。

```
double hypot (x, y)
```

返回 x² + y² 的平方根。

```
int ilogb (x)
```

将 x 的指数提取为有符号整数。

```
double ldexp (x, n)
```

返回 x × 2ⁿ。

```
double lgamma (x)
```

返回 x 的伽马函数绝对值的自然对数。

```
double log (x)
```

返回 x 的自然对数，x ≥ 0。

```
double logb (x)

