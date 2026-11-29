

## 40.7.3 分布

伯努利分布反映了不同加载程度硬币抛掷序列的情况：

### 伯努利分布（§iso.26.5.8.3）

| 分布 | 前提条件 | 默认值 | 结果 |
| :--- | :--- | :--- | :--- |
| `bernoulli_distribution(p)` | $0 \le p < 1$ | $(0.5)$ | $\{true, false\}$ |

$$
P(b \mid p) = \begin{cases} p & \text{if } b = true \\ 1 - p & \text{if } b = false \end{cases}
$$

| 分布 | 前提条件 | 默认值 | 结果 |
| :--- | :--- | :--- | :--- |
| `binomial_distribution<I>(t,p)` | $0 \le p \le 1$ 且 $0 \le t$ | $(1, 0.5)$ | $[0:\infty)$ |

$$
P(i \mid t, p) = \binom{t}{i} p^i (1 - p)^{t - i}
$$

| 分布 | 前提条件 | 默认值 | 结果 |
| :--- | :--- | :--- | :--- |
| `geometric_distribution<I>(p)` | $0 < p < 1$ | $(0.5)$ | $[0:\infty)$ |

$$
P(i \mid p) = p(1 - p)^i
$$

| 分布 | 前提条件 | 默认值 | 结果 |
| :--- | :--- | :--- | :--- |
| `negative_binomial_distribution<I>(k,p)` | $0 < p < 1$ 且 $0 < k$ | $(1, 0.5)$ | $[0:\infty)$ |

$$
P(i \mid k, p) = \binom{k + i - 1}{i} p^k (1 - p)^i
$$

泊松分布表达了在固定的时间和/或空间区间内发生特定数量事件的概率：

### 泊松分布（§iso.26.5.8.4）

| 分布 | 前提条件 | 默认值 | 结果 |
| :--- | :--- | :--- | :--- |
| `poisson_distribution<I>(m)` | $0 < m$ | $(1.0)$ | $[0:\infty)$ |

$$
P(i \mid \mu) = \frac{e^{-\mu} \mu^i}{i!}
$$

| 分布 | 前提条件 | 默认值 | 结果 |
| :--- | :--- | :--- | :--- |
| `exponential_distribution<R>(lambda)` | $1 < \lambda$ | $(1.0)$ | $(0:\infty)$ |

$$
p(x \mid \lambda) = \lambda e^{-\lambda x}
$$

| 分布 | 前提条件 | 默认值 | 结果 |
| :--- | :--- | :--- | :--- |
| `gamma_distribution<R,R>(alpha,beta)` | $0 < \alpha$ 且 $0 < \beta$ | $(1.0, 1.0)$ | $(0:\infty)$ |

$$
p(x \mid \alpha, \beta) = \frac{e^{-x/\beta} x^{\alpha - 1}}{\beta^\alpha \Gamma(\alpha)}
$$

| 分布 | 前提条件 | 默认值 | 结果 |
| :--- | :--- | :--- | :--- |
| `weibull_distribution<R>(a,b)` | $0 < a$ 且 $0 < b$ | $(1.0, 1.0)$ | $[0:\infty)$ |

$$
p(x \mid a, b) = \frac{a}{b} \left( \frac{x}{b} \right)^{a-1} \exp \left( - \left( \frac{x}{b} \right)^a \right)
$$

| 分布 | 前提条件 | 默认值 | 结果 |
| :--- | :--- | :--- | :--- |
| `extreme_value_distribution<R>(a,b)` | $0 < b$ | $(0.0, 1.0)$ | $R$ |

$$
p(x \mid a, b) = \frac{1}{b} \exp \left( - \frac{a - x}{b} \right) \exp \left( - \exp \left( - \frac{a - x}{b} \right) \right)
$$

正态分布将实数值映射到实数值。最简单的是著名的“钟形曲线”，它将值对称地分布在峰值（均值）周围，元素与均值的距离由标准差参数控制：

### 正态分布（§iso.26.5.8.5）

| 分布 | 前提条件 | 默认值 | 结果 |
| :--- | :--- | :--- | :--- |
| `normal_distribution<R>(m,s)` | $0 < s$ | $(0.0, 1.0)$ | $R$ |

$$
p(x \mid \mu, \sigma) = \frac{1}{\sigma\sqrt{2\pi}} \exp \left( -\frac{(x - \mu)^2}{2\sigma^2} \right)
$$

