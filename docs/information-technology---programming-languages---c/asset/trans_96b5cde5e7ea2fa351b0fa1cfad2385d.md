

| 表达式 | 返回类型 | 前置/后置条件 | 复杂度 |
| :--- | :--- | :--- | :--- |
| `is >> v` | `is` 类型的引用 | 当 `is.fmtflags` 设置为 `ios_base::dec` 时，根据从 `is` 读取的文本表示设置 `v` 的状态。如果遇到错误输入，则确保 `v` 的状态在操作中保持不变，并调用 `is.setstate(ios::failbit)`（可能抛出 `ios::failure` [27.5.5.4]）。如果通过 `os << x` 写入的文本表示随后通过 `is >> v` 读取，则 `x == v`，前提是没有对 `x` 或 `v` 进行中间调用。pre: `is` 提供了先前使用与 `is` 具有相同 imbued locale 的输出流写入的文本表示，且其类型的模板特化参数 `charT` 和 `traits` 分别与 `is` 的相同。post: `is.fmtflags` 保持不变。 | O(状态大小) |

5 E 必须满足可拷贝构造（表 21）和可拷贝赋值（表 23）类型的要求。这些操作的复杂度均不应超过 O(状态大小)。

## 26.5.1.5 随机数引擎适配器要求

1 类型 A 的随机数引擎适配器（通常简称为适配器）a 是一种随机数引擎，它获取由其他某个随机数引擎产生的值，并对这些值应用算法，以提供一系列具有不同随机性属性的值。以这种方式被适配的类型 B 的引擎 b 在此上下文中被称为基础引擎。表达式 `a.base()` 应为有效，并应返回 a 的基础引擎的 const 引用。

2 随机数引擎类型的要求在应用于随机数引擎适配器类型时，应按以下方式理解。

```
A::A();
```

3 效果：基础引擎仿佛通过其默认构造函数进行初始化。

```
bool operator==(const A& a1, const A& a2);
```

4 返回：如果 a1 的基础引擎等于 a2 的基础引擎，则返回 true；否则返回 false。

§ 26.5.1.5

```
A::A(result_type s);
Effects: The base engine is initialized with s.
template<class Sseq> void A::A(Sseq q);
Effects: The base engine is initialized with q.
void seed();
Effects: With b as the base engine, invokes b.seed().
void seed(result_type s);
Effects: With b as the base engine, invokes b.seed(s).
template<class Sseq> void seed(Sseq q);
Effects: With b as the base engine, invokes b.seed(q).
```

A 还应满足以下附加要求：

- 每个函数的复杂度不应超过对基础引擎应用相应函数的复杂度。
- A 的状态应包括其基础引擎的状态。A 的状态大小不应小于基础引擎的状态大小。
- 拷贝 A 的状态（例如，在拷贝构造或拷贝赋值期间）应包括拷贝 A 的基础引擎的状态。
- A 的文本表示应包括其基础引擎的文本表示。

## 26.5.1.6 随机数分布要求

1 类型 D 的随机数分布（通常简称为分布）d 是一个函数对象，它返回的值分布遵循关联的数学概率密度函数 p(z) 或关联的离散概率函数 P(z_i)。分布的规范标识其关联的概率函数 p(z) 或 P(z_i)。

2 关联概率函数通常使用某些外部提供的量来表示，这些量称为分布的参数。在此上下文中，此类分布参数通过例如写出 p(z | a, b) 或 P(z_i | a, b) 来命名特定参数，或通过例如写出 p(z | {p}) 或 P(z_i | {p}) 来表示分布的参数 p 作为一个整体。

3 如果表 118 中显示的表达式有效并具有指示的语义，并且 D 及其关联类型也满足本节 26.5.1.6 的所有其他要求，则类 D 满足随机数分布的要求。在该表和本节中，

