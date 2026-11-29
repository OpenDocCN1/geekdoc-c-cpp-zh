
# 34.7 建议

-   [1] 在需要具有 `constexpr` 大小的序列时使用 `array`；§34.2.1。
-   [2] 优先使用 `array` 而非内置数组；§34.2.1。
-   [3] 如果需要 N 位且 N 不一定是内置整数类型的位数，使用 `bitset`；§34.2.2。
-   [4] 避免使用 `vector<bool>`；§34.2.3。
-   [5] 使用 `pair` 时，考虑使用 `make_pair()` 进行类型推导；§34.2.4.1。
-   [6] 使用 `tuple` 时，考虑使用 `make_tuple()` 进行类型推导；§34.2.4.2。
-   [7] 使用 `unique_ptr` 表示独占所有权；§34.3.1。
-   [8] 使用 `shared_ptr` 表示共享所有权；§34.3.2。
-   [9] 尽量减少使用 `weak_ptr`；§34.3.3。
-   [10] 仅当通常的 `new`/`delete` 语义因逻辑或性能原因不足时，使用分配器；§34.4。
-   [11] 优先使用具有特定语义的资源句柄而非智能指针；§34.5。
-   [12] 优先使用 `unique_ptr` 而非 `shared_ptr`；§34.5。
-   [13] 优先使用智能指针而非垃圾回收；§34.5。
-   [14] 为通用资源的管理制定连贯且完整的策略；§34.5。
-   [15] 对于指针使用混乱的程序中的泄漏，垃圾回收可能非常有用；§34.5。
-   [16] 垃圾回收是可选的；§34.5。
-   [17] 不要伪装指针（即使你不使用垃圾回收）；§34.5。
-   [18] 如果你使用垃圾回收，使用 `declare_no_pointers()` 让垃圾回收器忽略不可能包含指针的数据；§34.5。
-   [19] 除非绝对必要，否则不要碰未初始化的内存；§34.6。

# 35

# 实用工具

> *你享受浪费的时间并非浪费的时间。*
> *——伯特兰·罗素*

-   引言
-   时间
    -   `duration`；`time_point`；时钟；时间特性
-   编译期有理数算术
-   类型函数
    -   类型特性；类型生成器
-   小型实用工具
    -   `move()` 和 `forward()`；`swap()`；关系运算符；比较和哈希 `type_info`
-   建议

## 35.1 引言

标准库提供了许多“实用组件”，它们非常广泛地有用，以至于不容易被归类为某个主要标准库组件的一部分。

## 35.2 时间

在 `<chrono>` 中，标准库提供了处理时间间隔和时间点的设施。所有 `chrono` 设施都位于 `std::chrono`（子）命名空间中，因此我们必须显式使用 `chrono::` 限定，或者添加 `using` 指令：

```cpp
using namespace std::chrono;
```

我们经常想为事物计时，或做依赖于计时的事情。例如，标准库的互斥量和锁提供了让 `thread` 等待一段时间（一个 `duration`）或等待到给定时间点（一个 `time_point`）的选项。

如果你想获取当前的 `time_point`，可以对三种时钟之一调用 `now()`：`system_clock`、`steady_clock`、`high_resolution_clock`。例如：

```cpp
steady_clock::time_point t = steady_clock::now();
// ... do something
steady_clock::duration d = steady_clock::now()-t;    // something took d time units
```

时钟返回一个 `time_point`，而 `duration` 是同一个时钟的两个 `time_point` 之间的差值。像往常一样，如果你不关心细节，`auto` 是你的朋友：

```cpp
auto t = steady_clock::now();
// ... do something ...
auto d = steady_clock::now()-t;    // something took d time units
cout << "something took " << duration_cast<milliseconds>(d).count() << "ms";  // print as milliseconds
```

这里的时间设施旨在高效地支持系统深处的使用；它们不提供帮助你维护社交日程的便利设施。事实上，时间设施源于高能物理的严苛需求。

事实证明，“时间”比通常认为的要复杂得多。例如，我们有闰秒、不准确且必须调整的时钟（可能导致时钟报告的时间倒退）、精度不同的时钟等。此外，处理短时间跨度（例如纳秒）的语言设施本身不能花费显著时间。因此，`chrono` 设施并不简单，但许多对这些设施的使用可以非常简单。

C 风格的时间实用工具可以在 §43.6 中找到。

### 35.2.1 `duration`

在 `<chrono>` 中，标准库提供了类型 `duration` 来表示两个时间点（`time_points` §35.2.2）之间的时间：

```cpp
template<typename Rep, typename Period = ratio<1>>
class duration {
public:
    using rep = Rep;
    using period = Period;
    // ...
};
```

| `duration<Rep,Period>` (§iso.20.11.5) | 描述 |
| :--- | :--- |
| `duration d {};` | 默认构造函数：`d` 变为 `{Rep{},Period{}}`；`constexpr` |
| `duration d {r};` | 从 `r` 构造；`r` 必须可在不窄化的情况下转换为 `Rep`；`constexpr`；`explicit` |
| `duration d {d2};` | 拷贝构造函数：`d` 获得与 `d2` 相同的值；`d2` 必须可在不窄化的情况下转换为 `Rep`；`constexpr` |
| `d=d2` | `d` 获得与 `d2` 相同的值；`d2` 必须可表示为 `Rep` |
| `r=d.count()` | `r` 是 `d` 中的时钟滴答数；`constexpr` |

