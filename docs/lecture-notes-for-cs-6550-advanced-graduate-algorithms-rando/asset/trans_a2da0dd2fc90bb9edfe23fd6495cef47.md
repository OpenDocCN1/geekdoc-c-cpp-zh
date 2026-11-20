

- 1999: Agrawal 和 Biswas [2] 提出了一种新型的随机素性测试，其基于以下事实：作为多项式，对于所有整数 \(a\)，\((x - a)^n \equiv x^n - a \mod n\) 当且仅当 \(n\) 为素数时成立。

- 2002: Agrawal, Kayal 和 Saxena [3] 描述了一种用于素性测试的多项式时间确定性算法，该算法本质上是对1999年提出的算法进行去随机化。

## 3 代数回顾

我们简要回顾素性测试算法所依赖的代数关键定义和事实。

**定义 1.** 群是一个集合 \(S\) 与一个二元运算 "*" 的组合，该运算将 \(S\) 的一个（有序）元素对映射到 \(S\) 的第三个元素，并满足以下四个条件：

- 封闭性：对于所有 \(a, b \in S\)，\(a * b \in S\)。
- 结合性：对于所有 \(a, b, c \in S\)，\(a * (b * c) = (a * b) * c\)。
- 单位元：存在一个元素 \(e\)，使得对于所有 \(a \in S\)，\(a * e = e * a = a\)。
- 逆元：对于每个 \(a \in S\)，存在一个元素 \(b\) 使得 \(a * b = b * a = e\)，其中 \(e\) 是单位元。

**定义 2.** 对于整数 \(n\)，群 \(\mathbb{Z}_n^+\) 定义为由整数 \(0, 1, \dots, n-1\) 组成的群，群运算为模 \(n\) 加法。

**定义 3.** 对于整数 \(n\)，群 \(\mathbb{Z}_n^*\) 定义为由所有满足 \(\gcd(a, n) = 1\) 的正整数 \(a < n\) 组成的群，群运算为模 \(n\) 乘法。

在上述定义中，应清楚为何需要 \(\gcd(a, n) = 1\) 这一限制：例如，若 \(n = 6\)，则数字 2 和 3 模 6 没有任何（乘法）逆元。

**事实 4** (拉格朗日定理). _对于任意群 G，以及任意子群_ \(H \subset G\)_,_ \(|H|\) _整除_ \(|G|\)_._

上述事实的一个相关且平凡的推论（我们将依赖此推论）是：如果 \(H \neq G\)，则 \(|H| \le |G|/2\)。

**定义 5.** _如果存在一个元素 x，使得集合_ \(\{x, x^2, x^3, x^4, \dots\}\) _等于整个群，则该群称为_ 循环群 _，这样的 x 称为该群的_ 生成器 _._

\(\mathbb{Z}_n^+\) 是循环群，因为数字 1 生成该群。借助一点群论，可以得出以下事实：

**事实 6.** _当 n 为素数时,_ \(\mathbb{Z}_n^*\) _是循环群。更一般地，任何域的乘法群的每个子群都是循环群。_

上述事实，结合对于素数 \(n\) 有 \(|\mathbb{Z}_n^*| = n - 1\) 的观察，得出以下费马提出的有用定理：

**事实 7** (费马小定理). 如果 $n$ 是素数，则对于所有 $x \in \mathbb{Z}_n^*$，

$x^{n-1} \equiv 1 \pmod n.$

费马小定理不是一个当且仅当语句。存在合数——称为 _Carmichael 数_——使得对于所有 $x \in \mathbb{Z}_n^*$，$x^{n-1} \equiv 1 \pmod n$。最小的 Carmichael 数是 $561 = 3 * 11 * 17$。虽然 Carmichael 数相对罕见——最近（相对而言）已证明存在无穷多这样的数；事实上，小于任何给定数 $n$ 的 Carmichael 数至少有 $n^{2/7}$ 个。[4]。[虽然 Erdős 推测存在无穷多 Carmichael 数，但这直到 1994 年才被严格证明，其渐近密度仍不甚清楚。]

与上述情况相反，以下费马小定理的多项式版本是素数的一个刻画（我们将在下一次作业中看到如何将其转化为随机素性测试）：

**事实 8** (多项式费马小定理). $n$ 是素数当且仅当，对于所有 $a \in \mathbb{Z}_n$，以下多项式方程成立：$(x - a)^n \equiv x^n - a \pmod n$。

## 4 检查素性的算法

检查整数 $n$ 素性的最简单算法是简单地检查每个整数 $1, 2, \dots, \sqrt{n}$，看它是否整除 $n$。虽然这种搜索类型有稍微更巧妙的变体（例如，仅检查素因数），但它们都具有运行时间在 $n$ 的表示长度上是超多项式的特性，这在实践中是禁止性的，即使在搜索中等大小的素数时也是如此。

