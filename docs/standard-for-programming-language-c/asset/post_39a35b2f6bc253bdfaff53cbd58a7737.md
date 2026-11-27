
public:
    using rep = Rep;
    using period = Period;
private:
    rep rep_; // exposition only
public:
    // 20.17.5.1, constructors/copy/destroy
    constexpr duration() = default;
    template <class Rep2>
    constexpr explicit duration(const Rep2& r);
    template <class Rep2, class Period2>
    constexpr duration(const duration<Rep2, Period2>& d);
    ~duration() = default;
    duration(const duration&) = default;
    duration& operator=(const duration&) = default;
    // 20.17.5.2, observer
    constexpr rep count() const;
```

```
// 20.17.5.3, arithmetic
constexpr duration operator+() const;
constexpr duration operator-() const;
constexpr duration& operator++();
constexpr duration operator++(int);
constexpr duration& operator--();
constexpr duration operator--(int);

constexpr duration& operator+=(const duration& d);
constexpr duration& operator-=(const duration& d);

constexpr duration& operator*=(const rep& rhs);
constexpr duration& operator/=(const rep& rhs);
constexpr duration& operator%=(const rep& rhs);
constexpr duration& operator/=(const duration& rhs);
```

```
// 20.17.5.4, special values
static constexpr duration zero();
static constexpr duration min();
static constexpr duration max();
};
```

2 Rep shall be an arithmetic type or a class emulating an arithmetic type. If duration is instantiated with a duration type as the argument for the template parameter Rep, the program is ill-formed.

3 If Period is not a specialization of ratio, the program is ill-formed. If Period::num is not positive, the program is ill-formed.

4 Members of duration shall not throw exceptions other than those thrown by the indicated operations on their representations.

5 The defaulted copy constructor of duration shall be a constexpr function if and only if the required initialization of the member rep_ for copy and move, respectively, would satisfy the requirements for a constexpr function.

6 [Example:
duration<long, ratio<60>> d0; // holds a count of minutes using a long
duration<long long, milli> d1; // holds a count of milliseconds using a long long
duration<double, ratio<1, 30>> d2; // holds a count with a tick period of 1/30 of a second (30 Hz) using a double
— end example]

## 20.17.5.1 duration constructors [time.duration.cons]

```cpp
template <class Rep2>
constexpr explicit duration(const Rep2& r);
```

1 Remarks: This constructor shall not participate in overload resolution unless Rep2 is implicitly convertible to rep and
(1.1) — treat_as_floating_point_v<Rep2> is true or
(1.2) — treat_as_floating_point_v<Rep2> is false.

[ Example:
duration<int, milli> d(3); // OK
duration<int, milli> d(3.5); // error
— end example]

2 Effects: Constructs an object of type duration.

3 Postconditions: count() == static_cast<rep>(r).

```cpp
template <class Rep2, class Period2>
constexpr explicit duration(const duration<Rep2, Period2>& d);
```

4 Remarks: This constructor shall not participate in overload resolution unless no overflow is induced in the conversion and treat_as_floating_point_v<rep> is true or both ratio_divide<Period2, period>::den is 1 and treat_as_floating_point_v<Rep2> is false. [ Note: This requirement prevents implicit truncation error when converting between integral-based duration types. Such a construction could easily lead to confusion about the value of the duration. —end note ] [ Example:
duration<int, milli> ms(3);
duration<int, micro> us = ms; // OK
duration<int, milli> ms2 = us; // error
— end example]

5 Effects: Constructs an object of type duration, constructing rep_ from duration_cast<duration>(d).count().

## 20.17.5.2 duration observer [time.duration.observer]

```cpp
constexpr rep count() const;
```

1 Returns: rep.

## 20.17.5.3 duration arithmetic [time.duration.arithmetic]

```cpp
constexpr duration operator+() const;
```

1 Returns: *this.

```cpp
constexpr duration operator-() const;
```

2 Returns: duration(-rep_).

```cpp
constexpr duration& operator++();
```

3 Effects: As if by ++rep_.

4 Returns: *this.

```cpp
constexpr duration operator++(int);
```

Returns: duration(rep++).

```cpp
constexpr duration operator--();
```

Effects: As if by --rep_.
Returns: *this.

```cpp
constexpr duration operator--(int);
```

Returns: duration(rep--).

```cpp
constexpr duration operator+=(const duration& d);
```

Effects: As if by: rep_ += d.count();
Returns: *this.

```cpp
constexpr duration operator-=(const duration& d);
```

Effects: As if by: rep_ -= d.count();
Returns: *this.

```cpp
constexpr duration& operator*=(const rep& rhs);
```

Effects: As if by: rep_ *= rhs;
Returns: *this.

```cpp
constexpr duration& operator/=(const rep& rhs);
```

Effects: As if by: rep_ /= rhs;
Returns: *this.

```cpp
constexpr duration& operator%=(const rep& rhs);
```

Effects: As if by: rep_ %= rhs;
Returns: *this.

```cpp
constexpr duration& operator%=(const duration& rhs);
```

Effects: As if by: rep_ %= rhs.count();
Returns: *this.

## 20.17.5.4 duration special values

```cpp
static constexpr duration zero();
```

Returns: duration(duration_values<rep>::zero()).

```cpp
static constexpr duration min();
```

Returns: duration(duration_values<rep>::min()).

```cpp
static constexpr duration max();
```

Returns: duration(duration_values<rep>::max()).

## 20.17.5.5 duration non-member arithmetic

In the function descriptions that follow, CD represents the return type of the function. CR(A, B) represents common_type_t<A, B>.

```cpp
template <class Rep1, class Period1, class Rep2, class Period2>
constexpr common_type_t<duration<Rep1, Period1>, duration<Rep2, Period2>>
operator+(const duration<Rep1, Period1>& lhs, const duration<Rep2, Period2>& rhs);
```

Returns: CD(CD(lhs).count() + CD(rhs).count()).

```cpp
template <class Rep1, class Period1, class Rep2, class Period2>
constexpr common_type_t<duration<Rep1, Period1>, duration<Rep2, Period2>>
operator-(const duration<Rep1, Period1>& lhs, const duration<Rep2, Period2>& rhs);
```

Returns: CD(CD(lhs).count() - CD(rhs).count()).

```cpp
template <class Rep1, class Period, class Rep2>
constexpr duration<common_type_t<Rep1, Rep2>, Period>
operator*(const duration<Rep1, Period>& d, const Rep2& s);
```

Remarks: This operator shall not participate in overload resolution unless Rep2 is implicitly convertible to CR(Rep1, Rep2).
Returns: CD(CD(d).count() * s).

```cpp
template <class Rep1, class Rep2, class Period>
constexpr duration<common_type_t<Rep1, Rep2>, Period>
operator*(const Rep1& s, const duration<Rep2, Period>& d);
```

Remarks: This operator shall not participate in overload resolution unless Rep1 is implicitly convertible to CR(Rep1, Rep2).
Returns: d * s.

```cpp
template <class Rep1, class Period, class Rep2>
constexpr duration<common_type_t<Rep1, Rep2>, Period>
operator/(const duration<Rep1, Period>& d, const Rep2& s);
```

Remarks: This operator shall not participate in overload resolution unless Rep2 is implicitly convertible to CR(Rep1, Rep2) and Rep2 is not a specialization of duration.
Returns: CD(CD(d).count() / s).

```cpp
template <class Rep1, class Period1, class Rep2, class Period2>
constexpr common_type_t<duration<Rep1, Period1>, duration<Rep2, Period2>>
operator/(const duration<Rep1, Period1>& lhs, const duration<Rep2, Period2>& rhs);
```

Returns: CD(CD(lhs).count() / CD(rhs).count()).

```cpp
template <class Rep1, class Period, class Rep2>
constexpr duration<common_type_t<Rep1, Rep2>, Period>
operator%(const duration<Rep1, Period>& d, const Rep2& s);
```

Remarks: This operator shall not participate in overload resolution unless Rep2 is implicitly convertible to CR(Rep1, Rep2) and Rep2 is not a specialization of duration.
Returns: CD(CD(d).count() % s).

```cpp
template <class Rep1, class Period1, class Rep2, class Period2>
constexpr common_type_t<duration<Rep1, Period1>, duration<Rep2, Period2>>
operator%(const duration<Rep1, Period1>& lhs, const duration<Rep2, Period2>& rhs);
```

Returns: CD(CD(lhs).count() % CD(rhs).count()).

## 20.17.5.6 duration comparisons [time.duration.comparisons]

1 In the function descriptions that follow, CT represents common_type_t<A, B>, where A and B are the types of the two arguments to the function.

```cpp
template <class Rep1, class Period1, class Rep2, class Period2>
constexpr bool operator==(const duration<Rep1, Period1>& lhs,
 const duration<Rep2, Period2>& rhs);
