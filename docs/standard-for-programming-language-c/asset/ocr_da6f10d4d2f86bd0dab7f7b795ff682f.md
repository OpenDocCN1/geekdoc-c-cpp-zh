# 20.17.5.6 duration comparisons [time.duration.comparisons]

1 In the function descriptions that follow, CT represents common_type_t<A, B>, where A and B are the types of the two arguments to the function.

```
template <class Rep1, class Period1, class Rep2, class Period2>
constexpr bool operator==(const duration<Rep1, Period1>& lhs,
 const duration<Rep2, Period2>& rhs);
```

+   2 Returns: CT(lhs).count() == CT(rhs).count().

```
template <class Rep1, class Period1, class Rep2, class Period2>
constexpr bool operator!=(const duration<Rep1, Period1>& lhs,
 const duration<Rep2, Period2>& rhs);
```

+   3 Returns: !(lhs == rhs).

```
template <class Rep1, class Period1, class Rep2, class Period2>
constexpr bool operator<(const duration<Rep1, Period1>& lhs,
 const duration<Rep2, Period2>& rhs);
```

+   4 Returns: CT(lhs).count() < CT(rhs).count().

```
template <class Rep1, class Period1, class Rep2, class Period2>
constexpr bool operator<=(const duration<Rep1, Period1>& lhs,
 const duration<Rep2, Period2>& rhs);
```

+   5 Returns: !(rhs < lhs).

```
template <class Rep1, class Period1, class Rep2, class Period2>
constexpr bool operator>(const duration<Rep1, Period1>& lhs,
 const duration<Rep2, Period2>& rhs);
```

+   6 Returns: rhs < lhs.

```
template <class Rep1, class Period1, class Rep2, class Period2>
constexpr bool operator>=(const duration<Rep1, Period1>& lhs,
 const duration<Rep2, Period2>& rhs);
```

+   7 Returns: !(lhs < rhs).

# 20.17.5.7 duration_cast [time.duration.cast]

```
template <class ToDuration, class Rep, class Period>
constexpr ToDuration duration_cast(const duration<Rep, Period>& d);
```

+   1 Remarks: This function shall not participate in overload resolution unless ToDuration is a specialization of duration.

+   2 Returns: Let CF be ratio_divide<Period, typename ToDuration::period>, and CR be common_type_t<typename ToDuration::rep, Rep, intmax_t>::type.

+   (2.1) — If CF::num == 1 and CF::den == 1, returns ToDuration(static_cast<typename ToDuration::rep>(d.count()))

+   (2.2) — otherwise, if CF::num == 1 and CF::den == 1, returns ToDuration(static_cast<typename ToDuration::rep>( static_cast<CR>(d.count()) * static_cast<CR>(CF::num)))

+   (2.3) — otherwise, if CF::num == 1 and CF::den != 1, returns ToDuration(static_cast<typename ToDuration::rep>( static_cast<CR>(d.count()) / static_cast<CR>(CF::den)))