```
throw;
}
statement5;
```

Answer the following questions:

+   - Will statement5 be executed if the exception is not caught?
+   - If the exception is of type Exception3, will statement4 be executed, and will statement5 be executed?

# 16.9 Exception Specification

You can declare potential exceptions a function may throw in the function header.

An exception specification, also known as throw list, lists exceptions that a function can throw. So far, you have seen the function defined without a throw list. In this case, the function can throw any exception. So, it is tempting to omit exception specification. However, this is not a good practice. A function should give warning of any exceptions it might throw, so that programmers can write a robust program to deal with these potential exceptions in a try-catch block.

The syntax for exception specification is as follows:

```
returnType functionName(parameterList) throw (exceptionList)
```

The exceptions are declared in the function header. For example, you should revise the check function and the Triangle constructor in Listing 16.13 to specify appropriate exceptions as follows:

```
void check(double side) throw (NonPositiveSideException)
{
   if (side <= 0)
      throw NonPositiveSideException(side);
}

Triangle(double side1, double side2, double side3)
   throw (NonPositiveSideException, TriangleException)
{
   check(side1);
   check(side2);
   check(side3);

   if (!isValid(side1, side2, side3))
      throw TriangleException(side1, side2, side3);

   this->side1 = side1;
   this->side2 = side2;
   this->side3 = side3;
}
```

Function check declares that it throws NonPositiveSideException and constructor Triangle declares that it throws NonPositiveSideException and TriangleException.

**Note**
Placing throw() after a function header, known as an empty exception specification, declares that the function does not throw any exceptions. If a function attempts to throw an exception, a standard C++ function unexpected is invoked, which normally terminates the program. In Visual C++, however, the empty exception specification is treated as if no exception list is present.