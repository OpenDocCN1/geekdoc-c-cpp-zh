
在任何时间点与 C 系统时间类型 time_t 之间进行转换，这意味着你可以将其与日历时间相互转换（参见第 5.7.4 节，第 158 页）。

- 2. steady_clock 保证永远不会被调整。29 因此，随着物理时间推进，时间点值永远不会减少，并且相对于真实时间以稳定的速率推进。

- 3. high_resolution_clock 表示当前系统上可能的最短时钟周期的时钟。

请注意，标准未对这些时钟的精度、纪元和范围（最小和最大时间点）提出要求。例如，你的系统时钟可能以 UNIX 纪元（1970 年 1 月 1 日）作为纪元，但这并不保证。如果你需要特定的纪元，或关心时钟可能未涵盖的超时，则必须使用便捷函数来查明。

例如，以下函数打印时钟的属性：

```cpp
// util/clock.hpp
#include <chrono>
#include <iostream>
#include <iomanip>

template <typename C>
void printClockData ()
{
    using namespace std;

    cout << " - precision: ";
    // if time unit is less or equal one millisecond
    typedef typename C::period P; // type of time unit
    if (ratio_less_equal<P,milli>::value) {
        // convert to and print as milliseconds
        typedef typename ratio_multiply<P,kilo>::type TT;
        cout << fixed << double(TT::num)/TT::den
             << " milliseconds" << endl;
    }
    else {
        // print as seconds
        cout << fixed << double(P::num)/P::den << " seconds" << endl;
    }
    cout << " - is_steady: " << boolalpha << C::is_steady << endl;
}
```

我们可以为 C++ 标准库提供的各种时钟调用此函数：

29 steady_clock 最初被提议为 monotonic_clock。

```cpp
// util/clock1.cpp

#include <chrono>
#include "clock.hpp"

int main()
{
    std::cout << "system_clock: " << std::endl;
    printClockData<std::chrono::system_clock>();
    std::cout << "\nhigh_resolution_clock: " << std::endl;
    printClockData<std::chrono::high_resolution_clock>();
    std::cout << "\nsteady_clock: " << std::endl;
    printClockData<std::chrono::steady_clock>();
}
```

例如，程序可能会有以下输出：

```
system_clock:
- precision: 0.000100 milliseconds
- is_steady: false

high_resolution_clock:
- precision: 0.000100 milliseconds
- is_steady: true

steady_clock:
- precision: 1.000000 milliseconds
- is_steady: true
```

例如，这里系统时钟和高分辨率时钟的精度均为 100 纳秒，而稳定时钟使用毫秒。你还可以看到，稳定时钟和高分辨率时钟都无法被调整。不过请注意，在其他系统上情况可能大不相同。例如，高分辨率时钟可能与系统时钟相同。

`steady_clock` 在你的程序中比较或计算两个时间的差值时非常重要，前提是你处理了当前时间点。例如，在

```
auto system_start = chrono::system_clock::now();
```

一个用于检查程序是否运行超过一分钟的条件：

```
if (chrono::system_clock::now() > system_start + minutes(1))
```

可能无法工作，因为如果在此期间时钟被调整，比较可能会返回 false，尽管程序确实运行了一分钟以上。同样，处理程序的运行时间：

```
auto diff = chrono::system_clock::now() - system_start;
auto sec = chrono::duration_cast<chrono::seconds>(diff);
cout << "this program runs: " << sec.count() << " seconds" << endl;
```

如果在此期间时钟被调整，可能会打印负的持续时间。出于同样的原因，使用非 `steady_clock` 的计时器在系统时钟被调整时可能会改变其持续时间（详情见第 5.7.5 节，第 160 页）。

## 时间点

使用这些时钟中的任何一个——甚至是用户定义的时钟——都可以处理时间点。类 `time_point` 提供相应的接口，由时钟参数化：

```
namespace std {
    namespace chrono {
        template <typename Clock,
                 typename Duration = typename Clock::duration>
        class time_point;
    }
}
```

四个特定的时间点起着特殊作用：

- 1. **纪元**，即类 `time_point` 的默认构造函数为每个时钟产生的时间点。
- 2. **当前时间**，即每个时钟的静态成员函数 `now()` 产生的时间点（参见第 5.7.3 节，第 149 页）。
- 3. **最小时间点**，即类 `time_point` 的静态成员函数 `min()` 为每个时钟产生的时间点。
- 4. **最大时间点**，即类 `time_point` 的静态成员函数 `max()` 为每个时钟产生的时间点。

例如，以下程序将这些时间点赋值给 `tp`，并将其转换为日历表示法后打印：

