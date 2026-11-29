
```c
#define DBL_DIG          15
#define DBL_MANT_DIG     53
#define DBL_MAX_10_EXP   +308
#define DBL_MAX_EXP      +1024
#define DBL_MIN_10_EXP   -307
#define DBL_MIN_EXP      -1021
#define DBL_MAX          0x1.fffffffffffffp1023
#define DBL_MIN          0x1.0p-1022
#define DBL_EPSILON      0x1.0p-52
```

下面列表中给出的宏名必须使用指定的值。这些常量表达式适合在 `#if` 预处理指令中使用。

下表描述了上述在 OpenCL C++ 库中给出的内置宏名，以及应用程序可用的相应宏名。

*表 23. 双精度内置宏*

| OpenCL C++ 中的宏 | 应用程序可用的宏 |
| --- | --- |
| DBL_DIG | CL_DBL_DIG |
| DBL_MANT_DIG | CL_DBL_MANT_DIG |
| DBL_MAX_10_EXP | CL_DBL_MAX_10_EXP |
| DBL_MAX_EXP | CL_DBL_MAX_EXP |
| DBL_MIN_10_EXP | CL_DBL_MIN_10_EXP |
| DBL_MIN_EXP | CL_DBL_MIN_EXP |
| DBL_MAX | CL_DBL_MAX |
| DBL_MIN | CL_DBL_MIN |
| DBL_EPSILON | CL_DBL_EPSILON |

如果支持半精度算术运算，则可以使用以下用于半精度浮点数的宏和常量：

```c
#define HALF_DIG          3
#define HALF_MANT_DIG     11
#define HALF_MAX_10_EXP   +4
#define HALF_MAX_EXP      +16
#define HALF_MIN_10_EXP   -4
#define HALF_MIN_EXP      -13
#define HALF_RADIX        2
#define HALF_MAX          0x1.ffcp15h
#define HALF_MIN          0x1.0p-14h
#define HALF_EPSILON      0x1.0p-10h
```

下面列表中给出的宏名必须使用指定的值。这些常量表达式适合在 `#if` 预处理指令中使用。

下表描述了上述在 OpenCL C++ 库中给出的内置宏名，以及应用程序可用的相应宏名。

**表 24. 半精度内置宏**

| OpenCL C++ 中的宏 | 应用程序可用的宏 |
|---|---|
| HALF_DIG | CL_HALF_DIG |
| HALF_MANT_DIG | CL_HALF_MANT_DIG |
| HALF_MAX_10_EXP | CL_HALF_MAX_10_EXP |
| HALF_MAX_EXP | CL_HALF_MAX_EXP |
| HALF_MIN_10_EXP | CL_HALF_MIN_10_EXP |
| HALF_MIN_EXP | CL_HALF_MIN_EXP |
| HALF_RADIX | CL_HALF_RADIX |
| HALF_MAX | CL_HALF_MAX |
| HALF_MIN | CL_HALF_MIN |
| HALF_EPSILON | CL_HALF_EPSILON |

可以使用以下符号常量。它们的值类型为 float，并且在单精度浮点数的精度范围内是准确的。

**表 25. 单精度符号常量**

| 常量名 | 描述 |
|---|---|
| MAXFLOAT | 最大非无穷单精度浮点数的值。 |
| HUGE_VALF | 一个正的 float 常量表达式。`HUGE_VALF` 求值为正无穷。用作内置数学函数返回的错误值。 |
| INFINITY | 一个表示正无穷或无符号无穷的 float 类型常量表达式。 |
| NAN | 一个表示静默 NaN 的 float 类型常量表达式。 |

如果设备支持双精度，则还可以使用以下符号常量：

**表 26. 双精度符号常量**

| 常量名 | 描述 |
|---|---|
| HUGE_VAL | 一个正的 double 常量表达式。`HUGE_VAL` 求值为正无穷。用作内置数学函数返回的错误值。 |

## 3.26.5. 整数宏与限制

下面列表中给出的宏名必须使用指定的值。这些值都应是适合在 `#if` 预处理指令中使用的常量表达式。

```c
#define CHAR_BIT      8
#define CHAR_MAX      SCHAR_MAX
#define CHAR_MIN      SCHAR_MIN
#define INT_MAX       2147483647
#define INT_MIN       (-2147483647 - 1)
#define LONG_MAX      0x7fffffffffffffffL
#define LONG_MIN      (-0x7fffffffffffffffL - 1)
#define SCHAR_MAX     127
#define SCHAR_MIN     (-127 - 1)
#define SHRT_MAX      32767
#define SHRT_MIN      (-32767 - 1)
#define UCHAR_MAX     255
#define USHRT_MAX     65535
#define UINT_MAX      0xffffffff
#define ULONG_MAX     0xffffffffffffffffUL
```

