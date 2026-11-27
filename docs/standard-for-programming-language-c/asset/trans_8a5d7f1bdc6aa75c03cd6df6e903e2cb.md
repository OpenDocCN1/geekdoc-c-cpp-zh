
相位角是 theta。

## 26.5.8 复数超越函数

[复数超越函数]

```
template<class T> complex<T> acos(const complex<T>& x);
1 Returns: The complex arc cosine of x.
2 Remarks: Behaves the same as C function cacos, defined in 7.3.5.1.
template<class T> complex<T> asin(const complex<T>& x);
3 Returns: The complex arc sine of x.
4 Remarks: Behaves the same as C function casin, defined in 7.3.5.2.
template<class T> complex<T> atan(const complex<T>& x);
5 Returns: The complex arc tangent of x.
6 Remarks: Behaves the same as C function catan, defined in 7.3.5.3.
template<class T> complex<T> acosh(const complex<T>& x);
7 Returns: The complex arc hyperbolic cosine of x.
8 Remarks: Behaves the same as C function cacosh, defined in 7.3.6.1.
template<class T> complex<T> asinh(const complex<T>& x);
9 Returns: The complex arc hyperbolic sine of x.
10 Remarks: Behaves the same as C function casinh, defined in 7.3.6.2.
template<class T> complex<T> atanh(const complex<T>& x);
11 Returns: The complex arc hyperbolic tangent of x.
12 Remarks: Behaves the same as C function catanh, defined in 7.3.6.3.
template<class T> complex<T> cos(const complex<T>& x);
13 Returns: The complex cosine of x.
template<class T> complex<T> cosh(const complex<T>& x);
14 Returns: The complex hyperbolic cosine of x.
template<class T> complex<T> exp(const complex<T>& x);
15 Returns: The complex base-e exponential of x.
template<class T> complex<T> log(const complex<T>& x);
16 Returns: The complex natural (base-e) logarithm of x. For all x, imag(log(x)) lies in the interval
[-π, π], and when x is a negative real number, imag(log(x)) is π.
17 The branch cuts are along the negative real axis.
template<class T> complex<T> log10(const complex<T>& x);
18 Returns: The complex common (base-10) logarithm of x, defined as log(x) / log(10).
19 Remarks: The branch cuts are along the negative real axis.
template<class T> complex<T> pow(const complex<T>& x, const complex<T>& y);
template<class T> complex<T> pow(const complex<T>& x, const T& y);
template<class T> complex<T> pow(const T& x, const complex<T>& y);
```

Returns: 以 x 为底、y 为幂的复数幂，定义为 exp(y * log(x))。pow(0, 0) 返回的值由实现定义。

Remarks: 分支切割沿负实轴。

```
template<class T> complex<T> sin(const complex<T>& x);
```

Returns: x 的复数正弦。

```
template<class T> complex<T> sinh(const complex<T>& x);
```

Returns: x 的复数双曲正弦。

```
template<class T> complex<T> sqrt(const complex<T>& x);
```

Returns: x 的复数平方根，范围在右半平面内。如果参数是负实数，则返回的值位于正虚轴上。

Remarks: 分支切割沿负实轴。

```
template<class T> complex<T> tan(const complex<T>& x);
```

Returns: x 的复数正切。

```
template<class T> complex<T> tanh(const complex<T>& x);
```

Returns: x 的复数双曲正切。

## 26.5.9 其他重载

以下函数模板应具有其他重载：

| 参数 | 共轭 | 范数 |
| --- | --- | --- |
| 虚部 | 投影 | 实部 |

其他重载应足以确保：

- 1. 如果参数的类型是 long double，则它实际上被强制转换为 complex<long double>。
- 2. 否则，如果参数的类型是 double 或整数类型，则它实际上被强制转换为 complex<double>。
- 3. 否则，如果参数的类型是 float，则它实际上被强制转换为 complex<float>。

函数模板 pow 应具有其他重载，足以确保，对于至少有一个参数类型为 complex<T> 的调用：

- 1. 如果任一参数的类型是 complex<long double> 或 long double，则两个参数实际上都被强制转换为 complex<long double>。
- 2. 否则，如果任一参数的类型是 complex<double>、double 或整数类型，则两个参数实际上都被强制转换为 complex<double>。
- 3. 否则，如果任一参数的类型是 complex<float> 或 float，则两个参数实际上都被强制转换为 complex<float>。

## 26.5.10 复数字面量后缀

本节描述用于构造复数字面量的字面量后缀。后缀 i、il 和 if 分别创建类型为 complex<double>、complex<long double> 和 complex<float> 的复数，其虚部由给定的字面量数表示，实部为零。

```
constexpr complex<long double> operator""il(long double d);
```

```
constexpr complex<long double> operator""il(unsigned long long d);
```

2 Returns: complex<long double>(0.0L, static_cast<long double>(d))。

```
constexpr complex<double> operator""i(long double d);
constexpr complex<double> operator""i(unsigned long long d);
```

3 Returns: complex<double>{0.0, static_cast<double>(d)}。

