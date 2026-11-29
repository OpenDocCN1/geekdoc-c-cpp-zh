```
{
auto t1 = system_clock::now();
f(x); // do something
auto t2 = system_clock::now();
cout << "f(x) took " << duration_cast<milliseconds>(t2-t1).count() <<
" ms";
}
```

# 1016 Utilities

# Chapter

35

A system provides three named clocks:

# Clock Types (§iso.20.11.7)

# system_clock

The system’s real-time clock; the system’s clock may be reset
(jump forward or backward) to match external clocks

# steady_clock

A clock where time moves steadily forward;
that is, time does not go backward
and the time between clock ticks is constant

# high_resolution_clock

A clock with the shortest time increment on a system