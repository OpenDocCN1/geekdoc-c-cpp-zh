
## 5.6 数学

C++ 最初的设计并非主要考虑数值计算。然而，C++ 被广泛用于数值计算，标准库也反映了这一点。

### 5.6.1 数学函数与算法

在 `<cmath>` 中，我们可以找到“常用的数学函数”，例如用于 float、double 和 long double 类型参数的 sqrt()、log() 和 sin()（§40.3）。这些函数的复数版本可以在 `<complex>` 中找到（§40.4）。

在 `<numeric>` 中，我们可以找到一小组通用数值算法，例如 accumulate()。例如：

```cpp
void f()
{
    list<double> lst {1, 2, 3, 4, 5, 9999.99999};
    auto s = accumulate(lst.begin(),lst.end(),0.0); // calculate the sum
    cout << s << '\n'; // print 10014.9999
}
```

这些算法适用于每一种标准库序列，并且可以将操作作为参数提供（§40.6）。

### 5.6.2 复数

标准库支持一系列复数类型，其形式类似于 §2.3 中描述的 *复数* 类。为了支持标量为单精度浮点数（`floats`）、双精度浮点数（`doubles`）等的复数，标准库 `complex` 是一个模板：

```cpp
template<typename Scalar>
class complex {
public:
    complex(const Scalar& re={}, const Scalar& im={});
    // ...
};
```

复数支持通常的算术运算和最常见的数学函数。例如：

```cpp
void f(complex<float> fl, complex<double> db)
{
    complex<long double> ld {fl+sqrt(db)};
    db += fl*3;
    fl = pow(1/fl,2);
    // ...
}
```

sqrt() 和 pow()（幂运算）函数是 `<complex>` 中定义的常用数学函数的一部分。更多细节请参见 §40.4。

### 5.6.3 随机数

随机数在许多场景中很有用，例如测试、游戏、模拟和安全。

标准库在 `<random>` 中提供了种类繁多的随机数生成器，这反映了应用领域的多样性。随机数生成器由两部分组成：

- [1] 一个引擎，用于产生随机或伪随机值序列。
- [2] 一个分布，将这些值映射到某个范围内的数学分布。

分布的示例包括 uniform_int_distribution（其中产生的所有整数等可能）、normal_distribution（“钟形曲线”）和 exponential_distribution（指数增长）；每种都针对某个指定范围。例如：

```cpp
using my_engine = default_random_engine;
// type of engine
using my_distribution = uniform_int_distribution<>;
// type of distribution
my_engine re {};
// the default engine
my_distribution one_to_six {1,6};
// distribution that maps to the ints 1..6
auto die = bind(one_to_six,re);
// make a generator
int x = die();
// roll the die: x becomes a value in [1:6]
```

标准库函数 bind() 会创建一个函数对象，该对象在给定第二个参数（这里是 re）作为其参数时，会调用第一个参数（这里是 one_to_six）（§33.5.1）。因此，调用 die() 等价于调用 one_to_six(re)。

由于其对通用性和性能毫不妥协的关注，一位专家认为标准库的随机数组件是“每个随机数库长大后都想成为的样子”。然而，它很难被认为“对新手友好”。using 语句使所做的事情稍微更明显一些。或者，我也可以直接写成：`auto die = bind(uniform_int_distribution<>{1,6}, default_random_engine{});` 哪个版本更可读完全取决于上下文和读者。

对于新手（无论何种背景）来说，随机数库完全通用的接口可能是一个严重的障碍。一个简单的均匀随机数生成器通常足以入门。

例如：

```cpp
Rand_int rnd {1,10};
// make a random number generator for [1:10]
int x = rnd();
// x is a number in [1:10]
```

那么，我们怎样才能实现这一点呢？我们必须在 Rand_int 类内部获得类似 die() 的东西：

```cpp
class Rand_int {
public:
    Rand_int(int low, int high) :dist{low,high} { }
    int operator()() { return dist(re); }
    // draw an int
private:
    default_random_engine re;
    uniform_int_distribution<> dist;
};
```

那个定义仍然是“专家级”的，但 Rand_int() 的使用在面向新手的 C++ 课程第一周中是可控的。例如：

```cpp
int main()
{
    Rand_int rnd {0,4};
    // make a uniform random number generator
    vector<int> histogram(5);
    // make a vector of size 5
    for (int i=0; i!=200; ++i)
        ++histogram[rnd()]; // fill histogram with the frequencies of numbers [0:4]
    for (int i = 0; i!=histogram.size(); ++i) {
        // write out a bar graph
        cout << i << '\t';
        for (int j=0; j!=histogram[i]; ++j)
            cout << ' *';
        cout << endl;
    }
}
```

输出是一个（令人安心地乏味的）均匀分布（具有合理的统计变化）：

```
0
 ***********************************
1
 *******************************
2
 *******************************
3
 *******************************
4
 *******************************
```

C++ 没有标准图形库，因此我使用“ASCII 图形”。显然，C++ 有许多开源和商业的图形与 GUI 库，但在本书中我将把自己限制在 ISO 标准设施内。

有关随机数的更多信息，请参见 §40.7。

### 5.6.4 向量算术

§4.4.1 中描述的 vector 被设计为一种用于保存值的通用机制，具有灵活性，并适合容器、迭代器和算法的架构。然而，它不支持数学向量运算。向 vector 添加此类操作很容易，但其通用性和灵活性排除了通常被认为对严肃数值工作至关重要的优化。因此，标准库（在 `<valarray>` 中）提供了一个类似 vector 的模板，称为 valarray，它通用性较低，但更易于针对数值计算进行优化：

```cpp
template<typename T>
class valarray {
// ...
};
```

valarray 支持通常的算术运算和最常见的数学函数。例如：

```cpp
void f(valarray<double>& a1, valarray<double>& a2)
{
    valarray<double> a = a1*3.14+a2/a1; // numeric array operators *, +, /, and =
    a2 += a1*3.14;
    a = abs(a);
    double d = a2[7];
    // ...
}
```

更多细节请参见 §40.5。特别地，valarray 提供步长访问，以帮助实现多维计算。

### 5.6.5 数值极限

在 `<limits>` 中，标准库提供了描述内置类型属性的类——例如 float 的最大指数或 int 的字节数；参见 §40.2。例如，我们可以断言 char 是有符号的：

```cpp
static_assert(numeric_limits<char>::is_signed,"unsigned characters!");
static_assert(100000<numeric_limits<int>::max()),"small ints!");
```

注意，第二个断言（仅）之所以有效，是因为 `numeric_limits<int>::max()` 是一个 constexpr 函数（§2.2.3，§10.4）。

### 5.7 建议

- [1] 使用资源句柄管理资源（RAII）；§5.2。
- [2] 使用 unique_ptr 引用多态类型的对象；§5.2.1。
- [3] 使用 shared_ptr 引用共享对象；§5.2.1。
- [4] 使用类型安全的并发机制；§5.3。
- [5] 尽量减少共享数据的使用；§5.3.4。
- [6] 不要仅因“效率”而未经思考就选择共享数据进行通信，并且最好在没有测量的情况下也不要这样做；§5.3.4。
- [7]
