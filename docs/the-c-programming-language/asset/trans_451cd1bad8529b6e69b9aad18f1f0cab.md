

## 5.6.2 复数

标准库支持一族复数类型，其形式与 §2.3 中描述的 complex 类类似。为了支持标量为单精度浮点数（float）、双精度浮点数（double）等的复数，标准库的 complex 是一个模板：

```
template<typename Scalar>
class complex {
public:
    complex(const Scalar& re ={}, const Scalar& im ={});
    // ...
};
```

复数支持通常的算术运算和最常见的数学函数。例如：

```
void f(complex<float> fl, complex<double> db)
{
    complex<long double> ld {fl+sqrt(db)};
    db += fl*3;
    fl = pow(fl,1/2);
    // ...
}
```

sqrt() 和 pow()（幂运算）函数是 <complex> 中定义的常用数学函数的一部分。更多细节见 §40.4。

## 5.6.3 随机数

随机数在许多场合都很有用，例如测试、游戏、模拟和安全。应用领域的多样性体现在标准库在 <random> 中提供的丰富随机数生成器选择上。随机数生成器由两部分组成：

-   [1] 一个引擎，用于产生随机或伪随机值序列。
-   [2] 一个分布，用于将这些值映射为某个范围内的数学分布。

分布的示例有 uniform_int_distribution（产生的所有整数等概率）、normal_distribution（“钟形曲线”）和 exponential_distribution（指数增长）；每一种都对应某个指定的范围。例如：

```
using my_engine = default_random_engine; // type of engine
using my_distribution = uniform_int_distribution<>; // type of distribution

my_engine re {}; // the default engine
my_distribution one_to_six {1,6}; // distribution that maps to the ints 1..6
auto die = bind(one_to_six,re); // make a generator

int x = die(); // roll the die: x becomes a value in [1:6]
```

标准库函数 bind() 生成一个函数对象，该对象会以第二个参数（此处为 re）作为参数来调用第一个参数（此处为 one_to_six）（§33.5.1）。因此，调用 die() 等价于调用 one_to_six(re)。

由于其对通用性和性能毫不妥协的关注，一位专家认为标准库的随机数组件是“每个随机数库长大后想成为的样子”。然而，它很难说是“对新手友好”的。`using` 语句让所做的事情更清晰一些。否则，我也可以直接写成：

```cpp
auto die = bind(uniform_int_distribution<>{1,6}, default_random_engine{});
```

哪个版本更易读，完全取决于上下文和读者。

对于新手（无论何种背景）来说，随机数库那完全通用的接口可能是一个严重的障碍。一个简单的均匀随机数生成器通常就足以入门了。例如：

```cpp
Rand_int rnd1 {10};     // make a random number generator for [1:10]
int x = rnd1;           // x is a number in [1:10]
```

那么，我们怎样才能做到这一点呢？我们需要在类 `Rand_int` 内部封装类似 `die()` 的东西：

```cpp
class Rand_int {
public:
    Rand_int(int low, int high) :dist{low,high} { }
    int operator()() { return dist(re); }    // draw an int
private:
    default_random_engine re;
    uniform_int_distribution<> dist;
};
```

那个定义仍然是“专家级”的，但 `Rand_int()` 的用法在面向新手的 `C++` 课程第一周里是可以掌握的。例如：

```cpp
int main()
{
    Rand_int rnd {0,4};    // make a uniform random number generator
    vector<int> histogram(5);    // make a vector of size 5
    for (int i=0; i<200; ++i)    // fill histogram with the frequencies of numbers [0:4]
        ++histogram[rnd()];
    for (int i = 0; i<histogram.size(); ++i) {    // write out a bar graph
        cout << i << '\t';
        for (int j=0; j!=histogram[i]; ++j) cout << '*';
        cout << '\n';
    }
}
```

输出是一个（令人安心地乏味的）均匀分布（带有合理的统计波动）：

```
0 ************************************************************************
1 ************************************************************************
2 ************************************************************************
3 ************************************************************************
4 ************************************************************************
```

C++ 没有标准图形库，所以我使用“ASCII 图形”。显然，C++ 有大量的开源和商业图形与 GUI 库，但在本书中我将把自己限制在 ISO 标准设施上。

关于随机数的更多信息，见 §40.7。

## 5.6.4 向量算术

§4.4.1 中描述的 vector 被设计为一种通用的值持有机制，具有灵活性，并契合容器、迭代器和算法的架构。然而，它不支持数学向量运算。向 vector 添加此类运算很容易，但其通用性和灵活性排除了那些通常被认为对严肃数值工作至关重要的优化。因此，标准库（在 <valarray> 中）提供了一个类似 vector 的模板，称为 valarray，它通用性较低，但更便于针对数值计算进行优化：

```
template<typename T>
class valarray {
  // ...
};
```

valarray 支持通常的算术运算和最常见的数学函数。例如：

```
void f(valarray<double>& a1, valarray<double>& a2)
{
    valarray<double> a = a1-3.14+a2/1; // numeric array operators *, /, +, and =
    a2 += a1-3.14;
    a = abs(a);
    double d = a2[7];
    // ...
}
```

更多细节见 §40.5。特别地，valarray 提供带步长的访问，以帮助实现多维计算。

## 5.6.5 数值极限

在 <limits> 中，标准库提供了描述内置类型属性的类——例如 float 的最大指数或 int 的字节数；见 §40.2。例如，我们可以断言 char 是有符号的：

```
static_assert(numeric_limits<char>::is_signed,"unsigned characters");
static_assert(100000<numeric_limits<int>::max(),"small ints!");
```

注意，第二个断言（之所以）能成立，是因为 numeric_limits<int>::max() 是一个 constexpr 函数（§2.2.3，§10.4）。

## 5.7 建议

-   [1] 使用资源句柄来管理资源（RAII）；§5.2。
-   [2] 使用 `unique_ptr` 来引用多态类型的对象；§5.2.1。
-   [3] 使用 `shared_ptr` 来引用共享对象；§5.2.1。
-   [4] 使用类型安全的机制进行并发；§5.3。
-   [5] 尽量减少共享数据的使用；§5.3.4。
-   [6] 不要不假思索地因为“效率”而选择共享数据进行通信，最好也不要未经测量就如此；§5.3.4。
-   [7] 以并发任务而非线程来思考；§5.3.5。
-   [8] 一个库不必庞大或复杂才有用；§5.4。
-   [9] 在断言效率之前先对你的程序计时；§5.4.1。
-   [10] 你可以编写显式依赖于类型属性的代码；§5.4.2。
-   [11] 使用正则表达式进行简单的模式匹配；§5.5。
-   [12] 不要试图只用语言本身来做严肃的数值计算；使用库；§5.6。
-   [13] 数值类型的属性可以通过 `numeric_limits` 访问；§5.6.5。

# 第二部分

# 基本设施

本部分描述 C++ 的内置类型以及用它们构建程序的基本设施。C++ 的 C 子集与 C++ 对传统编程风格的额外支持一起呈现。它还讨论了用逻辑部分和物理部分组成一个 C++ 程序的基本设施。

# 章节

-   6 类型与声明
-   7 指针、数组和引用
-   8 结构、联合和枚举
-   9 语句
-   10 表达式
-   11 选择操作
-   12 函数
-   13 异常处理
-   14 命名空间
-   15 源文件和程序

