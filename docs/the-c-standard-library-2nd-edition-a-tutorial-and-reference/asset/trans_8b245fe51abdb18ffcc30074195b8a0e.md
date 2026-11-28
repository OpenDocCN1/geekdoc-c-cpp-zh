

| Operation | Yields | Effect |
|---|---|---|
| `timepoint t` | `timepoint` | 默认构造函数；创建表示纪元的时间点 |
| `timepoint t(tp2)` | `timepoint` | 创建与 tp2 等效的时间点（持续时间单位可能更精细） |
| `timepoint t(d)` | `timepoint` | 创建在纪元之后持续时间 d 的时间点 |
| `time_point_cast<C,D>(tp)` | `timepoint` | 将 tp 转换为带有时钟 C 和持续时间 D 的时间点（可能更粗糙） |
| `tp += d`<br>`tp -= d` | `timepoint`<br>`timepoint` | 将持续时间 d 添加到当前时间点 tp<br>从当前时间点 tp 减去持续时间 d |
| `tp + d`<br>`d + tp` | `timepoint` | 返回添加了持续时间 d 的新时间点 tp<br>返回添加了持续时间 d 的新时间点 tp |
| `tp - d` | `timepoint` | 返回减去持续时间 d 的新时间点 tp |
| `tp1 - tp2` | `duration` | 返回时间点 tp1 和 tp2 之间的持续时间 |
| `tp1 == tp2` | `bool` | 返回时间点 tp1 是否等于时间点 tp2 |
| `tp1 != tp2` | `bool` | 返回时间点 tp1 是否不同于时间点 tp2 |
| `tp1 < tp2` | `bool` | 返回时间点 tp1 是否在时间点 tp2 之前 |
| `tp1 <= tp2` | `bool` | 返回时间点 tp1 是否不在时间点 tp2 之后 |
| `tp1 > tp2` | `bool` | 返回时间点 tp1 是否在时间点 tp2 之后 |
| `tp1 >= tp2` | `bool` | 返回时间点 tp1 是否不在时间点 tp2 之前 |
| `tp.time_since_epoch()` | `duration` | 返回纪元与时间点 tp 之间的持续时间 |
| `timepoint::min()` | `timepoint` | 返回类型 timepoint 的第一个可能时间点 |
| `timepoint::max()` | `timepoint` | 返回类型 timepoint 的最后一个可能时间点 |

### 表 5.24. time_points 的操作

```cpp
string asString (const chrono::system_clock::time_point& tp)
{
    time_t t = chrono::system_clock::to_time_t(tp); // convert to system time
    string ts = ctime(&t); // convert to calendar time
    ts.resize(ts.size()-1); // skip trailing newline
    return ts;
}
```

```cpp
int main()
{
    // define type for durations that represent day(s):
    typedef chrono::duration<int,ratio<3600*24>> Days;

    // process the epoch of this system clock
    chrono::time_point<chrono::system_clock> tp;
    cout << "epoch: " << asString(tp) << endl;

    // add one day, 23 hours, and 55 minutes
    tp += Days(1) + chrono::hours(23) + chrono::minutes(55);
    cout << "later: " << asString(tp) << endl;

    // process difference from epoch in minutes and days:
    auto diff = tp - chrono::system_clock::time_point();
    cout << "diff: "
         << chrono::duration_cast<chrono::minutes>(diff).count()
         << " minute(s)" << endl;
    Days days = chrono::duration_cast<Days>(diff);
    cout << "diff: " << days.count() << " day(s)" << endl;

    // subtract one year (hoping it is valid and not a leap year)
    tp -= chrono::hours(24*365);
    cout << "-1 year: " << asString(tp) << endl;

    // subtract 50 years (hoping it is valid and ignoring leap years)
    tp -= chrono::duration_cast<ratio<3600*24*365>>(50);
    cout << "-50 years: " << asString(tp) << endl;

    // subtract 50 years (hoping it is valid and ignoring leap years)
    tp -= chrono::duration<int,ratio<3600*24*365>>(50);
    cout << "-50 years: " << asString(tp) << endl;
}
```

首先，诸如

```
tp = tp + Days(1) + chrono::hours(23) + chrono::minutes(55);
```

或

```
tp -= chrono::hours(24*365);
```

的表达式允许使用时间点算术调整时间点。

由于系统时钟的精度通常优于分钟和天，您必须显式将两个时间点之间的差值转换为天：

```
auto diff = tp - chrono::system_clock::time_point();
Days days = chrono::duration_cast<Days>(diff);
```

但是请注意，这些操作不会检查组合是否会发生溢出。在我的系统上，程序的输出如下：

```
epoch: Thu Jan 1 01:00:00 1970
later: Sat Jan 3 00:55:00 1970
diff: 2875 minute(s)
diff: 1 day(s)
-1 year: Fri Jan 3 00:55:00 1969
-50 years: Thu Jan 16 00:55:00 1919
-50 years: Sat Mar 5 07:23:16 2005
```

