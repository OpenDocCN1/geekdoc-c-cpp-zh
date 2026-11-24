
Note that the “north to south” search for a matching parameter type requires us to place the catch-all handler last. If we placed it first in the structure, it would trap *every* exception, and the remaining handlers would be ignored.

Another issue related to formal parameters in exception handlers is this: Should the parameter declaration include a name for the parameter? If you look at the syntax template for FormalParameter, you’ll see that the parameter’s data type is required but its name is optional. In fact, the parameter’s name is needed only if statements in the body of the exception handler use that variable. In our earlier example of catching int, string, and SalaryError exceptions, the parameter lists for the first and third exception handlers contain data type names only. In contrast, the parameter list for the second handler specifies string s because the body of that handler uses the statement

```
cout << s << endl; // Prints "Invalid customer age"
```

to print the message contained in s.

Finally, we must address a very important issue in the programming of exceptions: the data types of the exceptions themselves. In our int, string, and SalaryError example, we used all three exception types simply to demonstrate the possibilities for the programmer and to show how exception handlers are written to catch exceptions of these types. In practice, exceptions of built-in types (int, float, and so on) and even of class string have limited usefulness. If a try-clause throws several exceptions of type int with different integer values, then an exception clause receiving an int value becomes complicated. It must include logic that tests the integer to determine exactly which kind of error occurred. Furthermore, statements such as

```
throw 23;
```

are much less readable and self-documenting than statements such as

```
throw SalaryError();
```

Consequently, it is a better idea to use only user-defined classes (or structs) as exception types, defining one type for each kind of exception and using descriptive identifiers:

```
class SalaryError // Exception class
{};
class BadRange // Exception class
{};
if (condition)
    throw SalaryError();
...
if (condition)
    throw BadRange();
```

With all of our example exception handlers, the parameter has been passed by value. This approach is sufficient for any of the standard types, and for the simple user-defined exception types that we use in this text. However, it is possible to develop exception classes that are quite complex, passing a considerable amount of information to a handler. These

![](img/072322c3be4443731901ac3fb2a79d1a_881_0.png)

classes may also be part of an entire class hierarchy. In such cases, passing by reference will be more efficient, and will also avoid the slicing problems that can occur when a subclass of an exception is passed up to a level where only a parent class is defined.³

## Nonlocal Exception Handlers

In our discussion so far, we have assumed that a throw statement is physically located within the try-catch statement that is intended to catch the exception. In that case, if the exception is thrown, control transfers to the catch-clause with the corresponding data type.

In C++ programs, it is actually more common for the throw to occur inside a function that is called from within a try-clause, as shown with functions Func3 and Func4 in FIGURE 16.1. At run time, the computer first looks for a catch within Func4. When it fails to find one, it causes Func4 to return immediately and pass the exception back to its caller, Func3. The computer then looks around the point where Func4 was called, finds an appropriate catch-clause, and executes the catch. As you can see in Figure 16.1, the exception was thrown in Func4, but the exception handler is nonlocal (it is found in the calling function, Func3).

Suppose that there was no matching catch-clause in Func3 in Figure 16.1. Then Func3 would return immediately and pass the exception back to its caller, perhaps Func2. This process is like the child's game of “Hot Potato.” Each function that doesn’t know how to deal with the problem passes the potato (the exception) back to the previous function. This sequence of returns continues working its way back through the chain of function calls until either a matching exception handler is found or control reaches main. If main fails to catch the exception (a situation known as an uncaught exception), the system terminates the program and displays a relatively unhelpful message like “Abnormal program termination.” FIGURE 16.2 illustrates this process.

### (a) Function Func1 has a handler for ErrType

### (b) No function has a handler for ErrType

![](img/072322c3be4443731901ac3fb2a79d1a_882_0.png)

![](img/072322c3be4443731901ac3fb2a79d1a_882_1.png)

FIGURE 16.2 Exception Handling Over Multiple Levels of Function Calls

Even if a throw statement is physically present in the try-clause of a try-catch, if there is no matching exception handler in that try-catch statement, the result is the same as we have just described—namely, the enclosing function returns immediately and passes the exception back up the calling chain.

