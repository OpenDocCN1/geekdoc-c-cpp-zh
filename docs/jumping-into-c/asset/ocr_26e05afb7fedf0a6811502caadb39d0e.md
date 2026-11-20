exception hierarchy allows you to write code that can handle a variety of errors in a single catch block. For example, all input and output errors might inherit from a class called IOException, thereby allowing all IO exceptions to be handled as a single unit—while in specific cases where different subclasses need different handling, the code can still catch specific subclasses of IOException.

The standard superclass exception for native C++ constructs in the standard library is std::exception. You do not have to define your own exception hierarchy with this as the parent class, but if you are using the standard library it would make sense to use std::exception as a common base class so that you can use it to catch all exceptions thrown in your program—both by the standard library and by your own code.

# Throw specifications

Okay, so you can throw an exception when you reach an error, and you can catch an exception if you know that a function will fail. But how do you know whether a function will throw an exception, anyway? In C++, you can specify the exceptions that you expect your function might throw by using a **throw spec**. A throw spec is a list of exceptions, possibly empty, that appears at the end of your function declaration and your function definition.

In the header:

```
void canFail () throw (FileNotFoundException) ;
void cannotFail () throw () ;
```

In the cpp file:

```
void canFail () throw (FileNotFoundException)
{
     throw FileNotFoundException();
}

void cannotFail () throw ()
{
}
```

The problem with exception specifications is that **they are not checked at compile time**; they are only checked at run time. Even worse, if a function throws an exception that is not expected, your program may simply terminate immediately. This means that you can't truly rely on the exception specification being accurate, but you can definitely expect them to cause your program to crash. Some tools, such as PC-Lint <http://www.gimpel.com/html/pclt.htm>, provide compile time checking of exceptions and mitigate many of the issues that people have with exception specifications. In the new C++ standard, C++11, full exception specs have been deprecated, which means they are unlikely to continue as part of the language in the future.84

The net result of this is that you have to rely on the author of a function properly documenting the exceptions that the function can throw, and if you write a function that throws an exception, you need to document that your function throws an exception.

84 The specification maintains the ability to say that a function definitely does not throw an exception, which can sometimes improve performance.