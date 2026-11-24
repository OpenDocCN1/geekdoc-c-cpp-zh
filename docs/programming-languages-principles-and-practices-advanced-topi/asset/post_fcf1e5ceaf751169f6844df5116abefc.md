
C, C++, Java, or Python argue that this restriction forces the programmer to code solutions to certain problems that are more complicated than they would be if unstructured exits were allowed. Two of these problems are the search of an array for a given element and the use of a sentinel-based loop to input and process data. To see the issues involved, we present Java code examples that solve each problem using the two competing approaches.

A typical search method expects an array of integers and a target integer as parameters. The method returns the index of the target integer if it’s in the array, or –1 otherwise. Table 9.1 shows two versions of this method, using structured and unstructured exits from the loop.

## Table 9.1 Search methods using structured and unstructured loop exits

| Search Using Structured Loop Exit | Search Using Unstructured Loop Exit |
| :--- | :--- |
| `int search(int array[], int target){` | `int search(int array[], int target){` |
| `boolean found = false;` | `for (int index = 0; index < array.length;` |
| `int index = 0;` | `index++)` |
| `while (index < array.length && ! found)` | `if (array[index] == target)` |
| `if (array[index] == target)` | `return index;` |
| `found = true;` | `return -1;` |
| `else` | `}` |
| `index++;` | |
| `if (found)` | |
| `return index;` | |
| `else` | |
| `return -1;` | |
| `}` | |

As you can see, the first method in Table 9.1 uses a while loop with two conditions, one of which tests for the end of the array. The other tests for the detection of the target item. This version of the method requires a separate Boolean flag, as well as a trailing if-else statement to return the appropriate value. The method adheres to the structured loop exit principle, but at the cost of some complexity in the code. The second version of the method, by contrast, uses an embedded return statement to exit a for loop immediately upon finding the target value. If the target is not found, the loop runs to its structured termination, and a default of –1 is returned below the loop. The unstructured loop exit, thus, eliminates the need for a Boolean flag and a trailing if-else statement.

A sentinel-based loop is often used in situations where a series of input values must be processed. Table 9.2 shows two versions of a Java method that accepts integers from a scanner object and processes them. The sentinel value to terminate the process is –1.

## Table 9.2 Methods using structured and unstructured sentinel-based loop exits

| Structured Loop Exit | Unstructured Loop Exit |
| :--- | :--- |
| `void processInputs(Scanner s){` | `void processInputs(Scanner s){` |
| `int datum = s.nextInt();` | `while (true){` |
| `while (datum != -1){` | `int datum = s.nextInt();` |
| `process(datum);` | `if (datum == -1)` |
| `datum = s.nextInt();` | `break;` |
| `}` | `process(datum);` |
| `}` | `}` |

The first method in Table 9.2 shows why this problem is often called the loop and a half problem. To maintain a structured loop exit, a separate priming input statement must read the first datum above the loop. Another input statement is run at the bottom of the loop before the datum is tested for the sentinel value once more. The second version of the method eliminates the redundant input statement by placing the single input statement within a while (true) loop. The input statement is immediately followed by an if statement that tests for the sentinel. A nested break statement exits the loop if the sentinel is reached. Although this code includes an extra if statement, there is now just a single input statement, and the loop control condition is as simple as it could be. These examples will likely not end the GOTO debate; for an extended discussion, see Roberts [1995].

## 9.5 Exception Handling

So far, all the control mechanisms you have studied have been explicit. At the point where a transfer of control takes place, there is a syntactic indication of the transfer. For example, in a while-loop, the loop begins with the keyword while. In a procedure call, the called procedure with its arguments is named at the point of call. There are situations, however, where transfer of control is implicit, which means the transfer is set up at a different point in the program than that where the actual transfer takes place. At the point where the transfer actually occurs, there may be no syntactic indication that control will in fact be transferred.

Such a situation is exception handling, which is the control of error conditions or other unusual events during the execution of a program. Exception handling involves the declaration of both exceptions and exception handlers. An exception is any unexpected or infrequent event. When an exception occurs, it is said to be raised or thrown. Typical examples of exceptions include runtime errors, such as out-of-range array subscripts or division by zero. In interpreted languages, exceptions can also include static errors, such as syntax and type errors. (These errors are not exceptions for compiled languages, since a program containing them cannot be executed.) Exceptions need not be restricted to errors, however. An exception can be any unusual event, such as input failure or a timeout. An exception handler is a procedure or code sequence that is designed to be executed when a particular exception is raised and that is supposed to make it possible for normal execution to continue in some way. An exception handler is said to handle or catch an exception.

Exception handling was pioneered by the language PL/I in the 1960s and significantly advanced by CLU in the 1970s, with the major design questions eventually resolved in the 1980s and early 1990s. Today, virtually all major current languages, including C++, Java, Ada, Python, ML, and Common Lisp (but not C, Scheme, or Smalltalk) have built-in exception-handling mechanisms. Exception handling has, in particular, been integrated very well into object-oriented mechanisms in Python, Java, and C++, and into functional mechanisms in ML and Common Lisp. Also, languages that do not have built-in mechanisms sometimes have libraries available that provide them, or have other built-in ways of simulating them. Still, exception-handling techniques are often ignored when programming is taught and deserve more widespread use by working programmers.

In this chapter, we will use C++ as our main example for exception handling, with additional overviews of Ada and ML exceptions.

Exception handling is an attempt to imitate in a programming language the features of a hardware interrupt or error trap, in which the processor transfers control automatically to a location that is specified in advance according to the kind of error or interrupt. It is reasonable to try to build such a feature into a language, since it is often unacceptable for a program to allow the underlying machine or operating system to take control. This usually means that the program is aborted, or “crashes.” Programs that exhibit this behavior fail the test of **robustness**, which is part of the design criteria of security and reliability. A program must be able to recover from errors and continue execution.

Even in a language with a good exception mechanism, however, it is unreasonable to expect a program to be able to catch and handle every possible error that can occur. The reason is that too many possible failures can occur at too low a level—the failure of a hardware device, memory allocation problems, communication problems—all can lead to situations in which the underlying operating system may need to take drastic action to terminate a program, without the program being able to do anything about it. Such errors are sometimes referred to as **asynchronous** exceptions, since they can occur at any moment, not just in response to the execution of program code. By contrast, errors that a program can definitely catch are called **synchronous** exceptions and are exceptions that occur in direct response to actions by the program (such as trying to open a file, perform a particular calculation, or the like). User-defined exceptions can only be synchronous (since they must be raised directly in program code), but predefined or library exceptions may include a number of asynchronous exceptions, since the runtime environment for the language can cooperate with the operating system to allow a program to trap some asynchronous errors.

It is helpful in studying exception-handling mechanisms to recall how exceptions can be dealt with in a language without such facilities. Exception conditions in such languages have to be found before an error occurs, and this assumes it is possible to test for them in the language. One can then attempt to handle the error at the location where it occurs, as in the following C code:

```
if (y == 0)
    handleError("denominator in ratio is zero");
else
    ratio = x / y;
```

Or, if the error occurs in a procedure, one can either pass an error condition back to the caller, as in the C code

```
enum ErrorKind {OutOfInput, BadChar, Normal};
...
ErrorKind getNumber ( unsigned* result )
{
    int ch = fgetc(input);
    if (ch == EOF) return OutOfInput;
    else if ( !isdigit(ch)) return BadChar;
    // continue to compute */
    ...
    *result = ... ;
    return Normal;
}
```