```cpp
// util/chrono1.cpp
#include <chrono>
#include <ctime>
#include <string>
#include <iostream>

std::string asString (const std::chrono::system_clock::time_point& tp)
{
    // convert to system time:
    std::time_t t = std::chrono::system_clock::to_time_t(tp);
    std::string ts = std::ctime(&t);     // convert to calendar time
    ts.resize(ts.size()-1);             // skip trailing newline
    return ts;
}

int main()
{
    // print the epoch of this system clock:
    std::chrono::system_clock::time_point tp;
    std::cout << "epoch: " << asString(tp) << std::endl;

    // print current time:
    tp = std::chrono::system_clock::now();
    std::cout << "now: " << asString(tp) << std::endl;

    // print minimum time of this system clock:
    tp = std::chrono::system_clock::time_point::min();
    std::cout << "min: " << asString(tp) << std::endl;

    // print maximum time of this system clock:
    tp = std::chrono::system_clock::time_point::max();
    std::cout << "max: " << asString(tp) << std::endl;
}
```

包含 <chrono> 后，我们首先声明一个名为 asString() 的便捷函数，它将系统时钟的时间点转换为相应的日历时间。使用

```
std::time_t t = std::chrono::system_clock::to_time_t(tp);
```

我们使用静态便捷函数 to_time_t()，它将时间点转换为 C 和 POSIX 的传统时间类型（即 time_t 类型）的对象，该类型通常表示自 UNIX 纪元（1970 年 1 月 1 日）以来的秒数（参见第 5.7.4 节，第 157 页）。然后，

```
std::string ts = std::ctime(&t);
```

使用 ctime() 将其转换为日历表示法，其中

```
ts.resize(ts.size()-1);
```

删除尾随换行符。

请注意，ctime() 会考虑本地时区，这将带来我们稍后将讨论的后果。还请注意，此便捷函数可能仅适用于 system_clock，它是唯一提供与 time_t 之间转换接口的时钟。对于其他时钟，此类接口也可能有效，但不可移植，因为其他时钟不要求将系统时间的纪元作为其内部纪元。

还请注意，时间点的输出格式最好通过使用 time_put 方面进行本地化。详情见第 16.4.3 节，第 884 页，示例见第 886 页。

在 main() 内部，tp 的类型声明为

```
std::chrono::system_clock::time_point
```

等效于：30

```
std::chrono::time_point<std::chrono::system_clock>
```

30 根据标准，system_clock::time_point 也可能与 time_point<C2,system_clock::duration> 相同，其中 C2 是另一个时钟，但与 system_clock 具有相同的纪元。

因此，tp 被声明为 system_clock 的时间点。将时钟作为模板参数可确保只能对同一时钟（纪元）的时间点进行算术运算。

程序可能会有以下输出：

```
epoch: Thu Jan 1 01:00:00 1970
now: Sun Jul 24 19:40:46 2011
min: Sat Mar 5 18:27:38 1904
max: Mon Oct 29 07:32:22 2035
```

因此，产生纪元的默认构造函数创建一个时间点，asString() 将其转换为

```
Thu Jan 1 01:00:00 1970
```

请注意，这是凌晨 1 点，而不是午夜。这可能有点令人惊讶，但请记住，asString() 内部使用 ctime() 转换为日历时间时会考虑时区。因此，此处使用的 UNIX 时钟（同样，这并不总是保证是系统时间的纪元）在英国格林威治从 00:00 开始。在我的时区（德国），那时是凌晨 1 点，因此在我的时区中，纪元始于 1970 年 1 月 1 日凌晨 1 点。相应地，如果你运行此程序，你的输出可能会因你的时区而有所不同，即使你的系统在系统时钟中使用相同的纪元。

要改为获取通用时间（UTC），应使用以下转换，而不是调用 time()（它是 asctime(localtime(...)) 的快捷方式）（参见第 5.7.4 节，第 157 页）：

```
std::string ts = std::asctime(gmtime(&t));
```

在这种情况下，程序的输出将是：

```
epoch: Thu Jan 1 00:00:00 1970
now: Sun Jul 24 17:40:46 2011
min: Sat Mar 5 17:27:38 1904
max: Mon Oct 29 06:32:22 2035
```

是的，在这里，now() 的差异是 2 小时，因为这个时间点正值夏令时，这导致德国与 UTC 之间有 2 小时的差异。

一般来说，time_point 对象只有一个成员，即 duration，它相对于关联时钟的纪元。时间点值可以通过 time_since_epoch() 请求。对于时间点算术，提供了时间点与另一个时间点或持续时间的任何有用组合（参见表 5.24）。

尽管接口使用了 class ratio（参见第 5.6 节，第 140 页），它确保持续时间单位的溢出会产生编译时错误，但持续时间值的溢出是可能的。

考虑以下示例：

```cpp
// util/chrono2.cpp
#include <chrono>
#include <ctime>
#include <iostream>
#include <string>
using namespace std;
```
