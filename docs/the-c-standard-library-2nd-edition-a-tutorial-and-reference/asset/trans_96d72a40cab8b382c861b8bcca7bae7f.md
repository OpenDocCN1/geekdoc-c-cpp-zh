

此问题在下一小节中讨论。

辅助 conj() 函数提供了创建复数的功能，该复数由另一个复数的共轭复数值初始化（共轭复数值是虚部取反后的值）。

```cpp
std::complex<double> c1(1.1,5.5);
std::complex<double> c2(conj(c1)); // initialize c2 with
                                      // complex<double>(1.1,-5.5)
```

自 C++11 起，提供了辅助 proj() 函数，它创建一个复数，该复数是将另一个复数投影到黎曼球面上计算得出的。

## 隐式类型转换

float、double 和 long double 特化版本的构造函数设计为：安全转换（例如 complex<float> 到 complex<double>）可以是隐式的，而不太安全的转换（例如 complex<long double> 到 complex<double>）必须是显式的：

```cpp
std::complex<float> cf;
std::complex<double> cd;
std::complex<long double> cld;
...
std::complex<double> cd1 = cf; // OK: safe conversion
std::complex<double> cd2 = cld; // ERROR: no implicit conversion
std::complex<double> cd3(cld); // OK: explicit conversion
```

此外，未定义来自任何其他复数类型的构造函数。特别是，你不能将具有整数值类型的复数转换为值类型为 float、double 或 long double 的复数。但是，你可以通过将实部和虚部作为单独的参数传递来转换值：

```cpp
std::complex<double> cd;
std::complex<int> ci;
...
std::complex<double> cd4 = ci; // ERROR: no implicit conversion
std::complex<double> cd5(ci); // ERROR: no explicit conversion
std::complex<double> cd6(ci.real(),ci.imag()); // OK
```

不幸的是，赋值运算符允许不太安全的转换。这些运算符为所有类型提供了函数模板。因此，只要值类型可转换，你可以赋值任何复数类型：

```cpp
std::complex<double> cd;
std::complex<long double> cld;
std::complex<int> ci;
...
cd = ci; // OK
cd = cld; // OK
```

复数特化版本的构造函数仅允许安全的隐式转换，而赋值操作允许任何隐式转换，这很可能是标准中的一个错误。

此问题还涉及 polar()、conj() 和 proj()。例如，以下表示法可以正常工作：

```cpp
std::complex<float> c2(std::polar(4.2,0.75)); // OK
```

但带等号的表示法不行：

```cpp
std::complex<float> c2 = std::polar(4.2,0.75); // ERROR
```

这是因为表达式

```cpp
std::polar(4.2,0.75)
```

创建一个临时的 complex<double>，并且从 complex<double> 到 complex<float> 的隐式转换未定义。

一般来说，带 = 的初始化语法要求提供隐式类型转换。

## 值访问

表 17.6 显示了用于访问复数属性的函数。

| 表达式 | 效果 |
|---|---|
| real(c) | 返回实部的值（作为全局函数） |
| c.real() | 返回实部的值（作为成员函数） |
| c.real(1.7) | 将 1.7 赋值为新的实部（自 C++11 起） |
| imag(c) | 返回虚部的值（作为全局函数） |
| c.imag() | 返回虚部的值（作为成员函数） |
| c.imag(1.7) | 将 1.7 赋值为新的虚部（自 C++11 起） |
| abs(c) | 返回 c 的绝对值（√(c.real()² + c.imag()²)） |
| norm(c) | 返回 c 的平方绝对值（c.real()² + c.imag()²） |
| arg(c) | 返回 c 的极坐标表示的角度（φ）（相当于 atan2(c.imag(), c.real()) 作为相位角） |

表 17.6. 类 complex<> 的值访问操作

请注意，在 C++11 之前，real() 和 imag() 仅提供对实部和虚部的只读访问。仅更改实部或仅更改虚部需要赋予一个新的复数。例如，以下语句将 c 的虚部设置为 3.7：