下表描述了上述在 OpenCL C++ 库中给出的内置宏名，以及应用程序可用的相应宏名。

*表 27. 整数内置宏*

| OpenCL C++ 中的宏 | 应用程序可用的宏 |
| --- | --- |
| CHAR_BIT | CL_CHAR_BIT |
| CHAR_MAX | CL_CHAR_MAX |
| CHAR_MIN | CL_CHAR_MIN |
| INT_MAX | CL_INT_MAX |
| INT_MIN | CL_INT_MIN |
| LONG_MAX | CL_LONG_MAX |
| LONG_MIN | CL_LONG_MIN |
| SCHAR_MAX | CL_SCHAR_MAX |
| SCHAR_MIN | CL_SCHAR_MIN |
| SHRT_MAX | CL_SHRT_MAX |
| SHRT_MIN | CL_SHRT_MIN |
| UCHAR_MAX | CL_UCHAR_MAX |
| USHRT_MAX | CL_USHRT_MAX |
| UINT_MAX | CL_UINT_MAX |
| ULONG_MAX | CL_ULONG_MAX |

## 3.27. 数学常量库

OpenCL C++ 实现了数学常量库。该库的目的是为 half、float 和 double 数据类型提供常用常量。

### 3.27.1. 头文件 `<opencl_math_constants>` 概要

```cpp
namespace cl
{
template<class T> class math_constants;

#ifdef cl_khr_fp16
#define M_E_H           see below
#define M_LOG2E_H       see below
#define M_LOG10E_H      see below
#define M_LN2_H         see below
#define M_LN10_H        see below
#define M_PI_H          see below
#define M_PI_2_H        see below
#define M_PI_4_H        see below
#define M_1_PI_H        see below
#define M_2_PI_H        see below
#define M_2_SQRTPI_H    see below
#define M_SQRT2_H       see below
#define M_SQRT1_2_H     see below

template<> class math_constants<half>;
template<> class math_constants<half2>;
template<> class math_constants<half3>;
template<> class math_constants<half4>;
template<> class math_constants<half8>;
template<> class math_constants<half16>;
#endif

#define M_E_F           see below
#define M_LOG2E_F       see below
#define M_LOG10E_F      see below
#define M_LN2_F         see below
#define M_LN10_F        see below
#define M_PI_F          see below
#define M_PI_2_F        see below
#define M_PI_4_F        see below
#define M_1_PI_F        see below
#define M_2_PI_F        see below
#define M_2_SQRTPI_F    see below
#define M_SQRT2_F       see below
#define M_SQRT1_2_F     see below

template<> class math_constants<float>;
template<> class math_constants<float2>;
template<> class math_constants<float3>;
template<> class math_constants<float4>;
template<> class math_constants<float8>;
template<> class math_constants<float16>;

#ifdef cl_khr_fp64
#define M_E             see below
#define M_LOG2E         see below
#define M_LOG10E        see below
#define M_LN2        see below
#define M_LN10       see below
#define M_PI         see below
#define M_PI_2       see below
#define M_PI_4       see below
#define M_1_PI       see below
#define M_2_PI       see below
#define M_2_SQRTPI   see below
#define M_SQRT2      see below
#define M_SQRT1_2    see below

template<> class math_constants<double>;
template<> class math_constants<double2>;
template<> class math_constants<double3>;
template<> class math_constants<double4>;
template<> class math_constants<double8>;
template<> class math_constants<double16>;
#endif

template<class T>
constexpr T e_v = math_constants<T>::e();
template<class T>
constexpr T log2e_v = math_constants<T>::log2e();
template<class T>
constexpr T log10e_v = math_constants<T>::log10e();
template<class T>
constexpr T ln2_v = math_constants<T>::ln2();
template<class T>
constexpr T ln10_v = math_constants<T>::ln10();
template<class T>
constexpr T pi_v = math_constants<T>::pi();
template<class T>
constexpr T pi_2_v = math_constants<T>::pi_2();
template<class T>
constexpr T pi_4_v = math_constants<T>::pi_4();
template<class T>
constexpr T one_pi_v = math_constants<T>::one_pi();
template<class T>
constexpr T two_pi_v = math_constants<T>::two_pi();
template<class T>
constexpr T two_sqrtpi_v = math_constants<T>::two_sqrtpi();
template<class T>
constexpr T sqrt2_v = math_constants<T>::sqrt2();
template<class T>
constexpr T sqrt1_2_v = math_constants<T>::sqrt1_2();

}
```
