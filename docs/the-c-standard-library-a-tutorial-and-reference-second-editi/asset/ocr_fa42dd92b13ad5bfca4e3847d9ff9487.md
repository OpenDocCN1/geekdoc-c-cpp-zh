+   • The concept of a timepoint, however, is parametrized by a **clock**, which is the object that defines the epoch of a timepoint. Thus, different clocks have different epochs. In general, operations dealing with multiple timepoints, such as processing the duration/difference between two timepoints, require using the same epoch/clock. A clock also provides a convenience function to yield the timepoint of *now*.

In other words, timepoint is defined as a duration before or after an epoch, which is defined by a clock (*see Figure 5.4*.

![](bbox=[0.2, 0.29, 0.86, 0.57])

# *Figure 5.4. Epoch, Durations, and Timepoints*

For more details about the motivation and design of these classes, *see* [N2661: *Chrono*].<sup>27</sup> Let's look into these types and concepts in detail.

Note that all identifiers of the chrono library are defined in namespace `std::chrono`.

# **5.7.2 Durations**

A duration is a combination of a **value** representing the number of ticks and a *fraction* representing the unit in seconds. Class `ratio` is used to specify the fraction (*see Section 5.6, page 140*). For example:

```
std::chrono::duration<int>            twentySeconds(20);
std::chrono::duration<double,std::ratio<60>>  halfAMinute(0.5);
std::chrono::duration<long,std::ratio<1,1000>>  oneMillisecond(1);
```

Here, the first template argument defines the type of the ticks, and the optional second template argument defines the unit type in seconds. Thus, the first line uses seconds as unit type, the second line uses minutes (“$\frac{60}{1}$ seconds”), and the third line uses milliseconds (“$\frac{1}{1000}$ of a second”).

For more convenience, the C++ standard library provides the following type definitions:

> <sup>27</sup> I use some quotes of [N2661: *Chrono*] in this book with friendly permission by the authors.