You may wonder why C++ programs typically use nonlocal exception handlers. The reason lies at the very heart of exception handling, no matter which programming language is used. The fundamental purpose of exceptions is to allow one part of a program to report an error to another part of the program if the error cannot be handled locally. When one function calls another function, the two generally exhibit a master-slave relationship. The master (the calling function) tells the slave (the called function) to do something for it. If the slave encounters an exceptional situation, it may not have enough information about the “outside world” to know how to recover from the error. As a consequence, the slave gives up and simply reports the error to the master by throwing an exception. If the master knows how to recover from the error, it catches the exception with an exception handler; otherwise, it passes the exception back to its own master, and so on. Often, the exception must be passed all the way back to main before a decision can be made as to whether to terminate the program or to recover from the error and continue executing.

## Rethrowing an Exception

We have been using throw statements of the following form:

```
throw SalaryError();
```

The syntax template for the throw statement, presented earlier in this chapter, shows that we use the word throw, followed optionally by an expression. Therefore, the throw expression may be omitted, as in

```
throw;
```

This statement is used within an exception handler that has caught an exception and performed some actions, and then wishes to pass the exception along to its caller (rethrow the exception) for further processing. Here is an example:

```
void WriteToFile( parameters )
{
   :  // Open a file for output
   try
   {
      while (condition)
      {
         DoSomething(arguments);  // May throw a BadData exception
         :                        // Write to output file
      }
   }
   catch ( BadData )
   {
      :   // Write message to output file and close it
      throw;  // Rethrow the exception
   }
   :   // Continue processing and close the output file
}
```

Rethrowing an exception is C++’s way of allowing partial exception handling. In the preceding code, the catch-clause handles the BadData exception partially (by writing an error message to the file and closing it) and then returns, rethrowing the exception up the chain of function calls until it is caught.

What will happen in this code if we deleted the throw statement? What would happen if we changed throw to return? An Exam Preparation exercise at the end of this chapter asks you to consider these questions.

## Standard Exceptions

Not all exceptions are defined by you as a C++ programmer. Several exception classes are predefined in the C++ standard library and are thrown either by C++ operations or by code that is supplied in standard library routines.

### Exceptions Thrown by the Language

Certain C++ operations throw exceptions if errors occur during their execution. These operations are new, dynamic_cast, typeid, and something called an exception specification. The last three are not covered in this book; instead, we discuss only the new operator here. If you did not read the coverage of dynamic allocation of data in Chapter 14, you may want to skip this discussion.

In Chapter 14, we said that the new operator obtains a chunk of memory from the free store (heap) and returns a pointer to (the address of) the beginning of that chunk. For example, the code

```
int* intPtr;
intPtr = new int[1000];
```

Creates a 1000-element int array on the free store and assigns the base address of the array to intPtr. We also said that if the system has run out of space on the free store, execution of new causes the program to terminate with an error message. Now that we know about exceptions, we can describe more completely what happens. If the new operator finds that the free store is exhausted, it throws an exception of type bad_alloc, a C++ class that is predefined in the standard library. If this exception is not caught by any exception handler, then—as with any uncaught exception—the program halts with a generic message such as “Abnormal program termination.” Alternatively, our program could catch the exception and take some corrective action (or at least display a more specific error message). For example, we might write the following code in our main function:

```
float* arr;
try {
    arr = new float[50000];
} catch(bad_alloc) {
    cout << "*** Out of memory. Can't allocate array." << endl;
    return 1; // Terminate the program
} // Continue. Allocation succeeded
```

Notice the return statement in this exception handler. This statement will terminate the program only if it is in the main function. If we want the preceding code to be located in some other function, we must change the return statement to something else. For example, we could rethrow the bad_alloc exception to a higher-level function or throw a new exception (naming it, say, OutOfMem) for a higher-level function to catch.

### Exceptions Thrown by Standard Library Routines

The C++ standard library is really two libraries: facilities inherited from the C language (called the C library) and facilities designed specifically for C++. In general, header files beginning with the letter “c”—cmath and cctype, for example—are found in the C library, and other header files are specific to C++. The C library doesn’t throw exceptions. Instead, it uses a global integer errno that is a nonzero value after an error occurs in a library routine.
