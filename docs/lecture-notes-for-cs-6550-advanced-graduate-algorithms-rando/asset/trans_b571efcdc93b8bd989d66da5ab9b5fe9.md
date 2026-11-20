

- [5] R. Motwani 和 P. Raghavan, *随机化算法*, Cambridge University Press, New York, 1995.

免责声明：这些笔记未经过通常保留给正式出版物的审查。

## 6.1 数据流

总体思路：我们想要统计 d，即流 S 中出现的不同值的数量。但是，存储所需的频率向量可能会占用大量空间。因此，我们不直接存储它，而是逐个对流中出现的值 k 进行哈希（旁注：对这些值进行哈希，将 S 中出现的任意值分布转换为哈希输出，使其大致均匀分布在集合 {0, 1, ..., p - 1} 上）。然后，我们逐个将 (h(k), zeros(h(k))) = (h(k)，h(k) 用二进制表示时末尾零的个数) 添加到一个集合（不是多重集）B 中。其思路是：如果我们知道哈希值 h(k) 具有超过一定数量零的次数，这个数字就能为我们提供流中不同值数量的估计。具体来说，假设我们有一个用二进制表示的哈希值 h(k)。由于哈希分布是均匀的，我们知道 h(k) 至少有 l 个末尾零的概率是 1/2^l。因此，B 中某个元素具有 $\ge l$ 个零的概率大约是 $\frac{d}{2^l}$（我说大约，因为可能存在哈希冲突）。随着算法的进行，我们实际上确保只保留 B 中末尾零的数量高于此阈值的元素。因此，在算法结束时，B 仅包含具有足够末尾零的元素。这些元素的期望数量是 $E[|B|] = \frac{d}{2^l}$。因此，我们的算法输出 $|B|2^l$ 应该是对 d 的一个相当不错的估计。

注：关于课堂上提出的能否只存储 zeros(h(k)) 而不是 (h(k), zeros(h(k))) 的问题，答案是不行。使该算法发挥作用的关键在于，我们将 B 的元素存储为一个集合而不是多重集，这使我们与不同元素的数量 d 之间建立了一定的关系（因为我们不保留带有重复度的元素）。因此，特别是，使我们知道只保留每个值的一个副本（好吧，实际上我们保留的是哈希值，但不同的值会产生不同的哈希值）的原因是，我们实际上知道 h(k) 这个值，因为它被存储了。如果我们只存储 zeros(h(k))，我们最终会将许多不同的哈希值视为同一事物，因为它们具有相同数量的末尾零。因此，基本上，d 与 |B| 之间存在联系的全部原因是，我们存储了所有恰好出现一次的哈希值（直到它们被移除）。如果我们只跟踪 zeros(h(k)) 而不是 (h(k), zeros(h(k)))，我们就会失去这种联系。

设列表 S = {S_1, ..., S_m}，其中 m 非常大，f = (f_1, ..., f_n)，且 f_i = |{j : 1 <= j <= m, s_j = i}|。我们的目标是计算 d = F_0 = |{i : f_i > 0}|，即不同项目的数量。从上一节课我们知道 Pr($\frac{d}{3} \le \hat{d} \le 3d$) $\ge$ 0.04。接下来，我们希望通过找到 O(log($\frac{1}{\delta}$)) 次试验的中位数，将其提升到 $\ge 1 - \delta$。

我们证明 $\forall \epsilon > 0, \delta > 0$，Pr($\hat{d}(1 - \epsilon) \le d \le \hat{d}(1 + \epsilon)$) $\ge 1 - \delta$。给定 h : [n] -> [n]，Pr(zeros(h(k)) >= l) = 2^-l。回顾上一节课，找到 max{l : zeros(h(k)), k $\in$ S} 的算法输出 2^{l+1/2}。考虑寻找满足 zeros(h(k)) >= l 的 k 的数量的问题，我们期望 $\frac{d}{2^l} = |B|$，相应的算法输出 |B|2^l。

