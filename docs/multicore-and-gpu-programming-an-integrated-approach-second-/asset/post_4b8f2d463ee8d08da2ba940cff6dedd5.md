
## Time measurement

### C.1 Introduction

High-resolution time measurement is a critical capability for calculating performance and keeping track of events in your system. This can serve both profiling and debugging purposes. After all, the bottom-line is how much time one can gain by introducing threads, GPU computation, and the like in an application.

Time measurement can be identified as absolute or relative. The concept of absolute or universal time is dated back to Isaac Newton, and many will argue that in the post-general relativity era there is no such thing as absolute time! In our context, absolute time has no place either, as we are concerned with time spans.

A common pattern is that is used in all the sections that follow is that of subtracting time stamps. The time functions that are provided by the various libraries typically measure time from a fixed point in time, e.g., the beginning of program execution, the bootup time of the system, or the distance to a fixed point in time (usually 00:00 Jan 1, 1970).

It should be noted that system clocks can be modified by time adjustments performed by the operating system. Many systems run daemons that periodically synchronize the system time with Internet time servers via the NTP protocol. Real-time clock adjustments are typically done once on a daily basis, but they can produce wild time differences, e.g., measured durations can be very big, or even negative! In such an event, the results should be discarded as bogus and the experiment repeated.

### C.2 POSIX high-resolution timing

Portable Operating System Interface for Unix (POSIX) is an IEEE standard that defines a set of APIs. POSIX was designed to provide cross-platform compatibility at the source-code level. Program written to use POSIX functions can be recompiled and executed in any system offering POSIX compatibility.

POSIX defines a set of function for high-resolution timing:

```
int clock_getres(clockid_t clk_id, struct timespec *res); // return
the clock resolution of the specified clock
int clock_gettime(clockid_t clk_id, struct timespec *tp); // return
the time according to the specified clock
```

The functions are defined in the header file time.h, and the -lrt switch has to be used during the linking process of a program.

Both functions return 0 for success and -1 for failure, and they operate on a pair of parameters of type:

- clockid_t: an integer identifying the clock to be queried. A number of clocks can be supported, either system-wide or process-specific, or even thread-specific. The most important ones, represented by symbolic constants, are:
  - CLOCK_REALTIME: system-wide real-time clock.
  - CLOCK_MONOTONIC: represents time since an unspecified starting point.
  - CLOCK_PROCESS_CPUTIME_ID: process-specific timer.
- struct timespec: contains two integer fields representing seconds and nanoseconds, respectively:

```
struct timespec {
    time_t  tv_sec;         /* seconds  */
    long    tv_nsec;        /* nanoseconds */
};
```

Given an instance of ts of struct timespec, the time is ts.tv_sec + ts.tv_nsec/1000000000.0

Equipped with the above functions, we can write a set of functions for conveniently measuring the time from a specified moment in the execution of a program. The time can be expressed in nanoseconds as an integer or in seconds as a floating point quantity, as shown in Listing C.1.

Listing C.1: An example of how the POSIX high-resolution timing functions can be utilized to measure execution times. The hrclock_sec (hrclock_nsec) function returns the time since the time0_nsec variable was initialized in seconds (nanoseconds).

```
// File: clock_example.cpp
...
#include <time.h>
long time0_nsec = 0;
double time0_sec = 0;
...
//********** hrclock_sec () **********
{
    timespec ts;
    clock_gettime (CLOCK_REALTIME, &ts);
    double aux = ts.tv_sec + ts.tv_nsec / 1000000000.0;
    return aux - time0_sec;
}
...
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

### C.3 Timing in C++11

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

The duration class overloads all the basic arithmetic and relational operators, allowing for easy manipulation of time spans. The milliseconds symbolic constant in the above statement is part of the set provided by the chrono library for controlling the casting outcome. The set includes:

- std::chrono::nanoseconds
- std::chrono::microseconds
- std::chrono::milliseconds
- std::chrono::seconds
- std::chrono::minutes
- std::chrono::hours

The count() method returns the duration in the specified time units.

### C.4 Timing in Qt

Qt provides a convenient class for timing events: QTime. The most useful methods supported are:

```
void QTime::start(); // Set the time in the QTime object to the current time.
int QTime::elapsed(); // Returns the number of milliseconds passed since the previous call to start() or restart().
int QTime::restart(); // Set the time in the QTime object to the current time, and returns the elapsed time in milliseconds since the previous call to start() or restart().
```

Using QTime for timing purposes is straightforward as the following example shows:

```
...
QTime t;
t.start();
do_something();
printf("Time elapsed %i (ms)\n", t.elapsed());
```

### C.5 Timing in OpenMP

OpenMP provides a timing function in the form of

```
double omp_get_wtime( void );
```

that returns the time elapsed from “some time in the past.”

The resolution of the timer used is reported by:

```
double omp_get_wtick( void );
```

The duration of a portion of a program can be estimated by subtracting two readings of the omp_get_wtime() function, as in the example shown below:

```
```cpp
double timeStart, timeEnd;
timeStart = omp_get_wtime();
// do something
timeEnd = omp_get_wtime();
cout << "Total time spent : " << timeEnd - timeStart << endl;
```
```

### C.6 Timing in MPI

In terms of timing, MPI provides two functions: MPI_Wtime (wall time) and MPI_Wticks. The first reads the system clock, while the second returns the clock's resolution in seconds per tick. Their syntax is the following:

```
```cpp
double MPI_Wtime( void );
double MPI_Wtick( void );
```
```

MPI_Wtime returns the time since an unspecified time in the past. Therefore, a single returned value has no meaning, but by subtracting two readings of the function, we can measure a time span.

```
```cpp
double timeStart, timeEnd;
timeStart = MPI_Wtime();
// do something
timeEnd = MPI_Wtime();
cout << "Total time spent : " << timeEnd - timeStart << endl;
```
```

### C.7 Timing in CUDA

Timing in CUDA is inherently tied to the use of events and streams, as explained in Section 6.7.5.1. CUDA kernel launches are asynchronous, i.e., the host returns immediately without waiting for the GPU to complete its assignment. The host can measure the timing of events on the GPU by inserting cudaEvent_t objects in streams.

An example of how events can be used to instrument a CUDA program is provided in Listing C.2.

Listing C.2: An example of how a CUDA program can be instrumented with the use of events.

```
```cpp
1 cudaStream_t str;
2 cudaEvent_t startT, endT;
3
4 float duration;
5

```
```
