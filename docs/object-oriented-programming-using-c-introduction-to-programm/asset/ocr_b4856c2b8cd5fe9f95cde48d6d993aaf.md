Depending on your compiler, you might have to use an #include<exception> statement at the top of your file to use exception objects.

The category of exceptions known as logic_errors are errors in preconditions of some operation, such as passing an invalid value to a function. The category known as runtime_errors include problems that occur during program execution. For example, an overflow_error occurs when the result of an arithmetic operation is larger than the largest number that can be stored on a computer. You will learn more about the other exception types as you continue to study C++, but in brief:

+   - A bad_alloc exception occurs when you attempt to allocate additional memory and an insufficient amount exists.

+   - The dynamic_cast operator converts pointers from parent to child types. A bad_cast exception occurs when a dynamic_cast to a reference type fails.

+   - A bad_exception is generated if you rethrow an exception from within an unexpected handler. You will learn about rethrowing exceptions later in this chapter.

+   - The typeid operator returns information about an object's data type. A bad_typeid exception is generated if you attempt to apply the typeid operator to a null expression.

You want to understand what these built-in exception types do in a general way so that when you extend the types to create your own exception classes you can choose the most appropriate type from which to inherit. The reason you want to extend from the appropriate type is so that your exceptions can be caught with others like themselves. For example, if you create an exception class that extends logic_error, then when your exception type is thrown, it will be caught in the same place that other logic_errors are caught.

# AN EXAMPLE OF AN AUTOMATICALLY THROWN logic_error

The group of exceptions that are logic_error exceptions include problems that occur because of errors in program logic. For example, the string class in the Standard Library contains a number of useful functions for working with strings. One of them, the substr() function, throws an out_of_range exception (a child of logic_error) when it receives an invalid parameter. The function extracts part of a string by using two parameters, a starting point and a length, and returns a substring from the original. For example, if a string named alpha contains "abcdefg" then the value of alpha.substr(2, 3) is "cde" because three characters are extracted starting with "c" which is in position 2 ("a" is in position 0). However, if the starting position parameter indicates a position beyond the length of the string object being used, then substr() throws a built-in exception.

> You first learned about the string class in Chapter 5.

Figure 12-14 shows a program in which the objective is to insert a dash as the fourth position in a telephone number that has no dashes. The user is prompted to enter a phone number. Then two substrings are extracted—the first three characters and the last four characters, so that a dash can be placed between them. Figure 12-15 shows a typical execution of the program in which all goes well. Figure 12-16 shows what happens when a user enters a phone