```
// ... code that won't throw ...
}
}
```

Is this a good technique? Present arguments for and against.

+   3. Is there any other good use for uncaught_exception()? Discuss and draw conclusions.

# SOLUTION

# Recapping uncaught_exception()

+   1. What does std::uncaught_exception() do?

The standard uncaught::exception() function provides a way of knowing whether there is an exception currently active. An important thing to note is that this is not the same thing as knowing whether it is safe to throw an exception. To quote directly from the standard (15.5.3/1):

> The function bool uncaught_exception() returns true after completing evaluation of the object to be thrown until completing the initialization of the exception-declaration in the matching handler. This includes stack unwinding. If the exception is rethrown, uncaught_exception() returns true from the point of rethrow until the rethrown exception is caught again.

As it turns out, this specification is deceptively close to being useful.

# Background: The Problem with Throwing Destructors

If a destructor throws an exception, Bad Things can happen. Specifically, consider code like the following:

```
// Example 19-1: The problem
// class X {
// public:
//   ~X() { throw 1; }
// };

void f() {
  X x;
  throw 2;
} // calls X::~X (which throws), then calls terminate()
```