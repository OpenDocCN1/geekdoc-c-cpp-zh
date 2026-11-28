
| 表达式 | 效果 |
| :--- | :--- |
| `strm << c` | 将复数 c 写入输出流 strm |
| `strm >> c` | 从输入流 strm 读取复数 c |

表 17.9. 类 complex<> 的 I/O 操作

特别是，输出运算符定义为等效于以下实现：

```
template <typename T, typename charT, typename traits>
std::basic_ostream<charT, traits>&
operator << (std::basic_ostream<charT,traits>& strm,
             const complex<T>& c)
{
    // temporary value string to do the output with one argument
    std::basic_ostringstream<charT,traits> s;

    s.flags(strm.flags());        // copy stream flags
    s.imbue(strm.getloc());       // copy stream locale
    s.precision(strm.precision()); // copy stream precision

    // prepare the value string
    s << '(' << c.real() << ',' << c.imag() << ')'; 

    // write the value string
    strm << s.str();

    return strm;
}
```

输入运算符提供以以下格式之一读取复数的能力：

- (realpart, imagpart)
- (realpart)
- realpart

如果根据输入流中的下一个字符，没有任何格式匹配，则设置 ios::failbit，这可能会抛出相应的异常（参见第 15.4.4 节，第 762 页）。

不幸的是，你无法指定复数实部和虚部之间的分隔符。因此，如果你使用逗号作为“小数点”（如德语中），I/O 看起来会非常奇怪。例如，实部为 4.6、虚部为 2.7 的复数将写为

- (4,6,2,7)

有关如何使用 I/O 操作的示例，请参见第 17.2.2 节，第 927 页。

## 超越函数

表 17.10 列出了复数的超越函数（三角函数、指数函数等）。

| 表达式 | 效果 |
| :--- | :--- |
| pow(c,3) | 复数幂 c^3 |
| pow(c,1.7) | 复数幂 c^1.7 |
| pow(c1,c2) | 复数幂 c1^c2 |
| pow(1.7,c) | 复数幂 1.7^c |
| exp(c) | c 的以 e 为底的指数 (e^c) |
| sqrt(c) | c 的平方根 (√c) |
| log(c) | c 的以 e 为底的复数自然对数 (ln c) |
| log10(c) | c 的以 10 为底的复数常用对数 (lg c) |
| sin(c) | c 的正弦 (sin c) |
| cos(c) | c 的余弦 (cos c) |
| tan(c) | c 的正切 (tan c) |
| sinh(c) | c 的双曲正弦 (sinh c) |
| cosh(c) | c 的双曲余弦 (cosh c) |
| tanh(c) | c 的双曲正切 (tanh c) |
| asin(c) | c 的反正弦 (自 C++11 起) |
| acos(c) | c 的反余弦 (自 C++11 起) |
| atan(c) | c 的反正切 (自 C++11 起) |
| asinh(c) | c 的反双曲正弦 (自 C++11 起) |
| acosh(c) | c 的反双曲余弦 (自 C++11 起) |
| atanh(c) | c 的反双曲正切 (自 C++11 起) |

表 17.10. 类 complex<> 的超越函数

## 17.2.4 类 complex<> 详解

本小节详细描述了类 complex<> 的所有操作。在以下定义中，T 是类 complex<> 的模板参数，即复数值的实部和虚部的类型。

### 类型定义

- complex::value_type
  - 实部和虚部的类型。

### 创建、复制和赋值操作

```
complex::complex ()
```

- 默认构造函数。
- 创建一个复数值，其实部和虚部通过显式调用各自的默认构造函数进行初始化。因此，对于基本类型，实部和虚部的初始值为 0（有关基本类型的默认值，请参见第 3.2.1 节，第 37 页）。

```
complex::complex (const T& re)
```

- 创建一个复数值，其中 re 是实部的值，虚部通过显式调用其默认构造函数进行初始化（基本数据类型为 0）。
- 此构造函数还定义了从 T 到 complex 的自动类型转换。

```
complex::complex (const T& re, const T& im)
```

- 创建一个复数值，re 作为实部，im 作为虚部。

```
complex polar (const T& rho)
complex polar (const T& rho, const T& theta)
```

