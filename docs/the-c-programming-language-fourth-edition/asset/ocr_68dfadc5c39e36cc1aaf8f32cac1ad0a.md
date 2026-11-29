powerful library facilities, including other components of the standard library.

# 5.4.1 Time

The standard library provides facilities for dealing with time. For example, here is the basic way of timing something:

```
using namespace std::chrono;
```

```
// see §35.2
```

```
auto t0 = high_resolution_clock::now();
```

```
do_work();
```

```
auto t1 = high_resolution_clock::now();
```

```
cout << duration_cast<milliseconds>(t1-t0).count() << "msec\n";
```

The clock returns a time_point (a point in time). Subtracting two time_points giv es a duration (a period of time). Various clocks give their results in various units of time (the clock I used measures nanoseconds), so it is usually a good idea to convert a duration into a known unit. That's what duration_cast does.

# A Tour of C++: Concurrency and Utilities

# Chapter 5

The standard-library facilities for dealing with time are found in the subnamespace std::chrono in

<chrono> (§35.2).

Don't make statements about “efficiency” of code without first doing time measurements.