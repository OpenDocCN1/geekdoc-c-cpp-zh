

```
if (math_errhandling & MATH_ERREXCEPT) {
    feclearexcept(FE_ALL_EXCEPT);
}
errno = 0;
result = sinh(x);
if ((math_errhandling & MATH_ERRNO) && errno != 0) {
    /* Handle range error */
} else if ((math_errhandling & MATH_ERREXCEPT) &&
           fetestexcept(FE_INVALID | FE_DIVBYZERO |
                        FE_OVERFLOW | FE_UNDERFLOW) != 0) {
    /* Handle range error */
}
}
/* Use result... */
```

### 6.2.8 不符合规范的代码示例 (pow())

此不符合规范的代码示例将 x 乘方 y：

```
#include <math.h>
void func(double x, double y) {
    double result;
    result = pow(x, y);
}
```

此代码可能会产生域错误，如果 x 为负且 y 不是整数值，或者 x 为 0 且 y 为 0。如果 x 为 0 且 y 为负，可能会发生域错误或极点错误，如果结果无法表示为 double，则可能发生范围错误。

### 6.2.9 符合规范的解决方案 (pow())

因为 pow() 函数可能会产生域错误、极点错误和范围错误，程序员必须先检查 x 和 y 是否在适当的域内且不会产生极点错误，然后检测是否发生范围错误并相应处理：

```
#include <math.h>
#include <fenv.h>
#include <errno.h>
void func(double x, double y) {
    double result;
    if (((x == 0.0f) && islessequal(y, 0.0)) || isless(x, 0.0)) {
        /* Handle domain or pole error */
    }
    {
#pragma STDC FENV_ACCESS ON
    if (math_errhandling & MATH_ERREXCEPT) {
        feclearexcept(FE_ALL_EXCEPT);
    }
    errno = 0;

    result = pow(x, y);

    if ((math_errhandling & MATH_ERRNO) && errno != 0) {
        /* Handle error */
    } else if ((math_errhandling & MATH_ERREXCEPT) &&
               fetestexcept(FE_INVALID | FE_DIVBYZERO |
                            FE_OVERFLOW | FE_UNDERFLOW) != 0) {
        /* Handle range error */
    }
    }

    /* Use result... */
}
```

### 6.2.10 不符合规范的代码示例 (asin(), 非规格化数)

此不符合规范的代码示例确定 x 的反正弦：

```
#include <math.h>

void func(float x) {
    float result = asin(x);
    /* ... */
}
```

### 6.2.11 符合规范的解决方案 (asin(), 非规格化数)

因为此函数没有域错误但可能有范围错误，程序员必须检测范围错误并相应处理：

```
#include <math.h>
#include <fenv.h>
#include <errno.h>
void func(float x) {
    float result;

    {
#pragma STDC FENV_ACCESS ON
    if (math_errhandling & MATH_ERREXCEPT) {
        feclearexcept(FE_ALL_EXCEPT);
    }
    }
    errno = 0;
    result = asin(x);
    if ((math_errhandling & MATH_ERRNO) && errno != 0) {
        /* Handle range error */
    } else if ((math_errhandling & MATH_ERREXCEPT) &&
               fetestexcept(FE_INVALID | FE_DIVBYZERO |
                            FE_OVERFLOW | FE_UNDERFLOW) != 0) {
        /* Handle range error */
    }
    /* Use result... */
}
```

### 6.2.12 风险评估

未能防止或检测数学函数中的域错误和范围错误可能会导致意外结果。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| FLP32-C | 中等 | 可能 | 中等 | P8 | L2 |

### 6.2.13 相关指南

| CERT C 安全编码标准 | FLP03-C. 检测并处理浮点错误 |
|---|---|
| MITRE CWE | CWE-682, 计算不正确 |

### 6.2.14 参考文献

| [ISO/IEC 9899:2011] | 7.3.2，“约定” 7.12.1，“错误条件的处理” F.10.7，“余数函数” |
|---|---|
| [IEEE 754 2006] | |
| [Plum 1985] | 规则 2-2 |
| [Plum 1989] | 主题 2.10，“conv—转换和溢出” |
| [UNIX 1992] | 系统 V 接口定义 (SVID3) |

