```
long hrclock_nsec ()
{
    timespec ts;
    clock_gettime (CLOCK_REALTIME, &ts);
    long aux = ts.tv_sec * 1000000000 + ts.tv_nsec;
    return aux;
}
//****************************************************
int main ()
{
    time_nsec = hrclock_nsec ();
    time_nsec = hrclock_nsec ();
    sleep (1);
    cout << hrclock_nsec () << endl;
    cout << hrclock_nsec () << endl;
    return 0;
};
```

# C.3 Timing in C++11

C++ has been evolving in leaps and bounds during the last decade, with the introduction of new language features and standard library functionalities. C++20 introduced yet more features in the form of extensions to the chrono library, which are mainly focused on calendar and time-zone functionalities. In this section we discuss the chrono library that became part of the C++11 standard.

The <chrono> header file provides a high_resolution_clock class that we can use for timing purposes by calling its now() static method. The latter returns an std::chrono::time_point instance, which represents the current value of the clock.

The difference between two time_point objects is a duration object that can be converted to different time units by utilizing the duration_cast template function:

```
#include <chrono>
using namespace std::chrono;
...
auto t1 = high_resolution_clock::now();
// do something
auto t2 = high_resolution_clock::now();
auto dur = t2-t1;
cout << duration_cast<milliseconds>(dur).count() << endl;
```

The duration class overloads all the basic arithmetic and relational operators, allowing for easy manipulation of time spans. The milliseconds symbolic constant