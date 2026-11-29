```
```
void test2()
{
  auto tp = steady_clock::now();
  auto d1 = time_point_cast<hours><tp).time_since_epoch().count()/24; // l days since start of epoch

  using days = duration<long,ratio<24*60*60,1>>;
  auto d2 = time_point_cast<days>(tp).time_since_epoch().count(); // l days since start of epoch

  if (d1!=d2) cout << "lmpossible\n";
}
```

The `time_point` operations that do not access a clock can be `constexpr`, but are not currently guaranteed to be so.
```

# ### 35.2.3 Clocks

The `time_point` and `duration` values are ultimately obtained from hardware clocks. In `<chrono>`, the standard library provides basic interfaces for clocks. Class `system_clock` represents “wall clock time” as obtained from a system's real-time clock:

```
```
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
```

**Clock Members (\$iso.20.11.7)**
| Column 1 | Column 2 |
| :--- | :--- |
| `is_steady` | Is this clock type steady?<br>That is, is `c.now()!==c.now()` for all consecutive calls of `now()` and is the time between clock ticks constant? `static` |
| `tp=now()` | `tp` is `system_clock`'s `time_point` for the time of call; noexcept |
| `t=to_time_t(tp)`<br>`tp=from_time_t(t)` | `t` is the `time_t` (\$43.6) for the `time_point` `tp`; noexcept<br>`tp` is the `time_point` for the `time_t` `t`; noexcept |

For example:

```
```
void test3()
{
  auto t1 = system_clock::now();
  f(x); // do something
  auto t2 = system_clock::now();
  cout << "f(x) took " << duration_cast<milliseconds>(t2-t1).count() << " ms";
}
```
```