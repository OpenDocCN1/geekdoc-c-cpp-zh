to be evaluated until the implicit exception specification of the derived function is needed, but an explicit `noexcept-specifier` needs the implicit exception specification to compare against. — end note]

The exception specification of a defaulted special member function is evaluated as described above only when needed; similarly, the `noexcept-specifier` of a specialization of a function template or member function of a class template is instantiated only when needed.

# 15.5 Special functions

The function `std::terminate()` (15.5.1) is used by the exception handling mechanism for coping with errors related to the exception handling mechanism itself. The function `std::current_exception()` (18.8.6) and the class `std::nested_exception` (18.8.7) can be used by a program to capture the currently handled exception.

# 15.5.1 The `std::terminate()` function

In some situations exception handling must be abandoned for less subtle error handling techniques. [Note: These situations are:

+   - (1.1) — when the exception handling mechanism, after completing the initialization of the exception object but before activation of a handler for the exception (15.1), calls a function that exits via an exception, or
+   - (1.2) — when the exception handling mechanism cannot find a handler for a thrown exception (15.3), or
+   - (1.3) — when the search for a handler (15.3) encounters the outermost block of a function with a non-throwing exception specification (15.4), or
+   - (1.4) — when the destruction of an object during stack unwinding (15.2) terminates by throwing an exception, or
+   - (1.5) — when initialization of a non-local variable with static or thread storage duration (3.6.3) exits via an exception, or
+   - (1.6) — when destruction of an object with static or thread storage duration exits via an exception (3.6.4), or
+   - (1.7) — when execution of a function registered with `std::atexit` or `std::at_quick_exit` exits via an exception (18.5), or
+   - (1.8) — when a `throw-expression` (5.17) with no operand attempts to rethrow an exception and no exception is being handled (15.1), or
+   - (1.9) — when the function `std::nested_exception::rethrown_nested` is called for an object that has captured no exception (18.8.7), or
+   - (1.10) — when execution of the initial function of a thread exits via an exception (30.3.2.2), or
+   - (1.11) — for a parallel algorithm whose `ExecutionPolicy` specifies such behavior (20.19.4, 20.19.5, 20.19.6), when execution of an element access function (25.4.1) of the parallel algorithm exits via an exception (25.4.4), or
+   - (1.12) — when the destructor or the copy assignment operator is invoked on an object of type `std::thread` that refers to a joinable thread (30.3.2.3, 30.3.2.4), or
+   - (1.13) — when a call to a `wait()`, `wait_until()`, or `wait_for()` function on a condition variable (30.5.3, 30.5.4) fails to meet a postcondition.

In all cases, `std::terminate()` is called (18.8.4). In the situation where no matching handler is found, it is implementation-defined whether or not the stack is unwound before `std::terminate()` is called. In the situation where the search for a handler (15.3) encounters the outermost block of a function with a non-throwing exception specification (15.4), it is implementation-defined whether the stack is unwound, unwound partially, or not unwound at all before `std::terminate()` is called. In all other situations, the