

complex binary-op (const complex& cmplx1, const complex& cmplx2)
complex binary-op (const complex& cmplx, const T& value)
complex binary-op (const complex& cmplx, const T& value)

- 所有形式都返回一个复数，其值为 binary-op 的结果。

- binary-op 可以是以下任意一个：
  - operator +
  - operator -
  - operator *
  - operator /

- 如果传递的是元素类型的标量值，则将其解释为实部，虚部具有其类型的默认值，对于基本类型，该值为 0。

bool comparison (const complex& cmplx1, const complex& cmplx2)
bool comparison (const complex& cmplx, const T& value)
bool comparison (const T& value, const complex& cmplx)

- 返回两个复数比较的结果，或复数与标量值比较的结果。

- comparison 可以是以下任意一个：
  - operator ==
  - operator !=

- 如果传递的是元素类型的标量值，则将其解释为实部，虚部具有其类型的默认值，对于基本类型，该值为 0。

- 注意，未提供 <、<=、> 和 >= 运算符。

## 超越函数

complex pow (const complex& base, const T& exp)
complex pow (const complex& base, const complex& exp)
complex pow (const T& base, const complex& exp)

- 所有形式都返回底数 base 的 exp 次幂的复数幂，定义为：
  - exp(exp*Log(base))

- 分支切割沿负实轴。

- pow(0, 0) 返回的值由实现定义。

complex exp (const complex& cmplx)

- 返回 cmplx 的复数底数 e 指数。

complex sqrt (const complex& cmplx)

- 返回 cmplx 在右半平面范围内的复数平方根。

- 如果参数是负实数，则返回的值位于正虚轴上。

- 分支切割沿负实轴。

complex log (const complex& cmplx)

- 返回 cmplx 的复数自然底数 e 对数。
- 当 cmplx 是负实数时，imag(log(cmplx)) 为 pi。
- 分支切割沿负实轴。

complex log10 (const complex& cmplx)

- 返回 cmplx 的复数以 10 为底的对数。
- 它等价于 log(cmplx)/log(10)。
- 分支切割沿负实轴。

- complex sin (const complex& cmplx)
- complex cos (const complex& cmplx)
- complex tan (const complex& cmplx)
- complex sinh (const complex& cmplx)
- complex cosh (const complex& cmplx)
- complex tanh (const complex& cmplx)
- complex asin (const complex& cmplx)
- complex acos (const complex& cmplx)
- complex atan (const complex& cmplx)
- complex asinh (const complex& cmplx)
- complex acosh (const complex& cmplx)
- complex atanh (const complex& cmplx)

- 这些操作返回 cmplx 上对应的复数三角函数运算。
- 反三角（逆）运算（即以 a 开头的那些）自 C++11 起可用。

## 17.3 全局数值函数

头文件 `<cmath>` 和 `<cstdlib>` 提供了从 C 继承的全局数值函数。表 17.11 和 17.12 列出了这些函数。⁹

| Function | Effect |
|---|---|
| pow() | 幂函数 |
| exp() | 指数函数 |
| sqrt() | 平方根 |
| log() | 自然对数 |
| log10() | 以 10 为底的对数 |
| sin() | 正弦 |
| cos() | 余弦 |
| tan() | 正切 |
| sinh() | 双曲正弦 |
| cosh() | 双曲余弦 |
| tanh() | 双曲正切 |
| asin() | 反正弦 |
| acos() | 反余弦 |
| atan() | 反正切 |
| atan2() | 商的反正切 |
| asinh() | 反双曲正弦（自 C++11 起） |
| acosh() | 反双曲余弦（自 C++11 起） |
| atanh() | 反双曲正切（自 C++11 起） |
| ceil() | 向上舍入到下一个整数值的浮点值 |
| floor() | 向下舍入到下一个整数值的浮点值 |
| fabs() | 浮点值的绝对值 |
| fmod() | 浮点值除法后的余数（取模） |
| frexp() | 将浮点值转换为分数部分和整数部分 |
| ldexp() | 将浮点值乘以 2 的整数幂 |
| modf() | 从浮点值中提取有符号整数部分和小数部分 |

