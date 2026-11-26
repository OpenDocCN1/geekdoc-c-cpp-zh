```
02 #include <stdio.h>
03 #include <stdlib.h>
04
05 void get_y_or_n(void) {
06   char response[8];
07   size_t len = sizeof(response);
08   puts("Continue? [y] n: ");
09   gets_s(response, len);
10   if (response[0] == 'n')
11     exit(0);
12 }
```

Most bounds-checking functions, upon detecting an error such as invalid arguments or not enough bytes available in an output buffer, call a special runtime-constraint-handler function. This function might print an error message and/or abort the program. The programmer can control which handler function is called via the set_constraint_handler_s() function and can make the handler simply return if desired. If the handler simply returns, the function that invoked the handler indicates a failure to its caller using its return value. Programs that install a handler that returns must check the return value of each call to any of the bounds-checking functions and handle errors appropriately. The CERT C Secure Coding Standard [Seacord 2008], "ERR03-C. Use runtime-constraint handlers when calling functions defined by TR24731-1," recommends installing a runtime-constraint handler to eliminate implementation-defined behavior.

Example 2.1 of reading from stdin using the C11 Annex K bounds-checking functions can be improved to remove the implementation-defined behavior at the cost of some additional complexity, as shown by Example 2.6.

# Example 2.6. Reading from stdin Using gets_s() (Improved)

Click here to view code image

```
01 #define __STDC_WANT_LIB_EXT1__ 1
02 #include <stdio.h>
03 #include <stdlib.h>
04
05 void get_y_or_n(void) {
06   char response[8];
07   size_t len = sizeof(response);
08   size_t len = sizeof(response);
09   puts("Continue? [y] n: ");
10   if ((gets_s(response, len) == NULL) || (response[0] == 'n')) {
11     exit(0);
12   }
13 }
14
15 int main(void) {
16   constraint_handler_t oconstraint =
17     set_constraint_handler_s(ignore_handler_s);
18   get_y_or_n();
19 }
```

This example adds a call to set_constraint_handler_s() to install the ignore_handler_s() function as the runtime-constraint handler. If the runtime-constraint handler is set to the ignore_handler_s() function, any library function in which a runtime-constraint violation occurs will return to its caller. The caller can determine whether a runtime-constraint violation occurred on the basis of the library function's specification. Most bounds-checking functions return a nonzero errno_t. Instead, the get_s() function returns a null pointer so that it can serve as a close drop-in replacement for gets().

In conformance with The CERT C Secure Coding Standard [Seacord 2008], "ERR00-C. Adopt and implement a consistent and comprehensive error-handling policy," the constraint handler is set in main() to allow for a consistent error-handling policy throughout the application. Custom library functions may wish to avoid setting a specific constraint-handler policy because it might conflict with the overall policy enforced by the application. In this case, library functions should assume calls to bounds-checked functions will return and check the return status accordingly. In cases in which the library function does set a constraint handler, the function must restore the original constraint handler (returned by the function set_constraint_handler_s()) before returning or exiting (in case there are atexit() registered functions).

Both the C string-handling and C11 Annex K bounds-checking functions require that storage be preallocated. It is impossible to add new data once the destination memory is filled. Consequently, these functions must either discard excess data or fail. It is important that the programmer ensure that the destination is of sufficient size to hold the character data to be copied and the null-termination character, as described by The CERT C Secure Coding Standard [Seacord 2008], "STR31-C. Guarantee that