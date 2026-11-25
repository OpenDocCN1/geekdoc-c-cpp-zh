```
auto t2 = system_clock::now();
// end time

cout << "do_something() << " < n << " times took "
<< duration_cast<milliseconds>(t2-t1).count() << " milliseconds\n";
}
```

The system_clock is one of the standard timers, and system_clock::now() returns the point of time (a time point) at which it is called. Subtract two time points (here, t2-t1) and you get a length of time (a duration). We can use auto to save us from the details of the duration and time point types, which are surprisingly complicated if your view of time is simply what you see on a wristwatch. In fact, the standard library's timing facilities were originally designed for advanced physics applications and are far more flexible and general than most users need.

To get a duration in terms of a particular unit of time, such as seconds, milliseconds, or nanoseconds, we convert ("cast") it to that unit using the conversion function duration_cast. You need something like duration_cast because different systems and different clocks measure time in different units. Don't forget the .count(). That is what extracts the number of units ("clock ticks") from the duration that contains both the clock ticks and their unit.

The system_clock is meant to measure intervals from a fraction of a second to a few seconds. Don't try to use it to measure hours.

Again, don't believe any time measurement that you cannot repeat with roughly the same result three times. What does "roughly the same" mean? "Within 10%" is a reasonable answer. Remember that modern computers are fast: 1,000,000,000 instructions per second is ordinary. This implies that you won't be able to measure anything unless you can repeat it tens of thousands of times or it does something really slow, such as writing to disk or accessing the web. In the latter case, you just have to get it to repeat a few hundred times, but you have to worry that so much is going on that you might not understand the results.

# 26.7 References

Stone, Debbie, Caroline Jarrett, Mark Woodroffe, and Shailey Minocha. User Interface Design and Evaluation. Morgan Kaufmann, 2005. ISBN 0120884364.

Whittaker, James A. How to Break Software: A Practical Guide to Testing. Addison-Wesley, 2003. ISBN 0321194330.