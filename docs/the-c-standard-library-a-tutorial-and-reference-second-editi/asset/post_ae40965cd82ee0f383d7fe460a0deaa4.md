
| Operation | Effect |
|---|---|
| d1 + d2 | Process sum of durations d1 and d2 |
| d1 - d2 | Process difference of durations d1 and d2 |
| d * val | Return result of val times duration d |
| val * d | Return result of val times duration d |
| d / val | Return the duration d divided by value val |
| d1 / d2 | Compute factor between durations d1 and d2 |
| d % val | Result of duration d modulo value val |
| d1 % d2 | Return duration d1 modulo the value of d2 |
| d1 == d2 | Return whether duration d1 is equal to duration d2 |
| d1 != d2 | Return whether duration d1 differs from duration d2 |
| d1 < d2 | Return whether duration d1 is shorter than duration d2 |
| d1 <= d2 | Return whether duration d1 is not longer than duration d2 |
| d1 > d2 | Return whether duration d1 is longer than duration d2 |
| d1 >= d2 | Return whether duration d1 is not shorter than duration d2 |
| +++ | Increment duration d by 1 tick |
| d++ | Increment duration d by 1 tick |
| --- | Decrement duration d by 1 tick |
| d-- | Decrement duration d by 1 tick |
| d += d1 | Extend the duration d by the duration d1 |
| d -= d1 | Shorten the duration d by the duration d1 |
| d *= val | Multiply the duration d by val |
| d /= val | Divide the duration d by val |
| d %= val | Process duration d modulo val |
| d %= d2 | Process duration d modulo the value of d2 |

Table 5.21. Arithmetic Operations of durations

You can also convert durations into durations of different units, as long as there is an implicit type conversion. Thus, you can convert hours into seconds but not the other way around. For example:

```cpp
std::chrono::seconds twentySeconds(20); // 20 seconds
std::chrono::hours aDay(24); // 24 hours
std::chrono::milliseconds ms;
ms += twentySeconds + aDay; // 86,400,000 milliseconds
--ms; // 86,399,999 milliseconds
ms = 2; // 172,839,998 milliseconds
std::cout << ms.count() << " ms" << std::endl;
std::cout << std::chrono::nanoseconds(ms).count() << " ns" << std::endl;
```

These conversions result in the following output:

```
172839998 ms
172839998000000 ns
```

## Other Duration Operations

In the preceding example, we use the member count() to yield the current number of ticks, which is one of the other operations provided for durations. Table 5.22 lists all operations, members, and types available for durations besides the arithmetic operations of Table 5.21. Note that the default constructor default-initializes (see Section 3.2.1, page 37) its value, which means that for fundamental representation types, the initial value is undefined.

| Operation | Effect |
| :--- | :--- |
| `duration d` | Default constructor; creates duration (default-initialized) |
| `duration d(d2)` | Copy constructor; copies duration (d2 might have a different unit type) |
| `duration d(val)` | Creates duration of val ticks of its unit type |
| `d = d2` | Assigns duration d2 to d (implicit conversion possible) |
| `d.count()` | Returns ticks of the duration d |
| `duration_cast<D>(d)` | Returns duration d explicitly converted into type D |
| `duration::zero()` | Yields duration of zero length |
| `duration::max()` | Yields maximum possible duration of this type |
| `duration::min()` | Yields minimum possible duration of this type |
| `duration::rep` | Yields the type of the ticks |
| `duration::period` | Yields the type of the unit type |

Table 5.22. Other Operations and Types of durations

You can use these members to define a convenience function for the output operator << for durations:28

```cpp
template <typename V, typename R>
ostream& operator << (ostream& s, const chrono::duration<V,R>& d)
{
  s << "[" << d.count() << " of " << R::num << "/"
    << R::den << "]";
  return s;
}
```

Here, after printing the number of ticks with count(), we print the numerator and denominator of the unit type used, which is a ratio processed at compile time (see Section 5.6, page 140). For example,

```cpp
std::chrono::milliseconds d(42);
std::cout << d << std::endl;
```

will then print:
[42 of 1/1000]

28 Note that this output operator does not work where ADL (argument-dependent lookup) does not work (see Section 15.11.1, page 812, for details).

