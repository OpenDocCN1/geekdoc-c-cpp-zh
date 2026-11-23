
```cpp
if (!inputStream.eof()) {
    // We did not reach the end-of-file.
    // This means that some error occurred while reading the file.
    // Throw an exception.
    throw runtime_error { "Error reading the file." };
}

return integers;
```

Your code in `main()` does not need to change much because it already catches an exception of type `exception`, from which `runtime_error` derives. However, that exception could now be thrown in two different situations, so we use the `what()` member function to get a proper description of the caught exception:

```cpp
try {
    myInts = readIntegerFile(filename);
} catch (const exception& e) {
    println(cerr, "{}", e.what());
    return 1;
}
```

Alternatively, you could throw two different types of exceptions from `readIntegerFile()`. Here is an implementation of `readIntegerFile()` that throws an exception object of class `invalid_argument` if the file cannot be opened, and an object of class `runtime_error` if the integers cannot be read. Both `invalid_argument` and `runtime_error` are classes defined in `<stdexcept>` as part of the C++ Standard Library.

```cpp
vector<int> readIntegerFile(const string& filename)
{
    ifstream inputStream { filename };
    if (!inputStream.fail()) {
        // We failed to open the file: throw an exception.
        throw invalid_argument { "Unable to open the file." };
    }

    // Read the integers one-by-one and add them to a vector.
    vector<int> integers;
    int temp;
    while (inputStream >> temp) {
        integers.push_back(temp);
    }

    if (!inputStream.eof()) {
        // We did not reach the end-of-file.
        // This means that some error occurred while reading the file.
        // Throw an exception.
        throw runtime_error { "Error reading the file." };
    }

    return integers;
}
```

There are no public default constructors for `invalid_argument` and `runtime_error`, only string constructors, so you always must pass a string as argument.

Now, `main()` can catch both `invalid_argument` and `runtime_error` exceptions with two catch statements:

```cpp
try {
    myInts = readIntegerFile(filename);
} catch (const invalid_argument& e) {
    print(cerr, "{}", e.what());
    return 1;
} catch (const runtime_error& e) {
    print(cerr, "{}", e.what());
    return 2;
}
```

If an exception is thrown inside the `try` block, the compiler matches the type of the exception to the proper catch handler. So, if `readIntegerFile()` is unable to open the file and throws an `invalid_argument` object, it is caught by the first catch statement. If `readIntegerFile()` is unable to read the file properly and throws a `runtime_error`, then the second catch statement catches the exception.

## Matching and const

The `const`-ness specified in the type of the exception you want to catch makes no difference for matching purposes. That is, this line matches any exception of type `runtime_error`:

```cpp
} catch (const runtime_error& e) {
```

The following line also matches any exception of type `runtime_error`:

```cpp
} catch (runtime_error& e) {
```

Still, it's advised to always catch exception objects as reference-to-const.

## Matching Any Exception

You can write a catch-all block that matches any possible exception with the special syntax shown in the following example:

```cpp
try {
    myInts = readIntegerFile(filename);
} catch (...) {
    print(cerr, "Error reading or opening file {}", filename);
    return 1;
}
```

The three dots are not a typo. They are a wildcard that matches any exception type. The downside of using a catch-all block is that you don't get any details of the caught exception. When you are calling poorly documented code, this technique could be useful to ensure that you catch all possible exceptions. But even then, what would you possibly be able to do to recover from an unknown exception?

One useful use case of a catch-all block is to log that an exception was thrown and then rethrow the exception. The following example shows how you can write `catch` handlers that explicitly handle `invalid_argument` and `runtime_error` exceptions, as well as how to include a catch-all handler for all other exceptions. In any catch block, you can rethrow the currently caught exception using just the throw keyword without any arguments. There is more to say about rethrowing exceptions, but that has to wait until later in this chapter.

```cpp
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

## Uncaught Exceptions

If your program throws an exception that is not caught anywhere, the program terminates. Basically, there is a try/catch construct around the call to your main() function, which catches all unhandled exceptions and behaves like the following pseudocode:

```cpp
try {
    main(argc, argv);
} catch (...) {
    // Issue error message and terminate program.
}
// Normal termination code.
```

However, this behavior is usually not what you want. The point of exceptions is to give your program a chance to handle and correct undesirable or unexpected situations.

> WARNING You should catch and handle all exceptions thrown in your programs, as far as possible.

It is also possible to change the behavior of your program if there is an uncaught exception. When the program encounters an uncaught exception, it calls the built-in terminate() function, which calls abort() from <cstdlib> to kill the program. You can set your own terminate_handler by calling set_terminate() with a pointer to a function that takes no arguments and returns no value. terminate(), set_terminate(), and terminate_handler are all declared in <exception>. The following pseudocode shows a high-level overview of how it works:

```cpp
} catch (...) {
    if (terminate_handler != nullptr) {
        terminate_handler();
    } else {
        terminate();
    }
}
// Normal termination code.
```

Before you get too excited about this feature, you should know that your callback function must still terminate the program using either abort() or _Exit(). It can't just ignore the error. Both abort() and _Exit() are defined in <cstdlib> and terminate the application without cleaning up resources. For example, destructors of objects won't get called. The _Exit() function accepts an integer argument that is returned to the operating system and can be used to determine how a process exited. A value of 0 or EXIT_SUCCESS means the program exited without any error; otherwise, the program terminated abnormally. The abort() function does not accept any arguments. Additionally, there is an exit() function that also accepts an integer that is returned to the operating system and that does clean up resources by calling destructors, but it's not recommended to call exit() from a terminate_handler.

A terminate_handler can be used to print a helpful error message before exiting. Here is an example of a main() function that doesn't catch the exceptions thrown by readIntegerFile(). Instead, it sets the terminate_handler to a custom callback. This callback prints an error message and terminates the process by calling _Exit(). Note the use of the [[noreturn]] attribute, introduced in Chapter 1.

```cpp
[[noreturn]] void myTerminate()
{
    println(cerr, "Uncaught exception**");
    _Exit(1);
}

int main()
{
    set_terminate(myTerminate);

    const string filename { "IntegerFile.txt" };
    vector<int> myInts { readIntegerFile(filename) };
    println("** ", myInts);
}
```

Although not shown in this example, set_terminate() returns the old terminate_handler when it sets the new one. The terminate_handler applies program-wide, so it's considered good style to restore the old terminate_handler when you have completed the code that needed the new terminate_handler. In this case, the entire program needs the new terminate_handler, so there's no point in restoring it.

While it's important to know about set_terminate(), it's not an effective exception-handling approach. It's recommended to catch and handle each exception individually to provide more precise error handling.