| 分布 | 前提条件 | 默认值 | 结果 |
| :--- | :--- | :--- | :--- |
| `lognormal_distribution<R>(m,s)` | $0 < s$ | $(0.0, 1.0)$ | $>0$ |

$$
p(x \mid m, s) = \frac{1}{x s \sqrt{2\pi}} \exp \left( -\frac{(\ln x - m)^2}{2s^2} \right)
$$

| 分布 | 前提条件 | 默认值 | 结果 |
| :--- | :--- | :--- | :--- |
| `chi_squared_distribution<R>(n)` | $0 < n$ | $(1)$ | $>0$ |

$$
p(x \mid n) = \frac{x^{n/2 - 1} e^{-x/2}}{2^{n/2} \Gamma(n/2)}
$$

| 分布 | 前提条件 | 默认值 | 结果 |
| :--- | :--- | :--- | :--- |
| `cauchy_distribution<R>(a,b)` | $0 < b$ | $(0.0, 1.0)$ | $R$ |

$$
p(x \mid a, b) = \frac{1}{\pi b \left( 1 + \left( \frac{x - a}{b} \right)^2 \right)}
$$

| 分布 | 前提条件 | 默认值 | 结果 |
| :--- | :--- | :--- | :--- |
| `fisher_f_distribution<R>(m,n)` | $0 < m$ 且 $0 < n$ | $(1, 1)$ | $>0$ |

$$
p(x \mid m, n) = \frac{\Gamma\left( \frac{m + n}{2} \right)}{\Gamma\left( \frac{m}{2} \right) \Gamma\left( \frac{n}{2} \right)} \left( \frac{m}{n} \right)^{m/2} \frac{x^{m/2 - 1}}{\left( 1 + \frac{m}{n} x \right)^{(m + n)/2}}
$$

| 分布 | 前提条件 | 默认值 | 结果 |
| :--- | :--- | :--- | :--- |
| `student_t_distribution<R>(n)` | $0 < n$ | $(1)$ | $R$ |

$$
p(x \mid n) = \frac{\Gamma\left( \frac{n + 1}{2} \right)}{\sqrt{n \pi} \Gamma\left( \frac{n}{2} \right)} \left( 1 + \frac{x^2}{n} \right)^{-\frac{n + 1}{2}}
$$

为了直观感受这些分布，可以参考不同参数下的图形表示。此类图形很容易生成，甚至更容易在网络上找到。

抽样分布根据概率密度函数 P 将整数映射到特定范围：

### 抽样分布（§iso.26.5.8.6）

| 分布 | 前提条件 | 默认值 | 结果 |
| :--- | :--- | :--- | :--- |
| `discrete_distribution<I>{b,e}` | $0 \le b[i]$ | 无 | $[0:e-b)$ |

$$
P(i \mid p_0, \dots, p_{n-1}) = p_i
$$

序列 $[b:e)$ 提供权重 $w_i$，使得 $p_i = \frac{w_i}{S}$ 且 $0 < S = w_0 + \dots + w_{n-1}$，其中 $n = e - b$。

| 分布 | 前提条件 | 默认值 | 结果 |
| :--- | :--- | :--- | :--- |
| `discrete_distribution<I>(lst)` | - | - | - |
| `discrete_distribution<I>(lst.begin(), lst.end())` | - | - | - |
| `discrete_distribution<I>(n, min, max, f)` | - | - | - |
| `discrete_distribution<I>(b, e)` | - | - | - |

其中 $[b:e)$ 的第 i 个元素通过 $f(min + i \cdot (\frac{max - min}{n} + \frac{max - min}{2 \cdot n}))$ 获得

| 分布 | 前提条件 | 默认值 | 结果 |
| :--- | :--- | :--- | :--- |
| `piecewise_constant_distribution<R>{b,e,b2,e2}` | $b[i] < b[i+1]$ | 无 | $[*:b:e*(e-1))$ |

$$
P(x \mid x_0, \dots, x_n, p_0, \dots, p_n)
$$

| 分布 | 前提条件 | 默认值 | 结果 |
| :--- | :--- | :--- | :--- |
| `piecewise_linear_distribution<R>{b,e,b2,e2}` | $b[i] < b[i+1]$ | 无 | $[*:b:e*(e-1))$ |

$$
P(x \mid x_0, \dots, x_n, \rho_0, \dots, \rho_n)
$$