```cpp
std::complex<double> c;
...
c = std::complex<double>(c.real(),3.7); // since C++11: c.imag(3.7)
```

## 比较操作

要比较复数，你只能检查相等性（表 17.7）。运算符 == 和 != 定义为全局函数，因此一个操作数可以是标量值。如果使用标量值作为操作数，它被解释为实部，而虚部具有其类型的默认值，通常为 0。

| 表达式 | 效果 |
| :--- | :--- |
| c1 == c2 | 返回 c1 是否等于 c2<br>(c1.real() == c2.real() && c1.imag() == c2.imag()) |
| c == 1.7 | 返回 c 是否等于 1.7<br>(c.real() == 1.7 && c.imag() == 0.0) |
| 1.7 == c | 返回 c 是否等于 1.7<br>(c.real() == 1.7 && c.imag() == 0.0) |
| c1 != c2 | 返回 c1 是否不同于 c2<br>(c1.real() != c2.real() || c1.imag() != c2.imag()) |
| c != 1.7 | 返回 c 是否不同于 1.7<br>(c.real() != 1.7 || c.imag() != 0.0) |
| 1.7 != c | 返回 c 是否不同于 1.7<br>(c.real() != 1.7 || c.imag() != 0.0) |

表 17.7. 类 complex<> 的比较操作

未定义其他比较操作，例如运算符 <。虽然为复数值定义排序并非不可能，但这种排序既不直观也不实用。例如，请注意，复数的模本身并不是对复数值进行排序的良好基础，因为两个复数值可能非常不同，但具有相同的模（1 和 -1 就是两个这样的数字）。可以添加一个临时标准来创建有效的排序。例如，给定两个复数值 c1 和 c2，当 |c1| < |c2| 时，你可以认为 c1 < c2，或者，如果两个模相等，则当 arg(c1) < arg(c2) 时。但是，这样的标准总是几乎没有或没有数学意义。

感谢 David Vandevoorde 指出这一点。

因此，除非你使用用户定义的排序标准，否则不能将 complex<> 用作关联容器的元素类型。原因是关联容器使用函数对象 less<>，它调用运算符 < 以便对元素进行排序（参见第 6.11.1 节，第 244 页）。

通过实现用户定义的运算符 <，你可以对复数进行排序并在关联容器中使用它们。请注意，你应该非常小心，不要污染标准命名空间。例如：

```cpp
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

| 表达式 | 效果 |
| :--- | :--- |
| c1 + c2 | 返回 c1 和 c2 的和 |
| c + 1.7 | 返回 c 和 1.7 的和 |
| 1.7 + c | 返回 1.7 和 c 的和 |
| c1 - c2 | 返回 c1 和 c2 的差 |
| c - 1.7 | 返回 c 和 1.7 的差 |
| 1.7 - c | 返回 1.7 和 c 的差 |
| c1 * c2 | 返回 c1 和 c2 的积 |
| c * 1.7 | 返回 c 和 1.7 的积 |
| 1.7 * c | 返回 1.7 和 c 的积 |
| c1 / c2 | 返回 c1 和 c2 的商 |
| c / 1.7 | 返回 c 和 1.7 的商 |
| 1.7 / c | 返回 1.7 和 c 的商 |
| - c | 返回 c 的取反值 |
| + c | 返回 c |
| c1 += c2 | 等价于 c1 = c1 + c2 |
| c1 -= c2 | 等价于 c1 = c1 - c2 |
| c1 *= c2 | 等价于 c1 = c1 * c2 |
| c1 /= c2 | 等价于 c1 = c1 / c2 |

表 17.8. 类 complex<> 的算术操作

## 输入/输出操作

类 complex 提供常见的 I/O 运算符 << 和 >>（表 17.9）。

输出运算符根据当前流状态以以下格式写入复数：

(实部, 虚部)