## 6.3 FLP34-C. 确保浮点转换在新类型的范围内

如果要将浮点值转换为范围和精度较小的浮点值或整数类型，或者要将整数类型转换为浮点类型，则该值必须在目标类型中可表示。

C 标准，6.3.1.4，第 1 段 [ISO/IEC 9899:2011] 规定，

> 当有限的实浮点类型值转换为除 `_Bool` 以外的整数类型时，小数部分被丢弃（即，值向零截断）。如果整数部分的值无法由整数类型表示，则行为是未定义的。

同一子句的第 2 段规定，

> 当整数类型的值转换为实浮点类型时，如果被转换的值可以在新类型中精确表示，则保持不变。如果被转换的值在可表示值的范围内但无法精确表示，则结果是最近的更高或更低的可表示值，以实现定义的方式选择。如果被转换的值超出可表示值的范围，则行为是未定义的。

并且子句 6.3.1.5，第 1 段规定，

> 当实浮点类型的值转换为实浮点类型时，如果被转换的值可以在新类型中精确表示，则保持不变。如果被转换的值在可表示值的范围内但无法精确表示，则结果是最近的更高或更低的可表示值，以实现定义的方式选择。如果被转换的值超出可表示值的范围，则行为是未定义的。

参见未定义行为 17 和 18。

此规则不适用于支持带符号无穷大的实现（例如 IEEE 754）上的浮点类型降级，因为所有值都在范围内。

### 6.3.1 不符合规范的代码示例 (float 到 int)

如果 `f_a` 的整数部分无法表示为整数，此不符合规范的代码示例会导致未定义行为：

```
void func(float f_a) {
    int i_a;
    /* Undefined if the integral part of f_a cannot be represented.
    */
    i_a = f_a;
}
```

### 6.3.2 符合规范的解决方案 (float 到 int)

此符合规范的解决方案在执行赋值之前测试以确保浮点值可以放入 int 变量中：

```
#include <float.h>
#include <limits.h>
#include <math.h>
#include <stddef.h>
#include <stdint.h>

extern size_t popcount(uintmax_t); /* See INT35-C */
#define PRECISION(umax_value) popcount(umax_value)

void func(float f_a) {
    int i_a;

    if (PRECISION(INT_MAX) < log2f(fabsf(f_a)) ||
        (f_a != 0.0F && fabsf(f_a) < FLT_MIN)) {
        /* Handle error */
    } else {
        i_a = f_a;
    }
}
```

### 6.3.3 不符合规范的代码示例 (缩小转换)

此不符合规范的代码示例尝试执行可能导致截断超出目标类型范围的值的转换：

```
void func(double d_a, long double big_d) {
    double d_b = (float)big_d;
    float f_a = (float)d_a;
    float f_b = (float)big_d;
}
```

由于这些转换，d_a 可能超出 float 可表示的值范围，或者 big_d 可能超出可表示为 float 或 double 的值范围。如果是这种情况，在不支持附录 F，“IEC 60559 浮点算术”的实现上，结果是未定义的。

### 6.3.4 符合规范的解决方案 (缩小转换)

此符合规范的解决方案检查要存储的值是否可以在新类型中表示：

```
#include <float.h>
#include <math.h>

void func(double d_a, long double big_d) {
  double d_b;
  float f_a;
  float f_b;

  if (isgreater(fabs(d_a), FLT_MAX) ||
      isless(fabs(d_a), FLT_MIN)) {
    /* Handle error */
  } else {
    f_a = (float)d_a;
  }
  if (isgreater(fabsl(big_d), FLT_MAX) ||
      isless(fabsl(big_d), FLT_MIN)) {
    /* Handle error */
  } else {
    f_b = (float)big_d;
  }
  if (isgreater(fabsl(big_d), DBL_MAX) ||
      isless(fabsl(big_d), DBL_MIN)) {
    /* Handle error */
  } else {
    d_b = (double)big_d;
  }
}
```

### 6.3.5 风险评估

将浮点值转换为范围和精度较小的浮点值或整数类型，或将整数类型转换为浮点类型，可能会导致无法在目标类型中表示的值，并且在不支持附录 F 的实现上是未定义行为。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| FLP34-C | 低 | 不太可能 | 低 | P3 | L3 |

