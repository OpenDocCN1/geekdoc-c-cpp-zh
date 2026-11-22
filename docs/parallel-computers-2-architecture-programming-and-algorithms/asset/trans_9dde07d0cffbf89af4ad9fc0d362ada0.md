

g 的复变换 (5.71a) 的实部和虚部，由：

$$a_k = 2 \text{Re}(\hat{g}^k), \quad b_k = -2 \text{Im}(\hat{g}^k). \quad (5.75d)$$

因此，可以通过对长度为 n 的数据执行复变换来获得实变换，其中数据的实部为 g_j，虚部为零。复变换的前 n/2 个谐波的实部和虚部通过方程 (5.75d) 得到实变换的系数。后 n/2 个谐波是冗余的，它们是前 n/2 个谐波的复共轭，由：

$$\hat{g}^{n-k} = (\hat{g}^k)^* = \text{Re}(\hat{g}^k) - i\text{Im}(\hat{g}^k), \quad 0 \leqslant k \leqslant n/2. \quad (5.76)$$

计算实变换的上述方法显然是浪费的，因为一半的输入数据为零（所有虚部），一半的结果不包含新信息并被丢弃。标量实算术运算的数量为 5n log_2 n。

执行实变换的一种更经济的方法是将实输入数据的偶数值视为待变换函数的实部，将实输入数据的奇数值视为虚部，即

$$f_j = g_{2j} + i g_{2j+1}, \quad 0 \leqslant j \leqslant n/2 - 1. \quad (5.77)$$

f_j 的复变换现在长度为 n/2，需要 2^{3/2} n log_2 n 次标量实运算。然后按以下方式求得实变换的系数：

- (a) 计算 k = 1, 2, ..., n/4 - 1 的 n/2 个偶数值和 n/2 个奇数值的变换：

$$\overline{\text{even}} k = \frac{2^{n/2-1}}{n} \sum_{j=0}^{n/2-1} g_{2j} \omega_{n/2}^{jk} = \frac{1}{2} [\hat{f}^k + (\hat{f}^{n/2-k})^*], \quad (5.78a)$$

$$\overline{\text{odd}} k = \frac{2^{n/2-1}}{n} \sum_{j=0}^{n/2-1} g_{2j+1} \omega_{n/2}^{jk} = \frac{1}{2i} [\hat{f}^k - (\hat{f}^{n/2-k})^*], \quad (5.78b)$$

其中星号表示复共轭。

- (b) 计算 k = 1, 2, ..., n/4 - 1 的长度为 n/2 的中间变换 C_k，定义为

$$C_k = \overline{\text{even}} k + \omega_n^k \overline{\text{odd}} k \quad (5.79a)$$

$$C_{n/2-k} = \overline{\text{even}} k - \omega_n^k \overline{\text{odd}} k \quad (5.79b)$$

$$C_{n/4} = (\hat{f}^{n/4})^*. \quad (5.79c)$$

- (c) 最后从以下公式获得实变换的系数：

\(a_0 = \text{Re}(\mathcal{J}^0) + \text{Im}(\mathcal{J}^0),\) (5.80a)
\(a_{n/2} = \text{Re}(\mathcal{J}^0) - \text{Im}(\mathcal{J}^0),\) (5.80b)
\(\begin{cases} a_k = \text{Re}(C_k), \\ b_k = -\text{Im}(C_k) \end{cases} \quad k=1, \dots, n/2-1.\) (5.80c)

标量实算术运算的数量为 \(2\frac{1}{2}n \log_2 n + 3\frac{1}{2}n\)，其中第二项源于方程 (5.78)-(5.80) 中对 \(\bar{J}_k\) 的后处理。

可以通过逆转上述过程，从系数 (5.75b,c) 计算傅里叶级数 (5.75a)，具体如下：

- (a) 设

\(C_0 = a_0, \quad C_{n/2} = a_{n/2}\) (5.81a)

和

\(C_k = a_k - i b_k, \quad k=1, 2, \dots, n/2-1.\) (5.81b)

- (b) 计算

\(\left. \begin{cases} \overline{\text{evens}} \, k = \frac{1}{2}(C_k + C^*_{n/2-k}), \\ \overline{\text{odds}} \, k = \frac{1}{2}(C_k - C^*_{n/2-k})\omega_k^{-*}, \end{cases} \right\} \quad k=1, 2, \dots, n/4-1.\) (5.82a) (5.82b)

- (c)

\(\left. \begin{cases} \mathcal{J}^k = \overline{\text{evens}} \, k + i \overline{\text{odds}} \, k, \\ \mathcal{J}^{n/2-k} = (\overline{\text{evens}} \, k - i \overline{\text{odds}} \, k)^*, \end{cases} \right\} \quad k=1, 2, \dots, n/4-1\) (5.83a) (5.83b)

以及

\(\mathcal{J}^0 = \frac{1}{2}(C_0 + C_{n/2}) + \frac{1}{2}i(C_0 - C_{n/2})\) (5.83c)
\(\mathcal{J}^{n/4} = C^*_{n/4}.\) (5.83d)

然后我们计算 \(n/2\) 个复数值 \(\mathcal{J}^k\) 的复傅里叶合成，得到的 \(n/2\) 个复数值在连续的实部和虚部中包含所需的合成值，即