```
1 choose a random pairwise independent hash function h : {1, ..., n} -> {1, ..., n};
2 find prime p s.t. n <= p <= 2n; choose a,b independently and uniformly from {0, 1, ..., p - 1} and define
the hash function h(i) = a * i + b mod p;
3 set the counter z = 0, and B = \emptyset;
4 goes through data stream S, at k: hash it, look at zeros(h(k))
5 if zeros(h(k)) >= z then
6   B = B U (h(k), zeros(h(k)));
7   while |B| > 100 / \epsilon^2 do
8     z = z + 1;
9     remove all (\alpha, \beta) from B where \beta < z
10 output |B| * 2^z
```

### 6.1.1 算法

对于 \( k \in \{1, ..., n\} \) 和整数 \( l \ge 1 \),

\( X_{l,k} = \begin{cases} 1, & \text{if } zeros(h(k)) \ge l \\ 0, & \text{otherwise} \end{cases} \) (6.1)

令 \( Y_l = \sum_{k: f_k > 0} X_{l,k} \)，输出 \( \hat{d} = Y_l 2^z \)。

\( E[Y_l] = \sum_{k: f_k > 0} E[X_{l,k}] = \frac{d}{2^l} \) (6.2)
\( Var(Y_l) = Var(\sum_{k: f_k > 0} X_{l,k}) \) (6.3)
\( = \sum_{k: f_k > 0} Var(X_{l,k}) \) (6.4)
\( \le \sum_{k: f_k > 0} E[X_{l,k}^2] \) (6.5)
\( = \sum_{k: f_k > 0} E[X_{l,k}] = \frac{d}{2^l} \) (6.6)

我们希望 \( (1-\epsilon)\hat{d} \le d \le (1+\epsilon)\hat{d} \)

如果 \( |d - \hat{d}| > \epsilon d \)，我们的算法就会失败。注意，\( |\hat{d} - d| = |Y_z 2^z - d| > \epsilon d\) 当且仅当 \( |Y_z - \frac{d}{2^z}| > \frac{\epsilon d}{2^z} \)。直观地讲，我们将此分为两种情况：如果 \( z < \) [某个阈值]，我们使用切比雪夫不等式进行界定；如果 \( z \ge \) [该阈值]，我们使用马尔可夫不等式来说明出现如此大的 z 不太可能发生。

现在，\( Pr(|Y_r - E[Y_r]| > \frac{\epsilon d}{2^z}) \le \frac{Var(Y_r)}{(\frac{\epsilon d}{2^z})^2} \le \frac{1}{\epsilon^2 (\frac{d}{2^z})^2} \)。

因此，\( Pr(FAILURE) = Pr(|Y_r - E[Y_r]| > \frac{\epsilon d}{2^z}) = \sum_{r=0}^{log(n)} Pr(|Y_r - E[Y_r]| > \frac{\epsilon d}{2^z} \text{ 且 } (z = r)) \)。我们将这个求和项拆分为两个求和。注意，我们使用了以下事实：\( Pr(A \text{ 且 } B) \le Pr(A) \)，并且

\(Pr(A \text{ 且 } B) \le Pr(B)\)。

