
```cpp
duration<long long, milli> d1(7); // 7 milliseconds
duration<double, pico> d2(3.333); // 3.333 picoseconds
duration<int, ratio<1, 1>> d3{3}; // 0 seconds
```

A duration's period holds the number of clock ticks of the period.

```cpp
cout << d1.count() << '\n'; // 7
cout << d2.count() << '\n'; // 3.33
cout << d3.count() << '\n'; // 0
```

Naturally, the value of count() depends on the period:

```cpp
d2 = d1;
cout << d1.count() << '\n'; // 7
cout << d2.count() << '\n'; // 7e+009
if (d1 == d2) cerr << "insane";
```

Here, d1 and d2 are equal but report very different count() values.

Care is taken to avoid truncation or loss of precision during initialization (even if the {} notation is not used). For example:

```cpp
duration<int, milli> d(3); // OK
duration<int, milli> d(3.5); // error: 3.5 to int is narrowing
```

```cpp
duration<int, milli> ms(3);
duration<int, micro> us(ms); // OK
duration<int, milli> ms2(us); // error: we could lose many microseconds
```

The standard library provides meaningful arithmetic operations on durations:

| duration<Rep, Period> (continued) (§iso.20.11.5) | |
| --- | --- |
| r is a Rep; arithmetic is done in the common_type of the representations | |
| ++d | ++d.r |
| d++ | duration(d.r++) |
| --d | --d.r |
| d-- | duration(d.r--) |
| +d | d |
| -d | duration(-d.r) |
| d += d2 | d.r += d2.r |
| d -= d2 | d.r -= d2.r |
| d %= d2 | d.r %= d2.r.count() |
| d *= r | d.r *= r |
| d /= r | d.r /= r |

The period is a unit system, so there is no = or += taking a plain value. Allowing that would be like allowing the addition of 5 of an unknown SI unit to a length in meters. Consider:

```cpp
duration<long long, milli> d1(7); // 7 milliseconds
d1 += 5; // error
duration<int, ratio<1, 1>> d2(7); // 7 seconds
d2 = 5; // error
d2 += 5; // error
```

What would 5 mean here? 5 seconds? 5 milliseconds? Something else? If you know what you mean, be explicit about it. For example:

```cpp
d1 += duration<long, milli>(5); // OK: milliseconds
d3 += decltype(d2)(5); // OK: seconds
```

Arithmetic involving durations with different representations is allowed as long as the combination makes sense (§35.2.4):

| r is a Rep; arithmetic is done in the common_type of the representations |
| --- |
| d3 = d + d2 constexpr |
| d3 = d - d2 constexpr |
| d3 = d % d2 constexpr |
| d2 %= r constexpr |
| d2 = d + x (x is a duration or a Rep); constexpr |
| d2 = r - d constexpr |
| d2 = d - x (x is a duration or a Rep); constexpr |

Comparisons between and explicit conversion between durations with compatible representations are supported:

| | |
| --- | --- |
| d == zero() | The 0 for Rep: d == duration(duration_values<rep>::zero()); constexpr |
| d = min() | The smallest Rep value (less than or equal to zero): d == duration(duration_values<rep>::min()); constexpr |
| d = max() | The largest Rep value (larger than or equal to zero): d == duration(duration_values<rep>::max()); constexpr |
| d == d2 | Comparison is done in the common_type of d and d2; constexpr |
| d != d2 | (d == d2) |
| d < d2 | Comparison is done in the common_type of d and d2; constexpr |
| d <= d2 | !(d > d2) |
| d > d2 | Comparison is done in the common_type of d and d2; constexpr |
| d >= d2 | !(d < d2) |
| d2 = duration_cast<D>(d) | Convert duration d to duration type D: no implicit conversions are used for the representation or period; constexpr |

The standard library provides some convenience aliases using the SI units from <ratio> (§35.3):

```cpp
using nanoseconds = duration<si64, nano>;
using microseconds = duration<si64, micro>;
using milliseconds = duration<si64, milli>;
using seconds = duration<si64>;
using minutes = duration<si64, ratio<60>>;
using hours = duration<si64, ratio<3600>>;
```

Here, siN means “an implementation-defined signed integer type of at least N bits.”

The duration_cast is used to get a duration with a known unit of measurement. For example:

```cpp
auto t1 = system_clock::now();
f(x); // do something
auto t2 = system_clock::now();
auto dms = duration_cast<milliseconds>(t2 - t1);
cout << "f(x) took " << dms.count() << " milliseconds\n";
auto ds = duration_cast<seconds>(t2 - t1);
cout << "f(x) took " << ds.count() << " seconds\n";
```

The reason we need a cast in this example is that we are throwing away information: on the system I used, the system_clock counts in nanoseconds.

