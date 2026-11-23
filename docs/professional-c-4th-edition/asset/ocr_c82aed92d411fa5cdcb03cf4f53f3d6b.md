+   - time_point() : This constructs a time_point initialized with duration::zero(). The resulting time_point represents the epoch of the associated clock.
+   - time_point(const duration& d): This constructs a time_point initialized with the given duration. The resulting time_point represents epoch + d.
+   - template<class Duration2> time_point(const time_point<clock, Duration2>& t): This constructs a time_point initialized with t.time_since_epoch().

Each time_point is associated with a clock. To create a time_point, you specify the clock as the template parameter:

```
time_point<steady_clock> tp1;
```

Each clock also knows its time_point type, so you can also write it as follows:

```
steady_clock::time_point tp1;
```

The following example demonstrates the time_point class:

```
// Create a time_point representing the epoch
// of the associated steady clock
time_point<steady_clock> tp1;

// Add 10 minutes to the time_point
tp1 += 10min;

// Store the duration between epoch and time_point
auto d1 = tp1.time_since_epoch();

// Convert the duration to seconds and output to the console
duration<double> d2(d1);
cout << d2.count() << " seconds" << endl;
```

The output should be as follows:

```
600 seconds
```

Converting time_points can be done implicitly or explicitly, similar to duration conversions. Here is an example of an implicit conversion. The output is 42000 ms.

```
time_point<steady_clock> seconds = tpSeconds(42s);
// Convert seconds to milliseconds implicitly.
time_point<steady_clock> milliseconds = tpMilliseconds(tpSeconds);
cout << tpMilliseconds.time_since_epoch().count() << " ms" << endl;
```

If the implicit conversion can result in a loss of data, then you need an explicit conversion using time_point_cast(), just as duration_cast() is needed for explicit duration casts. The following example outputs 42000 ms, even though you start from 42,424ms.

```
time_point<steady_clock> milliseconds = tpMilliseconds(42'424ms);
// Convert milliseconds to seconds explicitly.
time_point<steady_clock> seconds = tpSeconds(
    time_point_cast<seconds>(tpMilliseconds));
```

```
// Convert seconds back to milliseconds and output the result.
milliseconds ms(tpSeconds::time_since_epoch()));
cout << ms.count() << " ms" << endl;
```