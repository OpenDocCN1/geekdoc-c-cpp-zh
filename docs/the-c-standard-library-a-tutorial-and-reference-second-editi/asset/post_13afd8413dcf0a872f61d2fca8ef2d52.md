
typedef ratio<25,15> AlsoFiveThirds;
cout << AlsoFiveThirds::num << "/" << AlsoFiveThirds::den << endl;

ratio<44,2> one;
cout << one.num << "/" << one.den << endl;

ratio<0> zero;
cout << zero.num << "/" << zero.den << endl;

typedef ratio<7,-3> Neg;
cout << Neg::num << "/" << Neg::den << endl;
}

The program has the following output:

```
5/3
5/3
1/1
0/1
-7/3
```

Table 5.19 lists the compile-time operations defined for ratio types. The four basic arithmetic compile-time operations +, -, *, and / are defined as ratio_add, ratio_subtract, ratio_multiply, and ratio_divide. The resulting type is a ratio<>, so the static member type yields the corresponding type. For example, the following expression yields std::ratio<13,21> (computed as 5/21 + 2/7):

```
std::ratio_add<std::ratio<2,7>, std::ratio<2,6>>::type
```

| Operation | Meaning | Result |
|---|---|---|
| ratio_add | Reduced sum of ratios | ratio<> |
| ratio_subtract | Reduced difference of ratios | ratio<> |
| ratio_multiply | Reduced product of ratios | ratio<> |
| ratio_divide | Reduced quotient of ratios | ratio<> |
| ratio_equal | Checks for == | true_type or false_type |
| ratio_not_equal | Checks for != | true_type or false_type |
| ratio_less | Checks for < | true_type or false_type |
| ratio_less_equal | Checks for <= | true_type or false_type |
| ratio_greater | Checks for > | true_type or false_type |
| ratio_greater_equal | Checks for >= | true_type or false_type |

Table 5.19. Operations of ratio<> Types

In addition, you can compare two ratio types with ratio_equal, ratio_not_equal, ratio_less, ratio_less_equal, ratio_greater, or ratio_greater_equal. As with type traits, the resulting type is derived from true_type or false_type (see Section 4.2, page 125), so its member value yields true or false:

```
ratio_equal<ratio<5,3>, ratio<25,15>>::value // yields true
```

As written, class ratio catches all errors, such as divide by zero and overflow, at compile time. For example,

```
ratio_multiply<ratio<1,numeric_limits< long >::max()> , ratio<1,2>>::type
```

won't compile, because 1/max times 1/2 results in an overflow, with the resulting value of the denominator exceeding the limit of its type.

Similarly, the following expression won't compile, because this is a division by zero:

```
ratio_divide<fiveThirds,zero>::type
```

Note, however, that the following expression will compile because the invalid value is detected when member type, num, or den are evaluated:

```
ratio_divide<fiveThirds,zero>
```

| Name | Unit |
| :--- | :--- |
| yocto | 1,000,000,000,000,000,000,000,000,000 (optional) |
| zepto | 1,000,000,000,000,000,000,000,000 (optional) |
| atto | 1,000,000,000,000,000,000,000,000 |
| femto | 1,000,000,000,000,000,000,000 |
| pico | 1,000,000,000,000,000 |
| nano | 1,000,000,000,000 |
| micro | 1,000,000,000,000 |
| milli | 1,000,000 |
| centi | 100 |
| deci | 10 |
| deca | 10 |
| hecto | 100 |
| kilo | 1,000 |
| mega | 1,000,000 |
| giga | 1,000,000,000 |
| tera | 1,000,000,000,000 |
| peta | 1,000,000,000,000,000 |
| exa | 1,000,000,000,000,000,000 |
| zetta | 1,000,000,000,000,000,000,000 (optional) |
| yotta | 1,000,000,000,000,000,000,000,000 (optional) |

Table 5.20. Predefined ratio Units

Predefined ratios make it more convenient to specify large or very small numbers (see Table 5.20). They allow you to specify large numbers without the inconvenience and error-prone listing of zeros.

For example,

    std::nano

is equivalent to

    std::ratio<1,10000000000LL>

which makes it more convenient to specify, for example, nanoseconds (see Section 5.7.2, page 145). The units marked as “optional” are defined only if they are representable by intmax_t.

## 5.7 Clocks and Timers

One of the most obvious libraries a programming language should have is one to deal with date and time. However, experience shows that such a library is harder to design than it sounds. The problem is the amount of flexibility and precision the library should provide. In fact, in the past, the interfaces to system time provided by C and POSIX switched from seconds to milliseconds, then to microseconds, and finally to nanoseconds. The problem was that for each switch, a new interface was provided. For this reason, a precision-neutral library was proposed for C++11. This library is usually called the chrono library, because its features are defined in `<chrono>`.

