application.

+   8. Programming Problem 5 in Chapter 7 asked you to write a program to input a time in numeric form and print it in English. Rewrite the program to check for entry of erroneous times in the input function, and throw an exception that is handled by the caller.

# Case Study Follow-Up

+   1. Complete the test plan for the Problem-Solving Case Study such that the three exceptions are called as specified in the “Testing” section.

+   2. Catch the RowOverflow exception in the Aircraft class. If a row is full, find a seat in another row and put the passenger there. Continue with the processing. Note that if one person is moved, another row may then be full. Thus passengers may be shifting out of their assigned row, but as long as there are only 8 passengers, all will find a seat. (Hint: You will have to put a try statement in InsertPassenger.)

+   3. Consider the exception TooHeavy. Is there any reasonable action that the program could take to solve the situation rather than causing the plane to not fly? Discuss your answer.

+   4. Consider the exception CofGWrong. Is there any reasonable action that the program could take to solve the situation rather than causing the plane to not fly? Discuss your answer.

+   1. Once a template function is defined, an additional definition, called an explicit specialization, can be written that redefines the function for a specific type. This redefinition is preceded by template<>, and the heading of the function includes the type to appear in angle brackets following the function name. There is controversy in the C++ community about the use of explicit specializations, and their definition may change in a future version of the language. Thus we do not discuss them further here. Even so, you should be aware of the implications of seeing template followed by empty brackets, in case you encounter such code elsewhere.

+   2. For the increment and decrement operators, this syntax overloads their prefix (e.g., ++x) forms. Early C++ compilers did not allow overloading of the postfix (i.e., x++) forms of ++ and --. Newer compilers, however, support a heading of the form data.operator++(int dummy). Nothing is actually passed to the parameter dummy, and it automatically has the value 0. (The name of the parameter doesn’t have to be dummy; any identifier will work. The presence of this unused int parameter is just a syntactic trick to signal to the compiler that the function should be applied to the object to the left of the operator.

+   3. Hierarchies of exception classes also affect how we order catch clauses. An exception superclass in a catchclause matches any of its subclasses as well as itself. Thus, when a try-catch is used to catch exceptions at different levels of an exception class hierarchy, the catch-clauses should be ordered so that the lowest-level subclasses come first, and the top-level class comes last.