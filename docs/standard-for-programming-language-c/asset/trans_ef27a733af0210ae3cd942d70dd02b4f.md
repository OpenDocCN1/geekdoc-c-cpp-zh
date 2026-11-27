

template<class Sseq> A::A(Sseq&& q);

6 效果：基础引擎使用 q 进行初始化。

void effect();

7 效果：以 b 为基础引擎，调用 b.seed()。

void seed(result_type s);

8 效果：以 b 为基础引擎，调用 b.seed(s)。

template<class Sseq> void seed(Sseq&& q);

9 效果：以 b 为基础引擎，调用 b.seed(q)。

10 A 还应满足以下附加要求：

- a) 每个函数的复杂度不得超过应用于基础引擎的相应函数的复杂度。
- b) A 的状态应包括其基础引擎的状态。A 的状态大小不得小于基础引擎的大小。
- c) 复制 A 的状态（例如，在复制构造或复制赋值期间）应包括复制 A 的基础引擎的状态。
- d) A 的文本表示应包括其基础引擎的文本表示。

## 26.6.1.6 随机数分布要求 [rand.req.dist]

1 类型 D 的随机数分布（通常简称为分布）d 是一个函数对象，它返回的值根据相关的数学概率密度函数 p(z) 或相关的离散概率函数 P(z_i) 分布。分布的规范标识其相关的概率函数 p(z) 或 P(z_i)。

2 相关概率函数通常使用某些外部提供的量来表示，这些量称为分布的参数。在此上下文中，此类分布参数通过编写（例如）p(z | a, b) 或 P(z_i | a, b) 来命名特定参数，或通过编写（例如）p(z | {p}) 或 P(z_i | {p}) 来表示分布的参数 p 作为一个整体。

3 如果表 105 中显示的表达式有效并具有指示的语义，并且 D 及其关联类型也满足本节 26.6.1.6 的所有其他要求，则类 D 满足随机数分布的要求。在该表和本节中，

- a) T 是 D 的关联 result_type 命名的类型；
- b) P 是 D 的关联 param_type 命名的类型；
- c) d 是 D 的一个值，x 和 y 是 D 的（可能是 const）值；
- d) glb 和 lub 是 T 的值，分别对应 d 的 operator() 可能返回的值的最大下界和最小上界，由 d 的参数的当前值确定；
- e) p 是 P 的一个（可能是 const）值；
- f) g、g1 和 g2 是满足均匀随机位生成器（26.6.1.3）要求的类型的左值；
- g) os 是某个类模板特化 basic_ostream<charT, traits> 的类型的左值；且
- h) is 是某个类模板特化 basic_istream<charT, traits> 的类型的左值；

其中 charT 和 traits 根据第 21 章和第 27 章进行约束。

| 表达式 | 返回类型 | 前/后条件 | 复杂度 |
| --- | --- | --- | --- |
| D::result_type | T | T 是算术类型 (3.9.1)。 | 编译时 |
| D::param_type | P | | 编译时 |
| D() | | 创建一个分布，其行为与任何其他新默认构造的类型 D 的分布的行为无法区分。 | 常数 |
| D(p) | | 创建一个分布，其行为与直接从用于构造 p 的值新构造的分布的行为无法区分。 | 与 p 的构造相同 |
| d.reset() | void | 在调用 reset 之后，对 d 的后续使用不依赖于任何引擎生成的值。 | 常数 |
| x.param() | P | 返回一个值 p，使得 D(p).param() == p。 | 不差于 D(p) 的复杂度 |
| d.param(p) | void | 后条件：d.param() == p。 | 不差于 D(p) 的复杂度 |
| d(g) | T | 使用 p = d.param()，使用同一对象 g 的连续调用返回的数字序列根据相关的 p(z|{p}) 或 P(z_i|{p}) 函数随机分布。 | g 的摊销常数次调用 |
| d(g,p) | T | 使用相同对象 g 和 p 的连续调用返回的数字序列根据相关的 p(z|{p}) 或 P(z_i|{p}) 函数随机分布。 | g 的摊销常数次调用 |
| x.min() | T | 返回 glb。 | 常数 |
| x.max() | T | 返回 lub。 | 常数 |
| `x == y` | `bool` | 该运算符是等价关系。如果 `x.param() == y.param()` 且 `S1 == S2`，则返回 `true`，其中 `S1` 和 `S2` 分别是通过重复未来调用 `x(g1)` 和 `y(g2)`（每当 `g1 == g2` 时）将生成的无限值序列。否则返回 `false`。 | `常数` |
| `x != y` | `bool` | `!(x == y).` | `与 x == y 相同.` |
| `os << x` | `os 类型的引用` | 将 `x` 的参数和额外内部数据的文本表示写入 `os`。<br>`后条件：` `os.fmtflags` 和填充字符保持不变。 | |
| `is >> d` | `is 类型的引用` | 从 `is` 恢复左值 `d` 的参数和额外内部数据。如果遇到错误输入，则确保 `d` 在操作中保持不变，并调用 `is.setstate(ios::failbit)`（可能抛出 `ios::failure` [27.5.5.4]）。<br>`要求：` is 提供了以前使用 `os` 写入的文本表示，该 `os` 的 imbued locale 及其类型的模板特化参数 `charT` 和 `traits` 与 `is` 的相同。<br>`后条件：` `is.fmtflags` 保持不变。 | |