\(f_j = \sum_{k=0}^{n/2-1} \exp\left(\frac{2\pi i j k}{n/2}\right) \mathcal{J}^k = g_{2j} + i g_{2j+1}, \quad j=0, 1, \dots, n/2-1.\) (5.83e)

上述过程涉及将 \(n\) 个实数据预处理为适当的 \(n/2\) 个复数值，然后使用复 FFT 进行变换。与分析一样，标量实算术运算的数量为 \(2n \log_2 n + 3^2 n\)。

实傅里叶变换的计算由 Cooley et al (1967) 和 Bergland (1968) 讨论。Hockney (1970) 描述了一种不同的方法，即在乘以正弦和余弦之前对数据进行折叠。后一种方法是手工计算方法的结合，例如由 Runge (1903, 1905) 和 Whittaker and Robinson (1944) 给出，除了上述描述的周期变换外，还给出了有限正弦和余弦变换。后者与拉普拉斯变换的计算一起由 Cooley et al (1970) 讨论。关于 FFT 的其他重要出版物有 Gentleman and Sande (1966)、Singleton (1967, 1969)、Uhrich (1969) 以及 Brigham (1974) 关于该主题的书籍。本章旨在仅阐述 FFT 算法的主要特点，并讨论影响其在并行计算机上实现的一些考虑因素。为此，我们将讨论限制在二进制（或基数-2）情况下，其中 \(n = 2^q\)（其中 \(q\) 为整数），尽管该算法可以高效地应用于任何 \(n\)，只要 \(n\) 是小素数的乘积，最好重复多次。这种混合基数算法由 Singleton (1969) 和 Temperton (1977, 1983a, 1983c) 描述。Pease (1968) 给出了一种特别适合并行处理的二进制算法形式，Temperton (1979b) 在 CRAY-1 上比较了上述几种算法的性能，Temperton (1984) 和 Kasicic (1984b) 在 CYBER 205 上进行了比较。Korn and Lambiotte (1979)、Wang (1980) 和 Swarztrauber (1982, 1984) 讨论了快速傅里叶变换的向量化。Jesshope (1980a) 考虑了在处理器阵列上实现快速基数-2算法。

上述算法都是 Cooley 和 Tukey (1965) 发表的算法的变体和扩展，可以描述为常规快速傅里叶变换。其效率依赖于 \(n\) 的因子被多次重复。奇怪的是，还有一种快速傅里叶变换形式，称为素因子算法 (PFA)，其中 \(n\) 被分解为非重复因子，这些因子互相互素。这些方法最初由 Good (1958, 1971) 和 Thomas (1963) 引入，随后由 Kolba and Parks (1977)、Winograd (1978) 和 Johnson and Burrus (1983) 发展。该方法在信号处理中得到最广泛的应用 (Burrus 1977, Burrus and Eschenbacher 1981)，并在 McClellan and Rader (1979) 和 Nussbaumer (1982) 的书籍中得到完整描述。Temperton (1983b, 1985, 1988) 讨论了在当前向量计算机上实现 PFA 的实际问题。

上述方法的一个方面是对 FFT 的代数公式进行操作，以尽量减少乘法的数量。该技术的理论由 Winograd (1978, 1980) 发展，该方法已被 Cooley (1982) 和 Auslander and Cooley (1986) 广泛用于 FFT 和卷积的计算。Auslander et al. (1984) 讨论了由此产生的算法的数值稳定性。

## 5.5.2 推导 FFT

快速傅里叶变换算法推导的关键是适当定义中间部分变换。这里我们采用 Roberts (1977) 使用的定义，尽管符号略有更改。n 个数据 $f_0, f_1, ..., f_{n-1}$ 在变换层级 $l$ 上的部分变换由 † 定义为

$$
{f^k}_i = \sum_{j=0}^{2^l-1} \omega^{jk} f_{2^{l-2} + i} \qquad (5.84a)
$$

其中

$$
j, k = 0, 1, ..., 2^l - 1 \qquad (5.84b)
$$

并且 $i$ 是一个整数下标，取值为

$$
i = 0, 1, ..., n 2^{-l} - 1. \qquad (5.84c)
$$

上述内容定义了一组 $n 2^{-l}$ 个变换。每个变换由其识别编号 $i$ 区分，$i$ 是计算变换所用的第一个数据的索引。变换的其余数据与第一个数据之间的间隔为 $n 2^{-l}$。每个变换的长度为 $2^l$。因此，${f_j^k}$ 是层级 $l$ 上第 $i$ 个变换的第 $k$ 个谐波。当 $l = 0$ 时，我们有 $j = k = 0$ 且

$$
{f^0}_i = f_i, \quad i = 0, 1, ..., n - 1. \qquad (5.85a)
$$

因此，零层变换是初始数据。在层级 $l = q$ 时，其中 $q = \log_2 n$，我们有 $i = 0$ 且

$$
{f^k}_0 = \sum_{j=0}^{n-1} \omega^{jk} f_j = n f^k. \qquad (5.85b)
$$

因此，在层级 $\log_2 n$ 时，只有一个部分变换，它与所有原始 $n$ 个数据所需的完整变换成正比。

† 符号 ${f^k}_i$ 仅在文本中使用。

