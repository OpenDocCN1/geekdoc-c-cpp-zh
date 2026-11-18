```
using system_clock::rep = unspecified;
2   Requires: system_clock::duration::min() < system_clock::duration::zero() shall be true.
    [Note: This implies that rep is a signed type. — end note]
static time_t to_time_t(const time_point& t) noexcept;
3   Returns: A time_t object represents the same point in time as t when both values are restricted
    to the coarser of the precisions of time_t and time_point. It is implementation-defined whether values
    are rounded or truncated to the required precision.
static time_point from_time_t(time_t t) noexcept;
4   Returns: A time_point object that represents the same point in time as t when both values are
    restricted to the coarser of the precisions of time_t and time_point. It is implementation-defined
    whether values are rounded or truncated to the required precision.
```

# 23.17.7.2 Class steady_clock [time.clock.steady]

Objects of class steady_clock represent clocks for which values of time_point never decrease as physical time advances and for which values of time_point advance at a steady rate relative to real time. That is, the clock may not be adjusted.

```
class steady_clock {
public:
    using rep       = unspecified;
    using period    = ratio<unspecified, unspecified>;
    using duration  = chrono::duration<rep, period>;
    using time_point= chrono::time_point<unspecified, duration>;
    static constexpr bool is_steady = true;
    static time_point now() noexcept;
};
```

# 23.17.7.3 Class high_resolution_clock [time.clock.hires]

Objects of class high_resolution_clock represent clocks with the shortest tick period. high_resolution_clock may be a synonym for system_clock or steady_clock.

```
class high_resolution_clock {
public:
    using rep       = unspecified;
    using period    = ratio<unspecified, unspecified>;
    using duration  = chrono::duration<rep, period>;
    using time_point= chrono::time_point<unspecified, duration>;
    static constexpr bool is_steady = unspecified;
    static time_point now() noexcept;
};
```

# 23.17.7.8 Header <ctime> synopsis [ctime.syn]

```
#define NULL see 21.2.3
#define CLOCKS_PER_SEC see below
#define TIME_UTC see below
namespace std {
    using size_t = see 21.2.4;
    using clock_t = see below;
    using time_t = see below;
}
```