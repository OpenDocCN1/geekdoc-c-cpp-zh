

## 比较操作

要比较复数，你只能检查相等性（表 17.7）。运算符 == 和 != 被定义为全局函数，因此一个操作数可以是标量值。如果将标量值用作操作数，它会被解释为实部，而虚拟部分具有其类型的默认值，通常为 0。

| Expression | Effect |
| :--- | :--- |
| `c1 == c2` | 返回 `c1` 是否等于 `c2` |
| `c == 1.7` | 返回 `c` 是否等于 `1.7`<br>`(c.real())==1.7 && c.imag()==0.0` |
| `1.7 == c` | 返回 `c` 是否等于 `1.7`<br>`(c.real())==1.7 && c.imag()==0.0` |
| `c1 != c2` | 返回 `c1` 是否不同于 `c2`<br>`(c1.real())!=c2.real() || c1.imag()!=c2.imag()` |
| `c != 1.7` | 返回 `c` 是否不同于 `1.7`<br>`(c.real())!=1.7 || c.imag()!=0.0` |
| `1.7 != c` | 返回 `c` 是否不同于 `1.7`<br>`(c.real())!=1.7 || c.imag()!=0.0` |

表 17.7. 类 complex<> 的比较操作

未定义其他比较操作，例如 operator <。虽然为复数值定义排序并非不可能，但这种排序既不直观也不太有用。例如，请注意，复数的模本身并不是对复数值进行排序的良好基础，因为两个复数值可能截然不同，但模相同（1 和 -1 就是两个这样的数字）。可以添加一个临时标准来创建有效的排序。例如，给定两个复数值 c1 和 c2，当 |c1| < |c2| 时，可以认为 c1 < c2，或者如果两个模相等，则当 arg(c1) < arg(c2) 时。但是，这种标准始终具有很少或没有数学意义。8

因此，除非你有用户定义的排序标准，否则不能将 complex<> 用作关联容器的元素类型。原因是关联容器使用函数对象 less<>，它调用 operator < 来对元素进行排序（参见第 6.1.1.1 节，第 244 页）。

通过实现用户定义的 operator <，你可以对复数进行排序并在关联容器中使用它们。请注意，你应非常小心不要污染标准命名空间。例如：

```
template <typename T>
bool operator< (const std::complex<T>& c1,
             const std::complex<T>& c2)
{
    return std::abs(c1)<std::abs(c2) ||
           (std::abs(c1)==std::abs(c2) &&
            std::arg(c1)<std::arg(c2));
}
```

## 算术操作

复数提供四种基本算术运算以及负号和正号（表 17.8）。

| Expression | Effect |
| :--- | :--- |
| c1 + c2 | 返回 c1 和 c2 的和 |
| c + 1.7 | 返回 c 和 1.7 的和 |
| 1.7 + c | 返回 1.7 和 c 的和 |
| c1 - c2 | 返回 c1 和 c2 之间的差 |
| c - 1.7 | 返回 c 和 1.7 之间的差 |
| 1.7 - c | 返回 1.7 和 c 之间的差 |
| c1 * c2 | 返回 c1 和 c2 的积 |
| c * 1.7 | 返回 c 和 1.7 的积 |
| 1.7 * c | 返回 1.7 和 c 的积 |
| c1 / c2 | 返回 c1 和 c2 的商 |
| c / 1.7 | 返回 c 和 1.7 的商 |
| 1.7 / c | 返回 1.7 和 c 的商 |
| - c | 返回 c 的负值 |
| + c | 返回 c |
| c1 += c2 | 等价于 c1 = c1 + c2 |
| c1 -= c2 | 等价于 c1 = c1 - c2 |
| c1 *= c2 | 等价于 c1 = c1 * c2 |
| c1 /= c2 | 等价于 c1 = c1 / c2 |

表 17.8. 类 complex<> 的算术操作

## 输入/输出操作

类 complex 提供常见的 I/O 运算符 << 和 >>（表 17.9）。

输出运算符根据当前流状态以以下格式写入复数：
(realpart, imagpart)

| Expression | Effect |
| :--- | :--- |
| `strm << c` | 将复数 c 写入输出流 strm |
| `strm >> c` | 从输入流 strm 读取复数 c |

