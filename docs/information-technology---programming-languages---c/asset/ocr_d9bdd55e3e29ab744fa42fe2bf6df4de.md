```
template <class Rep1, class Period, class Rep2>
constexpr duration<typename common_type<Rep1, Rep2>::type, Period>
operator/(const duration& Rep1, Period2& d, const Rep2& s);
```

8 Remarks: This operator shall not participate in overload resolution unless Rep2 is implicitly convertible to CR(Rep1, Rep2) and Rep2 is not an instantiation of duration.

9 Returns: CD(CD(d).count() / s).

```
template <class Rep1, class Period1, class Rep2, class Period2>
constexpr typename common_type<Rep1, Rep2>::type
operator/(const duration<Rep1, Period1>& lhs, const duration<Rep2, Period2>& rhs);
```

10 Returns: CD(lhs).count() / CD(rhs).count().

```
template <class Rep1, class Period, class Rep2>
constexpr typename common_type<Rep1, Rep2>::type
operator%(const duration<Rep1, Period>& d, const Rep2& s);
```

11 Remarks: This operator shall not participate in overload resolution unless Rep2 is implicitly convertible to CR(Rep1, Rep2) and Rep2 is not an instantiation of duration.

12 Returns: CD(CD(d).count() % s).

```
template <class Rep1, class Period1, class Rep2, class Period2>
constexpr typename common_type<Period1, Period2>::type
operator%(const duration<Rep1, Period1>& lhs, const duration<Rep2, Period2>& rhs);
```

13 Returns: CD(CD(lhs).count() % CD(rhs).count()).

# 20.11.5.6 duration comparisons

1 In the function descriptions that follow, CT represents common_type<A, B>::type, where A and B are the types of the two arguments to the function.

```
template <class Rep1, class Period1, class Rep2, class Period2>
constexpr bool operator==(const duration<Rep1, Period1>& lhs, const duration<Rep2, Period2>& rhs);
```

2 Returns: CT(lhs).count() == CT(rhs).count().

```
template <class Rep1, class Period1, class Rep2, class Period2>
constexpr bool operator!=(const duration<Rep1, Period1>& lhs, const duration<Rep2, Period2>& rhs);
```

3 Returns: !(lhs == rhs).

```
template <class Rep1, class Period1, class Rep2, class Period2>
constexpr bool operator<(const duration<Rep1, Period1>& lhs, const duration<Rep2, Period2>& rhs);
```

4 Returns: CT(lhs).count() < CT(rhs).count().

```
template <class Rep1, class Period1, class Rep2, class Period2>
constexpr bool operator<=(const duration<Rep1, Period1>& lhs, const duration<Rep2, Period2>& rhs);
```

5 Returns: !(rhs < lhs).

```
template <class Rep1, class Period1, class Rep2, class Period2>
constexpr bool operator>(const duration<Rep1, Period1>& lhs, const duration<Rep2, Period2>& rhs);
```

6 Returns: rhs < lhs.

§ 20.11.5.6