我们可以定义具有特定 `period` 值的 `duration`。例如：

```cpp
duration<long long,milli> d1 {7};    // 7 milliseconds
duration<double,pico> d2 {3.33};    // 3.33 picoseconds
duration<int,ratio<1,1>> d3 {};     // 0 seconds
```

一个 duration 的 *周期* 保存该 *周期* 的 *时钟滴答* 数。

```cpp
cout << d1.count() << '\n';    // 7
cout << d2.count() << '\n';    // 3.33
cout << d3.count() << '\n';    // 0
```

自然，`count()` 的值取决于 *周期*：

```cpp
d2=d1;
cout << d1.count() << '\n';    // 7
cout << d2.count() << '\n';    // 7e+009
if (d1!=d2) cerr<<"Insane!";
```

这里，`d1` 和 `d2` 相等，但报告的 `count()` 值非常不同。

初始化期间会注意避免截断或精度损失（即使没有使用 `{}` 表示法）。例如：

```cpp
duration<int, milli> d {3};    // OK
duration<int, milli> d {3.5};  // error: 3.5 to int is narrowing

duration<int, milli> ms {3};    // OK
duration<int, micro> us {ms};   // error: we could lose many microseconds
duration<int, milli> ms2 {us};
```

标准库对 *持续时间* 提供了有意义的算术运算：

| `duration<Rep,Period>`（续）（§iso.20.11.5） | 描述 |
| :--- | :--- |
| r 是一个 Rep；算术运算在表示的公共类型中进行 | |
| `++d` | `++d.r` |
| `d++` | `duration(d.r++)` |
| `--d` | `--d.r` |
| `d--` | `duration(d.r--)` |
| `+d` | `d` |
| `-d` | `duration(-d.r)` |
| `d+=d2` | `d.r+=d2.r` |
| `d-=d2` | `d.r-=d2.r` |
| `d%=d2` | `d.r%=d2.r.count()` |
| `d%=r` | `d.r%=r` |
| `d/=r` | `d.r/=r` |
| `d*=r` | `d.r*=r` |

*周期* 是一种单位制，因此没有接受普通值的 `=` 或 `+`。允许这样做就像允许将一个未知 SI 单位的 5 加到以米为单位的长度上。考虑：

```cpp
duration<long long,milli> d1 {7};   // 7 milliseconds
d1 += 5;              // error

duration<int,ratio<1,1>> d2 {7};    // 7 seconds
d2 = 5;               // error
d2 += 5;              // error
```

这里的 5 会是什么意思？5 秒？5 毫秒？还是别的什么？如果你知道自己指的是什么，就明确写出来。例如：

```cpp
d1 += duration<long long,milli>{5}; // OK: milliseconds
d3 += decltype(d2){5};              // OK: seconds
```

只要组合有意义，涉及具有不同表示的 duration 的算术运算是允许的（§35.2.4）：

| `duration<Rep,Period>`（续）（§iso.20.11.5） | 描述 |
| :--- | :--- |
| r 是一个 Rep；算术运算在表示的 **common_type** 中进行 | |
| `d2=d+d2` | `constexpr` |
| `d3=d-d2` | `constexpr` |
| `d3=d%d2` | `constexpr` |
| `d2=d%r` | `d2=d%r.count(); constexpr` |
| `d2=d2-x` | x 是一个 duration 或一个 Rep；`constexpr` |
| `d2=r-d` | `constexpr` |
| `d2=d/x` | x 是一个 duration 或一个 Rep；`constexpr` |

支持具有兼容表示的 duration 之间的比较和显式转换：

| `duration<Rep,Period>`（续）（§iso.20.11.5） | 描述 |
| :--- | :--- |
| `d==zero()` | 0（对于 Rep；d=duration<duration_values<rep>::zero()）；`constexpr` |
| `d=min()` | 最小的 Rep 值（小于或等于 zero()）；d=duration<duration_values<rep>::min()）；`constexpr` |
| `d=max()` | 最大的 Rep 值（大于或等于 zero()）；d=duration<duration_values<rep>::max()）；`constexpr` |
| `d==d2` | 比较在 d 和 d2 的 **common_type** 中进行；`constexpr` |
| `d!=d2` | 比较在 d 和 d2 的 **common_type** 中进行；`constexpr` |
| `d<d2` | 比较在 d 和 d2 的 **common_type** 中进行；`constexpr` |
| `d<=d2` | 比较在 d 和 d2 的 **common_type** 中进行；`constexpr` |
| `d>d2` | 比较在 d 和 d2 的 **common_type** 中进行；`constexpr` |
| `d>=d2` | 比较在 d 和 d2 的 **common_type** 中进行；`constexpr` |
| `d2=duration_cast<D>(d)` | 将 duration d 转换为 duration 类型 D；对于表示或周期不使用隐式转换；`constexpr` |

标准库提供了一些使用 `<ratio>` 中 SI 单位的便利别名（§35.3）：

