
When an object-oriented program detects an error within a function, the function should send an error object to the calling function, or throw an exception. A throw resembles a return statement in a function, except that the execution of the program does not continue from where the function was called. It also resembles an exit() call, except that control does not have to be returned to the operating system. Instead, when you throw an exception, control continues at a new program location chosen by the programmer where the program can catch, or receive, the exception that was thrown.

You throw an exception by using the keyword throw followed by any C++ object, including an object that is a built-in scalar type, such as an int or a double; a nonscalar type, such as a string or numeric array; or even a programmer-defined object such as an Employee or a Student. As you will see later in this chapter, frequently, you will want to throw objects that you derive from the built-in exception class.

For example, if you write a getUserNumber() function in which a negative userEntry represents an error condition, then you can throw an error message exception that is a string, as shown in Figure 12-2.

```
int getUserNumber()
{
   int userEntry;
   const string MSG = "Invalid entry";
   cout << "Enter a positive value ";
   cin >> userEntry;
   if(userEntry < 0)
      throw(MSG);
   return userEntry;
}
```

Figure 12-2 Function that throws an exception

In the getUserNumber() function in Figure 12-2, if userEntry is negative, then a string is thrown (in the shaded statement) and the execution of the function is finished. Therefore, only valid (that is, non-negative) entries cause the function to continue to execute all the way through the return statement. The string that is thrown is not “returned” from the getUserNumber() function; the function has an int return type and so can return only an int. The getUserNumber() function concludes in one of two ways: either the error message string is thrown or the userEntry integer is returned.

A function can contain any number of throw statements. Assume, for example, that you need one error message if a value is negative, but a different error message if a value is greater than 9. The function in Figure 12-3 throws two different error messages, based on a userEntry.

## HANDLING EXCEPTIONS

```
int getPositiveSingleDigit()
{
   int userEntry;
   const int LOW = 0;
   const int HIGH = 9;
   const string MSG1 = "Value is negative";
   const string MSG2 = "Value is too high";
   cout << "Enter a single-digit positive value ";
   cin >> userEntry;
   if(userEntry < LOW)
      throw(MSG1);
   if(userEntry > HIGH)
      throw(MSG2);
   return userEntry;
}
```

Figure 12-3 Function that throws one of two exceptions

The shaded statements in Figure 12-3 each throw a string, one if the value entered is too low and a different one if it is too high. Not only can a function make multiple throws, but it also can make throws of different types. Assume you need a function that throws an error message if userEntry is negative, but throws the actual value entered if the user enters a number greater than 9. The getPositiveSingleDigit() function in Figure 12-4 accomplishes this goal. One shaded throw statement throws a string; the other throws an integer.

```
int getPositiveSingleDigit()
{
   int userEntry;
   const int LOW = 0;
   const int HIGH = 9;
   const string ERROR_MSG = "Negative number";
   cout << "Enter a single-digit positive value ";
   cin >> userEntry;
   if(userEntry < LOW)
      throw(ERROR_MSG);
   if(userEntry > HIGH)
      throw(userEntry);
   return userEntry;
}
```

Figure 12-4 Function that throws one of two exceptions of different types

When you use the version of the getPositiveSingleDigit() function shown in Figure 12-4, if the user enters a value between 0 and 9 inclusive, the actual value is returned to the calling function when the function ends. If the user enters a negative number, the string message “Negative number” is thrown. If the user entry is greater than 9, the actual number that the user entered is thrown. This does not mean that the multi-digit number is returned to the calling function; only values between 0 and 9 are returned to the calling function, which presumably continues using the value. Instead, any value that is 10 or greater is thrown, or sent, to a different location where it can be caught.

At this point, throwing an exception does not appear to have any advantages over simply exiting a function when an error occurs. When you learn to catch exceptions later in this chapter, you will be able to appreciate more fully the advantages of object-oriented exception handling.

## TWO TRUTHS AND A LIE: THROWING EXCEPTIONS

- 1. An exception is an object that contains information that is passed from the place where a problem occurs to another place that will handle the problem.
- 2. In C++, an exception object can be of any data type, including a scalar or class type.
- 3. In C++, a function can only throw an object that has the same type as the function’s return type.

## USING TRY BLOCKS

When a function might cause an exception, and therefore includes a statement that throws an exception, the call to the potentially offending function should be placed within a try block. A try block consists of one or more statements that the program attempts to execute, but which might result in thrown exceptions. You want to place a function call in a try block when the function might throw an exception, because placing it in a try block allows you to handle, or “take care of,” the problem that caused the exception.

Some programmers say that placing curly braces around the code under exception inspection

A try block includes the following components:

- the keyword try
- an opening curly brace
- the statements that are tried
- a closing curly brace

For example, Figure 12-5 shows a main() function that calls the getUserNumber() function from Figure 12-2—the one that throws a string message if the user’s value is negative. In this case, the function call is contained in the only statement within the shaded try block, but any number of statements could be placed within the block. When an if, for, or while block contains just one statement, curly braces are not required around the contained statement. With a try block, however, you must include the curly braces, even if only one statement is tried.

```
int main()
{
    int value;
    try
    {
        value = getUserNumber();
    }
    cout << "Data entry value is " << value << endl;
    // rest of the program goes here
}
```

**DON'T DO IT**
This program is not complete. You cannot have a try without a catch. You will learn about catch blocks in the next section of this chapter.

Figure 12-5 Incomplete main() function containing a try block

39 Programmers refer to the scenario where no errors occur during program execution as no exceptions are thrown as the “sunny day” case.

38 If a function throws an exception, but the function call has not been placed in a try block, then the program terminates.

In Figure 12-4, the call to the getUserNumber() function occurs within the shaded try block. When the function executes, if the userEntry is valid, then no exception is thrown, and main() executes to the end, using the valid value returned by the getUserNumber() function.

The main() function in Figure 12-5 is incomplete, however. If the getUserNumber() function throws an exception, you want to be able to handle the exception; you handle a thrown exception by catching it.

## TWO TRUTHS AND A LIE: USING TRY BLOCKS

- 1. A try block consists of one or more statements that are guaranteed to throw exceptions when executed.
- 2. You want to place a function call in a try block when the function might throw an exception, because placing it in a try block allows you to handle the problem that caused the exception.
- 3. When a try block contains just one statement, you still must enclose the statement in curly braces.

The lie is statement #1. A try block consists of one or more statements that might throw exceptions, not statements that execute when an exception occurs.

## CATCHING EXCEPTIONS

To handle a thrown object, you include one or more catch blocks in your program immediately following a try block. A catch block contains statements that execute when an exception is thrown and includes the following components:

- the keyword catch
- a single parameter in parentheses
- an opening curly brace
- one or more statements that describe the exception action to be taken
- a closing curly brace
