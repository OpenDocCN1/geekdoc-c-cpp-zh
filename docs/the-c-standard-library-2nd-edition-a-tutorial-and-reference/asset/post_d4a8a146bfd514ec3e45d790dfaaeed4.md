
According to the concept of namespaces, you have three options when using an identifier of the C++ standard library:

1. You can qualify the identifier directly. For example, you can write `std::ostream` instead of `ostream`. A complete statement might look like this:
`std::cout << std::hex << 3.4 << std::endl;`

2. You can use a using declaration. For example, the following code fragment introduces the local ability to skip `std::` for `cout` and `endl`:
`using std::cout;`
`using std::endl;`

Thus, the example in option 1 could be written like this:
`cout << std::hex << 3.4 << endl;`

3. You can use a using directive. This is the easiest option. By using a using directive for namespace `std`, all identifiers of the namespace `std` are available as if they had been declared globally. Thus, the statement
`using namespace std;`

allows you to write
`cout << hex << 3.4 << endl;`

Note that in complex code, this might lead to accidental name clashes or, worse, to different behavior due to some obscure overriding rules. You should never use a using directive when the context is not clear, such as in header files.

The examples in this book are quite small, so for my own convenience, I usually use using directives throughout this book in complete example programs.

## 4.2 Header Files

The use of namespace `std` for all identifiers of the C++ standard library was introduced during the standardization process. This change is not backward compatible to old header files, in which identifiers of the C++ standard library are declared in the global scope. In addition, some interfaces of classes changed during the standardization process (however, the goal was to stay backward compatible if possible). So, a new style for the names of standard header files was introduced, thus allowing vendors to stay backward compatible by providing the old header files.

The definition of new names for the standard header files was a good opportunity to standardize the extensions of header files. Previously, several extensions for header files were used; for example, `.h`, `.hpp`, and `.hxx`. However, the new standard extension for header files might be a surprise: Standard headers no longer have extensions. Hence, `include` statements for standard header files look like this:

```cpp
#include <iostream>
#include <string>
```

This convention also applies to header files assumed from the C standard. C header files now have the new prefix `c` instead of the old extension `.h`:

```cpp
#include <cstdlib>     // was: <stdlib.h>
#include <cstring>     // was: <string.h>
```

Inside these header files, all identifiers are declared in namespace std.

One advantage of this naming scheme is that you can distinguish the old string header for char* C functions from the new string header for the standard C++ class string:

```cpp
#include <string>      // C++ class string
#include <cstring>     // char* functions from C
```

The new naming scheme of header files does not necessarily mean that the filenames of standard header files have no extensions from the point of view of the operating system. How include statements for standard header files are handled is implementation defined. C++ systems might add an extension or even use built-in declarations without reading a file. In practice, however, most systems simply include the header from a file that has exactly the same name as used in the include statement. So, in most systems, C++ standard header files simply have no extension. In general, it is still a good idea to use a certain extension for your own header files to help identify them in a file system.

To maintain compatibility with C, the "old" standard C header files are still available. So if necessary, you can still use, for example:

```cpp
#include <stdio.h>
```

In this case, the identifiers are declared in both the global scope and namespace std. In fact, these headers behave as if they declare all identifiers in namespace std, followed by an explicit using declaration.

For the C++ header files in the "old" format, such as <iostream.h>, there is no specification in the standard. Hence, they are not supported. In practice, most vendors will probably provide them to enable backward compatibility. Note that there were more changes in the headers than just the introduction of namespace std. In general, you should either use the old names of header files or switch to the new standardized names.

## 4.3 Error and Exception Handling

The C++ standard library is heterogeneous. It contains software from diverse sources that have different styles of design and implementation. Error and exception handling is a typical example of these differences. Parts of the library, such as string classes, support detailed error handling, checking for every possible problem that might occur and throwing an exception if there is an error. Other parts, such as the STL and valarrays, prefer speed over safety, so they rarely check for logical errors and throw exceptions only if runtime errors occur.

