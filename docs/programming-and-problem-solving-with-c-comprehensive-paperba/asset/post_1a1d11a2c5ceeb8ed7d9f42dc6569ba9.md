
Of course, the compiler ignores all comments. They are not executable statements; they are for humans to examine.

The C++ standard library also gives us a way to write executable assertions. Through the header file cassert, the library provides a void function named assert. This function takes a logical (Boolean) expression as an argument and halts the program if the expression is false. Here is an example:

```
#include <cassert>
...
assert(studentCount > 0);
average = sumOfScores / studentCount;
```

The argument to the assert function must be a valid C++ logical expression. If its value is true, nothing happens; execution continues on to the next statement. If its value is false, execution of the program terminates immediately with a message stating (1) the assertion as it appears in the argument list, (2) the name of the file containing the program source code, and (3) the line number in the program. In the preceding example, if the value of studentCount is less than or equal to 0, the program halts after printing a message like this:

```
Assertion failed: studentCount > 0, file myprog.cpp, line 48
```

(This message is potentially confusing. It doesn't mean that studentCount is greater than 0. In fact, it's just the opposite. The message tells you that the assertion studentCount > 0 is false.)

Executable assertions have a profound advantage over assertions expressed as comments: The effect of a false assertion is highly visible (the program terminates with an error message). The assert function is, therefore, valuable in software testing. A program under development might be filled with calls to the assert function to help identify where errors are occurring. If an assertion is false, the error message gives the precise line number of the failed assertion.

There is also a way to “remove” the assertions without really removing them. Suppose you use the preprocessor directive #define NDEBUG before including the header file cassert, like this:

```
#define NDEBUG
#include <cassert>
...
```