$$
\rho = \frac{\rho_{i+1} b_i - \rho_i b_{i+1} + x (\rho_i - \rho_{i+1})}{b_i - b_{i+1}}
$$

其中 $b_i < x < b_{i+1}$

$$
\rho_i = \frac{w_i}{S} \quad \text{where} \quad S = \sum_{i=0}^{n-1} \frac{w_i w_{i+1}}{2} (b_{i+1} - b_i)^2 + w_0^2 (b_1 - b_0)
$$

*   $[b:e]$ 是区间边界
*   $[b_2:e_2]$ 是权重

## 40.7.4 C 风格随机数

在 `<cstdlib>` 和 `<stdlib.h>` 中，标准库提供了生成随机数的简单基础：

```cpp
#define RAND_MAX implementation_defined /* large positive integer */
int rand();
// pseudo-random number between 0 and RAND_MAX
void srand(unsigned int i);
// seed random number generator by i
```

制造一个好的随机数生成器并不容易，不幸的是并非所有系统都能提供良好的 `rand()`。特别是随机数的低位往往不可靠，因此 `rand()%n` 不是生成 0 到 n–1 之间随机数的良好可移植方式。通常，`int((double(rand())/RAND_MAX)*n)` 能给出可接受的结果。然而，对于严肃的应用，基于 `uniform_int_distribution`（§40.7.3）的生成器将提供更可靠的结果。

调用 `srand(s)` 从给定的种子 s 开始一个新的随机数序列。

对于调试而言，给定种子的随机数序列可重复往往很重要。然而，我们通常希望每次实际运行都使用新的种子。事实上，为了使游戏不可预测，从程序环境中选取种子通常很有用。对于此类程序，来自实时时钟的一些位通常是很好的种子。

*   [1] 数值问题往往很微妙。如果你对数值问题的数学方面没有 100% 的把握，要么寻求专家建议，要么进行实验，或者两者都做；§29.1。
*   [2] 使用适合其用途的数值类型变体；§40.2。
*   [3] 使用 `numeric_limits` 检查数值类型是否适合其用途；§40.2。
*   [4] 为用户定义的数值类型特化 `numeric_limits`；§40.2。
*   [5] 优先使用 `numeric_limits` 而非极限宏；§40.2.1。
*   [6] 使用 `std::complex` 进行复数运算；§40.4。
*   [7] 使用 `{}` 初始化以防止窄化转换；§40.4。
*   [8] 当运行时效率比操作和元素类型的灵活性更重要时，使用 `valarray` 进行数值计算；§40.5。
*   [9] 使用切片而非循环来表达对数组部分的操作；§40.5.5。
*   [10] `Slices` 是访问紧凑数据的一种通常有用的抽象；§40.5.4，§40.5.6。
*   [11] 在编写循环从序列中计算值之前，考虑使用 `accumulate()`、`inner_product()`、`partial_sum()` 和 `adjacent_difference()`；§40.6。
*   [12] 将引擎绑定到分布以获得随机数生成器；§40.7。
*   [13] 注意你的随机数是否足够随机；§40.7.1。
*   [14] 如果你需要真正的随机数（而不仅是伪随机序列），使用 `random_device`；§40.7.2。
*   [15] 对于特定分布，优先使用随机数类而非直接调用 `rand()`；§40.7.4。

# 41 并发

> 保持简单：
> 尽可能简单，
> 但不能更简单：
> – A. 爱因斯坦

*   引言
*   内存模型
*   原子操作
*   `volatile`
*   建议

## 41.1 引言

并发——即同时执行多个任务——被广泛用于提高吞吐量（通过为单个计算使用多个处理器）或提高响应性（允许程序的一部分在另一部分等待响应时继续执行）。

C++ 标准对并发的支持在 §5.3 中以教程形式介绍。本章和下一章提供了更详细和系统的视角。

我们将可能与其它活动并发执行的活动称为任务。线程是计算机执行任务功能的系统级表示。标准库线程（§42.2）可以执行任务。线程可以与其他线程共享地址空间。也就是说，单个地址空间中的所有线程都可以访问相同的内存位置。并发系统程序员面临的中心挑战之一是确保线程以合理的方式访问内存。

标准库对并发的支持包括：

*   内存模型：一组针对并发内存访问的保证（§41.2），基本上确保简单和普通的访问按朴素预期工作

