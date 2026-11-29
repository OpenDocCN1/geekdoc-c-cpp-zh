

### 第 40.6.2 节 inner_product()

像往常一样，只把第二个输入序列的起始位置作为参数传入。假定第二个输入序列的长度至少与第一个序列一样长。

用 valarray 乘 Matrix 的关键操作是 inner_product：valarray<double> operator*(const Matrix& m, valarray<double>& v)

```
{
valarray<double> res(m.dim2());
for (size_t i = 0; i<m.dim2(); i++) {
auto& ri = m.row(i);
res[i] = inner_product(ri.begin(),ri.end(),&v[0],double(0));
}
return res;
}
```

valarray<double> operator*(valarray<double>& v, const Matrix& m)

```
{
valarray<double> res(m.dim1());
for (size_t i = 0; i<m.dim1(); i++) {
auto& ci = m.column(i);
res[i] = inner_product(ci.begin(),ci.end(),&v[0],double(0));
}
return res;
}
```

inner_product 的某些形式被称为“点积”。

### 40.6.3 partial_sum() 和 adjacent_difference()

partial_sum() 和 adjacent_difference() 算法互为逆运算，处理的是增量变化的概念。

给定序列 a, b, c, d 等，adjacent_difference() 产生 a, b–a, c–b, d–c 等。

考虑一个温度读数的 vector。我们可以像这样把它转换为温度变化量的 vector：

```
vector<double> temps;
void f()
{
adjacent_difference(temps.begin(),temps.end(),temps.begin());
}
```

例如，17, 19, 20, 20, 17 变成 17, 2, 1, 0, –3。

反之，partial_sum() 让我们能够计算一组增量变化的最终结果：

```
template<typename In, typename Out, typename BinOp>
Out partial_sum(In first, In last, Out res, BinOp op)
```

```
{
if (first==last) return res;
*res = *first;
T val = *first;
while (++first != last) {
val = op(val, *first);
*++res = val;
}
return ++res;
}
```

```
template<typename In, typename Out>
Out partial_sum(In first, In last, Out res)
{
return partial_sum(first,last,res,plus); // use std::plus (§33.4)
}
```

给定序列 a, b, c, d 等，partial_sum() 产生 a, a+b, a+b+c, a+b+c+d 等。例如：

```
void f() {
partial_sum(temps.begin(),temps.end(),temps.begin());
}
```

注意 partial_sum() 在通过 res 赋新值之前先递增 res 的这种方式。这使得 res 可以与输入是同一个序列；adjacent_difference() 的行为也类似。因此，partial_sum(v.begin(),v.end(),v.begin()); 把序列 a, b, c, d 变成 a, a+b, a+b+c, a+b+c+d，而 adjacent_difference(v.begin(),v.end(),v.begin()); 则重现原始值。因此，partial_sum() 把 17 2, 1, 0, -3 还原为 17, 19, 20, 20, 17。

对于那些认为温差只是气象学或科学实验室实验中枯燥细节的人，我要指出，分析股票价格或海平面的变化所涉及的正是同样的两个操作。这些操作对于分析任何变化序列都很有用。

### 40.6.4 iota()

调用 iota(b,e,n) 会把 n+i 赋给 [b:e) 的第 i 个元素。例如：

```
vector<int> v(5);
iota(v.begin(),v.end(),50);
vector<int> v2 {50,51,52,53,54};
if (v!=v2)
error("complain to your library vendor");
```

名称 iota 是希腊字母 ι 的拉丁拼写，APL 中就用它来表示那个函数。

不要把 iota() 与非标准但并不罕见的 itoa()（int-to-alpha；§12.2.4）混淆。

### 40.7 随机数

随机数对许多应用都至关重要，例如模拟、游戏、基于采样的算法、密码学和测试。例如，我们可能想为路由器模拟选择 TCP/IP 地址，决定一个怪物应该攻击还是挠头，或者生成一组值来测试平方根函数。在 <random> 中，标准库定义了用于生成（伪）随机数的设施。这些随机数是按照数学公式产生的值序列，而不是可以从物理过程（如放射性衰变或太阳辐射）获得的不可猜测的（“真正随机的”）数。如果实现具有这样的真正随机设备，它将表示为 random_device（§40.7.1）。