Then all calls to the assert function are ignored when you run the program. (NDEBUG stands for “No debug,” and a #define directive is a preprocessor feature that we won’t discuss right now.) After program testing and debugging, programmers often like to “turn off” debugging statements yet leave them physically present in the source code in case they might need the statements later. Inserting the line #define NDEBUG turns off assertion checking without having to remove the assertions.

As useful as the assert function is, it has two limitations. First, the argument to the function must be expressed as a C++ logical expression. We can turn a comment such as

```
// yearlyInterest is greater than 0.0 AND
// numberOfYears is less than or equal to 30
```

into an executable assertion with the following statement:

```
assert(0.0 <= yearlyInterest && numberOfYears <= 30);
```

Conversely, there is no easy way to turn the comment

```
// The file contains a loan amount,
// interest rate, and number of years
```

into a C++ logical expression.

The second limitation is that the assert function is appropriate only for testing a program that is under development. A production program (one that has been completed and released to the public) must be robust and must furnish helpful error messages to the user of the program. You can imagine how baffled a user would be if the program suddenly quit and displayed an error message such as this:

```
Assertion failed: sysRes <= resCount, file newproj.cpp, line 298
```

Despite these limitations, you should consider using the assert function as a regular tool for testing and debugging your programs.

## Testing and Debugging Hints

- 1. Follow documentation guidelines carefully when writing functions (see Appendix F). As your programs become more complex and, therefore, prone to errors, it becomes increasingly important to adhere to documentation and formatting standards. Include comments that state the function precondition (if any) and postcondition and that explain the purposes of all parameters and local variables whose roles are not obvious.

- 2. Provide a function prototype near the top of your program for each function you've written. Make sure that the prototype and its corresponding function heading are an exact match (except for the absence of parameter names in the prototype).

- 3. Be sure to put a semicolon at the end of a function prototype, but do not put a semicolon at the end of the function heading in a function definition. Because function prototypes look so much like function headings, it's a common mistake to get one of them wrong.

- 4. Make sure the parameter list gives the data type of each parameter.

- 5. Use value parameters unless a result is to be returned through a parameter. Reference parameters can change the contents of the caller's argument; value parameters cannot. However, file names must be reference parameters.

- 6. In a parameter list, make sure the data type of each reference parameter ends with an ampersand (&). Without the ampersand, the parameter is a value parameter.

- 7. Make sure that the argument list of every function call matches the parameter list in terms of number and order of items, and be very careful with their data types. The compiler will trap any mismatch in the number of arguments. If a mismatch in data types occurs, however, there may be no compile-time error message generated. Specifically, with the pass by value mechanism, a type mismatch can lead to implicit type coercion rather than a compile-time error.

- 8. Remember that an argument matching a reference parameter must be a variable, whereas an argument matching a value parameter can be any expression that supplies a value of the same data type (except as noted above in Hint 7).

- 9. Become familiar with all the tools available to you when you're trying to locate the sources of errors—the algorithm walk-through, hand tracing, the system's debugger program, the assert function, and debug output statements.

## Summary

C++ allows us to write programs in modules expressed as functions. The structure of a program, therefore, can parallel its functional decomposition even when the program is complicated. To make your `main` function look exactly like Level 0 of your functional decomposition, simply write each lower-level module as a function. The `main` function then executes these other functions in logical sequence.

Functions communicate by means of two lists: the parameter list (which specifies the data type of each identifier) in the function heading, and the argument list in the calling code. The items in these lists must agree in number and position, and they should agree in data type.

Part of the functional decomposition process involves determining which data must be received by a lower-level module and which information must be returned from it. The names of these data items, together with the precondition and postcondition of a module, define its interface. The names of the data items become the parameter list, and the module name becomes the name of the function. With void functions, a call to the function is accomplished by writing the function's name as a statement, enclosing the appropriate arguments in parentheses.

C++ supports two kinds of parameters: reference and value. Reference parameters have data types ending in `&` in the parameter list; whereas value parameters do not. Parameters that return values from a function must be reference parameters. All others should be value parameters. This practice minimizes the risk of errors, because only a copy of the value of an argument is passed to a value parameter, which protects the argument from change.

In addition to the variables declared in its parameter list, a function may have local variables declared within it. These variables are accessible only within the block in which they are declared. Local variables must be initialized each time the function containing them is called because their values are destroyed when the function returns.

You may call functions from more than one place in a program. The positional matching mechanism allows the use of different variables as arguments to the same function. Multiple calls to a function, from different places and with different arguments, can simplify greatly the coding of many complex programs.

## Quick Check Answers

- 8.1.1 Modules.
- 8.1.2 You code the module once, placing it, or its prototype, before any reference to it in the rest of the program. You then call the module once from each place in the program that corresponds to its appearance in the functional decomposition.
- 8.1.3 Incoming values, 2. Outgoing values, 3. Incoming/outgoing values.
- 8.1.4 `void PrintName()`
- 8.1.5 `{`

```
void PrintName()
{
    cout << "Tim" << endl;
}
```

- 8.2.1 To the first statement in that function's body, with its remaining statements executed in logical order.
- 8.2.2 To the statement immediately following the function call.
- 8.2.3 An argument is a variable or expression listed in a call to a function, whereas a parameter is a variable declared in a function heading.
- 8.2.4 Arguments and parameters are matched by their relative ordering in the two lists.
- 8.3.1 They must be declared before they are used, so they appear before `main`. Hence, their declaration may simply be a function prototype and the actual definition can be placed after `main`.
- 8.3.2 Ordinary function declarations are block-local, so function declarations
- 8.3.3 A function declaration without the body of the function.
- 8.3.4 They allow you to declare a function before they are defined so that we can arrange function definitions in any order.
- 8.3.5 `void UpdateRace(int, float);`
- 8.3.6 local variable
- 8.4.1 Because a function can assign a new value to the argument.
- 8.4.2 Because a function could possibly have two or more parameters of the same data type.
- 8.4.3 The `&` character appears at the end of the type name of the parameter.
- 8.4.4 Arguments appear in function calls; parameters appear in function headings.
- 8.4.5 It should have two parameters, one for each string. The full name parameter should be a value parameter.