- 这两种形式都创建并返回由极坐标初始化的复数。
- rho 是模。
- theta 是相位角（弧度，默认值：0）。

```
complex conj (const complex& cmplx)
```

- 创建并返回由 cmplx 的共轭复数值（虚部取反的值）初始化的复数。

```
complex proj (const complex& cmplx)
```

- 创建并返回由 x 在黎曼球面上的投影得到的临时复数。
- 行为等效于 C 函数 cproj()。
- 自 C++11 起可用。

```
complex::complex (const complex& cmplx)
```

- 拷贝构造函数。
- 创建 cmplx 的副本作为新复数。
- 复制实部和虚部。
- 一般来说，此函数既作为非模板函数也作为模板函数提供（有关成员模板的介绍，请参见第 3.2 节，第 34 页）。因此，一般来说，提供元素类型的自动类型转换。
- 但是，float、double 和 long double 的特例化限制了拷贝构造函数，因此不安全的转换（例如从 double 和 long double 到 float，以及从 long double 到 double）不能隐式进行。有关此影响的更多信息，请参见第 17.2.3 节，第 930 页。

```
complex& complex::operator= (const complex& cmplx)
```

- 赋值 complex cmplx。
- 返回 *this。
- 此函数既作为非模板函数也作为模板函数提供（有关成员模板的介绍，请参见第 3.2 节，第 34 页）。因此，提供元素类型的自动类型转换。（C++ 标准库提供的特例化也是如此。）

```
complex& complex::operator += (const complex& cmplx)
complex& complex::operator -= (const complex& cmplx)
complex& complex::operator *= (const complex& cmplx)
complex& complex::operator /= (const complex& cmplx)
```

- 这些操作分别将 cmplx 的值加到、减去、乘以、除以 *this，并将结果存储在 *this 中。
- 它们返回 *this。
- 这些操作既作为非模板函数也作为模板函数提供（有关成员模板的介绍，请参见第 3.2 节，第 34 页）。因此，提供元素类型的自动类型转换。（C++ 标准库提供的特例化也是如此。）

请注意，赋值运算符是唯一允许修改现有复数值的函数。

### 元素访问

```
T complex::real () const
T real (const complex& cmplx)
T complex::imag () const
T imag (const complex& cmplx)
```

- 这些函数分别返回实部或虚部。
- 请注意，返回值不是引用。因此，你不能使用这些函数来修改实部或虚部。要仅更改实部或仅更改虚部，必须赋予一个新的复数（请参见第 17.2.3 节，第 931 页）。

```
T complex::real (const T& re)
T complex::imag (const T& im)
```

- 这些函数分别将 re 或 im 赋值为新的实部或虚部。
- 自 C++11 起可用。在 C++11 之前，要仅修改实部或仅修改虚部，必须赋予一个新的复数（请参见第 17.2.3 节，第 931 页）。

- T abs (const complex& cmplx)
  - 返回 cmplx 的绝对值（模）。
  - 绝对值为 \(\sqrt{cmplx.real()^2 + cmplx.imag()^2}\)。

- T norm (const complex& cmplx)
  - 返回 cmplx 的平方绝对值（平方模）。
  - 平方绝对值为 \(cmplx.real()^2 + cmplx.imag()^2\)。

- T arg (const complex& cmplx)
  - 返回 cmplx 极坐标表示（\(\varphi\)）的角度（弧度）。
  - 它等效于 atan2(cmplx.imag(), cmplx.real()) 作为相位角。

### 输入/输出操作

- ostream& operator << (ostream& strm, const complex& cmplx)
  - 将 cmplx 的值以 (realpart,imagpart) 格式写入流 strm。
  - 返回 strm。
  - 有关此操作的精确行为，请参见第 17.2.3 节，第 933 页。

- istream& operator >> (istream& strm, complex& cmplx)
  - 从 strm 读取新值到 cmplx。
  - 有效的输入格式为 (realpart,imagpart) (realpart) realpart
  - 返回 strm。
  - 有关此操作的精确行为，请参见第 17.2.3 节，第 934 页。

### 运算符

- complex operator + (const complex& cmplx)
  - 正号。
  - 返回 cmplx。

- complex operator - (const complex& cmplx)
  - 负号。
  - 返回 cmplx 取反实部和取反虚部后的值。