- 4. D 应满足 CopyConstructible（表 24）和 CopyAssignable（表 26）类型的要求。
- 5. 通过重复调用 d(g) 生成的数字序列应独立于在任何 d(g) 调用之间的任何 os << d 调用或 D 的任何 const 成员函数。
- 6. 如果使用 os << x 写入文本表示，并使用 is >> y 将该表示恢复到同一类型的同一对象或不同对象 y 中，则重复调用 y(g) 应产生与重复调用 x(g) 相同的数字序列。
- 7. 未指定 D::param_type 是作为（嵌套）类还是通过 typedef 声明。在本小节 26.6 中，D::param_type 的声明仅以 typedef 形式出现，以方便说明。
- 8. P 应满足 CopyConstructible（表 24）、CopyAssignable（表 26）和 EqualityComparable（表 20）类型的要求。
- 9. 对于 D 的每个接受与分布参数对应的参数的构造函数，P 应具有相应的构造函数，受相同要求约束，并接受数量、类型和默认值相同的参数。此外，对于 D 的每个返回与分布参数对应的值的成员函数，P 应具有名称、类型和语义相同的相应成员函数。

10 P 应具有如下形式的声明

```
using distribution_type = D;
```

## 26.6.2 头文件 <random> 概要 [rand.synopsis]

```
#include <initializer_list>

namespace std {

// 26.6.3.1, class template linear_congruential_engine
template<class UIntType, UIntType a, UIntType c, UIntType m>
class linear_congruential_engine;

// 26.6.3.2, class template mersenne_twister_engine
template<class UIntType, size_t w, size_t n, size_t m, size_t r,
         UIntType a, size_t u, UIntType d, size_t s,
         UIntType b, size_t t,
         UIntType c, size_t l, UIntType f>
class mersenne_twister_engine;

// 26.6.3.3, class template subtract_with_carry_engine
template<class UIntType, size_t w, size_t s, size_t r>
class subtract_with_carry_engine;

// 26.6.4.2, class template discard_block_engine
template<class Engine, size_t p, size_t r>
class discard_block_engine;

// 26.6.4.3, class template independent_bits_engine
template<class Engine, size_t w, class UIntType>
class independent_bits_engine;

// 26.6.4.4, class template shuffle_order_engine
template<class Engine, size_t k>
class shuffle_order_engine;

// 26.6.5, engines and engine adaptors with predefined parameters
using minstd_rand0 = see below;
using minstd_rand = see below;
using mt19937 = see below;
using mt19937_64 = see below;
using ranlux24_base = see below;
using ranlux48_base = see below;
using ranlux24 = see below;
using ranlux48 = see below;
using knuth_b = see below;

using default_random_engine = see below;

// 26.6.6, class random_device
class random_device;
```

