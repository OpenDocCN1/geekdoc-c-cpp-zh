

```
// and print the resulting distribution
std::cout << "======" << std::endl;
for (auto elem : value_counter) {
    std::cout << std::setw(3) << elem.first << ": "
              << elem.second << std::endl;
}
std::cout << "======" << std::endl;
std::cout << std::endl;
}
```

```
int main()
{
    std::knuth_b e;

    std::uniform_real_distribution<> ud(0, 10);
    distr(ud,e,"uniform_real_distribution");

    std::normal_distribution<> nd;
    distr(nd,e,"normal_distribution");

    std::exponential_distribution<> ed;
    distr(ed,e,"exponential_distribution");

    std::gamma_distribution<> gd;
    distr(gd,e,"gamma_distribution");
}
```

在我的机器上，程序的输出如下（分为两列）：

```
uniform_real_distribution:
 - min(): 0
 - max(): 10
 - values: 8.30965 1.30427 9.47764 8.38416
----------------------
 0: 20087
 1: 19877
 2: 19878
 3: 19877
 4: 20025
 5: 20118
 6: 20063
 7: 19886
 8: 20083
 9: 20026
-------
```

```
normal_distribution:
 - min(): 2.22507e-308
 - max(): 1.79769e+308
 - values: -0.13174 0.117963 -0.140331 0.538967
----------------------
 -4: 9
 -3: 45
 -2: 4325
 -1: 26843
  0: 100947
  1: 26987
  2: 4377
  3: 258
  4: 9
-------
```

```
exponential_distribution:
 - min(): 0
 - max(): 1.79769e+308
 - values: 0.185167 2.03694 0.0536495 0.958636
 ......
 1: 0.26487
 4: 16436
 2: 17940
 3: 2294
 4: 2326
 5: 865
 6: 353
 7: 107
 8: 52
 9: 17
 10: 7
 11: 6
 12: 1
 ......
```

```
gamma_distribution:
 - min(): 0
 - max(): 1.79769e+308
 - values: 0.117964 1.06557 0.558526 1.21066
 ......
 1: 0.26315
 4: 46477
 2: 23606
 3: 6271
 4: 2413
 5: 866
 6: 373
 7: 109
 8: 41
 9: 10
 10: 12
 11: 1
 12: 1
 ......
```

## 17.1.5 分布详解

分布、其概率（密度）函数及其参数如下：

### uniform_int_distribution:

> P(i|a,b) = 1/(b - a + 1)

- 参数：
  - IntType a（默认值：0）
  - IntType b（默认值：limits::max()）

### uniform_real_distribution:

> p(x|a,b) = 1/(b - a)

- 参数：
  - RealType a（默认值：0.0）
  - RealType b（默认值：1.0）

### bernoulli_distribution:

