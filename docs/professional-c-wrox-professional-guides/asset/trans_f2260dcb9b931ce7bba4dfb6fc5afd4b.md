

旧式 C 风格的 rand() 函数生成 0 到 RAND_MAX 范围内的随机数，RAND_MAX 由标准定义为至少 32767。不幸的是，rand() 的低阶位通常不够随机，这意味着，使用之前的 getRandom() 数字来生成一个小范围（例如 1 到 6）的随机数，将无法获得很好的随机性。

> 基于软件的随机数生成器永远无法生成真正的随机数，因此被称为伪随机数生成器，因为它们依赖数学公式来营造随机性的印象。

旧式 rand() 和 srand() 函数在灵活性方面不尽如人意。例如，你无法更改生成的随机数的分布。C++11 添加了一个强大的库，用于通过不同的算法和分布生成随机数。该库定义在 <random> 头文件中。该库有三个主要组件：引擎、引擎适配器和分布。随机数引擎负责生成实际的随机数，并存储生成后续随机数的状态。分布确定生成的随机数的范围，以及它们在该范围内的数学分布方式。随机数引擎适配器修改你与其关联的随机数引擎的结果。

## 随机数引擎

C++11 定义了以下随机数引擎模板：

- random_device
- linear_congruential_engine
- Mersenne_twister_engine
- subtract_with_carry_engine

random_device 引擎不是基于软件的生成器；它是一种特殊的引擎，需要连接到计算机的一段硬件来生成真正的非确定性随机数，例如利用物理定律。一种经典机制通过计算单位时间内的 α 粒子数来测量放射性同位素的衰变，或者类似的方法，但还有许多其他基于物理的随机数生成器，包括测量反向偏置二极管的“噪声”（从而消除了计算机中放射性源的顾虑）。这些机制的细节超出了本书的范围。

根据 random_device 的规范，如果计算机未连接此类设备，库可以自由使用一种软件算法。算法的选择由库设计者决定。

随机数生成器的质量称为其熵度量。random_device 类的 entropy() 方法在使用基于软件的伪随机数生成器时返回 0.0，如果连接了硬件设备，则返回非零值。非零值是连接设备熵的估计值。

使用 random_device 引擎非常简单：

```
random_device rnd;
cout << "Entropy: " << rnd.entropy() << endl;
cout << "Min value: " << rnd.min() << endl;
cout << "Max value: " << rnd.max() << endl;
cout << "Random number: " << rnd() << endl;
```

该程序的可能输出如下：

Entropy: 32
Min value: 0, Max value: 4294967295
Random number: 3590924439

除了 random_device 引擎之外，还有三个伪随机数引擎：

- 线性同余引擎只需极少的内存来存储其状态。状态是一个单一整数，包含最后生成的随机数，或者如果尚未生成任何随机数，则包含初始种子。该引擎的周期取决于一个算法参数，可高达 2^64，但通常更小。因此，当你需要高质量的随机数序列时，不应使用线性同余引擎。

- 在三个伪随机数引擎中，梅森旋转生成质量最高的随机数。梅森旋转的周期取决于一个算法参数，但远大于线性同余引擎的周期。存储梅森旋转状态所需的内存也取决于其参数，但远高于线性同余引擎的单个整数状态。例如，预定义的梅森旋转 mt19937 的周期为 2^19937-1，而状态包含 624 个整数或约 2.5 千字节。

- 减法借位引擎需要 25 个整数或约 100 字节的状态，然而，生成的随机数质量低于梅森旋转生成的数字。

引擎的数学细节超出了本书的范围，定义随机数质量需要数学背景。如果你想了解更多关于此主题的信息，可以查阅附录 B 中“随机数”部分的参考资料。

random_device 引擎易于使用，不需要任何参数。然而，创建三个伪随机数生成器之一的实例需要你指定多个数学参数，这可能很复杂。参数的选择极大地影响生成的随机数的质量。例如，mersenne_twister_engine 类的定义如下：

```
template<class UintType, size_t w, size_t n, size_t m, size_t r,
        UintType a, size_t u, UintType d, size_t s,
        UintType b, size_t t, UintType c, size_t l, UintType f>
class mersenne_twister_engine (...)
```

它需要 14 个参数。`linear_congruential_engine` 和 `subtract_with_carry_engine` 类也需要多个此类数学参数。因此，标准定义了一些预定义的引擎。一个示例是 `mt19937` 梅森旋转，定义如下：

```
typedef mersenne_twister_engine<uint_fast32_t, 32, 624, 397, 31,
0x9908b0df, 11, 0xffffffff, 7, 0x9d2c5680, 15, 0xefc60000, 18,
1812433253> mt19937;
```

除非你理解梅森旋转算法的细节，否则这些参数都是神奇数字。通常，除非你是伪随机数生成器数学方面的专家，否则不想修改这些参数中的任何一个。相反，强烈建议使用预定义的 `typedef`，例如 `mt19937`。预定义引擎的完整列表将在后续部分给出。

## 随机数引擎适配器

随机数引擎适配器修改你与其关联的随机数引擎的结果，该引擎称为 _base engine_。这是第 29 章中描述的 _adapter pattern_ 的一个示例。定义了以下三个适配器模板：

```
template<class Engine, size_t p, size_t r> class
discard_block_engine (...)
template<class Engine, size_t w, class UIntType> class
independent_bits_engine (...)
template<class Engine, size_t k> class
shuffle_order_engine (...)
```

`discard_block_engine` 适配器通过丢弃其基础引擎生成的一些值来生成随机数。它需要三个参数：要适配的引擎、块大小 _p_ 和使用的块大小 _r_。基础引擎用于生成 _p_ 个随机数。然后适配器丢弃其中的 _p_-_r_ 个数字，并返回剩余的 _r_ 个数字。

`independent_bits_engine` 适配器通过组合基础引擎生成的多个随机数，生成具有给定位数 _w_ 的随机数。

`shuffle_order_engine` 适配器生成与基础引擎生成的相同随机数，但以不同的顺序传递它们。

这些适配器的精确工作原理取决于数学，超出了本书的范围。

标准包含一些预定义的引擎适配器。以下部分列出了预定义的引擎和引擎适配器。

