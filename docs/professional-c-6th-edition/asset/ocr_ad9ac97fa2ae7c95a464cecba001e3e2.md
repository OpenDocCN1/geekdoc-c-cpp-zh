interested only in the stack trace leading up to the construction of this MyException instance. This new exception class can be tested as follows:

```
void doSomething()
{
    throw MyException ( "Throwing MyException." );
}

int main()
{
    try
    {
        doSomething();
    }
    catch ( const MyException& e )
    {
        // Print exception description + location where exception was raised.
        const auto& location { e.where() };
        print(cerr, "Caught: '{0}' at line {1} in {2}.\n",
              e.what(), location.line(), location.function_name() );

        // Print the stack trace at the point where exception was raised.
        print(cerr, " Stack trace:\n");
        for (unsigned index = 0; auto& frame : e.how()) {
            const auto& filename { frame.source_file() };
            print(cerr, "  [{0}] {1} {2}, index={3}, frame.description(),
                   (filename.empty() ? "n/a" : filename), frame.source_line());
        }
    }
}
```

When compiling with Microsoft Visual C++ and running on Windows, the output resembles the following. Only the top two relevant entries of the stack trace are shown. The stack entries that are inside the Visual C++ runtime or inside Windows itself are omitted for brevity.

> Caught: 'Throwing MyException.' at line 30 in void _cdecl doSomething(void).
> Stack trace:
>     0> TestApp!doSomething+0x02d, D:\...\03_CustomExceptionWithStackTrace.cpp(30)
>     1> TestApp!main+0x8D, D:\...\03_CustomExceptionWithStackTrace.cpp(36)
>     ... <skip> ...

> NOTE If you are using custom exceptions, embed a stack trace in them for easier debugging of errors.

# COMMON ERROR-HANDLING ISSUES

Whether or not you use exceptions in your programs is up to you and your colleagues. However, you are strongly encouraged to formalize an error-handling plan for your programs, regardless of your use of exceptions. If you use exceptions, it is generally easier to come up with a unified error-handling scheme, but it is not impossible without exceptions. The most important aspect of a good plan is uniformity of error handling throughout all the modules of the program. Make sure that every programmer on the project understands and follows the error-handling rules.

This section discusses the most common error-handling issues in the context of exceptions, but the issues are also relevant to programs that do not use exceptions.