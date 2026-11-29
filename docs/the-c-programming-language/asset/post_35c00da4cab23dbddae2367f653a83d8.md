
```cpp
using nanoseconds = duration<int64, nano>;
using microseconds = duration<int55, micro>;
using milliseconds = duration<int45, milli>;
using seconds = duration<int35>;
using minutes = duration<int29, ratio<60>>;
using hours = duration<int23, ratio<3600>>;
```

Here, `intN` means “an implementation-defined signed integer type of at least N bits.”

The `duration_cast` is used to get a `duration` with a known unit of measurement. For example:

```cpp
auto t1 = system_clock::now();
f(x); // do something
auto t2 = system_clock::now();

auto dms = duration_cast<milliseconds>(t2-t1);
cout << "f(x) took " << dms.count() << " milliseconds\n";

auto ds = duration_cast<seconds>(t2-t1);
cout << "f(x) took " << ds.count() << " seconds\n";
```

The reason we need a cast in this example is that we are throwing away information: on the system I used, the `system_clock` counts in nanoseconds.

Alternatively, we can simply (try to) construct a suitable `duration`:

```cpp
auto t1 = system_clock::now();
f(x); // do something
auto t2 = system_clock::now();

cout << "f(x) took " << milliseconds(t2-t1).count() << " milliseconds\n";    // error: truncation
cout << "f(x) took " << microseconds(t2-t1).count() << " microseconds\n";
```

The precision of a clock is implementation-dependent.

### 35.2.2 time_point

In `<chrono>`, the standard library provides type `time_point` to represent a point in time of a given epoch as measured by a given clock:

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

An epoch is a range of time determined by a clock, measured in terms of a duration, starting at the `duration::zero()`.

| time_point<Clock,Duration> (§iso.20.11.6) | |
|---|---|
| `time_point tp {};` | Default constructor: start of epoch: `duration::zero()` |
| `time_point tp(d);` | Constructor: time point `d` of epoch: `time_point(d)`; explicit |
| `time_point tp(tp2);` | Constructor: `tp` refers to same point in time as `tp2`; `tp2`'s duration type must be implicitly convertible to `tp`'s |
| `tp.time_since_epoch()` | `d` is `tp`'s stored duration |
| `tp=tp2` | `tp` refers to same point in time as `tp2`; `tp2`'s duration type must be implicitly convertible to `tp`'s |

For example:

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

As for durations, meaningful arithmetic and comparisons are supported for time points:

| time_point<Clock,Duration> (continued) (§iso.20.11.6) | |
|---|---|
| `tp+=d` | Move `tp` forward: `tp.d+=d` |
| `tp-=d` | Move `tp` backward: `tp.d-=d` |
| `tp2=tp+d` | `tp2=time_point<Clock>(tp.time_since_epoch()+d)` |
| `tp2=d+tp` | `tp2=time_point<Clock>(d+tp.time_since_epoch())` |
| `tp2=tp-d` | `tp2=time_point<Clock>(tp.time_since_epoch()-d)` |
| `d=tp2-tp` | `d=duration(tp.time_since_epoch()-tp2.time_since_epoch())` |
| `tp2=tp.min()` | `tp2=time_point(duration::min());` static; constexpr |
| `tp2=tp.max()` | `tp2=time_point(duration::max());` static; constexpr |
| `tp==tp2` | `tp.time_since_epoch()==tp2.time_since_epoch()` |
| `tp!=tp2` | `!(tp==tp2)` |
| `tp<tp2` | `tp.time_since_epoch()<tp2.time_since_epoch()` |
| `tp<=tp2` | `!(tp2<tp)` |
| `tp>tp2` | `tp2<tp` |
| `tp>=tp2` | `!(tp<tp2)` |
| `tp2=time_point_cast<D>(tp)` | Convert the `time_point` `tp` to `time_point<C,D>`: `time_point<C,D>(duration_cast<D>(tp.time_since_epoch()))` |

For example:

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

The `time_point` operations that do not access a clock can be `constexpr`, but are not currently guaranteed to be so.

### 35.2.3 Clocks

The `time_point` and `duration` values are ultimately obtained from hardware clocks. In `<chrono>`, the standard library provides basic interfaces for clocks. Class `system_clock` represents “wall clock time” as obtained from a system's real-time clock:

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

All data and function members are `static`. We don't explicitly deal with clock objects. Instead, we use clock types:

