
// 通过在 [0;k] 范围内选择一个随机 // 数 r 来对 [first+n:last] 中剩余的值进行采样，如果 r<n，则替换它。 // k 每次迭代都会增加，使概率变小。 // 对于随机访问迭代器，k = i-first（假设我们递增 i 而不是 first）。

```C++
Dist dist;
for (Size k = n; first!=last; ++first,++k) {
    Size r = dist(gen,Param(0,k));
    if(r < n)
        *(result + r) = *first;
}
return result;
```

## 40.7.1 引擎

均匀随机数生成器是一个函数对象，它产生一个近似均匀分布的、属于其 `result_type` 的值序列。

<table>
<tr><th colspan="2">均匀随机数生成器：G&lt;T&gt; (§so.26.5.1.3)</th></tr>
<tr><td><code>G::result_type</code></td><td>序列中元素的类型</td></tr>
<tr><td><code>x=g()</code></td><td>应用运算符：<code>x</code> 是序列的下一个元素</td></tr>
<tr><td><code>x=G::min()</code></td><td><code>x</code> 是 <code>g()</code> 可以返回的最小元素</td></tr>
<tr><td><code>x=G::max()</code></td><td><code>x</code> 是 <code>g()</code> 可以返回的最大元素</td></tr>
</table>

随机数引擎是一种具有额外属性、使其广泛适用的均匀随机数生成器：

<table>
<tr><th colspan="2">随机数引擎：E&lt;T&gt; (§so.26.5.1.4)</th></tr>
<tr><td><code>E e {};</code></td><td>默认构造函数</td></tr>
<tr><td><code>E e {e2};</code></td><td>拷贝构造函数</td></tr>
<tr><td><code>E e {s};</code></td><td><code>e</code> 将处于由种子 <code>s</code> 确定的状态</td></tr>
<tr><td><code>E e {g};</code></td><td><code>e</code> 将处于由对种子序列 <code>g</code> 调用 <code>generate()</code> 所确定的状态</td></tr>
<tr><td><code>e.seed()</code></td><td><code>e</code> 将处于默认状态</td></tr>
<tr><td><code>e.seed(s)</code></td><td><code>e</code> 将处于由种子 <code>s</code> 确定的状态</td></tr>
<tr><td><code>e.seed(g)</code></td><td><code>e</code> 将处于由对种子序列 <code>g</code> 调用 <code>generate()</code> 所确定的状态</td></tr>
<tr><td><code>e.discard(n)</code></td><td>跳过序列接下来的 <code>n</code> 个元素</td></tr>
<tr><td><code>e==e2</code></td><td rowspan="2"><code>e</code> 和 <code>e2</code> 是否会产生完全相同的序列？<br>||(e==e2)</td></tr>
<tr><td><code>e!=e2</code></td></tr>
<tr><td><code>os&lt;&lt;e</code></td><td>将 <code>e</code> 的表示写入 <code>os</code></td></tr>
<tr><td><code>is&gt;&gt;e</code></td><td>从 <code>is</code> 中读取先前由 <code>&lt;&lt;</code> 写入的某个引擎的表示到 <code>e</code> 中</td></tr>
</table>

种子是位于 [0,2$^{32}$) 范围内的值，可用于初始化特定引擎。种子序列 `g` 是一个对象，它提供函数 `g.generate(b,e)`，调用该函数会用新生成的种子填充 `[b,e)`（§so.26.5.1.2）。

**标准随机数引擎** (§iso.26.5.3)

- `default_random_engine`: 一个适用广泛且成本低的引擎的别名
- `linear_congruential_engine<Ul,a,c,m>`: $x_{i+1} = (a x_i + c) \mod m$ §iso.26.5.3.2
- `mersenne_twister_engine<Ul,n,m,r,a,u,d,s,t,c,l,b>`: $x_{i+1} = (a x_i) \mod b$ 其中 $b = m^r - m^t + 1$ 且 $a = b - (b - 1)/m$
- `subtract_with_carry_engine<Ul,W,S>`: $x_{i+1} = (a x_i) \mod b$ 其中 $b = m^r - m^t + 1$ 且 $a = b - (b - 1)/m$

标准随机数引擎的 `UI` 参数必须是无符号整数类型。对于 `linear_congruential_engine<Ul,a,c,m>`，如果模数 `m` 为 `0`，则使用值 `numeric_limits<result_type>::max()+1`。例如，下面这段代码会写出某个数第一次重复出现的索引：

```cpp
map<int,int> m;
linear_congruential_engine<unsigned int,17,5,0> linc_eng;
for (int i=0; i<1000000; ++i)
    if (1<++m[linc_eng()] ) cout << i << "\n";
```

我很幸运；参数还算不错，我没有得到重复值。改为尝试 `unsigned int,16,5,0>`，看看差异。除非你确有需要并且知道自己在做什么，否则请使用 `default_random_engine`。

*随机数引擎适配器* 接受一个随机数引擎作为参数，并生成一个具有不同随机性属性的新随机数引擎。

**标准随机数引擎适配器** (§iso.26.5.4)

- `discard_block_engine<E,p,r>`: E 是引擎；§iso.26.5.4.2
- `independent_bits_engine<E,W,Ul>`: 在类型 `Ul` 中生成 `w` 位；§iso.26.5.4.3
- `shuffle_order_engine<E,k>`: §iso.26.5.4.4

例如：

```cpp
independent_bits_engine<default_random_engine,4,unsigned int> ibe;
for (int i=0; i<100; ++i)
    cout << '0'+ibe() << " ";
```

这将产生 100 个位于 `[48,63]` 范围内的数（`'0'`+`0`+`2`^4-1)）。

为一些有用的引擎定义了几个别名：

