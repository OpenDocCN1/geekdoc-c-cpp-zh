

```cpp
using nanoseconds = duration<int64, nano>;
using microseconds = duration<int55, micro>;
using milliseconds = duration<int45, milli>;
using seconds = duration<int35>;
using minutes = duration<int29, ratio<60>>;
using hours = duration<int23, ratio<3600>>;
```

这里，`intN` 表示“一种由实现定义、至少 N 位的有符号整数类型”。

`duration_cast` 用于获得具有已知计量单位的 `duration`。例如：

```cpp
auto t1 = system_clock::now();
f(x); // do something
auto t2 = system_clock::now();

auto dms = duration_cast<milliseconds>(t2-t1);
cout << "f(x) took " << dms.count() << " milliseconds\n";

auto ds = duration_cast<seconds>(t2-t1);
cout << "f(x) took " << ds.count() << " seconds\n";
```

在这个例子中需要转换的原因是我们在丢弃信息：在我使用的系统上，`system_clock` 以纳秒计数。

或者，我们可以简单地（尝试）构造一个合适的 `duration`：

```cpp
auto t1 = system_clock::now();
f(x); // do something
auto t2 = system_clock::now();

cout << "f(x) took " << milliseconds(t2-t1).count() << " milliseconds\n";    // error: truncation
cout << "f(x) took " << microseconds(t2-t1).count() << " microseconds\n";
```

时钟的精度取决于实现。

### 35.2.2 time_point

在 `<chrono>` 中，标准库提供类型 `time_point`，用于表示由给定时钟测量的、给定纪元中的一个时间点：

```cpp
template<typename Clock, typename Duration = typename Clock::duration>
class time_point {
public:
    using clock = Clock;
    using duration = Duration;
    using rep = typename duration::rep;
    using period = typename duration::period;
    // ...
};
```

纪元是由时钟确定的一段时间范围，以 duration 度量，从 `duration::zero()` 开始。

| time_point<Clock,Duration>（§iso.20.11.6） | |
|---|---|
| `time_point tp {};` | 默认构造函数：纪元起点：`duration::zero()` |
| `time_point tp(d);` | 构造函数：纪元中的时间点 `d`：`time_point(d)`；explicit |
| `time_point tp(tp2);` | 构造函数：`tp` 与 `tp2` 指代同一时间点；`tp2` 的 duration 类型必须可隐式转换为 `tp` 的 duration 类型 |
| `tp.time_since_epoch()` | `d` 是 `tp` 存储的 duration |
| `tp=tp2` | `tp` 与 `tp2` 指代同一时间点；`tp2` 的 duration 类型必须可隐式转换为 `tp` 的 duration 类型 |

例如：

```cpp
void test()
{
    time_point<steady_clock,milliseconds> tp1(milliseconds(100));
    time_point<steady_clock,microseconds> tp2(microseconds(100*1000));

    tp1=tp2;        // error: would truncate
    tp2=tp1;        // OK

    if (tp1!=tp2) cerr << "Insane!";
}
```

与 duration 类似，time_point 也支持有意义的算术运算和比较：

| time_point<Clock,Duration>（续）（§iso.20.11.6） | |
|---|---|
| `tp+=d` | 将 `tp` 向前移动：`tp.d+=d` |
| `tp-=d` | 将 `tp` 向后移动：`tp.d-=d` |
| `tp2=tp+d` | `tp2=time_point<Clock>(tp.time_since_epoch()+d)` |
| `tp2=d+tp` | `tp2=time_point<Clock>(d+tp.time_since_epoch())` |
| `tp2=tp-d` | `tp2=time_point<Clock>(tp.time_since_epoch()-d)` |
| `d=tp2-tp` | `d=duration(tp.time_since_epoch()-tp2.time_since_epoch())` |
| `tp2=tp.min()` | `tp2=time_point(duration::min());` 静态；constexpr |
| `tp2=tp.max()` | `tp2=time_point(duration::max());` 静态；constexpr |
| `tp==tp2` | `tp.time_since_epoch()==tp2.time_since_epoch()` |
| `tp!=tp2` | `!(tp==tp2)` |
| `tp<tp2` | `tp.time_since_epoch()<tp2.time_since_epoch()` |
| `tp<=tp2` | `!(tp2<tp)` |
| `tp>tp2` | `tp2<tp` |
| `tp>=tp2` | `!(tp<tp2)` |
| `tp2=time_point_cast<D>(tp)` | 将 `time_point` `tp` 转换为 `time_point<C,D>`：`time_point<C,D>(duration_cast<D>(tp.time_since_epoch()))` |