| Column 1 | Column 2 |
|---|---|
| `is_steady` | Is this clock type steady? That is, is `c.now()!==c.now()` for all consecutive calls of `now()` and is the time between clock ticks constant? `static` |
| `tp=now()` | `tp` is `system_clock`'s `time_point` for the time of call; noexcept |
| `t=to_time_t(tp)`; `tp=from_time_t(t)` | `t` is the `time_t` (§43.6) for the `time_point` `tp`; noexcept; `tp` is the `time_point` for the `time_t` `t`; noexcept |

For example:

```cpp
void test3()
{
  auto t1 = system_clock::now();
  f(x); // do something
  auto t2 = system_clock::now();
  cout << "f(x) took " << duration_cast<milliseconds>(t2-t1).count() << " ms";
}
```

A system provides three named clocks:

| Clock | Description |
|---|---|
| `system_clock` | The system’s real-time clock; the system’s clock may be reset (jump forward or backward) to match external clocks |
| `steady_clock` | A clock where time moves steadily forward; that is, time does not go backward and the time between clock ticks is constant |
| `high_resolution_clock` | A clock with the shortest time increment on a system |

These three clocks need not be different; a standard-library clock name may be an alias. We can determine the basic properties of the clocks like this:

```cpp
cout << "min " << system_clock::duration::min().count() << ", max " << system_clock::duration::max().count()
<< ", " << (treat_as_floating_point<system_clock::duration>::value? "FP": "integral") << "\n";
cout << (system_clock::is_steady?"steady\n": "not steady\n");
```

When I ran it on one of my systems, this produced:

```text
min -9223372036854775808, max 9223372036854775807, integral
not steady
```

Different systems and different clocks can give different results.

### 35.2.4 Time Traits

Implementations of the chrono facilities depend on a few standard facilities, collectively known as time traits.

The conversion rules for duration and time_point depend on whether their representation is floating-point (so that rounding is acceptable) or integral:

```cpp
template<typename Rep>
struct treat_as_floating_point : is_floating<Rep>{};
```

A few standard values are provided:

| Constant | Definition |
|---|---|
| `r::zero()` | `r=Rep(0);` static; constexpr |
| `r::min()` | `r=numeric_limits<Rep>::lowest();` static; constexpr |
| `r::max()` | `r=numeric_limits<Rep>::max();` static; constexpr |

The common type of two durations is determined by computing their greatest common denominator (GCD):

```cpp
template<typename Rep1, typename P1, typename Rep2, typename P2>
struct common_type<duration<Rep1, P1>, duration<Rep2, P2>> {
    using type = duration<typename common_type<Rep1, Rep2>::type, GCD<P1, P2>>;
};
```

This makes `type` an alias for the `duration` with the largest possible tick period so that both `duration` arguments will convert to it without requiring a division operation. This implies that `common_type<duration<R1,P1>, duration<R2,P2>>::type` can hold any value from `duration<R1,P1>` and `duration<R2,P2>` without truncation error. However, floating-point `duration`s may have round-off errors.

```cpp
template<typename Clock, typename Duration1, typename Duration2>
struct common_type<time_point<Clock, Duration1>, time_point<Clock, Duration2>> {
    using type = time_point<Clock, typename common_type<Duration1, Duration2>::type>;
};
```

In words, to have a `common_type`, two `time_point`s must have a common clock type. Their `common_type` is a `time_point` with the `common_type` of their durations.

## 35.3 Compile-Time Rational Arithmetic

In `<ratio>`, we find class `ratio`, which provides compile-time rational arithmetic. The standard library uses `ratio` to provide a compile-time representation of time duration and time points (§35.2):

```cpp
template<intmax_t N, intmax_t D = 1>
struct ratio {
    static constexpr intmax_t num;
    static constexpr intmax_t den;

    using type = ratio<num, den>;
};
```

The basic idea is to encode the numerator and denominator of a rational number as (value) template arguments. The denominator must always be nonzero.

| ratio Arithmetic Operations (§iso.20.10.4) | |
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

For example:

```cpp
static_assert(ratio_add<ratio<1,3>, ratio<1,6>>::num == 1, "problem: 1/3+1/6 != 1/2");
static_assert(ratio_add<ratio<1,3>, ratio<1,6>>::den == 2, "problem: 1/3+1/6 != 1/2");
static_assert(ratio_multiply<ratio<1,3>, ratio<3,2>>::num == 1, "problem: 1/3*3/2 != 1/2");
static_assert(ratio_multiply<ratio<1,3>, ratio<3,2>>::den == 2, "problem: 1/3*3/2 != 1/2");
```