Alternatively, we can simply (try to) construct a suitable duration:

```cpp
auto t1 = system_clock::now();
f(x); // do something
auto t2 = system_clock::now();
cout << "f(x) took " << milliseconds(t2 - t1).count() << " milliseconds\n"; // error: truncation
cout << "f(x) took " << microseconds(t2 - t1).count() << " microseconds\n";
```

The precision of a clock is implementation-dependent.

## 35.2.2 time_point

In <chrono>, the standard library provides type time_point to represent a point in time of a given epoch as measured by a given clock:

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

An epoch is a range of time determined by a clock, measured in terms of a duration, starting at the duration::zero():

| time_point<Clock, Duration> (iso.20.11.6) |
| --- |
| time_point tp(); Default constructor: start of epoch: duration::zero() |
| time_point tp(d); Constructor: time point d of epoch: time_point{d}; explicit |
| time_point tp(tp2); Constructor: tp refers to the same point in time as tp2; tp2's duration type must be implicitly convertible to tp's |
| d = tp.time_since_epoch() d is tp's stored duration |
| tp = tp2 tp refers to the same point in time as tp2; tp2's duration type must be implicitly convertible to tp's |

For example:

```cpp
void test()
{
    time_point<steady_clock, milliseconds> tp1(milliseconds(100));
    time_point<steady_clock, microseconds> tp2(microseconds(100 * 1000));

    tp1 = tp2; // error: would truncate
    tp2 = tp1; // OK

    if (tp1 == tp2) cerr << "insane!";
}
```

As for durations, meaningful arithmetic and comparisons are supported for time_points:

| time_point<Clock, Duration> (continued) (iso.20.11.6) |
| --- |
| tp += d Move tp forward: tp.d += d |
| tp -= d Move tp backward: tp.d -= d |
| tp2 = tp + d tp2 = time_point<Clock>(tp.time_since_epoch() + d) |
| tp2 = d + tp tp2 = time_point<Clock>(d + tp.time_since_epoch()) |
| tp2 = tp - d tp2 = time_point<Clock>(tp.time_since_epoch() - d) |
| d = tp - tp2 d = duration(tp.time_since_epoch() - tp2.time_since_epoch()) |
| tp2 = tp.min() tp2 = time_point(duration::min()); static; constexpr |
| tp2 = tp.max() tp2 = time_point(duration::max()); static; constexpr |
| tp == tp2 tp.time_since_epoch() == tp2.time_since_epoch() |
| tp != tp2 !(tp == tp2) |
| tp < tp2 tp.time_since_epoch() < tp2.time_since_epoch() |
| tp <= tp2 !(tp2 < tp) |
| tp > tp2 tp2 < tp |
| tp >= tp2 !(tp < tp2) |
| tp2 = time_point_cast<D>(tp) Convert the time_point tp to time_point<C, D>: time_point<C, D>(duration_cast<D>(tp.time_since_epoch())) |

For example:

```cpp
void test2()
{
    auto tp = steady_clock::now();
    auto d1 = time_point_cast<hours>(tp).time_since_epoch().count() / 24; // II days since start of epoch

    using days = duration<long, ratio<24 * 60 * 60, 1>>;
    auto d2 = time_point_cast<days>(tp).time_since_epoch().count(); // II days since start of epoch

    if (d1 != d2) cout << "Impossible!\n";
}
```

The time_point operations that do not access a clock can be constexpr, but are not currently guaranteed to be so.

## 35.2.3 Clocks

The time_point and duration values are ultimately obtained from hardware clocks. In <chrono>, the standard library provides basic interfaces for clocks. Class system_clock represents “wall clock time” as obtained from a system’s real-time clock:

```cpp
class system_clock {
public:
    using rep = /* implementation-defined signed type */;
    using period = /* implementation-defined ratio */;
    using duration = chrono::duration<rep, period>;
    using time_point = chrono::time_point<system_clock>;
    // ...
};
```

All data and function members are static. We don't explicitly deal with clock objects. Instead, we use clock types:

| Clock Members (iso.20.11.7) | |
| --- | --- |
| is_steady | Is this clock type steady? That is, is now() <= now() for all consecutive calls of now() and is the time between clock ticks constant? static |
| tp = now() | tp is system_clock's time_point for the time of call; noexcept |
| t = to_time_t(tp) | t is the time_t (§43.6) for the time_point tp; noexcept |
| tp = from_time_t(t) | tp is the time_point for the time t; noexcept |

For example:

```cpp
void test3()
{
    auto t1 = system_clock::now();
    f(x); // do something
    auto t2 = system_clock::now();
    cout << "f(x) took " << duration_cast<milliseconds>(t2 - t1).count() << " ms";
}
```