您可以看到以下内容：

- 转换对目标单位使用 static_cast<>，对于普通整数单位类型，这意味着值被截断而不是四舍五入。因此，47 小时 55 分钟的持续时间转换为 1 天。

- 减去 50 个 365 天的年份不考虑闰年，因此结果日期是 1 月 16 日而不是 1 月 3 日。

- 当再减去 50 年时，时间点低于最小时间点，在我的系统上最小时间点是 1904 年 3 月 5 日（参见第 5.7.3 节，第 152 页），因此结果是 2005 年。在这种情况下，C++ 标准库不需要错误处理。

这表明 chrono 是一个持续时间和时间点，而不是日期/时间库。您可以使用持续时间和时间点进行计算，但仍需考虑纪元、最小和最大时间点、闰年和闰秒。

## 5.7.4 C 和 POSIX 的日期和时间函数

C++ 标准库还提供了标准 C 和 POSIX 接口来处理日期和时间。在 <ctime> 中，<time.h> 的宏、类型和函数在 std 命名空间中可用。类型和函数列于表 5.2 中。此外，宏 CLOCKS_PER_SEC 定义了 clock() 的单位类型（它以 CLOCKS_PER_SEC 秒返回已用 CPU 时间）。有关使用这些时间函数和类型的更多详细信息和示例，请参见第 16.4.3 节，第 884 页。

| Identifier | Meaning |
| --- | --- |
| clock_t | clock() 返回的已用 CPU 时间的数值类型 |
| time_t | 表示时间点的数值类型 |
| struct tm | "拆分"日历时间的类型 |
| clock() | 以 CLOCKS_PER_SEC 秒返回已用 CPU 时间 |
| time() | 以数值返回当前时间 |
| difftime() | 以 double 返回两个 time_t 之间以秒为单位的差值 |
| localtime() | 将 time_t 转换为考虑时区的 struct tm |
| gmtime() | 将 time_t 转换为不考虑时区的 struct tm |
| asctime() | 将 struct tm 转换为标准日历时间字符串 |
| strftime() | 将 struct tm 转换为用户定义的日历时间字符串 |
| ctime() | 将 time_t 转换为考虑时区的标准日历时间字符串（asctime(localtime(t)) 的快捷方式） |
| mktime() | 将 struct tm 转换为 time_t 并查询星期和一年中的天数 |

### 表 5.25. <ctime> 中的定义

请注意，time_t 通常只是自 UNIX 纪元（即 1970 年 1 月 1 日）以来的秒数。但是，根据 C 和 C++ 标准，这并不保证。

## 时间点与日历时间之间的转换

将时间点转换为日历时间字符串的便捷函数已在第 5.7.3 节，第 153 页中讨论过。以下是一个头文件，它还允许将日历时间转换为时间点：

```
// util/timepoint.hpp
#include <chrono>
#include <ctime>
#include <string>

// convert timepoint of system clock to calendar time string
inline
std::string asString (const std::chrono::system_clock::time_point& tp)
{
  // convert to system time:
  std::time_t t = std::chrono::system_clock::to_time_t(tp);
  std::string ts = ctime(&t);        // convert to calendar time
  ts.resize(ts.size()-1);            // skip trailing newline
  return ts;
}

// convert calendar time to timepoint of system clock
inline
std::chrono::system_clock::time_point
makeTimePoint (int year, int mon, int day,
               int hour, int min, int sec=0)
{
    struct std::tm t;
    t.tm_sec = sec;        // second of minute (0 .. 59 and 60 for leap seconds)
    t.tm_min = min;        // minute of hour (0 .. 59)
    t.tm_hour = hour;      // hour of day (0 .. 23)
    t.tm_mday = day;       // day of month (0 .. 31)
    t.tm_mon = mon-1;      // month of year (0 .. 11)
    t.tm_year = year-1900; // year since 1900
    t.tm_isdst = -1;       // determine whether daylight saving time
    std::time_t tt = std::mktime(&t);
    if (tt == -1) {
        throw "no valid system time";
    }
    return std::chrono::system_clock::from_time_t(tt);
}
```

以下程序演示了这些便捷函数：

```
// util/timepoint1.cpp
#include <chrono>
#include <iostream>
#include "timepoint.hpp"

int main()
{
    auto tp1 = makeTimePoint(2010,01,01,00,00);
    std::cout << asString(tp1) << std::endl;

    auto tp2 = makeTimePoint(2011,05,23,13,44);
    std::cout << asString(tp2) << std::endl;
}
```

程序的输出如下：

Fri Jan 1 00:00:00 2010
Mon May 23 13:44:00 2011

请再次注意，makeTimePoint() 和 asString() 都会考虑本地时区。因此，传递给 makeTimePoint() 的日期与 asString() 的输出匹配。另外，是否使用夏令时无关紧要（向 t.tm_isdst 传递负值在