例如：

```cpp
void test2()
{
  auto tp = steady_clock::now();
  auto d1 = time_point_cast<hours>(tp).time_since_epoch().count()/24; // 1 days since start of epoch

  using days = duration<long,ratio<24*60*60,1>>;
  auto d2 = time_point_cast<days>(tp).time_since_epoch().count(); // 1 days since start of epoch

  if (d1!=d2) cout << "Impossible\n";
}
```

不访问时钟的 `time_point` 操作可以是 `constexpr`，但目前并不保证一定如此。

### 35.2.3 时钟

`time_point` 和 `duration` 值最终来自硬件时钟。在 `<chrono>` 中，标准库为时钟提供基本接口。类 `system_clock` 表示从系统实时时钟获得的“墙上时钟时间”：

```cpp
class system_clock {
public:
  using rep = /* implementation-defined signed type */;
  using period = /* implementation-defined ratio */;
  using duration = chrono::duration<rep,period>;
  using time_point = chrono::time_point<system_clock>;
  // ...
};
```

所有数据和函数成员都是 `static`。我们不显式处理时钟对象，而是使用时钟类型：

| 列 1 | 列 2 |
|---|---|
| `is_steady` | 此时钟类型是否稳定？也就是说，对于所有连续的 `now()` 调用，是否 `c.now()!==c.now()`，并且时钟滴答之间的时间是否恒定？`static` |
| `tp=now()` | `tp` 是调用时刻对应的 `system_clock` 的 `time_point`；noexcept |
| `t=to_time_t(tp)`; `tp=from_time_t(t)` | `t` 是 `time_point` `tp` 对应的 `time_t`（§43.6）；noexcept；`tp` 是 `time_t` `t` 对应的 `time_point`；noexcept |

例如：

```cpp
void test3()
{
  auto t1 = system_clock::now();
  f(x); // do something
  auto t2 = system_clock::now();
  cout << "f(x) took " << duration_cast<milliseconds>(t2-t1).count() << " ms";
}
```

系统提供三种具名时钟：

| 时钟 | 描述 |
|---|---|
| `system_clock` | 系统的实时时钟；系统时钟可能会被重置（向前或向后跳变）以匹配外部时钟 |
| `steady_clock` | 时间稳定向前推进的时钟；也就是说，时间不会倒退，并且时钟滴答之间的时间恒定 |
| `high_resolution_clock` | 系统上时间增量最短的时钟 |

这三种时钟不必互不相同；标准库中的时钟名称可能是别名。我们可以像这样确定时钟的基本属性：

```cpp
cout << "min " << system_clock::duration::min().count() << ", max " << system_clock::duration::max().count()
<< ", " << (treat_as_floating_point<system_clock::duration>::value? "FP": "integral") << "\n";
cout << (system_clock::is_steady?"steady\n": "not steady\n");
```

当我在自己的一个系统上运行它时，产生了：

```text
min -9223372036854775808, max 9223372036854775807, integral
not steady
```

不同的系统和不同的时钟可能给出不同的结果。

### 35.2.4 时间特征

chrono 设施的实现依赖于一些标准设施，统称为时间特征。

duration 和 time_point 的转换规则取决于其表示是浮点类型（因此舍入是可接受的）还是整数类型：

