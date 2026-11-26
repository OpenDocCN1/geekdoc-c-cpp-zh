![](bbox=[0.13, 0.01, 0.87, 0.35])

# Figure 4.2. The pic vector and the picture list with the pool of shared reference-counted objects

# Deallocation Function Throws an Exception

If a deallocation function terminates by throwing an exception, the behavior is undefined. Deallocation functions, including the global `operator delete()` function, its array form, and their user-defined overloads, are often invoked during the destruction of objects of class types, which includes stack unwinding as a result of an exception. Allowing an exception thrown during stack unwinding to escape results in a call to `std::terminate()` with the default effect of calling `std::abort()`. Such situations could be exploited as an opportunity for a denial-of-service attack. Consequently, deallocation functions must avoid throwing exceptions. This problem is further described by _The CERT C++ Secure Coding Standard_ [SEI 2012b], "ERR38-CPP. Deallocation functions must not throw exceptions."

Example 4.12 further illustrates this problem. The user-defined deallocation function `UserClass::operator delete() {}` throws an exception in response to `some_condition` evaluating to true. If an exception is thrown from the constructor of one of the array's elements during the invocation of an array new expression, the stack is unwound, all successfully constructed array elements are destroyed, and `UserClass::operator delete[]()` is invoked. Allowing `UserClass::operator delete[]()` to throw another exception while the first exception is still _in flight_ (that is, has not yet been handled) results in undefined behavior, typically abnormal program termination.

# Example 4.12. Deallocation Function Throws an Exception

Click here to view code image

```
01 class UserClass {
02 public:
03 // ...
04 UserClass() /* may throw */
05 static void* operator new[](std::size_t);
06 static void operator delete[] (void *ptr) {
07 if (some_condition)
08 throw std::runtime_error("deallocating a bad pointer");
09 // ...
10 }
11 };
12
13 void f(std::size_t nelems) {
14 UserClass *array = new UserClass[nelems];
15 // ...
16 delete[] array;
17 }
```

# 4.5. Memory Managers