表 17.11. 头文件 `<cmath>` 的函数

与 C 不同，C++ 为不同类型重载了一些操作，这使得 C 的一些数值函数过时了。例如，C 分别提供 `abs()`、`labs()`、`llabs()`、`fabs()`、`fabsl()` 和 `fabs1()` 来处理 `int`、`long`、`long long`、`double`、`float` 和 `long double` 的绝对值。在 C++ 中，`abs()` 被重载，因此您可以对所有这些数据类型使用 `abs()`。

⁹ 出于历史原因，某些数值函数定义在 `<cstdlib>` 中，而非 `<cmath>`。

| Function | Effect |
|---|---|
| abs() | int 值的绝对值 |
| labs() | long 的绝对值 |
| llabs() | long long 的绝对值（自 C++11 起） |
| div() | int 除法的商和余数 |
| ldiv() | long 除法的商和余数 |
| lldiv() | long long 除法的商和余数（自 C++11 起） |
| rand() | 随机值生成器（播种新序列） |
| srand() | 随机值生成器（序列的下一个数） |

表 17.12. 头文件 `<cstdlib>` 的数值函数

特别是，所有针对整型值的数值函数都针对 int、long 和 long long 类型进行了重载，而所有针对浮点型值的数值函数都针对 float、double 和 long double 类型进行了重载。

然而，这有一个重要的副作用：当您传递一个整型值，而仅存在多个浮点型重载时，表达式是歧义的：¹⁰

```
std::sqrt(7)        //AMBIGUOUS: sqrt( float), sqrt( double), or
                        //      sqrt( long double)?
```

相反，您必须编写

```
std::sqrt( 7.0)     // OK
```

或者，如果您使用变量，则必须编写

```
int x;
...
std::sqrt( float(x)) // OK
```

库厂商对该问题的处理方式完全不同：有些不提供重载，有些提供符合标准的行为（对所有浮点型进行重载），有些对所有数值类型进行重载，有些允许您通过预处理器在不同策略之间切换。因此，在实际中，歧义可能出现也可能不出现。为了编写可移植代码，您应始终以参数完全匹配的方式编写代码。

¹⁰ 感谢 David Vandevoorde 指出此问题。

## 17.4 Valarrays

自 C++98 起，C++ 标准库就提供了类 valarray 用于处理数值数组。

### Valarrays 的用途

valarray 是数学中线性值序列概念的一种表示。它具有一个维度，但您可以通过计算索引的特殊技术和强大的子集功能，获得更高维度的错觉。因此，valarray 可以作为向量和矩阵运算以及多项式方程组数学系统处理的基础，且性能良好。

从技术上讲，valarray 是从零开始按顺序编号元素的一维数组。它们提供了对一个或多个值数组中所有或部分值进行数值处理的能力。例如，您可以处理以下语句

```
z = a***x + b**x + c
```

其中 a、b、c、x 和 z 是包含数百个数值的数组。这样做的优势在于记法简单。

此外，处理过程性能良好，因为这些类提供了一些优化，可在处理整个语句时避免创建临时对象。这些优化基于 valarray 保证无别名的事实。也就是说，非 const valarray 的任何值都通过唯一路径访问。因此，对这些值的操作可以得到更好的优化，因为编译器不必考虑数据可能通过另一路径访问。

此外，特殊接口和辅助类提供了仅处理值数组的某个子集或进行某些多维处理的能力。这样一来，valarray 概念也有助于实现向量和矩阵运算及类。

### Valarrays 的问题

valarray 类的设计并不理想。事实上，没有人尝试确定最终规范是否有效。造成这种情况是因为没有人对这些类感到“负责”。将 valarray 引入 C++ 标准库的人在标准完成之前很久就离开了委员会。因此，valarray 很少被使用。

出于此原因以及由于本书篇幅较大，介绍类 valarray 的章节作为补充章节提供在 http://www.cppstdlib.com。