```

2 Returns: CT(lhs).count() == CT(rhs).count().

```cpp
template <class Rep1, class Period1, class Rep2, class Period2>
constexpr bool operator!=(const duration<Rep1, Period1>& lhs,
 const duration<Rep2, Period2>& rhs);
```

3 Returns: !(lhs == rhs).

```cpp
template <class Rep1, class Period1, class Rep2, class Period2>
constexpr bool operator<(const duration<Rep1, Period1>& lhs,
 const duration<Rep2, Period2>& rhs);
```

4 Returns: CT(lhs).count() < CT(rhs).count().

```cpp
template <class Rep1, class Period1, class Rep2, class Period2>
constexpr bool operator<=(const duration<Rep1, Period1>& lhs,
 const duration<Rep2, Period2>& rhs);
```

5 Returns: !(rhs < lhs).

```cpp
template <class Rep1, class Period1, class Rep2, class Period2>
constexpr bool operator>(const duration<Rep1, Period1>& lhs,
 const duration<Rep2, Period2>& rhs);
```

6 Returns: rhs < lhs.

```cpp
template <class Rep1, class Period1, class Rep2, class Period2>
constexpr bool operator>=(const duration<Rep1, Period1>& lhs,
 const duration<Rep2, Period2>& rhs);
```

7 Returns: !(lhs < rhs).

## 20.17.5.7 duration_cast [time.duration.cast]

```cpp
template <class ToDuration, class Rep, class Period>
constexpr ToDuration duration_cast(const duration<Rep, Period>& d);
```

1 Remarks: This function shall not participate in overload resolution unless ToDuration is a specialization of duration.

2 Returns: Let CF be ratio_divide<Period, typename ToDuration::period>, and CR be common_type_t<typename ToDuration::rep, Rep, intmax_t>::type.

(2.1) — If CF::num == 1 and CF::den == 1, returns ToDuration(static_cast<typename ToDuration::rep>(d.count()))

(2.2) — otherwise, if CF::num == 1 and CF::den == 1, returns ToDuration(static_cast<typename ToDuration::rep>( static_cast<CR>(d.count()) * static_cast<CR>(CF::num)))

(2.3) — otherwise, if CF::num == 1 and CF::den != 1, returns ToDuration(static_cast<typename ToDuration::rep>( static_cast<CR>(d.count()) / static_cast<CR>(CF::den)))