> P(b|p) = { p if b = true
>        { 1 - p if b = false

- 参数：
  - double p（默认值：0.5）

### binomial_distribution:

$P(i|t,p) = \binom{t}{i} \cdot p^i \cdot (1-p)^{t-i}$

- 参数：
  - IntType t（默认值：1）
  - double p（默认值：0.5）

### geometric_distribution:

$P(i|p) = p \cdot (1-p)^i$

- 参数：
  - double p（默认值：0.5）

### negative_binomial_distribution:

$P(i|k,p) = \binom{k+i-1}{i} \cdot p^k \cdot (1-p)^i$

- 参数：
  - IntType k（默认值：1）
  - double p（默认值：0.5）

### poisson_distribution:

$P(i|\mu) = \frac{e^{-\mu}\mu^i}{i!}$

- 参数：
  - double mean（默认值：1.0）

### exponential_distribution:

$p(x|\lambda) = \lambda e^{-\lambda x}$

- 参数：
  - RealType lambda（默认值：1.0）

### gamma_distribution:

$p(x|\alpha, \beta) = \frac{e^{-x/\beta}}{\beta^\alpha \cdot \Gamma(\alpha)} \cdot x^{\alpha-1}$

- 参数：
  - RealType alpha（默认值：1.0）
  - RealType beta（默认值：1.0）

### weibull_distribution:

$p(x|a,b) = \frac{a}{b} \cdot \left(\frac{x}{b}\right)^{a-1} \cdot \exp\left(-\left(\frac{x}{b}\right)^a\right)$

- 参数：
  - RealType a（默认值：1.0）
  - RealType b（默认值：1.0）

### extreme_value_distribution:

p[x|a,b] = \frac{1}{b} \cdot \exp\left(\frac{a-x}{b} - \exp\left(\frac{a-x}{b}\right)\right)

- 参数：
  - RealType a（默认值：1.0）
  - RealType b（默认值：1.0）

### normal_distribution:

p[x|\mu,\sigma] = \frac{1}{\sigma\sqrt{2\pi}} \cdot \exp\left(-\frac{(x-\mu)^2}{2\sigma^2}\right)

- 参数：
  - RealType mean（默认值：0.0）
  - RealType stddev（默认值：1.0）

### lognormal_distribution:

p[x|m,s] = \frac{1}{sx\sqrt{2\pi}} \cdot \exp\left(-\frac{(\ln x - m)^2}{2s^2}\right)

- 参数：
  - RealType m（默认值：0.0）
  - RealType s（默认值：1.0）

### chi_squared_distribution:

p[x|n] = \frac{x^{(n/2)-1} \cdot e^{-x/2}}{\Gamma(n/2) \cdot 2^{n/2}}

- 参数：
  - RealType n（默认值：1）

### cauchy_distribution:

p[x|a,b] = \left(\pi b \left(1 + \left(\frac{x-a}{b}\right)^2\right)\right)^{-1}

- 参数：
  - RealType a（默认值：1.0）
  - RealType b（默认值：1.0）

### fisher_f_distribution:

$p(x|m,n) = \frac{\Gamma((m+n)/2)}{\Gamma(m/2)\Gamma(n/2)} \cdot \left(\frac{m}{n}\right)^{m/2} \cdot x^{(m/2)-1} \cdot \left(1 + \frac{mx}{n}\right)^{-(m+n)/2}$

- 参数：
  - RealType m（默认值：1）
  - RealType n（默认值：1）

### student_t_distribution:

$p(x|n) = \frac{1}{\sqrt{n\pi}} \cdot \frac{\Gamma((n+1)/2)}{\Gamma(n/2)} \cdot \left(1 + \frac{x^2}{n}\right)^{-(n+1)/2}$

- 参数：
  - RealType n（默认值：1）

### discrete_distribution:

$P(i | p_0, \dots, p_{n-1}) = p_i$

- 参数：
  - vector<double> probabilities

对于这些参数，构造函数接受 double 的初始化列表、double 的范围以及创建 double 的函数对象。

### piecewise_constant_distribution:

$p(x | b_0, \dots, b_n, \rho_0, \dots, \rho_{n-1}) = \rho_i, \text{ for } b_i \le x < b_{i+1}$

- 参数：
  - vector<RealType> intervals（默认值：inconsistent）
  - vector<RealType> densities（默认值：inconsistent）

对于这些参数，构造函数接受区间边界和权重的范围、边界和权重生成器的初始化列表，以及用于边界的数量、最小值和最大值和权重生成器。

### piecewise_linear_distribution:

$p(x | b_0, \dots, b_n, \rho_0, \dots, \rho_n) = \rho_i \cdot \frac{b_{i+1} - x}{b_{i+1} - b_i} + \rho_{i+1} \cdot \frac{x - b_i}{b_{i+1} - b_i}, \text{ for } b_i \le x < b_{i+1}$

- 参数：
  - vector<RealType> intervals
  - vector<RealType> densities

对于这些参数，构造函数接受区间边界和权重的范围、边界和权重生成器的初始化列表，以及用于边界的数量、最小值和最大值和权重生成器。

更多细节请参阅 C++ 标准库中的精确描述。

## 17.2 复数

C++ 标准库提供了类模板 complex<> 来操作复数。复数有两部分：实部和虚部。虚部的性质是其平方为负数。换句话说，复数的虚部是因子 i，即 -1 的平方根。

### C++11 的最近更改

C++98 规定了类 complex<> 的几乎所有特性。随着 C++ 的首次标准化，类 complex 的几乎所有特性都已规定。事实上，除了在适当地方使用 constexpr 之外，C++11 的新语言特性都未对类 complex<> 及其特例化产生影响。仅添加了少量修复和增强：

- 添加了以下以复数作为参数的操作：proj(), asin(), acos(), atan(), asin(), acosh(), atanh()。
- 使用 real(val) 和 imag(val)，现在可以直接设置实部和虚部。

### 17.2.1 类 complex<> 概述

类 complex<> 在头文件 <complex> 中声明：

```
#include <complex>
```

在 <complex> 中，类 complex<> 定义如下：

```
namespace std {
  template <typename T>
  class complex;
}
```

模板参数 T 用作复数实部和虚部的标量类型。

此外，C++ 标准库还为 float、double 和 long double 提供了三个特例化：

```
namespace std {
  template<> class complex<float>;
  template<> class complex<double>;
  template<> class complex<long double>;
}
```

提供这些类型是为了允许某些优化以及从一种复数类型到另一种复数类型的更安全的转换。

### 17.2.2 使用类 complex<> 的示例

以下程序演示了类 complex<> 的一些功能，用于创建复数、打印复数的不同表示形式，并对复数执行一些常见操作：

```
// num/complex1.cpp
#include <iostream>
#include <complex>
using namespace std;

int main()
{
// complex number with real and imaginary parts
// - real part: 4.0
// - imaginary part: 3.0
complex<double> c1(4.0,3.0);

// create complex number from polar coordinates
// - magnitude: 5.0
// - phase angle: 0.75
complex<float> c2(polar(5.0,0.75));

// print complex numbers with real and imaginary parts
cout << "c1: " << c1 << endl;
cout << "c2: " << c2 << endl;

// print complex numbers as polar coordinates
cout << "c1: magnitude: " << abs(c1)
<< " (squared magnitude: " << norm(c1) << ")"
<< ", phase angle: " << arg(c1) << endl;
cout << "c2: magnitude: " << abs(c2)
<< " (squared magnitude: " << norm(c2) << ")"
<< ", phase angle: " << arg(c2) << endl;

// print complex conjugates
cout << "c1 conjugated: " << conj(c1) << endl;
cout << "c2 conjugated: " << conj(c2) << endl;

// print result of a computation
cout << "4.4 + c1 * 1.8: " << 4.4 + c1 * 1.8 << endl;

// print sum of c1 and c2:
```

