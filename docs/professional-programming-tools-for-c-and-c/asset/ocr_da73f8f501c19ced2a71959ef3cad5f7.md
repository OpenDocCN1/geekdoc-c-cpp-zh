bugs to be found and fixed immediately, and not allow an app to get into an unstable state.

+   - A custom assert() can be used to programmatically trigger debugger breakpoints to help you analyse the failing condition in a debugger. The method for doing this varies per debugger or platform.
+   - A custom assert() macro can also print or log more detailed information, such as a backtrace of function calls to help you diagnose and reproduce a reported crash very quickly.
+   - Many IDEs (Integrated Development Environment) will recognise the printed output of assert() and let you click on it to jump to the file and line.
+   - Most fuzz testing tools will count assertions as crashes to fix. In this case you need to gracefully handle any invalid inputs without crashing.
+   - CMake builds can quietly enable NDEBUG on release builds without you asking for it. If your assertions aren’t working, maybe that’s why.
+   - Some languages have a “static” version of assertions for compile-time checks. C11 and C++11 have static_assert(). These assertions are useful for ensuring the size of different types or the values of enumerated types.