- T 是 D 的关联 result_type 命名的类型；
- P 是 D 的关联 param_type 命名的类型；
- d 是 D 的一个值，x 和 y 是 D 的（可能是 const）值；
- glb 和 ub 是 T 的值，分别对应 d 的 operator() 可能返回的值的最大下界和最小上界，由 d 参数的当前值确定；
- p 是 P 的（可能是 const）值；
- g、g1 和 g2 是满足均匀随机数生成器 [26.5.1.3] 要求的类型的值；
- os 是某个类模板特化 basic_ostream<charT, traits> 类型的左值；且
- `is` 是某个类模板特化 basic_istream<charT, traits> 类型的左值；

其中 charT 和 traits 根据子句 21 和 27 进行约束。

### 表 118 — 随机数分布要求

| 表达式 | 返回类型 | 前置/后置条件 | 复杂度 |
| :--- | :--- | :--- | :--- |
| D::result_type | T | T 是算术类型（3.9.1）。 | 编译时 |
| D::param_type | P | | 编译时 |
| D() | | 创建一个分布，其行为与任何其他类型 D 的新默认构造分布的行为无法区分。 | 常数 |
| D(p) | | 创建一个分布，其行为与直接从用于构造 p 的值新构造的分布的行为无法区分。 | 与 p 的构造相同 |
| d.reset() | void | 随后对 d 的使用不依赖于在调用 reset 之前由任何引擎产生的值。 | 常数 |
| x.param() | P | 返回一个值 p，使得 D(p).param() == p。 | 不差于 D(p) 的复杂度 |
| d.param(p) | void | 后置：d.param() == p。 | 不差于 D(p) 的复杂度 |
| d(g) | T | 使用 p = d.param()，使用同一对象 g 的连续调用返回的数字序列随机分布，遵循关联的 p(z|{p}) 或 P(z_i|{p}) 函数。 | 对 g 的摊销常数次调用 |
| d(g,p) | T | 使用相同对象 g 和 p 的连续调用返回的数字序列随机分布，遵循关联的 p(z|{p}) 或 P(z_i|{p}) 函数。 | 对 g 的摊销常数次调用 |
| x.min() | T | 返回 glb。 | 常数 |
| x.max() | T | 返回 lub。 | 常数 |
| `x == y` | `bool` | 该运算符是等价关系。如果 x.param() == y.param() 且 S1 == S2，则返回 true，其中 S1 和 S2 分别是通过重复未来调用 x(g1) 和 y(g2) 将生成的无限值序列（在 g1 == g2 时）。否则返回 false。 | 常数 |
| `x != y` | `bool` | !(x == y)。 | 与 x == y 相同。 |
| `os << x` | os 类型的引用 | 将 x 的参数和额外内部数据的文本表示写入 os。后置：os.fmtflags 和填充字符保持不变。 | |
| `is >> d` | is 类型的引用 | 从 is 恢复值 d 的参数和额外内部数据。如果遇到错误输入，则确保 d 在操作中保持不变，并调用 is.setstate(ios::failbit)（可能抛出 ios::failure [27.5.5.4]）。前置：is 提供了先前使用具有相同 imbued locale 且其类型的模板特化参数 charT 和 traits 与 is 相同的 os 写入的文本表示。后置：is.fmtflags 保持不变。 | |

4 D 必须满足可拷贝构造（表 21）和可拷贝赋值（表 23）类型的要求。

5 通过重复调用 d(g) 产生的数字序列应独立于在 d(g) 的任何调用之间对 os << d 或 D 的任何 const 成员函数的调用。

6 如果使用 os << x 写入文本表示，并使用 is >> y 将该表示恢复到同一类型的同一对象或不同对象 y 中，则对 y(g) 的重复调用应产生与对 x(g) 的重复调用相同的数字序列。

7 未指定 D::param_type 是作为（嵌套）类声明还是通过 typedef 声明。在本小节 26.5 中，D::param_type 的声明仅以 typedef 形式出现，以便于说明。

8 P 必须满足可拷贝构造（表 21）、可拷贝赋值（表 23）和可相等比较（表 17）类型的要求。

§ 26.5.1.6

