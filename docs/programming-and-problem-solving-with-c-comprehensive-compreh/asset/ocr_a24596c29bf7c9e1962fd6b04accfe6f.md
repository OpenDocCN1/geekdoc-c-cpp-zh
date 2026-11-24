parameter lists for the first and third exception handlers contain data type names only. In contrast, the parameter list for the second handler specifies string s because the body of that handler uses the statement cout << s << endl; // Prints "Invalid customer age" to print the message contained in s.

Finally, we must address a very important issue in the programming of exceptions: the data types of the exceptions themselves. In our int, string, and SalaryError example, we used all three exception types simply to demonstrate the possibilities for the programmer and to show how exception handlers are written to catch exceptions of these types. In practice, exceptions of built-in types (int, float, and so on) and even of class string have limited usefulness. If a try-clause throws several exceptions of type int with different integer values, then an exception handler receiving an int value becomes complicated. It must include logic that tests the integer to determine exactly which kind of error occurred. Furthermore, statements such as throw 23;

```
throw SalaryError ();
```

Consequently, it is a better idea to use only user-defined classes (or structs) as exception types, defining one type for each kind of exception and using

```
class SalaryError // Exception class
{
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