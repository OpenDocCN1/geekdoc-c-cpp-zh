
interested only in the stack trace leading up to the construction of this MyException instance. This new exception class can be tested as follows:

```cpp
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

## COMMON ERROR-HANDLING ISSUES

Whether or not you use exceptions in your programs is up to you and your colleagues. However, you are strongly encouraged to formalize an error-handling plan for your programs, regardless of your use of exceptions. If you use exceptions, it is generally easier to come up with a unified error-handling scheme, but it is not impossible without exceptions. The most important aspect of a good plan is uniformity of error handling throughout all the modules of the program. Make sure that every programmer on the project understands and follows the error-handling rules.

This section discusses the most common error-handling issues in the context of exceptions, but the issues are also relevant to programs that do not use exceptions.

### Memory Allocation Errors

Despite that all the examples so far in this book have ignored the possibility, memory allocation can fail. On current 64-bit platforms, this will almost never happen, but on mobile or legacy systems, memory allocation can fail. On such systems, you must account for memory allocation failures. C++ provides several different ways to handle memory errors.

The default behaviors of `new` and `new[]` are to throw an exception of type `bad_alloc`, defined in `<new>`, if they cannot allocate memory. Your code could catch these exceptions and handle them appropriately.

It's not realistic to wrap all your calls to `new` and `new[]` with a `try/catch`, but at least you should do so when you are trying to allocate a big block of memory. The following example demonstrates how to catch memory allocation exceptions:

```cpp
int* ptr { nullptr };
size_t integerCount { numeric_limits<size_t>::max() };
println("Trying to allocate memory for {} integers.", integerCount);
try
{
    ptr = new int[integerCount];
}
catch (const bad_alloc& e)
{
    auto location { source_location::current() };
    println(cerr, "({}): Unable to allocate memory: {}",
            location.file_name(), location.line(), e.what());
    // Handle memory allocation failure.
    return;
}
// Proceed with function that assumes memory has been allocated.
```

Note that this code uses `source_location` to include the name of the file and the current line number in the error message. This makes debugging easier.

You could, of course, bulk handle many possible new failures with a single `try/catch` block at a higher point in the program, if that works for your program.

Another point to consider is that logging an error might try to allocate memory. If `new` fails, there might not be enough memory left even to log the error message.

### Non-throwing new

If you don't like exceptions, you can revert to the old C model in which memory allocation routines return a null pointer if they cannot allocate memory. C++ provides `nothrow` overloads of `new` and `new[]`, which return `nullptr` instead of throwing an exception if they fail to allocate memory. This is done by using the syntax `new(nothrow)` instead of `new`, as shown in the following example:

```cpp
int* ptr { new(nothrow) int[integerCount] };
if (ptr == nullptr)
{
    auto location { source_location::current() };
    println(cerr, "({}): Unable to allocate memory.",
            location.file_name(), location.line());
    // Handle memory allocation failure.
    return;
}
// Proceed with function that assumes memory has been allocated.
```

> > NOTE I do not recommend using non-throwing new, but the default behavior, which uses exceptions. An exception thrown when allocation fails cannot be ignored, while it’s easy to forget checking for nullptr when using non-throwing new.

### Customizing Memory Allocation Failure Behavior

C++ allows you to specify a new handler callback function. By default, there is no new handler, so new and new[] just throw bad_alloc exceptions. However, if there is a new handler, the memory allocation routine calls the new handler upon memory allocation failure instead of throwing an exception. If the new handler returns, the memory allocation routine attempts to allocate memory again, calling the new handler again if it fails. This cycle could become an infinite loop unless your new handler changes the situation with one of three alternatives. Practically speaking, some of the options are better than others.

- Make more memory available. One trick to expose space is to allocate a large chunk of memory at program start-up and then to free it in the new handler. A practical example is when you hit an allocation error and you need to save the user state so no work gets lost. The key is to allocate a block of memory at program start-up large enough to allow a complete document save operation. When the new handler is triggered, you free this block, save the document, restart the application, and let it reload the saved document.

- Throw an exception. The C++ standard mandates that if you throw an exception from your new handler, it must be a bad_alloc exception or an exception derived from bad_alloc. Here are some examples:

- Write and throw a document_recovery_alloc exception, deriving from bad_alloc. This exception can be caught somewhere in your application to trigger the document save operation and restart of the application.

- Write and throw a please_terminate_me exception, deriving from bad_alloc. In your top-level function—for example, main()—you catch this exception and handle it by returning from the top-level function. It’s recommended to terminate a program by returning from the top-level function, instead of calling a function such as exit().

- Set a different new handler. Theoretically, you could have a series of new handlers, each of which tries to create memory and sets a different new handler if it fails. However, such a scenario is usually more complicated than useful.

If you don’t do one of these things in your new handler, any memory allocation failure will cause an infinite loop.

If there are some memory allocations that can fail but you don’t want your new handler to be called, you can simply set the new handler back to its default of nullptr temporarily before calling new in such cases.

You set the new handler with a call to set_new_handler(), declared in <new>. Here is an example of a new handler that logs an error message and throws an exception:

```cpp
class please_terminate_me : public bad_alloc { };

void myNewHandler()
{
    println(cerr, "Unable to allocate memory.");
    throw please_terminate_me();
}
```

The new handler must take no arguments and return no value. This new handler throws a please_terminate_me exception, as suggested in the preceding list. You can activate this new handler like this:

```cpp
int main()
{
    try {
        // Set the new new handler and save the old one.
        new_handler oldHandler { set_new_handler(myNewHandler) };

        // Generate allocation error.
        size_t numInts { numeric_limits<size_t>::max() };
        int* ptr { new int[numInts] };

        // Reset the old handler.
        set_new_handler(oldHandler);
    } catch (const please_terminate_me&) {
        auto location { source_location::current() };
        println(cerr, "({}): Terminating program.",
                location.file_name(), location.line());
        return 1;
    }
}
```

new_handler is a type alias for the type of function pointer that set_new_handler() takes.

### Errors in Constructors

Before C++ programmers discover exceptions, they are often stymied by error handling and constructors. What if a constructor fails to construct the object properly? Constructors don't have a return value, so the standard pre-exception error-handling mechanism doesn't work. Without exceptions, the best you can do is to set a flag in the object specifying that it is not constructed properly. You can provide a member function, with a name like checkConstructionStatus(), which returns the value of that flag, and hope that clients remember to call this member function on the object after constructing it.

Exceptions provide a much better solution. You can throw an exception from a constructor, even though you can't return a value! With exceptions, you can easily tell clients whether construction of an object succeeded. However, there is one major problem: if an exception leaves a constructor, the

1 There is one caveat, do not throw exceptions from constructors of global objects. Such exceptions cannot be caught because these objects are constructed before main() even starts executing.
