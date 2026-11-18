

9 对于 D 中每个接受与分布参数对应的参数的构造函数，P 应当具有相应的构造函数，遵循相同的要求，并接受数量、类型和默认值均相同的参数。此外，对于 D 中每个返回与分布参数对应的值的成员函数，P 应当具有同名、同类型、同语义的相应成员函数。

10 P 应当具有如下形式的声明

```
typedef D distribution_type;
```

## 26.5.2 头文件 <random> 概要

```
#include <initializer_list>

namespace std {
// 26.5.3.1, class template linear_congruential_engine
template<class UIntType, UIntType a, UIntType c, UIntType m>
class linear_congruential_engine;

// 26.5.3.2, class template mersenne_twister_engine
template<class UIntType, size_t w, size_t n, size_t m, size_t r,
         UIntType a, size_t u, UIntType d, size_t s,
         UIntType b, size_t t,
         UIntType c, size_t l, UIntType f>
class mersenne_twister_engine;

// 26.5.3.3, class template subtract_with_carry_engine
template<class UIntType, size_t w, size_t s, size_t r>
class subtract_with_carry_engine;

// 26.5.4.2, class template discard_block_engine
template<class Engine, size_t p, size_t r>
class discard_block_engine;

// 26.5.4.3, class template independent_bits_engine
template<class Engine, size_t w, class UIntType>
class independent_bits_engine;

// 26.5.4.4, class template shuffle_order_engine
template<class Engine, size_t k>
class shuffle_order_engine;

// 26.5.5, engines and engine adaptors with predefined parameters
typedef see below minstd_rand0;
typedef see below minstd_rand;
typedef see below mt19937;
typedef see below mt19937_64;
typedef see below ranlux24_base;
typedef see below ranlux48_base;
typedef see below ranlux24;
typedef see below ranlux48;
typedef see below knuth_b;
typedef see below default_random_engine;

// 26.5.6, class random_device
class random_device;
// 26.5.7.1, class seed_seq
class seed_seq;
// 26.5.7.2, function template generate_canonical
template<class RealType, size_t bits, class URNG>
RealType generate_canonical(URNG& g);
// 26.5.8.2.1, class template uniform_int_distribution
template<class IntType = int>
class uniform_int_distribution;
// 26.5.8.2.2, class template uniform_real_distribution
template<class RealType = double>
class uniform_real_distribution;
// 26.5.8.3.1, class bernoulli_distribution
class bernoulli_distribution;
// 26.5.8.3.2, class template binomial_distribution
template<class IntType = int>
class binomial_distribution;
// 26.5.8.3.3, class template geometric_distribution
template<class IntType = int>
class geometric_distribution;
// 26.5.8.3.4, class template negative_binomial_distribution
template<class IntType = int>
class negative_binomial_distribution;
// 26.5.8.4.1, class template poisson_distribution
template<class IntType = int>
class poisson_distribution;
// 26.5.8.4.2, class template exponential_distribution
template<class RealType = double>
class exponential_distribution;
// 26.5.8.4.3, class template gamma_distribution
template<class RealType = double>
class gamma_distribution;
// 26.5.8.4.4, class template weibull_distribution
template<class RealType = double>
class weibull_distribution;
// 26.5.8.4.5, class template extreme_value_distribution
template<class RealType = double>
class extreme_value_distribution;
// 26.5.8.5.1, class template normal_distribution
template<class RealType = double>
class normal_distribution;

// 26.5.8.5.2, class template lognormal_distribution
template<class RealType = double>
class lognormal_distribution;

// 26.5.8.5.3, class template chi_squared_distribution
template<class RealType = double>
class chi_squared_distribution;

// 26.5.8.5.4, class template cauchy_distribution
template<class RealType = double>
class cauchy_distribution;

// 26.5.8.5.5, class template fisher_f_distribution
template<class RealType = double>
class fisher_f_distribution;

// 26.5.8.5.6, class template student_t_distribution
template<class RealType = double>
class student_t_distribution;

// 26.5.8.6.1, class template discrete_distribution
template<class IntType = int>
class discrete_distribution;

// 26.5.8.6.2, class template piecewise_constant_distribution
template<class RealType = double>
class piecewise_constant_distribution;

// 26.5.8.6.3, class template piecewise_linear_distribution
template<class RealType = double>
class piecewise_linear_distribution;

} // namespace std
```

## 26.5.3 随机数引擎类模板 [rand.eng]

- 1 从本节 26.5.3 中指定的类模板实例化的每种类型均满足随机数引擎（26.5.1.4）类型的要求。

- 2 除非另有规定，本节 26.5.3 中指定的每个函数的复杂度均为常数。

- 3 除非另有规定，本节 26.5.3 中描述的没有函数会抛出异常。

- 4 本节 26.5.3 仅对未在 26.5.1.4 中描述的引擎操作，或具有额外语义信息的操作提供描述。特别是，拷贝构造函数、拷贝赋值运算符、流运算符以及相等和不相等运算符的声明未在概要中显示。

- 5 本节 26.5.3 中指定的每个模板都要求其非类型模板参数的值之间满足一个或多个关系。如果任何此类必需关系不成立，则实例化这些模板的任何程序均属于格式错误。

- 6 对于本小节（26.5.3）和子小节 26.5.4 中定义的每个随机数引擎和每个随机数引擎适配器 X：
  - 如果使用不符合种子序列资格的类型 Sseq 调用构造函数

    ```
    template <class Sseq> explicit X(Sseq& q);
    ```

    则该构造函数不参与重载决议；

  - 如果使用不符合种子序列资格的类型 Sseq 调用成员函数

    ```
    template <class Sseq> void seed(Sseq& q);
    ```

    则该函数不参与重载决议。

实现确定某类型不能作为种子序列的程度未指定，但最低限度，如果某类型可以隐式转换为 X::result_type，则其不符合种子序列资格。

### 26.5.3.1 类模板 linear_congruential_engine [rand.eng.lcong]

1 linear_congruential_engine 随机数引擎生成无符号整数随机数。linear_congruential_engine 对象 x 的状态 x_i 大小为 1，由单个整数组成。转换算法是形式为 TA(x_i) = (a · x_i + c) mod m 的模线性函数；生成算法是 GA(x_i) = x_{i+1}。

```
template<class UIntType, UIntType a, UIntType c, UIntType m>
class linear_congruential_engine
{
public:
// types
typedef UIntType result_type;
// engine characteristics
static constexpr result_type multiplier = a;
static constexpr result_type increment = c;
static constexpr result_type modulus = m;
static constexpr result_type min() { return c == 0u ? 1u : 0u; }
static constexpr result_type max() { return m - 1u; }
static constexpr result_type default_seed = 1u;
// constructors and seeding functions
explicit linear_congruential_engine(result_type s = default_seed);
template<class Sseq> explicit linear_congruential_engine(Sseq& q);
void seed(result_type s = default_seed);
template<class Sseq> void seed(Sseq& q);
// generating functions
result_type operator()();
void discard(unsigned long long z);
};
```

2 如果模板参数 m 为 0，则本节 26.5.3.1 中使用的模数 m 为 numeric_limits<result_type>::max() 加 1。[注：m 不必可表示为 result_type 类型的值。——注结束]

3 如果模板参数 m 不为 0，则应满足以下关系：a < m 且 c < m。

