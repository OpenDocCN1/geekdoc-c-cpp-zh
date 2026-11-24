
In the world of software, an **exception** is an unusual event, often an error, that requires special processing. A section of program code that provides the necessary special processing is called an **exception handler**. When a section of code announces that an exception has occurred, it is said to **throw** (or **raise**) an exception, hoping that another section of code (the exception handler) will **catch** the exception and process it. If no exception handler exists for that particular exception, the entire program terminates with an error message.

- **Exception** An unusual, often unpredictable event, detectable by software or hardware, that requires special processing; also, in C++, a variable or class object that represents an exceptional event.
- **Exception handler** A section of program code that is executed when a particular exception occurs.
- **Throw (raise)** To signal the fact that an exception has occurred.
- **Catch** To process a thrown exception. (The catching is performed by an exception handler.)

Let’s look now at the mechanisms C++ provides for throwing and catching exceptions.

## The throw Statement

In C++, the term “exception” not only has the general meaning of an unusual event, but also has a more specific meaning: a variable or class object that represents such an event. To throw (raise) an exception, the programmer uses a **throw** statement, whose syntax is as follows:

```
throw Expression ;
```

In the **throw** statement, Expression can be a value or a variable of any data type, either built in or user defined. Let’s look at three examples of **throw** statements. Here is Example 1: **throw 5**;

In this example, we throw an exception of type **int** with the expectation that one or more exception handlers wants to catch an exception of type **int** (we see how this is done in the next section).

In Example 2, we throw an exception of type **string**, the standard library class:

```
string str = "Invalid customer age";
throw str;
```

Example 3 throws an exception of a class type that we define ourselves:

```
class SalaryError
{
    // Member list is empty
};
SalaryError sal;
throw sal;
```

In Example 3, observe how we first declare a class object named `sal` and then throw that object.

More commonly, C++ programmers do the following:

```
class SalaryError
{
    // Member list is empty
};
throw SalaryError();
```

In this code, the **throw** statement creates an anonymous (unnamed) object of type `SalaryError` by explicitly calling its default constructor (signified by the empty argument list) and then passes this anonymous object to an exception handler. It would be a syntax error to leave off the parentheses: **throw SalaryError; // Invalid**

The reason is that the syntax for the **throw** statement requires an expression, not the name of a data type.

Finally, notice in the syntax template that Expression is optional. We discuss later what happens if the **throw** expression is absent.

## The try-catch Statement

If one part of a program throws an exception, how does another part of the program catch the exception and process it? The answer is by using a try-catch statement, which has the following form:

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1131_0.png)

The syntax of FormalParameter is as follows:

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1131_1.png)

(In the latter syntax template, the three dots are literally three periods that are typed into the program.)

As the first syntax template shows, the **try-catch** statement consists of a try-clause followed by one or more catch-clauses. The try-clause consists of the reserved word **try** and a block (a pair of brackets { }) enclosing any number of statements. Each catch-clause consists of the reserved word **catch**, a single parameter declaration enclosed in parentheses, and a block. Each catch-clause is, in fact, an exception handler.

When a statement or group of statements in a program might result in an exception, we enclose them in a try-clause. For each type of exception that can be produced by the statements, we write a catch-clause (exception handler). Here is an example of a **try-catch** statement involving the three types of exceptions (**int**, **string**, and **SalaryError**) discussed previously with the **throw** statement:

```
try
{
   :     // Statements that process personnel data and may throw
   :     // exceptions of type int, string, and SalaryError
}
catch(int)
{
   :     // Statements to handle an int exception
}
catch(string s)
{
   cout << s << endl; // Prints "Invalid customer age"
   :     // More statements to handle a string exception
}
catch(SalaryError)
{
   :     // Statements to handle a salary error
}
```

The **try-catch** statement is meant to sound like a coach telling a gymnast, “Go ahead and try this flip; I’ll catch you if you fall.” In our case, we tell the computer to try executing some operations that might fail, and then we provide code to catch the potential exceptions.

## Execution of try-catch

Execution of the preceding **try-catch** statement works as follows. If none of the statements in the try-clause throws an exception, control transfers to the statement following the entire **try-catch** statement. That is, we try some statements, and if everything goes according to plan, we just continue with the succeeding statements. However, if an exception is thrown by a statement in the try-clause, control immediately transfers to the appropriate exception handler (catch-clause). Note that control jumps directly from whatever statement caused the exception to the exception handler. If there are statements in the try-clause following the one that caused the exception, they are skipped. When control reaches the exception handler, statements to deal with the exception are executed. If these statements do not cause any new exceptions and do not transfer control elsewhere (as with a return statement), then control passes to the next statement following the entire try-catch structure.

## Formal Parameters in Exception Handlers

When an exception is thrown, how does the computer know which of several exception handlers is appropriate? It looks at the data type of the formal parameter declared in each handler and selects the first one whose data type matches that of the thrown exception. A formal parameter consisting solely of an ellipsis (three dots or periods), as shown earlier in the syntax template for FormalParameter, is a “wild card”—it matches any exception type. Because the computer searches the exception handlers for a matching parameter in sequential or “north to south” order, a final exception handler with an ellipsis parameter serves as a “catch-all” handler for any exception whose type hasn’t been listed:

```
try
{
    :      // Statements that may throw an exception
}
catch(Type1)
{
    :      // Handle a Type1 exception
}
catch(Type2)
{
    :      // Handle a Type2 exception
}
catch(...) // Catch-all handler
{
    cout << "Panic! Unexpected exception." << endl;
    :      // Statements to deal with this situation
}
```

Note that the “north to south” search for a matching parameter type requires us to place the catch-all handler last. If we placed it first in the structure, it would trap every exception, and the remaining handlers would be ignored.

Another issue related to formal parameters in exception handlers is this: Should the parameter declaration include a name for the parameter? (If you look at the syntax template for FormalParameter, you’ll see that the parameter’s data type is required but its name is optional.) In fact, the parameter’s name is needed only if statements in the body of the exception handler use that variable. In our earlier example of catching int, string, and SalaryError exceptions, the parameter lists for the first and third exception handlers contain data type names only. In contrast, the parameter list for the second handler specifies string s because the body of that handler uses the statement cout << s << endl; // Prints "Invalid customer age" to print the message contained in s.

Finally, we must address a very important issue in the programming of exceptions: the data types of the exceptions themselves. In our int, string, and SalaryError example, we used all three exception types simply to demonstrate the possibilities for the programmer and to show how exception handlers are written to catch exceptions of these types. In practice, exceptions of built-in types (int, float, and so on) and even of class string have limited usefulness. If a try-clause throws several exceptions of type int with different integer values, then an exception handler receiving an int value becomes complicated. It must include logic that tests the integer to determine exactly which kind of error occurred. Furthermore, statements such as throw 23;

```
throw SalaryError ();
```

Consequently, it is a better idea to use only user-defined classes (or structs) as exception types, defining one type for each kind of exception and using

```
class SalaryError // Exception class
{
};
class BadRange // Exception class
{
};
```

descriptive identifiers:

```
if (condition)
...
throw SalaryError ();
if (condition)
throw BadRange ();
```

With all of our example exception handlers, the parameter has been passed by value. This approach is sufficient for any of the standard types, and for the simple user-defined exception types that we use in this text. However, it is possible to develop exception classes that are quite complex, passing a considerable amount of information to a handler. These classes may also be part of an entire class hierarchy. In such cases, passing by reference will be more efficient, and will also avoid the slicing problems that can occur when a subclass of an exception is passed up to a level where only a parent class is defined.3