```cpp
template<typename Rep>
struct treat_as_floating_point : is_floating<Rep>{};
```

提供了一些标准值：

| 常量 | 定义 |
|---|---|
| `r::zero()` | `r=Rep(0);` 静态；constexpr |
| `r::min()` | `r=numeric_limits<Rep>::lowest();` 静态；constexpr |
| `r::max()` | `r=numeric_limits<Rep>::max();` 静态；constexpr |

两个 duration 的公共类型通过计算它们的最大公约数（GCD）来确定：

```cpp
template<typename Rep1, typename P1, typename Rep2, typename P2>
struct common_type<duration<Rep1, P1>, duration<Rep2, P2>> {
    using type = duration<typename common_type<Rep1, Rep2>::type, GCD<P1, P2>>;
};
```

这使得 `type` 成为具有尽可能大的滴答周期的 `duration` 的别名，以便两个 `duration` 实参都能转换为它而无需除法操作。这意味着 `common_type<duration<R1,P1>, duration<R2,P2>>::type` 可以无截断误差地保存来自 `duration<R1,P1>` 和 `duration<R2,P2>` 的任意值。然而，浮点 `duration` 可能存在舍入误差。

```cpp
template<typename Clock, typename Duration1, typename Duration2>
struct common_type<time_point<Clock, Duration1>, time_point<Clock, Duration2>> {
    using type = time_point<Clock, typename common_type<Duration1, Duration2>::type>;
};
```

换句话说，要具有 `common_type`，两个 `time_point` 必须具有公共时钟类型。它们的 `common_type` 是一个 `time_point`，其 duration 为二者 duration 的 `common_type`。

## 35.3 编译期有理数算术

在 `<ratio>` 中，我们可以找到类 `ratio`，它提供编译期有理数算术。标准库使用 `ratio` 提供时间 duration 和时间点的编译期表示（§35.2）：

```cpp
template<intmax_t N, intmax_t D = 1>
struct ratio {
    static constexpr intmax_t num;
    static constexpr intmax_t den;

    using type = ratio<num, den>;
};
```

基本思想是将有理数的分子和分母编码为（值）模板实参。分母必须始终非零。

| ratio 算术运算（§iso.20.10.4） | |
|---|---|
| `z=ratio_add<x,y>` | `z.num=x::num*y::den+y::num*x::den; z.den=x::den*y::den` |
| `z=ratio_subtract<x,y>` | `z.num=x::num*y::den-y::num*x::den; z.den=x::den*y::den` |
| `z=ratio_multiply<x,y>` | `z.num=x::num*y::num; z.den=x::den*y::den` |
| `z=ratio_divide<x,y>` | `z.num=x::num*y::den; z.den=x::den*y::num` |
| `ratio_equal<x,y>` | `x::num==y::num && x::den==y::den` |
| `ratio_not_equal<x,y>` | `!ratio_equal<x,y>::value` |
| `ratio_less<x,y>` | `x::num*y::den < y::num*x::den` |
| `ratio_less_equal<x,y>` | `ratio_less<x,y>::value &#124;&#124; ratio_equal<x,y>::value` |
| `ratio_greater<x,y>` | `ratio_less<y,x>::value` |
| `ratio_greater_equal<x,y>` | `!ratio_less<x,y>::value` |

例如：

```cpp
static_assert(ratio_add<ratio<1,3>, ratio<1,6>>::num == 1, "problem: 1/3+1/6 != 1/2");
static_assert(ratio_add<ratio<1,3>, ratio<1,6>>::den == 2, "problem: 1/3+1/6 != 1/2");
static_assert(ratio_multiply<ratio<1,3>, ratio<3,2>>::num == 1, "problem: 1/3*3/2 != 1/2");
static_assert(ratio_multiply<ratio<1,3>, ratio<3,2>>::den == 2, "problem: 1/3*3/2 != 1/2");
```

