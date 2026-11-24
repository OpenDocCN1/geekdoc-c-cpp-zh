We have discussed how function preconditions and postconditions are useful for debugging (by checking that the precondition of each function is true prior to a function call, and by verifying that each function correctly transforms the precondition into the postcondition) and for testing (by pushing the precondition to its limits and even violating it). To state the preconditions and postconditions for our functions, we’ve been writing the assertions as program comments: // Pre: studentCount > 0 Of course, the compiler ignores all comments. They are not executable statements; they are for humans to examine.

The C++ standard library also gives us a way to write executable assertions. Through the header file cassert, the library provides a void function named assert. This function takes a logical (Boolean) expression as an argument and halts the program if the expression is false. Here’s an example:

```
#include <cassert>
::
assert(studentCount > 0);
average = sumOfScores / studentCount;
```

The argument to the assert function must be a valid C++ logical expression. If its value is true, nothing happens; execution continues on to the next statement. If its value is false, execution of the program terminates immediately with a message stating (1) the assertion as it appears in the argument list, (2) the name of the file containing the program source code, and (3) the line number in the program. In the preceding example, if the value of studentCount is less than or equal to 0, the program halts after printing a message like this: Assertion failed: studentCount > 0, file myprog.cpp, line 48

(This message is potentially confusing. It doesn’t mean that studentCount is greater than 0. In fact, it’s just the opposite. The message tells you that the assertion studentCount > 0 is false.) Executable assertions have a profound advantage over assertions expressed as comments: The effect of a false assertion is highly visible (the program terminates with an error message). The assert function is, therefore, valuable in software testing. A program under development might be filled with calls to the assert function to help identify where errors are occurring. If an assertion is false, the error message gives the precise line number of the failed assertion.

There is also a way to “remove” the assertions without really removing them. Suppose you use the preprocessor directive #define NDEBUG before including the header file cassert, like this:

```
#define NDEBUG
#include <cassert>
::
```

Then all calls to the assert function are ignored when you run the program.