### 4.3.1 Standard Exception Classes

All exceptions thrown by the language or the library are derived from the base class exception, defined in <exception>. This class is the root of several standard exception classes, which form a hierarchy, as shown in Figure 4.1. These standard exception classes can be divided into three groups:

![Figure 4.1. Hierarchy of Standard Exceptions](img/8a9501e41ef5a1a81950dd243b7e272b_70_0.png)

1. Language support
2. Logic errors
3. Runtime errors

Logic errors usually can be avoided because the reason is inside the scope of a program, such as a precondition violation. Runtime exceptions are caused by a reason that is outside the scope of the program, such as not enough resources.

### Exception Classes for Language Support

Exceptions for language support are used by language features. So in a way they are part of the core language rather than the library. These exceptions are thrown when the following operations fail:

- An exception of class bad_cast, defined in <typeinfo>, is thrown by the dynamic_cast operator of type conversion on a reference fails at runtime.
- An exception of class bad_typeid, defined in <typeinfo>, is thrown by the typeid operator for runtime type identification. If the argument to typeid is zero or the null pointer, this exception gets thrown.
- An exception of class bad_exception, defined in <exception>, is used to handle unexpected exceptions. It can be thrown by the function unexpected(), which is called if a function throws an exception that is not listed in an exception specification. Note, however, that the use of exception specifications is deprecated since C++11 (see Section 3.1.7, page 24).

These exceptions might also be thrown by library functions. For example, bad_cast might be thrown by use_facet<> if a facet is not available in a locale (see Section 16.2.2, page 864).

### Exception Classes for Logic Errors

Exception classes for logic errors are usually derived from class logic_error. Logic errors are errors that, at least in theory, could be avoided by the program; for example, by performing additional tests of function arguments. Examples of such errors are a violation of logical preconditions or a class invariant. The C++ standard library provides the following classes for logic errors:

- An exception of class invalid_argument is used to report invalid arguments, such as when a bitset (array of bits) is initialized with a char other than '0' or '1'.
- An exception of class length_error is used to report an attempt to do something that exceeds a maximum allowable size, such as appending too many characters to a string.
- An exception of class out_of_range is used to report that an argument value is not in the expected range, such as when a wrong index is used in an array-like collection or string.
- An exception of class domain_error is used to report a domain error.
- Since C++11, an exception of class future_error is used to report logical errors when using asynchronous system calls (see Chapter 18). Note that runtime errors in this domain are raised via class system_error.

In general, classes for logic errors are defined in <stdexcept>. However, class future_error is defined in <future>.

### Exception Classes for Runtime Errors

Exceptions derived from runtime_error are provided to report events that are beyond the scope of a program and are not easily avoidable. The C++ standard library provides the following classes for runtime errors:

- An exception of class range_error is used to report a range error in internal computations. In the C++ standard library, the exception can occur since C++11 in conversions between wide strings and byte strings (see Section 16.4.4, page 901).
- An exception of class overflow_error is used to report an arithmetic overflow. In the C++ standard library the exception can occur if a bitset is converted into an integral value (see Section 12.5.1, page 652).
- An exception of class underflow_error is used to report an arithmetic underflow.
- Since C++11, an exception of class system_error is used to report errors caused by the underlying operating system. In the C++ standard library, this exception can be thrown in the context of concurrency, such as class thread, classes to control data races, and async() (see Chapter 18).
- An exception of class bad_alloc, defined in <new>, is thrown whenever the global operator new fails, except when the nothrow version of new is used. This is probably the most important runtime exception because it might occur at any time in any nontrivial program.

Since C++11, bad_array_new_length, derived from bad_alloc, will be thrown by new if the size passed to new is less than zero or such that the size of the allocated object would exceed the implementation-defined limit (that is, if it's a logic error rather than a runtime error).
