for all other exceptions. In any catch block, you can rethrow the currently caught exception using just the throw keyword without any arguments. There is more to say about rethrowing exceptions, but that has to wait until later in this chapter.

```
try {
    // Code that can throw exceptions.
} catch (const std::invalid_argument& e) {
    // Handle invalid_argument exception.
} catch (const std::runtime_error& e) {
    // Handle runtime_error exception.
} catch (...) {
    // Handle all other exceptions.
    // Log that an exception occurred...
    throw; // Rethrow the caught exception.
}
```

In situations where you have complete information about the set of thrown exceptions, a catch-all block is not recommended because it handles every exception type identically. It's better to match exception types explicitly and take appropriate, targeted actions.

# Uncaught Exceptions

If your program throws an exception that is not caught anywhere, the program terminates. Basically, there is a try/catch construct around the call to your main() function, which catches all unhandled exceptions and behaves like the following pseudocode:

```
try {
    main(argc, argv);
} catch (...) {
    // Issue error message and terminate program.
}
// Normal termination code.
```

However, this behavior is usually not what you want. The point of exceptions is to give your program a chance to handle and correct undesirable or unexpected situations.

> WARNING You should catch and handle all exceptions thrown in your programs, as far as possible.

It is also possible to change the behavior of your program if there is an uncatch exception. When the program encounters an uncatch exception, it calls the built-in terminate() function, which calls abort() from <cstdlib> to kill the program. You can set your own terminate_handler by calling set_terminate() with a pointer to a function that takes no arguments and returns no value. terminate(), set_terminate(), and terminate_handler are all declared in <exception>. The following pseudocode shows a high-level overview of how it works:

```
try {
    main(argc, argv);
```