表 17.9. 类 complex<> 的 I/O 操作

特别是，输出运算符定义为等效于以下实现：

```
template <typename T, typename charT, typename traits>
std::basic_ostream<charT,traits>&
operator << (std::basic_ostream<charT,traits>& strm,
             const std::complex<T>& c)
{
    // temporary value string to do the output with one argument
    std::basic_ostringstream<charT,traits> s;

    s.flags(strm.flags());
    // copy stream flags
    s.imbue(strm.getloc());
    // copy stream locale
    s.precision(strm.precision());
    // copy stream precision

    // prepare the value string
    s << '(' << c.real() << ',' << c.imag() << ')';;

    // write the value string
    strm << s.str();

    return strm;
}
```

输入运算符提供以以下格式之一读取复数的功能：
- (realpart, imagpart)
- (realpart)
- realpart

如果根据输入流中的下一个字符，没有任何格式匹配，则会设置 `ios::failbit`，这可能会抛出相应的异常（参见第 15.4.4 节，第 762 页）。

不幸的是，你无法指定复数实部和虚部之间的分隔符。因此，如果你使用逗号作为“小数点”（如德语中），I/O 看起来会非常奇怪。例如，如果你有一个实部为 4.6、虚部为 2.7 的复数，它会写成
(4,6,2,7)

有关如何使用 I/O 操作的示例，请参见第 17.2.2 节，第 927 页。

## 超越函数

表 17.10 列出了复数的超越函数（三角函数、指数函数等）。

| Expression | Effect |
|---|---|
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
| asin(c) | c 的反正弦（自 C++11 起） |
| acos(c) | c 的反余弦（自 C++11 起） |
| atan(c) | c 的反正切（自 C++11 起） |
| asinh(c) | c 的反双曲正弦（自 C++11 起） |
| acosh(c) | c 的反双曲余弦（自 C++11 起） |
| atanh(c) | c 的反双曲正切（自 C++11 起） |

表 17.10. 类 complex<> 的超越函数

## 17.2.4 类 complex<> 详解

本小节详细描述了类 complex<> 的所有操作。在以下定义中，T 是类 complex<> 的模板参数，即复数值的实部和虚部的类型。

### 类型定义

```
complex::value_type
```

- 实部和虚部的类型。

### 创建、复制和赋值操作

`complex::complex()`

- 默认构造函数。
- 调用一个复数值，其中实部和虚部通过显式调用其默认构造函数进行初始化。因此，对于基本类型，实部和虚部的初始值为 0（有关基本类型的默认值，请参见第 3.2.1 节，第 37 页）。

`complex::complex(const T& re)`

- 创建一个复数值，其中 `re` 是实部的值，虚部通过显式调用其默认构造函数进行初始化（基本数据类型为 0）。
- 该构造函数还定义了从 `T` 到 `complex` 的自动类型转换。

`complex::complex(const T& re, const T& im)`

- 创建一个复数值，其中 `re` 作为实部，`im` 作为虚部。

`complex polar (const T& rho)`
`complex polar (const T& rho, const T& theta)`

- 这两种形式都创建并返回由极坐标初始化的复数。
- `rho` 是模。
- `theta` 是相位角（弧度，默认值：0）。

`complex conj (const complex& cmplx)`

- 创建并返回由 `cmplx` 的共轭复数值（虚部取反的值）初始化的复数。

`complex proj (const complex& cmplx)`

- 从 `x` 在黎曼球面上的投影创建并返回一个临时复数。
- 该行为等效于 C 函数 `cproj()`。
- 自 C++11 起可用。

`complex::complex(const complex& cmplx)`

- 复制构造函数。
- 创建 `cmplx` 的副本作为新复数。
- 复制实部和虚部。
- 通常，此函数既作为非模板函数也作为模板函数提供（有关成员模板的介绍，请参见第 3.2 节，第 34 页）。因此，通常会提供元素类型的自动类型转换。
- 但是，`float`、`double` 和 `long double` 的特例化限制了复制构造函数，因此不太安全的转换——从 `double` 和 `long double` 到 `float`，以及从 `long`

