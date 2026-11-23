# Summary

This chapter is itself a summary, which makes it hard to condense it to a few central points. Its purpose was to introduce you to the C++ programming language and give you a crash course in how to write simple programs in that language. This chapter focused on the low-level structure of the language, focusing on the concepts of expressions and statements, which together make it possible to define functions.

Important points in this chapter include:

+   In the 30+ years of its existence, the C++ programming language has become one of the most widely used languages in the world.

+   A typical C++ program consists of comments, library inclusions, program-level definitions, function prototypes, a function named `main` that is called when the program is started, and a set of auxiliary functions that work together with the main program to accomplish the required task.

+   Variables in a C++ program must be declared before they are used. Most variables in C++ are local variables, which are declared within a function and can only be used inside the body of that function.

+   A data type is defined by a domain of values and a set of operations. C++ includes several primitive types that allow programs to store common data values including integers, floating-point numbers, Booleans, and characters. As you will learn in later chapters, C++ also allows programmers to define new types from existing ones.

+   The easiest way to perform input and output operations in C++ is to use the `iostream` library. This library defines three standard streams that refer to the console: `cin` for reading input data, `cout` for writing normal program output, and `cerr` for reporting error messages. Console input is traditionally performed using the `>>` operator, as in the statement
+   
+   `cin >> limit;`
+   
+   which reads a value from the console into the variable `limit`. Console output uses the `<<` operator, as illustrated by the line
+   
+   `cout << "The answer is " << answer << endl;`
+   
+   which would display the value of `answer` on the console along with an identifying label. The `endl` value ensures that the next console output appears on a new line.

+   Expressions in C++ are written in a form similar to that in most programming languages, with individual terms connected by operators. A list of the C++ operators appears in Table 1-4 along with their precedence and associativity.