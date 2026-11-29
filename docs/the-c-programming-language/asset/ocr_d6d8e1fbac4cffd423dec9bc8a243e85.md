# # 35

# # Utilities

> > *The time you enjoy wasting is not wasted time.*
> > *– Bertrand Russell*

+   - Introduction
+   - Time
+     - `duration`; `time_point`; Clocks; Time Traits
+   - Compile-Time Rational Arithmetic
+   - Type Functions
+     - Type Traits; Type Generators
+   - Minor Utilities
+     - `move()` and `forward()`; `swap()`; Relational Operators; Comparing and Hashing `type_info`
+   - Advice

# ## 35.1 Introduction

The standard library provides many “utility components” that are so widely useful that they are not easily classified as part of some major standard-library component.

# ## 35.2 Time

In `<chrono>`, the standard library provides facilities for dealing with time durations and time points. All `chrono` facilities are in the `std::chrono` (sub)namespace, so we have to either explicitly qualify with `chrono::` or add a `using-directive`:

```
```cpp
using namespace std::chrono;
```
```

We often want to time things or to do things that depend on timing. For example, the standard-library mutexes and locks provide the option for a `thread` to wait for a period of time (a `duration`) or to wait until a given point in time (a `time_point`).