```
constexpr complex<float> operator""if(long double d);
constexpr complex<float> operator""if(unsigned long long d);
```

4 Returns: complex<float>{0.0f, static_cast<float>(d)}。

## 26.5.11 头文件 <complex> 概要

```
#include <complex>
```

1 头文件 <complex> 的行为就好像它只是包含头文件 <complex>。

## 26.6 随机数生成

1 本小节定义了一种生成（伪）随机数的设施。

2 除了少数实用工具外，还描述了四类实体：均匀随机位生成器、随机数引擎、随机数引擎适配器和随机数分布。这些分类适用于满足相应要求的类型、从这些类型实例化的对象，以及在实例化时生成此类类型的模板。[注意：这些实体的规定方式允许将任何均匀随机位生成器对象 e 作为参数绑定到任何随机数分布对象 d，从而生成一个零参数函数对象，例如由 bind(d,e) 给出。— 结束注意]

3 通过本小节指定的每个实体都有一个关联的算术类型（3.9.1），标识为 result_type。将 T 作为此类实体关联的 result_type，则该实体的特征如下：

- a) 如果 T 是 bool，则为布尔值或等效地为布尔类型；
- b) 否则，如果 numeric_limits<T>::is_integer 为真，则为整数值或等效地为整数类型；
- c) 否则为浮点值或等效地为实值。

如果是整数值，则实体还可以根据 numeric_limits<T>::is_signed 进一步描述为有符号或无符号。

4 除非另有说明，本小节中所有计算的描述均使用数学实数。

5 在整个本小节中，运算符 bitand、bitor 和 xor 分别表示相应的常规按位操作。此外：

- a) 运算符 shift 表示按位右移，高位填充为零值的位；
- b) 运算符 shiftl 表示按位左移，低位填充为零值的位，且结果始终对 2^w 取模。

### 26.6.1 要求

### 26.6.1.1 常规要求

1 在整个本小节 26.6 中，实例化模板的效果如下：

- a) 如果模板类型参数名为 Sseq，则除非相应的模板实参是未 cv 限定的且满足种子序列（26.6.1.2）的要求，否则未定义；
- b) 如果模板类型参数名为 URBG，则除非相应的模板实参是未 cv 限定的且满足均匀随机位生成器（26.6.1.3）的要求，否则未定义；
- c) 如果模板类型参数名为 `Engine`，则除非相应的模板实参是未 cv 限定的且满足随机数引擎（26.6.1.4）的要求，否则未定义；
- d) 如果模板类型参数名为 `RealType`，则除非相应的模板实参是未 cv 限定的且是 `float`、`double` 或 `long double` 之一，否则未定义；
- e) 如果模板类型参数名为 `IntType`，则除非相应的模板实参是未 cv 限定的且是 `short`、`int`、`long`、`long long`、`unsigned short`、`unsigned int`、`unsigned long` 或 `unsigned long long` 之一，否则未定义；
- f) 如果模板类型参数名为 `UIntType`，则除非相应的模板实参是未 cv 限定的且是 `unsigned short`、`unsigned int`、`unsigned long` 或 `unsigned long long` 之一，否则未定义。

2 在整个本小节 26.6 中，形式为“x 是某种特定类型的迭代器”的短语应解释为等同于更正式的要求：“x 是满足指定迭代器类型要求的类型的值”。

3 在整个本小节 26.6 中，任何可以用单个参数调用且满足本小节规定要求的构造函数都应声明为 explicit。

### 26.6.1.2 种子序列要求 [rand.req.seedseq]

1 *种子序列*是一个对象，它消耗一系列整数值数据，并根据消耗的数据生成请求数量的无符号整数值 i，0 <= i < 2^32。[注意：此类对象提供了一种避免复制随机数流的机制。例如，这在需要大量随机数引擎的应用中很有用。— 结束注意]

2 如果类 S 满足种子序列的要求，则表 102 中显示的表达式有效并具有指示的语义，并且 S 还满足本节 26.6.1.2 的所有其他要求。在该表和整个本节中：

- a) T 是 S 的关联 result_type 所命名的类型；
- b) q 是 S 的一个值，r 是 S 的一个可能为 const 的值；
- c) ib 和 ie 是具有至少 32 位无符号整数 value_type 的输入迭代器；
- d) rb 和 re 是具有至少 32 位无符号整数 value_type 的可变随机访问迭代器；
- e) ob 是一个输出迭代器；以及
- f) ii 是 initializer_list<T> 的一个值。

表 102 — 种子序列要求

| 表达式 | 返回类型 | 前置/后置条件 | 复杂度 |
| :--- | :--- | :--- | :--- |
| S::result_type | T | T 是（3.9.1）中至少 32 位的无符号整数类型。 | 编译时 |
| S() | | 创建一个种子序列，其初始状态与类型 S 的所有其他默认构造的种子序列相同。 | 常数 |
| S(ib, ie) | | 创建一个种子序列，其内部状态取决于提供的序列 [ib, ie) 的一些或所有位。 | O(ie - ib) |

