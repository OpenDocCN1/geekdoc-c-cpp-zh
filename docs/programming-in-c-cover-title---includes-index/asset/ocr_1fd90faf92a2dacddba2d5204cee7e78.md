may be required in the calling function for further processing. The best software engineering practices suggest the following:

+   1. The developed functions should be kept as general as possible so that they can be used in different situations.
+   2. Functions should generally be coded without involving any direct I/O operation (i.e. direct use of I/O functions like printf, scanf, getch, etc.). A function should receive inputs in the form of arguments and return the result of computations instead of directly printing it.
+   3. A function should behave like a 'black box' that receives inputs, and outputs the desired value.

The result of the computations performed inside the called function is returned to the calling function by using the return statement.

# 5.3.1.1.3.3.1 return Statement

The return statement is used to return the result of the computations performed in the called function and/or to transfer the program control back to the calling function. There are two forms of the return statement:

+   1. return;
+   2. return expression;

The important points about the return statement are as follows:

+   1. First form of the return statement, i.e. return:
+      a. This form of the return statement is used when a function does not return any value (i.e. inside void functions).
+      b. It cannot be used inside a function whose return type is not void.
+      c. It terminates the execution of the called function and transfers the program control back to the calling function without returning any value.
+   2. Second form of the return statement, i.e. return expression:
+      a. This form of the return statement returns the function's result along with the program control back to the calling function.
+      b. It cannot be placed inside the body of a void function and can only appear inside the body of a function whose return type is not void.
+      c. The expression following the keyword return in the return statement is known as the return expression.
+      d. The return expression can be an arbitrarily complex expression, and can even have function calls. For example, in the statement return n*fact(n-1);, the return expression consists of a call to the function fact.
+      e. The return expression is evaluated and the result of evaluation of the return expression is returned to the calling function along with the program control.
+      f. If the return type of a function and the type of the result of evaluation of a return expression are not the same, the result of evaluation of the return expression is implicitly type casted to the return type of the function, if they are compatible. If they are incompatible, there will be a compilation error. Consider Program 5-8 that makes use of a function to compute the area of a circle.