Remarks: If Period is not a specialization of ratio, the program is ill-formed.
Remarks: If Period::num is not positive, the program is ill-formed.
Requires: Members of duration shall not throw exceptions other than those thrown by the indicated operations on their representations.

```
[Example:
duration<long, ratio<60> > d0; // holds a count of minutes using a long
duration<long long, milli> d1; // holds a count of milliseconds using a long long
duration<double, ratio<1, 30> > d2; // holds a count with a tick period of 1/30
// (30 Hz) using a double
— end example ]
```

# 20.11.5.1 duration constructors

```
template <class Rep2>
constexpr explicit duration(const Rep2& r);
```

Remarks: This constructor shall not participate in overload resolution unless Rep2 is implicitly convertible to rep and

+   — treat_as_floating_point<rep2>::value is true or
+   — treat_as_floating_point<rep2>::value is false.

```
[Example:
duration<int, milli> d(3); // OK
duration<int, milli> d(3.5); // error
— end example ]
```

Effects: Constructs an object of type duration.

Postcondition: count() == static_cast<rep>(r).

```
template <class Rep2, class Period2>
constexpr duration(const duration<Rep2, Period2>& d);
```

Remarks: This constructor shall not participate in overload resolution unless treat_as_floating_point<rep>::value is true or both ratio_divide<Period2, period>::den is 1 and treat_as_floating_point<Rep2>::value is false. [ Note: This requirement prevents implicit truncation error when converting between integral-based duration types. Such a construction could easily lead to confusion about the value of the duration. — end note ] [ Example:

```
duration<int, milli> ms = 3;
duration<int, micro> us = ms; // OK
duration<int, milli> ms2 = us; // error
— end example ]
```

Effects: Constructs an object of type duration, constructing rep_ from duration_cast<duration>(d).count().