As we have seen, implicit conversions to a more precise unit type are always possible. However, conversions to a coarser unit type are not, because you might lose information. For example, when converting an integral value of 42,010 milliseconds to seconds, the resulting integral value, 42, means that the precision of having a duration of 10 milliseconds over 42 seconds gets lost. But you can still explicitly force such a conversion with a duration_cast.

```cpp
std::chrono::seconds sec(55);
std::chrono::minutes m1 = sec; // ERROR
std::chrono::minutes m2 =
    std::chrono::duration_cast<std::chrono::minutes>(sec); // OK
```

As another example, converting a duration with a floating-point tick also requires an explicit cast to convert it into an integral duration type:

```cpp
std::chrono::duration<double, ratio<60>> halfMin(0.5);
std::chrono::seconds s1 = halfMin; // ERROR
std::chrono::seconds s2 =
    std::chrono::duration_cast<std::chrono::seconds>(halfMin); // OK
```

A typical example is code that segments a duration into different units. For example, the following code segments a duration of milliseconds into the corresponding hours, minutes, seconds, and milliseconds (to output the first line starting with raw: we use the output operator just defined):

```cpp
using namespace std;
using namespace std::chrono;
milliseconds ms(7255042);

// split into hours, minutes, seconds, and milliseconds

hours hh = duration_cast<hours>(ms);
minutes mm = duration_cast<minutes>(ms % chrono::hours(1));
seconds ss = duration_cast<seconds>(ms % chrono::minutes(1));
milliseconds msec =
    duration_cast<milliseconds>(ms % chrono::seconds(1));

// and print durations and values:

cout << "raw: " << hh << ":" << mm << ":" << endl;
cout << "   " << ss << ":" << msec << endl;
cout << "   " << setw(2) << hh.count() << ":" <<
    setw(2) << mm.count() << ":" <<
    setw(2) << ss.count() << ":" <<
    setw(3) << msec.count() << endl;
```

Here, the cast

```cpp
std::chrono::duration_cast<std::chrono::hours>(ms)
```

converts the milliseconds into hours, where the values are truncated, not rounded. Thanks to the modulo operator %, for which you can even pass a duration as second argument, you can easily process the remaining milliseconds with ms % std::chrono::hours(1), which is then converted into minutes. Thus, the output of this code will be as follows:

```
raw: [2 of 3600/1]::[0 of 60/1]::[55 of 1/1]::[42 of 1/1000]

02:00:55:042
```

Finally, class duration provides three static functions: zero(), which yields a duration of 0 seconds, as well as min() and max(), which yield the minimum and maximum value a duration can have.

## 5.7.3 Clocks and Timepoints

The relationships between timepoints and clocks are a bit tricky:

- A **clock** defines an epoch and a tick period. For example, a clock might tick in milliseconds since the UNIX epoch (January 1, 1970) or tick in nanoseconds since the start of the program. In addition, a clock provides a type for any timepoint specified according to this clock. The interface of a clock provides a function now() to yield an object for the current point in time.

- A **timepoint** represents a specific point in time by associating a positive or negative duration to a given clock. Thus, if the duration is “10 days” and the associated clock has the epoch of January 1, 1970, the timepoint represents January 11, 1970. The interface of a timepoint provides the ability to yield the epoch, minimum and maximum timepoints according to the clock, and timepoint arithmetic.

### Clocks

Table 5.23 lists the type definitions and static members required for each clock.

| Operation | Effect |
| :--- | :--- |
| clock::duration | Yields the duration type of the clock |
| clock::rep | Yields the type of the ticks (equivalent to clock::duration::rep) |
| clock::period | Yields the type of the unit type (equivalent to clock::duration::period) |
| clock::time_point | Yields the timepoint type of the clock |
| clock::is_steady | Yields true if the clock is steady |
| clock::now() | Yields a timepoint for the current point in time |

Table 5.23. Operations and Types of Clocks

The C++ standard library provides three clocks, which provide this interface:

- The system_clock represents timepoints associated with the usual real-time clock of the current system. This clock also provides convenience functions to_time_t() and from_time_t()
