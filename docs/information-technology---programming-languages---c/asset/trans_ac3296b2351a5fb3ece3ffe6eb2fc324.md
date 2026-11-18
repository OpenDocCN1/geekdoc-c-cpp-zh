

```
static constexpr result_type max() { return Engine::max(); }

// constructors and seeding functions
discard_block_engine();
explicit discard_block_engine(const Engine& e);
explicit discard_block_engine(Engine&& e);
explicit discard_block_engine(result_type s);
template<class Sseq> explicit discard_block_engine(Sseq& q);
void seed();
void seed(result_type s);
template<class Sseq> void seed(Sseq& q);

// generating functions
result_type operator()();
void discard(unsigned long long z);

// property functions
const Engine& base() const noexcept { return e; };

private:
Engine e; // exposition only
int n; // exposition only
};
```

4 以下关系应成立：0 < r 且 r <= p。

5 文本表示由 e 的文本表示后跟 n 的值组成。

6 除遵循第 26.5.1.5 节规定的行为外，每个非拷贝构造函数都将 n 设置为 0。

## 26.5.4.3 类模板 independent_bits_engine [rand.adapt.ibits]

1 independent_bits_engine 随机数引擎适配器将由某个基础引擎 e 生成的随机数组合起来，以生成具有指定位数 w 的随机数。独立位引擎适配器对象 x 的状态 x_i 由其基础引擎 e 的状态 e_i 组成；状态的大小等于 e 的状态的大小。

2 状态转换和生成算法使用以下整数常量来描述：

- a) 令 R = e.max() - e.min() + 1，m = floor(log R)。

- b) 使用下文确定的 n，令 w0 = floor(w/n)，n0 = n - w mod n，y0 = 2^n0 floor(R/2^n0)，y1 = 2^(n0+1) floor(R/2^(n0+1))。

- c) 当且仅当关系 R - y0 <= floor(y0/n) 成立时，令 n = floor(w/m)。否则，令 n = 1 + floor(w/m)。

[注：关系 w = n0*w0 + (n - n0)*(w0 + 1) 始终成立。—— 结束注]

3 状态转换算法通过根据需要调用 e() 来执行，以获得 n0 个小于 y0 + e.min() 的值和 n - n0 个小于 y1 + e.min() 的值。

4 生成算法使用上述推进状态时生成的值，以得出一个数量 S，仿佛通过以下算法获得：

```
S = 0;
for (k = 0; k != n0; k += 1) {
do u = e() - e.min(); while (u >= y0);
S = 2^w0 . S + u mod 2^w0;
}
for (k = n0; k != n; k += 1) {
do u = e() - e.min(); while (u >= y1);
S = 2^(w0+1) . S + u mod 2^(w0+1);
}
```

```
template<class Engine, size_t w, class UIntType>
class independent_bits_engine
{
public:
// types
typedef UIntType result_type;
// engine characteristics
static constexpr result_type min() { return 0; }
static constexpr result_type max() { return 2^w - 1; }
// constructors and seeding functions
independent_bits_engine();
explicit independent_bits_engine(const Engine& e);
explicit independent_bits_engine(Engine&& e);
explicit independent_bits_engine(result_type s);
template<class Sseq> explicit independent_bits_engine(Sseq& q);
void seed();
void seed(result_type s);
template<class Sseq> void seed(Sseq& q);
// generating functions
result_type operator()();
void discard(unsigned long long z);
// property functions
const Engine& base() const noexcept { return e; };
private:
Engine e; // exposition only
};
```

5 以下关系应成立：0 < w 且 w <= numeric_limits<result_type>::digits。

6 文本表示由 e 的文本表示组成。

## 26.5.4.4 类模板 shuffle_order_engine

1 shuffle_order_engine 随机数引擎适配器生成与某个基础引擎 e 生成的相同随机数，但以不同的序列传递它们。shuffle_order_engine 适配器对象 x 的状态 x_i 由其基础引擎 e 的状态 e_i、e 传递的类型的附加值 Y 以及 k 个同样为 e 传递的类型的值的附加序列 V 组成。状态的大小等于 e 的状态的大小加上 k + 1。

2 状态转换算法允许 e 生成的值。状态转换按以下方式执行：

