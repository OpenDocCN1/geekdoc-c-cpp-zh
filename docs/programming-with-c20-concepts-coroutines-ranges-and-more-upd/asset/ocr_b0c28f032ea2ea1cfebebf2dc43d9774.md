Well, from some point of view, we can say it did in C++17. C++20 took the liberty to fix this bizarre case, which is not backward compatible. If you accidentally have such code in your code base, it will stop working in C++20, and you will get a compile error.

The C++20 behavior making both initialization forms produce the same result is more consistent. In addition, C++20 reduces the gap between parenthesis and braced initialization. The way it is done is that the type NotDefaultConstructible is no aggregate in C++20.

# 8.4 Class Template Argument Deduction for aggregates

# 8.2 C++17: Class Template Argument Deduction

CTAD is a feature introduced with C++17 that makes the compiler deduce class template arguments as it does for function template parameters. In the listing below, we can create a std::vector without specifying the vector type ourselves. The compiler deduces the type from the arguments provided to initialize the std::vector:

```
1  Using std::vector without specifying a type
2  const std::vector a{2, 3, 4};
```

Imagine a situation where you are working with POSIX functions from C++ code. Say we like to use open to open a file. The open-call may fail for various reasons, including the file not existing or the process not having permission to open it. All these conditions are signaled by the return value, which is -1 if the open-call fails or a valid file descriptor otherwise. If the call to open fails, there are situations where we would like to know the exact reason. If so, we must inspect the global variable errno. Since C++11 errno is thread-safe, that reduces the number of issues in a multi-threaded program.

But how do we transport the result and the errno value at the time up our call stack if we do not like to sprinkle the POSIX API all over our code base? Say we want to create an abstraction function Open which calls on POSIX platforms open. One approach for the return-type of Open is to provide an aggregate consisting of