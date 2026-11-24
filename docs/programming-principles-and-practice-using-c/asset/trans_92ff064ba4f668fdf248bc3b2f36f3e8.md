

static float min() { return 1.17549435E-38F; } // example value
static float max() { return 3.40282347E+38F; } // example value

static float epsilon() { return 1.19209290E-07F; } // example value
static float round_error() { return 0.5F; } // example value

static float infinity() { return /* some value */; }
static float quiet_NaN() { return /* some value */; }
static float signaling_NaN() { return /* some value */; }
static float denorm_min() { return min(); }

static const int min_exponent = -125; // example value
static const int min_exponent10 = -37; // example value
static const int max_exponent = +128; // example value
static const int max_exponent10 = +38; // example value

static const bool has_infinity = true;
static const bool has_quiet_NaN = true;
static const bool has_signaling_NaN = true;
static const float_denorm_style has_denorm = denorm_absent;
static const bool has_denorm_loss = false;

static const bool is_iec559 = true; // conforms to IEC-559
static const bool is_bounded = true;
static const bool is_modulo = false;
static const bool traps = true;
static const bool tinyness_before = true;

static const float_round_style round_style = round_to_nearest;
};

从 <limits.h> 和 <float.h> 中，我们获得了指定整数和浮点数关键属性的宏，包括：

| 限制宏 | |
|---|---|
| CHAR_BIT | char 中的位数（通常为 8） |
| CHAR_MIN | char 的最小值 |
| CHAR_MAX | char 的最大值（如果 char 是有符号的，通常为 127；如果 char 是无符号的，通常为 255） |
| INT_MIN | int 的最小值 |
| INT_MAX | int 的最大值 |
| LONG_MIN | int 的最小值 |
| LONG_MAX | int 的最大值 |
| FLT_MIN | 最小的正 float 值（例如，1.175494351e-38F） |
| FLT_MAX | 最大的 float 值（例如，3.402823466e+38F） |
| FLT_DIG | 十进制精度位数（例如，6） |
| FLT_MAX_10_EXP | 最大的十进制指数（例如，38） |
| DBL_MIN | 最小的 double 值 |
| DBL_MAX | 最大的 double 值（例如，1.7976931348623158e+308） |
| DBL_EPSILON | 最小的值，使得 1.0+DBL_EPSILON != 1.0 |

## B.9.2 标准数学函数

标准库提供了最常见的数学函数（定义在 <cmath> 和 <complex> 中）：

| 标准数学函数 | |
|---|---|
| abs(x) | 绝对值 |
| ceil(x) | 不小于 x 的最小整数 |
| floor(x) | 不大于 x 的最大整数 |
| sqrt(x) | 平方根；x 必须是非负数 |
| cos(x) | 余弦 |
| sin(x) | 正弦 |
| tan(x) | 正切 |
| acos(x) | 反余弦；结果非负 |
| asin(x) | 反正弦；返回最接近 0 的结果 |
| atan(x) | 反正切 |
| sinh(x) | 双曲正弦 |
| cosh(x) | 双曲余弦 |
| tanh(x) | 双曲正切 |
| exp(x) | 底数为 e 的指数 |
| log(x) | 自然对数，底数为 e；x 必须是正数 |
| log10(x) | 底数为 10 的对数 |

有针对 float、double、long double 和 complex 参数的版本。
对于每个函数，返回类型与参数类型相同。
如果标准数学函数无法产生数学上有效的结果，它会设置变量 errno。

## B.9.3 复数

标准库提供了复数类型 complex<float>、complex<double> 和 complex<long double>。complex<Scalar>（其中 Scalar 是支持常规算术运算的其他某个类型）通常可以工作，但不保证可移植性。

```
template<class Scalar> class complex {
    // a complex is a pair of scalar values, basically a coordinate pair
    Scalar re, im;
public:
    complex(const Scalar & r, const Scalar & i) : re(r), im(i) { }
    complex(const Scalar & r) : re(r), im(Scalar()) { }
    complex() : re(Scalar()), im(Scalar()) { }
    Scalar real() { return re; } // real part
    Scalar imag() { return im; } // imaginary part
    // operators: == += -= *= /=
};
```

除了 complex 的成员外，<complex> 还提供了一系列有用的操作：

| 运算符 | 描述 |
|---|---|
| z1+z2 | 加法 |
| z1-z2 | 减法 |
| z1*z2 | 乘法 |
| z1/z2 | 除法 |
| z1==z2 | 相等 |
| z1!=z2 | 不相等 |
| norm(z) | abs(z) 的平方 |
| conj(z) | 共轭：如果 z 是 (re,im)，则 conj(z) 是 (re,-im) |
| polar(x,y) | 根据极坐标 (rho,theta) 创建复数 |
| real(z) | 实部 |
| imag(z) | 虚部 |
| abs(z) | 也称为 rho |
| arg(z) | 也称为 theta |
| out << z | 复数输出 |
| in >> z | 复数输入 |

