message. Now that we know about exceptions, we can describe more completely what happens. If the new operator finds that the free store is exhausted, it throws an exception of type bad_alloc, a C++ class that is predefined in the standard library. If this exception is not caught by any exception handler, then—as with any uncaught exception—the program halts with a generic message such as “Abnormal program termination.” Alternatively, our program could catch the exception and take some corrective action (or at least display a more specific error message). For example, we might write the following code in our main

```
float* arr;
try
{
  arr = new float[50000];
}
function:
catch(bad_alloc)
{
  cout << "*** Out of memory. Can't allocate array." << endl;
  return 1; // Terminate the program
}
::: // Continue. Allocation succeeded
```

Notice the return statement in this exception handler. This statement will terminate the program only if it is in the main function. If we want the preceding code to be located in some other function, we must change the return statement to something else. For example, we could rethrow the bad_alloc exception to a higher-level function or throw a new exception (naming it, say, OutOfMem) for a higher-level function to catch.

# Exceptions Thrown by Standard Library Routines

The C++ standard library is really two libraries: facilities inherited from the C language (called the C library) and facilities designed specifically for C++. In general, header files beginning with the letter “c”—cmath and cctype, for example—are found in the C library, and other header files are specific to C++. The C library doesn’t throw exceptions. Instead, it uses a global integer errno that is a nonzero value after an error occurs in a library routine. If you want to check for an error, set errno to 0, call the library routine, and then check if errno is nonzero. One option at that point is to throw your own exception.

The portion of the library that is specific to C++ defines exception classes and length_error, both of which can be thrown when working with strings. Let’s see how we might work with these exceptions.

In Chapter 3, we examined the substring function: str.substr(pos, len). We said then that if pos is too large, the program terminates with an error message.