```cpp
using minstd_rand0 = linear_congruential_engine<uint_fast32_t, 16807, 0, 2147483647>;
using minstd_rand = linear_congruential_engine<uint_fast32_t, 48271, 0, 2147483647>;
using mt19937 = mersenne_twister_engine<uint_fast32_t, 32,624,397,
    31,0x9908b0df,
    11,0xfffffff,
    7,0x9d2c5680,
    15,0xeffc6000,
    18,1812433523>;
```

```cpp
using mt19937_64 = mersenne_twister_engine<cuint_fast64_t, 64,312,156,
                 31,0xb5026f5aa96619e9,
                 29,0x5555555555555555,
                 17,0x71d67fffed6a0000,
                 37,0xfff7eee000000000,
                 43, 6364136223846793005>;
using ranlux24_base = subtract_with_carry_engine<cuint_fast32_t, 24, 10, 24>;
using ranlux48_base = subtract_with_carry_engine<cuint_fast64_t, 48, 5, 12>;
using ranlux24 = discard_block_engine<ranlux24_base, 223, 23>;
using ranlux48 = discard_block_engine<ranlux48_base, 389, 11>;
using knuth_b = shuffle_order_engine<minstd_rand0,256>;
```

## 40.7.2 随机设备

如果某个实现能够提供真正的随机数生成器，那么该随机数源会以一个称为 **random_device** 的均匀随机数生成器呈现：

| **random_device (§1so.26.5.6)** |
|---|
| **random_device rd{&s};** 字符串 **s** 标识一个随机数源；由实现定义；explicit |
| **d = rd.entropy()** **d** 是 **double**；对于伪随机数生成器，**d==0.0** |

将 **s** 视为随机数源的名称，例如盖革计数器、Web 服务，或包含真正随机源记录的文件/设备。**entropy()** 定义为

$S(P_0, \dots, P_{n-1}) = -\sum_{i=0}^{n-1} P_i \log P_i$

对于具有 $n$ 个状态且各自概率为 $P_0, \dots, P_{n-1}$ 的设备。熵是对生成数字的*随机性*、不可预测程度的估计。与热力学不同，对于随机数而言，高熵是好的，因为这意味着后续数字很难被猜中。该公式反映了反复投掷一个完美的 $n$ 面骰子的结果。

**random_device** 旨在用于密码学应用，但在未仔细研究某个 **random_device** 实现之前便信任它，会违反这类应用的所有规则。

## 40.7.3 分布

随机数分布是一个函数对象，当以随机数生成器作为参数调用它时，会产生其 **result_type** 类型的值序列：

| **随机数分布 D (§1so.26.5.1.6)（续）** |
|---|
| **D::result_type** **D** 中元素的类型 |
| **D::param_type** 构造 **D** 所需参数集的类型 |
| **D d();** 默认构造函数 |
| **D d(p);** 从 **param_type p** 构造 |

| | 随机数分布 \(\mathbf{d}\)（续）($\S 26.5 .1 .6$) | |
| --- | --- | --- |
| d.reset() | 重置为默认状态 | |
| p=d.param(p) p 是 d 的 param_type 参数 | | d.param(p) 重置为由 param_type p 确定的状态 |
| x=d(g) x=d(g,p) | x 是在给定生成器 \(\mathbf{g}\) 时由 \(\mathbf{d}\) 产生的值 x 是在给定生成器 \(\mathbf{g}\) 和参数 \(\mathbf{p}\) 时由 \(\mathbf{d}\) 产生的值 | |
| x=d.min() | x 是 d 可以返回的最小值 | |
| x=d.max() | x 是 \(\mathbf{d}\) 可以返回的最大值 | |
| d==d2 | \(\mathbf{d}\) 和 \(\mathbf{d2}\) 是否会产生相同的元素序列？ | |
| d!=d2 | !(d==d2) | |
| os<\<d | 将 d 的状态写入 os，以便之后可由 >> 读回 | |
| is>\>d | 从 is 中读取先前由 << 写入的状态到 \(\mathbf{d}\) 中 | |

在接下来的表格中，模板参数 \(\mathbf{R}\) 表示数学公式中需要实数，默认是 double。 \(\mathbf{I}\) 表示需要整数，默认是 int。

| | 均匀分布 ($\S 26.5 .8 .2$) | | | |
| --- | --- | --- | --- | --- |
| 分布 | 前置条件 | 默认值 | 结果 | |
| uniform_int_distribution<Db>(a,b) | \(a \leq b\) | (0,max) | [a:b] | |
| \(P(ia,b)=1/(b-a+1)\) | | | | |
| uniform_real_distribution<DR>(a,b) | \(a \leq b\) | (0.0,1.0) | [a:b) | |
| \(P(ia,b)=1/(b-a)\) | | | | |

前置条件字段指定对分布参数的要求。例如：

```
uniform_int_distribution<int> uid1(1,100); // OK
uniform_int_distribution<int> uid2(100,1); // error: a>b
```

默认值字段指定默认参数。例如：

```
uniform_real_distribution<double> urd1 {}; // use a==0.0 and b==1.0
uniform_real_distribution<> urd2 [10,20]; // use a==10.0 and b==20.0
uniform_real_distribution<> urd3 {}; // use double and a==0.0 and b==1.0
```

结果字段指定结果的范围。例如：

```
uniform_int_distribution<> uid3 (0,5);
default_random_engine e;
for (int i=0; i<20; ++i)
    cout << uid3(e) << ' ';
```

uniform_int_distribution 的范围是封闭的，我们可以看到六个可能的值：

```
2 0 2 5 4 1 5 5 0 1 1 5 0 0 5 0 3 4 1 4
```

对于 uniform_real_distribution，与所有其他具有浮点结果的分布一样，范围是半开的。
