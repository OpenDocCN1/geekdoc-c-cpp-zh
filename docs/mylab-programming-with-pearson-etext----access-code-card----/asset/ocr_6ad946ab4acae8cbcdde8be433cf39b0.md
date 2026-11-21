DivideByZeroException object created by function quotient’s throw statement (line 14),
so that the catch handler does not make a copy of the exception object.
The catch’s body (lines 39–40) prints the error message returned by function what of
base class runtime_error—i.e., the string that the DivideByZeroException constructor
(lines 11–12 in Fig. 17.1) passed to the runtime_error base-class constructor.

> Good Programming Practice 17.1
> Executing each type of runtime error with an appropriately named exception type im-
> proves program clarity.

# 17.3 Rethrowing an Exception

A function might use a resource—like a file—and might want to release the resource (i.e.,
close the file) if an exception occurs. An exception handler, upon receiving an exception,
can release the resource then notify its caller than an exception occurred by rethrowing the
exception via the statement

```
throw;
```

Regardless of whether a handler can process an exception, the handler can rethrow the
exception for further processing outside the handler. The next enclosing try block detects
the rethrown exception, which a catch handler listed after that enclosing try block
attempts to handle.

> Common Programming Error 17.5
> Executing an empty throw statement outside a catch handler abandons exception processing
> and terminates the program immediately.

The program of Fig. 17.3 demonstrates rethrowing an exception. In main’s try block
(lines 29–34), line 32 calls function throwException (lines 8–24). The throwException
function also contains a try block (lines 11–15), from which the throw statement in line
14 throws an instance of standard-library class exception. Function throwException’s
catch handler (lines 16–21) catches this exception, prints an error message (lines 18–19)
and rethrows the exception (line 20). This terminates function throwException and
returns control to line 32 in the try...catch block in main. The try block terminates (so
line 33 does not execute), and the catch handler in main (lines 35–38) catches this excep-
tion and prints an error message (line 37). Since we do not use the exception parameters
in the catch handlers for this example, we omit the exception parameter names and specify
only the type of exception to catch (lines 16 and 35).

```
// Fig. 17.3: fig17_03.cpp
// Rethrowing an exception.
#include <iostream>
#include <exception>
using namespace std;
```