提供了四类实体：

-   均匀随机数生成器是一种函数对象，返回无符号整数值，使得可能结果范围内的每个值（理想情况下）被返回的概率相等。
-   随机数引擎（engine）是一种均匀随机数生成器，可以用默认状态 E{} 创建，也可以用由种子确定的状态 E{s} 创建。
-   随机数引擎适配器（adaptor）是一种随机数引擎，它接受由其他某个随机数引擎产生的值，并对这些值应用算法，以产生具有不同随机性属性的一系列值。
-   随机数分布（distribution）是一种函数对象，返回的值按照相关的数学概率密度函数 p(z) 或相关的离散概率函数 P(zi) 分布。

详情见 §iso.26.5.1。

用更简单的话说，用用户的术语来说，随机数生成器就是一个引擎加一个分布。

引擎产生均匀分布的数值序列，而分布把这些值弯折成所需的形状（分布）。也就是说，如果你从一个随机数生成器中取出大量数字并把它们画出来，你应该能得到一张相当平滑的分布图。例如，把 normal_distribution 绑定到 default_random_engine 上，就得到一个产生正态分布的随机数生成器：

```
auto gen = bind(normal_distribution<double>
{15.4,0},default_random_engine{}); for (int i=0; i<500; ++i) cout <<
gen();
```

标准库函数 bind() 生成一个函数对象，该对象在给定第二个参数的情况下调用它的第一个参数（§33.5.1）。

使用 ASCII 图形（§5.6.3），我得到：

```
3
**
4
*
5
******
6
****
7
****
8
********
9
****************
10
********************************************************
11
********************************************************************************
12
****************************************
13
********************************************************************************
14
********************************************************************************
15
********************************************************************************
16
******************************************
17
********************************************************************************
18
************************************************************
19
********************************************************
20
**************
21
**********
22
**********
23
*******
24
*****
25
****
26
*
27
*
```

大多数时候，大多数程序员只需要给定范围内整数或浮点数的简单均匀分布。例如：

```
void test()
{
Rand_int ri {10,20};
// uniform distribution of ints in [10:20)
Rand_double rd {0,0.5}; // uniform distribution of doubles in [0:0.5)
for (int i=0; i<100; ++i)
cout << ri() << ' ';
for (int i=0; i<100; ++i)
cout << rd() << ' ';
}
```

遗憾的是，Rand_int 和 Rand_double 不是标准类，但它们很容易构建：

```
class Rand_int {
Rand_int(int lo, int hi) : p{lo,hi} { }
// store the parameters
int operator()() const { return r(); }
private:
uniform_int_distribution<>::param_type p;
auto r = bind(uniform_int_distribution<>{p},default_random_engine{});
};
```

我使用分布的标准 param_type 别名（§40.7.3）来存储参数，这样我就可以用 auto 来避免必须写出 bind() 的结果类型。

为了有些变化，我对 Rand_double 使用了不同的技术：

```
class Rand_double {
public:
Rand_double(double low, double high)
:r(bind(uniform_real_distribution<>
(low,high),default_random_engine()))) { }

double operator()() { return r(); }

private:

function<double()> r;

};
```

随机数的一个重要用途是采样算法。在这类算法中，我们需要从规模大得多的*总体*中选取某个规模的*样本*。下面是著名旧论文 [Vitter,1985] 中的算法 R（最简单的算法）：

```
template<typename Iter, typename Size, typename Out, typename Gen> Out random_sample(Iter first, Iter last, Out result, Size n, Gen& gen)

{

using Dist = uniform_int_distribution<Size>;

using Param = typename Dist::param_type;

// Fill the reservoir and advance first:

copy(first,n,result);

advance(first,n);
```

