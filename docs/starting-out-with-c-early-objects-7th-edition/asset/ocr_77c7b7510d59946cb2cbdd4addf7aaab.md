try/catch construct. The general format of the try/catch construct is

![](bbox=[0.05, 0.1, 0.15, 0.18])

# Throwing and Handling Exceptions

```
try
{
  // code here calls functions or object member
  // functions that might throw an exception
  catch(parameter)
  {
  // code here handles the exception
  }
  // Repeat as many catch blocks as needed.
}
```

The first part of the construct is the try block. This starts with the key word try and is followed by a block of code executing any statements that might directly throw an exception or call functions that do so. The try block is immediately followed by one or more catch blocks, which are the exception handlers. A catch block starts with the key word catch followed by a set of parentheses containing the declaration of an exception parameter. For example here is a try/catch construct that can be used with the divide function:

```
try
{
  quotient = divide(num1, num2);
  cout << "The quotient is " << quotient << endl;
}
catch (char* exceptionString)
{
  cout << exceptionString;
}
```

Because the divide function throws an exception whose type is a string, there must be an exception handler with a catch block whose exception parameter is type char*. When the catch block shown catches the error message in the exceptionString parameter, then displays it with cout.

Now let's look at an entire program to see how try, throw, and catch work together. In the first sample run of Program 15-1, valid data