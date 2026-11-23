This function returns an `exception_ptr` object that refers to the exception currently being handled, or a copy of the currently handled exception, or a null `exception_ptr` object if no exception is being handled. This referenced exception object remains valid for as long as there is an object of type `exception_ptr` that is referencing it. `exception_ptr` is of type `NullablePointer`, which means it can easily be tested with a simple `if` statement as the example later in this section demonstrates.

```
[[noreturn]] void rethrow_exception(exception_ptr p);
```

This function rethrows the exception referenced by the `exception_ptr` parameter. Rethrowing the referenced exception does not have to be done in the same thread that generated the referenced exception in the first place, which makes this feature perfectly suited for handling exceptions across different threads. The `[[noreturn]]` attribute makes it clear that this function will never return normally and is introduced in Chapter 9.

```
template<class E> exception_ptr make_exception_ptr(E e) noexcept;
```

This function creates an `exception_ptr` object that refers to a copy of the given exception object. This is basically a shorthand notation for the following code:

```
try {
    throw e;
} catch(...) {
    return current_exception();
}
```

Let's see how handling exceptions across different threads can be implemented by using these new features.

The following code defines a function that does some work and throws an exception. This function will ultimately be running in a separate background thread:

![](bbox=[0.1, 0.6, 0.14, 0.66])

```
void doSomeWork() throw(runtime_error)
{
    for (int i = 0; i < 5; ++i)
    {
        cout << i << endl;
        cout << "Thread throwing a runtime_error exception..." << endl;
        throw runtime_error("Exception from thread");
    }
}
```

Code snippet from ExceptionsWithThreads/ExceptionsWithThreads.cpp

The following `threadFunc()` function wraps the call to the preceding function in a `try/catch` block, which will catch all exceptions that `doSomeWork()` might throw. A single argument is supplied to `threadFunc()`, which is of type `exception_ptr&`. Once an exception is caught, the function `current_exception()` is used to get a reference to the exception being handled, which is then assigned to the `exception_ptr` parameter. After that, the thread exits normally:

![](bbox=[0.1, 0.86, 0.14, 0.92])

```
void threadFunc(exception_ptr& err)
{
    try {
        doSomeWork();
    }
```