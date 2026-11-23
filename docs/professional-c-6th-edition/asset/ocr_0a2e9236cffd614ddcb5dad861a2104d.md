```
try {
    throw runtime_error { "A runtime_error exception" };
} catch (const runtime_error& e) {
    println("doSomething() caught a runtime_error");
    println("doSomething() throwing MyException");
    throw_with_nested(
        MyException { "MyException with nested runtime_error" });
}
```

throw_with_nested() works by throwing an unnamed new compiler-generated type that derives from both nested_exception and, in this example, from MyException. Hence, it's another example of useful multiple inheritance in C++. The default constructor of the nested exception base class automatically captures the exception currently being handled by calling std::current_exception() and stores it in an std::exception_ptr. An exception_ptr is a pointer-like type capable of storing either a null pointer or a pointer to an exception object that was thrown and captured with current_exception(). Instances of exception_ptr can be passed to functions (usually by value) and across different threads.

Finally, the following code snippet demonstrates how to handle an exception with a nested exception. The code calls doSomething() and has one catch handler for exceptions of type MyException. When it catches such an exception, it writes a message and then uses a dynamic_cast() to get access to the nested exception. If there is no nested exception inside, the result will be a null pointer. If there is a nested exception inside, the rethrow_nested() member function on the nested_exception is called. This causes the nested exception to be rethrown, which you can then catch in another try/catch block.

```
try {
    doSomething();
} catch (const MyException& e) {
    println("main caught MyException: {}", e.what());

    const auto* nested { dynamic_cast<const nested_exception*>(&e) };
    if (nested) {
        try {
            nested->rethrow_nested();
        } catch (const runtime_error& e) {
            // Handle nested exception.
            println(" Nested exception: {}", e.what());
        }
    }
}
```

The output is as follows:

```
doSomething() caught a runtime_error
doSomething() throwing MyException
main caught MyException: MyException with nested runtime_error
Nested exception: A runtime_error exception
```

This code uses a dynamic_cast() to check for a nested exception. Because you always have to perform such a dynamic_cast() if you want to check for a nested exception, the standard provides a helper function called std::rethrow_if_nested() that does it for you. This helper function can be used as follows:

```
try {
    doSomething();
```