\(\sum_{r=0}^{\log(n)} Pr(|Y_r - E[Y_r]| > \frac{\epsilon d}{2^r} \text{ 且 } (z=r)) = \sum_{r=0}^{s-1} Pr(|Y_r - E[Y_r]| > \frac{\epsilon d}{2^r} \text{ 且 } (z=r)) + \tag{6.7}\)
\(\sum_{r=s}^{\log(n)} Pr(|Y_r - E[Y_r]| > \frac{\epsilon d}{2^r} \text{ 且 } (z=r)) \tag{6.8}\)
\(\le \sum_{r=0}^{s-1} Pr(|Y_r - E[Y_r]| > \frac{\epsilon d}{2^r}) + \tag{6.9}\)
\(\sum_{r=s}^{\log(n)} Pr(z=r) \tag{6.10}\)
\(= \sum_{r=0}^{s-1} \frac{2^r}{\epsilon^2 d} + Pr(z \ge s) \tag{6.11}\)
\(= \frac{1}{\epsilon^2 d} (\sum_{r=0}^{s-1} 2^r) + Pr(Y_{s-1} > \frac{1000}{\epsilon^2}) \tag{6.12}\)
\(\le \frac{2^s}{\epsilon^2 d} + \frac{\epsilon^2 E[Y_{s-1}]}{1000} \tag{6.13}\)
\(= \frac{2^s}{\epsilon^2 d} + \frac{\epsilon^2 d}{1000 * 2^{s-1}} \tag{6.14}\)

选择 \(s = \max\{n \in \mathbb{N} | \frac{d}{\epsilon^2} < \frac{24}{\epsilon^4}\} \le \frac{2^s}{\epsilon^2 d} + \frac{3\epsilon^2}{\epsilon^4 d} \frac{24}{\epsilon^2 d} = \frac{2^s}{\epsilon^2 d} + \frac{48}{1000} * \frac{2^s}{\epsilon^2 d} \le \frac{1}{12} + \frac{1}{12} + \frac{1}{12} = \frac{1}{6}\)。现在，\(\frac{12}{\epsilon^2} \le \frac{d}{\epsilon^2}\) 意味着 \(2^s \le \frac{d\epsilon^2}{12}\)，因此 \(s = O(\log_2(d^2\epsilon^2))\)。这个算法使用多少空间？嗯，每个 \(h(k)\) 使用 \(O(\log(n))\) 位。另外，zeros(\(h(k)\)) 使用 \(O(\log(n))\) 位。因此，总体而言，这个算法使用 \(O(\log(n)) * O(\frac{d}{\epsilon^2})\) 位来存储 B，还使用 \(O(\log(\log(n)))\) 位来存储 z，最后使用 \(O(\log(n))\) 位来存储 a 和 b。总共，它使用 \(O(\log(n)) * O(\frac{1}{\epsilon^2}) + O(\log(\log(n))) + O(\log(n)) = O(\log(n)) * O(\frac{1}{\epsilon^2})\) 位。那么，如果我们想比 \(\frac{d}{\epsilon^2}\) 更好呢？实际上，我们应该使用 \(O(\log(\frac{n}{\epsilon}))\) 来记住 B 中的每个项目，这意味着我们应该构建另一个哈希函数。我们仍然使用原始哈希函数 \(h : [n] \rightarrow [n]\)，以及一个新哈希函数 \(g : [n] \rightarrow [\frac{100}{\epsilon^2}]\)，存在某个常数概率的冲突。

上一节课，我们看到针对数据流中不同元素数量的 (3, \(\delta\))-近似。

设置：数据流 \(S=\{s_1, ..., s_m\}\)，其中 m 非常大，且对于每个 \(i\)，\(s_i \in \{1, 2, ..., n\}\)

令 \(f=(f_1, ..., f_n)\)，其中 \(f_i = |\{j : 1 \le j \le m, s_j = i\}|\) = \(i\) 在 \(S\) 中出现的次数

我们的目标是计算 \(Q = |\{i : f_i > 0\}|\) = \(S\) 中不同元素的数量

注意，\(Q = F_0\)，其中 \(F_k\) 是几节课前定义的。

上一节课：我们看到一个近似算法，输出 \(\hat{Q}\)，其中：

\(Pr(\frac{Q}{3} \le \hat{Q} \le 3Q) \ge .04\)

& 通过取 \(O(\log(1/\delta))\) 次试验的中位数，我们可以将此成功概率提升到 \(\ge 1 - \delta\)。

这需要空间 \(O(\log(1/\delta)\log n)\)。