- a) 计算整数 j = floor(k * (Y - e.min()) / (e.max() - e.min() + 1))。

- b) 将 Y 设置为 V[j]，然后将 V[j] 设置为 e()。

3 生成算法产生在按上述方式推进 e 的状态时生成的 Y 的最后一个值。

```
template<class Engine, size_t k>
class shuffle_order_engine
{
public:
// types
typedef typename Engine::result_type result_type;
// engine characteristics
static constexpr size_t table_size = k;
static constexpr result_type min() { return Engine::min(); }
static constexpr result_type max() { return Engine::max(); }
// constructors and seeding functions
shuffle_order_engine();
explicit shuffle_order_engine(const Engine& e);
explicit shuffle_order_engine(Engine&& e);
explicit shuffle_order_engine(result_type s);
template<class Sseq> explicit shuffle_order_engine(Sseq& q);
void seed();
void seed(result_type s);
template<class Sseq> void seed(Sseq& q);
// generating functions
result_type operator()();
void discard(unsigned long long z);
// property functions
const Engine& base() const noexcept { return e; };
private:
Engine e; // exposition only
result_type Y; // exposition only
result_type V[k]; // exposition only
};
```

4 以下关系应成立：0 < k。

5 文本表示由 e 的文本表示、后跟 V 的 k 个值、后跟 Y 的值组成。

6 除遵循第 26.5.1.5 节规定的行为外，每个非拷贝构造函数按顺序使用 e() 连续调用返回的值初始化 V[0]、...、V[k-1] 和 Y。

## 26.5.5 具有预定义参数的引擎和引擎适配器 [rand.predef]

```
typedef linear_congruential_engine<uint_fast32_t, 16807, 0, 2147483647> minstd_rand0;
```

1 所需行为：类型 minstd_rand0 的默认构造对象的第 10000 次连续调用应产生值 1043618065。

```
typedef linear_congruential_engine<uint_fast32_t, 48271, 0, 2147483647> minstd_rand;
```

2 所需行为：类型 minstd_rand 的默认构造对象的第 10000 次连续调用应产生值 399268537。

```
typedef mersenne_twister_engine<uint_fast32_t, 32,624,397,31,0x9908B0df,11,0xffffffff,7,0x9d2c5680,15,0xefc60000,18,1812433253> mt19937;
```

3 所需行为：类型 mt19937 的默认构造对象的第 10000 次连续调用应产生值 4123659995。

```
typedef mersenne_twister_engine<uint_fast64_t, 64,312,156,31,0xB5026F5AA96619E9,29,0x5555555555555555,17,0x71D67FFFEDA60000,37,0xFFF7EEE000000000,43,6364136223846793005> mt19937_64;
```

4 所需行为：类型 mt19937_64 的默认构造对象的第 10000 次连续调用应产生值 9981545732273789042。

```
typedef subtract_with_carry_engine<uint_fast32_t, 24, 10, 24> ranlux24_base;
```

5 所需行为：类型 ranlux24_base 的默认构造对象的第 10000 次连续调用应产生值 70937952。

```
typedef subtract_with_carry_engine<uint_fast64_t, 48, 5, 12> ranlux48_base;
```

6 所需行为：类型 ranlux48_base 的默认构造对象的第 10000 次连续调用应产生值 61839128582725。

```
typedef discard_block_engine<ranlux24_base, 223, 23> ranlux24;
```

7 所需行为：类型 ranlux24 的默认构造对象的第 10000 次连续调用应产生值 9901578。

```
typedef discard_block_engine<ranlux48_base, 389, 11> ranlux48;
```

8 所需行为：类型 ranlux48 的默认构造对象的第 10000 次连续调用应产生值 249142670248501。

```
typedef shuffle_order_engine<minstd_rand0,256> knuth_b;
```

9 所需行为：类型 knuth_b 的默认构造对象的第 10000 次连续调用应产生值 1112339016。

```
typedef implementation-defined default_random_engine;
```

10 备注：此 typedef 所命名的引擎类型的选择由实现定义。[注：实现可基于性能、大小、质量或这些因素的任何组合选择此类型，以便为相对随意、非专业和/或