In addition, the C++ standard library provides the basic C and POSIX interfaces to deal with calendar time. Finally, you can use the thread library, provided since C++11, to wait for a thread or the program (the main thread) for a period of time.

## 5.7.1 Overview of the Chrono Library

The chrono library was designed to be able to deal with the fact that timers and clocks might be different on different systems and improve over time in precision. To avoid having to introduce a new time type every 10 years or so—as happened with the POSIX time libraries, for example—the goal was to provide a precision-neutral concept by separating duration and point of time ("timepoint") from specific clocks. As a result, the core of the chrono library consists of the following types or concepts, which serve as abstract mechanisms to specify and deal with points in time and durations of time:

- A duration of time is defined as a specific number of ticks over a time unit. One example is a duration such as “3 minutes” (3 ticks of a “minute”). Other examples are “45 milliseconds” or “86,400 seconds,” which represents the duration of 1 day. This concept also allows specifying something like “1.5 times a third of a second,” where 1.5 is the number of ticks and “a third of a second” the time unit used.

- A timepoint is defined as combination of a duration and a beginning of time (the so-called epoch). A typical example is a timepoint that represents “New Year’s Midnight 2000,” which is described as “1,262,300,400 seconds since January 1, 1970” (this day is the epoch of the system clock of UNIX and POSIX systems).

- The concept of a timepoint, however, is parametrized by a **clock**, which is the object that defines the epoch of a timepoint. Thus, different clocks have different epochs. In general, operations dealing with multiple timepoints, such as processing the duration/difference between two timepoints, require using the same epoch/clock. A clock also provides a convenience function to yield the timepoint of *now*.

In other words, timepoint is defined as a duration before or after an epoch, which is defined by a clock (*see Figure 5.4*.

![](img/12dcf0d57e9ed461434b4913ccb9487f_159_0.png)

*Figure 5.4. Epoch, Durations, and Timepoints*

For more details about the motivation and design of these classes, *see* [N2661: *Chrono*].<sup>27</sup> Let's look into these types and concepts in detail.

Note that all identifiers of the chrono library are defined in namespace `std::chrono`.

## 5.7.2 Durations

A duration is a combination of a **value** representing the number of ticks and a *fraction* representing the unit in seconds. Class `ratio` is used to specify the fraction (*see Section 5.6, page 140*). For example:

```
std::chrono::duration<int>            twentySeconds(20);
std::chrono::duration<double,std::ratio<60>>  halfAMinute(0.5);
std::chrono::duration<long,std::ratio<1,1000>>  oneMillisecond(1);
```

Here, the first template argument defines the type of the ticks, and the optional second template argument defines the unit type in seconds. Thus, the first line uses seconds as unit type, the second line uses minutes (“$\frac{60}{1}$ seconds”), and the third line uses milliseconds (“$\frac{1}{1000}$ of a second”).

For more convenience, the C++ standard library provides the following type definitions:

> <sup>27</sup> I use some quotes of [N2661: *Chrono*] in this book with friendly permission by the authors.

```
namespace std {
    namespace chrono {
        typedef duration<signed int-type >= 64 bits,nano>   nanoseconds;
        typedef duration<signed int-type >= 55 bits,micro>  microseconds;
        typedef duration<signed int-type >= 45 bits,milli>  milliseconds;
        typedef duration<signed int-type >= 35 bits>        seconds;
        typedef duration<signed int-type >= 29 bits,ratio<60>> minutes;
        typedef duration<signed int-type >= 23 bits,ratio<3600>> hours;
    }
}
```

With them, you can easily specify typical time periods:

```
std::chrono::seconds   twentySeconds(20);
std::chrono::hours     aDay(24);
std::chrono::milliseconds oneMillisecond(1);
```

## Arithmetic Duration Operations

You can compute durations in the expected way (see Table 5.21):

- You can process the sum, difference, product, or quotient of two durations.
- You can add or subtract ticks or other durations.
- You can compare two durations.

The important point here is that the unit type of two durations involved in such an operation might be different. Due to a provided overloading of `common_type<` (see Section 5.4.1, page 124) for durations, the resulting duration will have a unit that is the greatest common divisor of the units of both operands.

For example, after

```
chrono::seconds   d1(42);    // 42 seconds
chrono::milliseconds d2(10); // 10 milliseconds
```

the expression

```
d1 - d2
```

yields a duration of 41,990 ticks of unit type milliseconds (1/1000 seconds).

Or, more generally, after

```
chrono::duration<int,ratio<1,3>> d1(1); // 1 tick of 1/3 second
chrono::duration<int,ratio<1,5>> d2(1); // 1 tick of 1/5 second
```

the expression

```
d1 + d2
```

yields 8 ticks of 1/15 second and

```
d1 < d2
```

yields false. In both cases, d1 gets expanded to 5 ticks of 1/15 second, and d2 gets expanded to 3 ticks of 1/15 second. So the sum of 3 and 5 is 8, and 5 is not less than 3.