### 4.1 费马测试

费马小定理（事实 7）激发了以下非常简单的素性测试，称为 _Fermat 测试_

```
Algorithm 9. FERMAT'S TEST
Given $n$ :
- Choose $x \in \{1, \dots, n-1\}$ uniformly at random.
- If $x^{n-1} = 1 \pmod n$ output _prime_ else output _composite_.
```

该算法的运行时间主要由计算 $x^{n-1} \pmod n$ 主导，这可以通过反复平方法完成，涉及最多 $O(\log n)$ 次对 $O(\log n)$ 位数的乘法。

如果 $n$ 是素数，则费马小定理保证上述算法将正确输出 $n$ 是素数。如果 $n$ 是 Carmichael 数，则上述算法显然会失败，并错误地说 $n$ 是素数。尽管如此，以下命题表明 Carmichael 数是该算法的 _唯一_ 错误输入，因为对于任何其他合数输入，算法将以至少 $1/2$ 的概率正确输出 "合数"（可以通过重复算法 $d$ 次将其提高到 $1 - 1/2^d$）。

**命题 10.** 对于任何合数但不是 Carmichael 数的 $n$，上述算法输出“合数”的概率至少为 1/2。

**证明.** 首先注意，如果算法选择的 $x$ 满足 $\gcd(n, x) \neq 1$，则 $x^{n-1} \neq 1 \mod n$ 且算法成功。我们现在论证，即使 $\gcd(n, x) = 1$，算法正确推断 $n$ 是合数的概率也至少为 1/2。

我们首先定义子群 $H := \{x : x \in \mathbb{Z}_n^*, \text{且 } x^{n-1} = 1 \mod n\}$。[可以轻松验证 $H$ 确实是一个群。] 假设 $n$ 是合数但不是 Carmichael 数，则存在某个 $a \in \mathbb{Z}_n^*$ 使得 $a^{n-1} \neq 1 \mod n$，因此 $a \notin H$，从而 $H \neq \mathbb{Z}_n^*$ 是一个真子群。根据拉格朗日定理（事实 4），可得 $|H| \le \frac{1}{3}|\mathbb{Z}_n^*|$，因此随机选择的 $x$ 将以至少 1/2 的概率成为 $n$ 合数的证人。

由于 Carmichael 数远比素数少见，上述算法是快速寻找素数的一种合理方法，并且常被使用。主要缺点是它对 Carmichael 数失效，因此不适用于返回合数会有严重惩罚的应用（例如，当由于秘密密钥的合数性而丢失加密属性时）。

### 4.2 Rabin/Miller 算法

Rabin/Miller 算法依赖于以下推论，该推论基于当 $n$ 为素数时 $\mathbb{Z}_n^*$ 是循环群的事实：

**推论 11.** 对于素数 $n$，如果 $a \in \mathbb{Z}_n^*$ 且 $a^2 = 1$，则 $a = 1$ 或 $a = -1$。

**证明.** 对于 $n = 2$，该结论平凡成立。否则，注意 $n - 1$ 必须是偶数。设 $g$ 为 $\mathbb{Z}_n^*$ 的一个生成元，因此 $g^1, g^2, \dots, g^{n-1}$ 互不相同，且 $g^{n-1} = 1$，对于任何 $j > n - 1$，有 $g^j = g^{j \mod n-1}$。因此，如果 $a^2 = (g^j)^2 = 1$，则必须有 $2j \equiv 0 \mod n - 1$，唯二的两个根是 $g^{n-1}$ 和 $g^{(n-1)/2}$。（因此这两个根必为 $\pm 1$。）

正如我们将展示的，如果 $n$ 是一个不是素数幂的奇合数，则 1 在 $\mathbb{Z}_n^*$ 中有超过 2 个平方根。Rabin/Miller 算法是一种搜索此类 1 的非平凡平方根的巧妙方法。

```
**Algorithm 12:** RABIN/MILLER PRIMALITY TEST
Given $n$:
- If $n$ is even, or is a power of a prime, then output **composite**. [Exercise: How does one check this efficiently?]
- Otherwise, find $k, m$ s.t. $n - 1 = 2^k m$ for some odd number $m$.
- Choose $x \in \{1, \dots, n - 1\}$ uniformly at random, and compute the list of $k$ numbers $(x^m, x^{2m}, x^{2^2m}, \dots, x^{2^k m} \mod n)$.
- If $x^{2^m} \neq 1 \mod n$, then $n$ fails Fermat’s Test, so output **composite**.
- Check whether any of the $k$ numbers in the list is a non-trivial square-root of unity. Specifically, for $i = 0, 1, \dots, k - 1$, check whether $\left(x^{2^m}\right)^2 = 1$, but $x^{2^m} \neq \pm 1$. If any such non-trivial root of 1 was found, output **composite**, else output **prime**.
```