标准数学函数（参见 §B.9.2）也适用于复数。注意：complex 不提供 < 或 %；另参见 §24.9。

## B.9.4 valarray

标准 valarray 是一维数值数组；也就是说，它为数组类型提供算术运算（类似于第 24 章中的 Matrix），并支持切片和步长。

## B.9.5 广义数值算法

来自 <numeric> 的这些算法为数值序列上的常见操作提供了通用版本：

| 算法 | 描述 |
|---|---|
| x = accumulate(b,e,i) | x 是 i 与 [b:e) 中元素的和。 |
| x = accumulate(b,e,i,f) | 累加，但使用 f 而不是 +。 |
| x = inner_product(b,e,b2,i) | x 是 [b:e) 和 [b2:b2+(e-b)) 的内积；也就是说，i 加上所有 p1 在 [b:e) 中且所有对应的 p2 在 [b2:b2+(e-b)) 中的 (*p1)*(*p2) 之和。 |
| x = inner_product(b,e,b2,i,f,f2) | inner_product，但分别使用 f 和 f2 代替 + 和 *。 |
| p=partial_sum(b,e,out) | [out:p) 中的第 i 个元素是 [b:e) 中元素 0..i 的和。 |
| p=partial_sum(b,e,out,f) | partial_sum，使用 f 代替 +。 |
| p=adjacent_difference(b,e,out) | [out:p) 中的第 i 个元素是 (*(b+i)-*(b+i-1)（当 i>1 时）；如果 e>b，则 *out 是 *b。 |
| p=adjacent_difference(b,e,out,f) | adjacent_difference，使用 f 代替 -。 |

## B.10 C 标准库函数

C 语言的标准库经过非常小的修改后被纳入 C++ 标准库。C 标准库提供了大量在多年中在各种场景下被证明很有用的函数——尤其是用于相对底层的编程。在此，我们将它们组织成几个常规类别：

- C 风格的 I/O
- C 风格的字符串
- 内存
- 日期和时间
- 等等

此处未列出的 C 标准库函数还有更多；如果需要了解更多，请参阅一本好的 C 教材，例如 Kernighan 和 Ritchie 编写的 *C 程序设计语言*（K&R）。

### B.10.1 文件

`<stdio>` I/O 系统基于“文件”。文件（一个 `FILE*`）可以指向一个文件，也可以指向标准输入和输出流之一，即 `stdin`、`stdout` 和 `stderr`。标准流默认可用；其他文件需要打开：

| 文件打开和关闭 | |
|---|---|
| `f=fopen(s,m)` | 以模式 `m` 打开名为 `s` 的文件的文件流。 |
| `x=fclose(f)` | 关闭文件流 `f`；如果成功则返回 `0`。 |

“模式”是一个字符串，包含一个或多个指令，指定如何打开文件：

| 文件模式 | |
|---|---|
| `"r"` | 读取 |
| `"w"` | 写入（丢弃之前的内容） |
| `"a"` | 追加（在末尾添加） |
| `"r+"` | 读取和写入 |
| `"w+"` | 读取和写入（丢弃之前的内容） |
| `"b"` | 二进制；与一个或多个其他模式一起使用 |

### B.10.2 printf() 家族

最流行的 C 标准库函数是 I/O 函数。然而，我们推荐 iostreams，因为该库是类型安全且可扩展的。格式化输出函数 printf() 被广泛使用（也用于 C++ 程序），并在其他编程语言中被广泛模仿：

| printf | |
|---|---|
| n=printf(fmt,args) | 将“格式字符串” fmt 打印到 stdout，并根据需要插入参数 args。 |
| n=fprintf(f,fmt,args) | 将“格式字符串” fmt 打印到文件 f，并根据需要插入参数 args。 |
| n=sprintf(s,fmt,args) | 将“格式字符串” fmt 打印到 C 风格字符串 s，并根据需要插入参数 args。 |

对于每个版本，n 是写入的字符数，如果输出失败则为负数。printf() 的返回值基本上总是被忽略。

printf() 的声明是

```
int printf(const char* format ...);
```

换句话说，它接受一个 C 风格的字符串（通常是字符串字面量），后面跟着任意数量的任意类型的参数。这些“额外参数”的含义由格式字符串中的转换说明符控制，例如 %c（作为字符打印）和 %d（作为十进制整数打印）。例如：

```
int x = 5;
const char* p = "asdf";
printf("the value of x is %d and the value of s is %s\n",x,s);
```

% 后面的字符控制参数的处理方式。第一个 % 应用于第一个“额外参数”（这里，%d 应用于 x），第二个 % 应用于第二个“额外参数”（这里，%s 应用于 s），依此类推。特别是，对该 printf() 调用的输出是

```
the value of x is '5' and the value of s is 'asdf'
```

后跟一个换行符。

