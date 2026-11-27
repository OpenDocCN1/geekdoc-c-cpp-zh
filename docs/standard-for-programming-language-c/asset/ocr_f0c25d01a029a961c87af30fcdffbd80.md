— end example]
// (30 Hz) using a double

# 20.17.5.1 duration constructors [time.duration.cons]

```
```cpp
template <class Rep2>
constexpr explicit duration(const Rep2& r);
```
```

1 Remarks: This constructor shall not participate in overload resolution unless Rep2 is implicitly convertible to rep and
(1.1) — treat_as_floating_point_v<Rep2> is true or
(1.2) — treat_as_floating_point_v<Rep2> is false.

```
```cpp
[ Example:
duration<int, milli> d(3); // OK
duration<int, milli> d(3.5); // error
— end example]
```
```

2 Effects: Constructs an object of type duration.

3 Postconditions: count() == static_cast<rep>(r).

```
```cpp
template <class Rep2, class Period2>
constexpr explicit duration(const duration<Rep2, Period2>& d);
```
```

4 Remarks: This constructor shall not participate in overload resolution unless no overflow is induced in the conversion and treat_as_floating_point_v<rep> is true or both ratio_divide<Period2, period>::den is 1 and treat_as_floating_point_v<Rep2> is false. [ Note: This requirement prevents implicit truncation error when converting between integral-based duration types. Such a construction could easily lead to confusion about the value of the duration. —end note ] [ Example:
duration<int, milli> ms(3);
duration<int, micro> us = ms; // OK
duration<int, milli> ms2 = us; // error
— end example]

5 Effects: Constructs an object of type duration, constructing rep_ from duration_cast<duration>(d).count().

# 20.17.5.2 duration observer [time.duration.observer]

```
```cpp
constexpr rep count() const;
```
```

1 Returns: rep.

# 20.17.5.3 duration arithmetic [time.duration.arithmetic]

```
```cpp
constexpr duration operator+() const;
```
```

1 Returns: *this.

```
```cpp
constexpr duration operator-() const;
```
```

2 Returns: duration(-rep_).

```
```cpp
constexpr duration& operator++();
```
```

3 Effects: As if by ++rep_.

4 Returns: *this.