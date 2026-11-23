
} catch (const MyException& e) {
    println("main() caught MyException: {}", e.what());
    try {
        rethrow_if_nested(e);
    } catch (const nested_runtime_error& e) {
        // Handle nested exception.
        println("Nested exception: {}", e.what());
    }
}

throw_with_nested(), nested_exception, rethrow_if_nested(), current_exception(), and exception_ptr are all defined in <exception>.

## RETHROWING EXCEPTIONS

The throw keyword can also be used to rethrow the current exception without copying it, as in the following example:

```
void g() { throw invalid_argument ( "Some exception" ); }

void f() {
    try {
        g();
    } catch (const invalid_argument& e) {
        println("caught in f(): {}", e.what());
        throw; // rethrow
    }
}

int main() {
    try {
        f();
    } catch (const invalid_argument& e) {
        println("caught in main(): {}", e.what());
    }
}
```

This example produces the following output:

```
caught in f(): Some exception
caught in main(): Some exception
```

You might think you could rethrow a caught exception e with throw e;. However, that's wrong, because it can cause slicing of your exception object. For example, suppose f() is modified to catch std::exception, and main() is modified to catch both exception and invalid_argument exceptions:

```
void g() { throw invalid_argument ( "Some exception" ); }

void f() {
    try {
        g();
    } catch (const exception& e) {
        println("caught in f(): {}", e.what());
        throw; // rethrow
    }
}
int main()
{
    try {
        f();
    } catch (const invalid_argument e) {
        println("invalid_argument caught in main(): {}", e.what());
    } catch (const exception e) {
        println("exception caught in main(): {}", e.what());
    }
}
```

Remember that invalid_argument derives from exception, hence it must be caught first. The output of this code is as you would expect, shown here:

```
caught in f(): Some exception
invalid_argument caught in main(): Some exception
```

Now, try replacing the throw; statement in f() with throw e;. The output then becomes as follows:

```
caught in f(): Some exception
exception caught in main(): Some exception
```

main() seems to be catching an exception object, instead of an invalid_argument object. That's because the throw e; statement causes slicing, reducing the invalid_argument to an exception.

> WARNING Always use throw; to rethrow an exception. Never do something like throw e; to rethrow a caught exception e!

## STACK UNWINDING AND CLEANUP

When a piece of code throws an exception, it searches for a catch handler on the stack. This catch handler could be zero or more function calls up the stack of execution. When one is found, the stack is stripped back to the stack level that defines the catch handler by unwinding all intermediate stack frames. Stack unwinding means that the destructors for all locally scoped variables are called, and all code remaining in each function past the current point of execution is skipped.

During stack unwinding, pointer variables are obviously not freed, and other cleanup is not performed either. This behavior can present problems. For example, the following code causes a memory leak:

```
void funcOne();
void funcTwo();

int main()
{
    try {
        funcOne();
    } catch (const exception& e) {
        println(cerr, "Exception caught!");
        return 1;
    }
}
```

```
void funcOne() {
 string str1;
 string* str2 { new string {} };
 funcTwo();
 delete str2;
}
```

```
void funcTwo() {
 ifstream fileStream;
 fileStream.open("filename");
 throw exception {};
 fileStream.close();
}
```

When funcTwo() throws an exception, the closest exception handler is in main(). Control then jumps immediately from this line in funcTwo(),

```
throw exception {};
```

to this line in main():

```
println(cerr, "Exception caught!");
```

In funcTwo(), control remains at the line that threw the exception, so this subsequent line never gets a chance to run:

```
fileStream.close();
```

However, luckily for you, the ifstream destructor is called because fileStream is a local variable on the stack. The ifstream destructor closes the file for you, so there is no resource leak here. If you had dynamically allocated fileStream, it would not be destroyed, and the file would not be closed.

In funcOne(), control is at the call to funcTwo(), so this subsequent line never gets a chance to run:

```
delete str2;
```

In this case, there really is a memory leak. Stack unwinding does not automatically call delete on str2 for you. On the other hand, str1 is destroyed properly because it is a local variable on the stack. Stack unwinding destroys all local variables correctly.

> > WARNING Careless exception handling can lead to memory and resource leaks.

This is one reason why you should never mix older C models of allocation (even if you are calling new so it looks like C++) with modern programming methodologies like exceptions. In C++, this situation should be handled by using stack-based allocations or, if that is not possible, by one of the techniques discussed in the upcoming two sections.

## Use Smart Pointers

If stack-based allocation is not possible, then use smart pointers. They allow you to write code that automatically prevents memory or resource leaks during exception handling. Whenever a smart pointer object is destroyed, it frees the underlying resource. Here is a modified funcOne() implementation using a unique_ptr smart pointer, defined in <memory>, and introduced in Chapter 7, “Memory Management”:

```
void funcOne()
{
    string str1;
    auto str2 = make_unique<string>("hello");
    funcTwo();
}
```

The str2 pointer will automatically be deleted when you return from funcOne() or when an exception is thrown.

Of course, you should only allocate something dynamically if you have a good reason to do so. For example, in funcOne(), there is no good reason to make str2 a dynamically allocated string. It should just be a stack-based string variable. It’s merely shown here as an artificial example of the consequences of throwing exceptions.

> NOTE With smart pointers, or other resource acquisition is initialization (RAII) objects, you never have to remember to free the underlying resource: the destructor of the RAII object does it for you, whether you leave the function normally or via an exception. It’s a design technique discussed in Chapter 32, “Incorporating Design Techniques and Frameworks.”

## Catch, Cleanup, and Rethrow

Another technique for avoiding memory and resource leaks is for each function to catch any possible exceptions, perform necessary cleanup work, and rethrow the exception for the function higher up the stack to handle. Here is a revised funcOne() with this technique:

```
void funcOne()
{
    string str1;
    string* str2 = new string { };
    try
    {
        funcTwo();
    }
    catch (...) {
        delete str2;
        throw; // Rethrow the exception.
    }
    delete str2;
}
```

This function wraps the call to `funcTwo()` with an exception handler that performs the cleanup (calls `delete` on `str2`) and then rethrows the exception. The keyword `throw` by itself rethrows whatever exception was caught most recently. Note that the catch statement uses the `...` syntax to catch all exceptions.

This method works fine but is messy and error prone. In particular, note that there are now two identical lines that call `delete` on `str2`: one while handling the exception and one when the function exits normally.

> WARNING The preferred solution is to use stack-based allocation, or, if not possible, to use smart pointers or other RAII classes instead of the catch, cleanup, and rethrow technique.

## SOURCE LOCATION

Before C++20, you could use the following preprocessor macros to get information about a location in your source code:

| MACRO | DESCRIPTION |
| :--- | :--- |
| `__FILE__` | Replaced with the current source code filename |
| `__LINE__` | Replaced with the current line number in the source code |

Additionally, every function has a locally defined static character array called `__func__` containing the name of the function.

Since C++20, a proper object-oriented replacement for `__func__` and these C-style preprocessor macros is available in the form of an `std::source_location` class, defined in `<source_location>`. An instance of `source_location` has the following public accessors:

| ACCESSOR | DESCRIPTION |
| :--- | :--- |
| `file_name()` | Contains the current source code filename |
| `function_name()` | Contains the current function name, if the current position is inside a function |
| `line()` | Contains the current line number in the source code |
| `column()` | Contains the current column number in the source code |

A static member function `current()` is provided that creates a `source_location` instance based on the location in the source code where the member function is called.
