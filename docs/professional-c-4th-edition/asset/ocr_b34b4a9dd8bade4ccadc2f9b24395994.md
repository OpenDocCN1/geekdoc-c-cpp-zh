```
exit(1);

}

int main()
{
    set_terminate(myTerminate);

    const string fileName = "IntegerFile.txt";
    vector<int> myInts = readIntegerFile(fileName);

    for (const auto& element : myInts) {
        cout << element << " ";
    }
    cout << endl;

    return 0;
}
```

Although not shown in this example, `set_terminate()` returns the old `terminate_handler` when it sets the new one. The `terminate_handler` applies program-wide, so it's considered good style to reset the old `terminate_handler` when you have completed the code that needed the new `terminate_handler`. In this case, the entire program needs the new `terminate_handler`, so there's no point in resetting it.

While it's important to know about `set_terminate()`, it's not a very effective exception-handling approach. It's recommended to try to catch and handle each exception individually in order to provide more precise error handling.

> > **NOTE** In professionally written software, a `terminate_handler` is usually set up that creates a crash dump before terminating the process. This crash dump can then be loaded into a debugger to allow you to figure out what the uncaught exception was, and what caused it. However, how to write crash dumps is platform dependent, and therefore not further discussed in this book.

# noexcept

A function is allowed to throw any exception it likes. However, it is possible to mark a function with the `noexcept` keyword to state that it will not throw any exceptions. For example, here is the `readIntegerFile()` function from earlier, but this time marked as `noexcept`, so it is not allowed to throw any exceptions:

```
vector<int> readIntegerFile(string_view fileName) noexcept;
```

> > **NOTE** A function marked with `noexcept` should not throw any exceptions.

When a function marked as `noexcept` throws an exception anyway, C++ calls `terminate()` to terminate the application.