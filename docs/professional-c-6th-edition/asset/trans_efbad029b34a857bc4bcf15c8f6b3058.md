

template<class Engine, size_t w, class UIntT> class independent_bits_engine {...}
template<class Engine, size_t k> class shuffle_order_engine {...}

discard_block_engine 适配器通过丢弃其基础引擎生成的一些值来生成随机数。它需要三个参数：要适配的引擎、块大小 p 和使用的块大小 r。基础引擎用于生成 p 个随机数。然后适配器丢弃其中的 p-r 个数并返回剩余的 r 个数。

independent_bits_engine 适配器通过组合基础引擎生成的多个随机数，生成具有给定位数 w 的随机数。

shuffle_order_engine 适配器生成与基础引擎相同的随机数，但以不同的顺序传递它们。模板参数 k 是适配器使用的内部表的大小。请求时，会从此表中随机选择一个随机数，然后用基础引擎生成的新随机数替换它。

与随机数引擎一样，有许多预定义的引擎适配器可用。下一节概述了预定义的引擎和引擎适配器。

## 预定义的引擎和引擎适配器

如前所述，不建议为伪随机数引擎和引擎适配器指定自己的参数，而是应使用标准引擎之一。C++ 标准库定义了以下预定义生成器，均位于 <random> 中。它们都有复杂的模板参数，但使用它们无需理解这些参数。

| 预定义生成器 | 类模板 |
| :--- | :--- |
| minstd_rand0 | linear_congruential_engine |
| minstd_rand | linear_congruential_engine |
| mt19937 | mersenne_twister_engine |
| mt19937_64 | mersenne_twister_engine |
| ranlux24_base | subtract_with_carry_engine |
| ranlux48_base | subtract_with_carry_engine |
| ranlux24 | discard_block_engine |
| ranlux48 | discard_block_engine |
| knuth_b | shuffle_order_engine |
| default_random_engine | 由实现定义 |

default_random_engine 取决于编译器。

下一节给出了如何使用这些预定义引擎的示例。

## 生成随机数

在生成任何随机数之前，首先需要创建一个引擎实例。如果使用基于软件的引擎，还需要定义一个分布。分布是描述数字在某个范围内分布方式的数学公式。创建引擎的推荐方法是使用上一节讨论的预定义引擎之一。

以下示例使用名为 mt19937 的预定义引擎，即梅森旋转引擎。这是一个基于软件的生成器。与旧的 rand() 生成器一样，基于软件的引擎必须用种子初始化。与 srand() 一起使用的种子通常是当前时间。在现代 C++ 中，建议使用 random_device 生成种子。以下是一个示例：

```
random_device seeder;
mt19937 engine { seeder() };
```

如前所述，大多数现代系统都有具有适当熵的 random_device 实现。如果不确定代码将在其上运行的系统上的 random_device 实现是否具有适当熵，则可以使用基于时间的种子作为后备：

```
random_device seeder;
const auto seed { seeder.entropy() ? seeder() : time(nullptr) };
mt19937 engine { static_cast<mt19937::result_type>(seed) };
```

接下来，定义一个分布。此示例使用范围为 1 到 99 的均匀整数分布。分布将在下一节详细说明，但此均匀分布足够简单，可用于此示例：

```
uniform_int_distribution<int> distribution { 1, 99 };
```

定义引擎和分布后，可以通过调用分布的函数调用运算符并将引擎作为参数传递来生成随机数。对于此示例，写作 distribution( engine )：

```
print( "{}", distribution( engine ) );
```

可以看出，使用基于软件的引擎生成随机数时，始终需要指定引擎和分布。在第 19 章“函数指针、函数对象和 Lambda 表达式”中介绍的 std::bind() 实用程序可用于在生成随机数时消除同时指定分布和引擎的需要。以下示例使用与前一个示例相同的 mt19937 引擎和均匀分布，但它通过使用 std::bind() 将引擎绑定为 distribution() 的第一个参数来定义 generator。这样，您可以不带任何参数调用 generator() 来生成随机数。然后示例演示了将 generator() 与受限的 ranges::generate() 算法结合使用，以用随机数填充包含十个元素的 vector。generate() 算法在第 20 章“掌握标准库算法”中讨论。

```
auto generator { bind( distribution, engine ) };
vector<int> values( 10 );
ranges::generate( values, generator );
print( "{:n}", values );
```

> 注意 请记住，generate() 算法会覆盖现有元素而不会插入新元素。这意味着您首先需要调整 vector 的大小以容纳所需的元素数量，然后再调用 generate() 算法。前一个示例通过将大小作为参数传递给构造函数来设置 vector 的大小。

即使不知道 generator 的精确类型，仍然可以将 generator 传递给想要使用该 generator 的另一个函数。您有几种选择：使用类型为 std::function<int()> 的参数或使用函数模板。前一个示例可以调整为在名为 fillVector() 的函数中生成随机数。以下是使用 std::function 的实现：

```
void fillVector(vector<int>& values, const function<int()>& generator)
{
    ranges::generate(values, generator);
}
```

以下是受限函数模板变体：

```
template <invocable T>
void fillVector(vector<T>& values, const T& generator)
{
    ranges::generate(values, generator);
}
```

可以使用缩写函数模板语法将其简化：

```
void fillVector(vector<int>& values, const auto& generator)
{
    ranges::generate(values, generator);
}
```

最后，可以按以下方式使用此函数：

```
vector<int> values(10);
fillVector(values, generator);
```

> 警告 随机数生成器不是线程安全的。如果需要在多个线程中生成随机数，应该在每个线程中创建一个生成器，而不是在多个线程之间共享一个生成器。第 27 章“使用 C++ 进行多线程编程”介绍了多线程。

## 随机数分布

分布是描述数字在某个范围内分布方式的数学公式。随机数生成器库附带了以下分布，可与伪随机数引擎一起用于定义生成的随机数的分布。这是一种紧凑的表示。每个分布的第一行是名称和类模板参数（如果有）。接下来的几行是分布的构造函数。仅显示每个分布的一个构造函数，以让您了解该类。有关每个分布的所有构造函数和成员函数的详细列表，请参阅标准库参考（参见附录 B）。

以下是可用的均匀整数分布：

```cpp
template<class IntType = int> class uniform_int_distribution
    uniform_int_distribution(IntType a = 0,
                             IntType b = numeric_limits<IntType>::max());
template<class RealType = double> class uniform_real_distribution
    uniform_real_distribution(RealType a = 0.0, RealType b = 1.0);
```

以下是可用的伯努利分布（第一个生成随机布尔值，而最后三个生成随机非负整数值，所有这些均根据离散概率分布）：

```cpp
class bernoulli_distribution
    bernoulli_distribution(double p = 0.5);
template<class IntType = int> class binomial_distribution
    binomial_distribution(IntType t = 1, double p = 0.5);
template<class IntType = int> class geometric_distribution
    geometric_distribution(double p = 0.5);
template<class IntType = int> class negative_binomial_distribution
    negative_binomial_distribution(IntType k = 1, double p = 0.5);
```

以下是可用的泊松分布（根据离散概率分布生成随机非负整数值）：

```cpp
template<class IntType = int> class poisson_distribution
    poisson_distribution(double mean = 1.0);
template<class RealType = double> class exponential_distribution
    exponential_distribution(RealType lambda = 1.0);
template<class RealType = double> class gamma_distribution
    gamma_distribution(RealType alpha = 1.0, RealType beta = 1.0);
template<class RealType = double> class weibull_distribution
    weibull_distribution(RealType a = 1.0, RealType b = 1.0);
template<class RealType = double> class extreme_value_distribution
    extreme_value_distribution(RealType a = 0.0, RealType b = 1.0);
```

以下是可用的正态分布：

```cpp
template<class RealType = double> class normal_distribution
    normal_distribution(RealType mean = 0.0, RealType stddev = 1.0);
template<class RealType = double> class lognormal_distribution
    lognormal_distribution(RealType m = 0.0, RealType s = 1.0);
template<class RealType = double> class chi_squared_distribution
    chi_squared_distribution(RealType n = 1);
template<class RealType = double> class cauchy_distribution
    cauchy_distribution(RealType a = 0.0, RealType b = 1.0);
template<class RealType = double> class fisher_f_distribution
    fisher_f_distribution(RealType m = 1, RealType n = 1);
template<class RealType = double> class student_t_distribution
    student_t_distribution(RealType n = 1);
```

