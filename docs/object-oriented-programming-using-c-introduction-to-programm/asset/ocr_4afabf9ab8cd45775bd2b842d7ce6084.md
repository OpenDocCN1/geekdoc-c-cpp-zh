> It is easy to forget to type the closing curly brace to a function, especially if you have typed many statements since typing the opening brace. Therefore, many programmers recommend typing the closing curly brace immediately after you type the opening one. Then you can go back and insert needed statements between them.

# TWO TRUTHS AND A LIE: GETTING STARTED IN THE C++ PROGRAMMING ENVIRONMENT

+   1. A runnable, or executable, program needs the object code as well as code from any outside sources (other files) to which it refers; the process of integrating these outside references is called linking.
+   2. A C++ program with errors or warnings will not execute; you must eliminate all error messages before you can run the program.
+   3. Every statement within every C++ program is contained in a function; each function has a header and a body.

> This true statement is #2. A C++ program will not execute if it contains errors. A program with warnings might execute, but it will not produce correct results.

# WORKING WITH VARIABLES AND THE const QUALIFIER

Boolean variables. You also provide identifiers for C++ functions, structures, and classes.

In C++, you must provide a name, also called an identifier, to each variable before you can use it. The ability to use identifiers is a key feature of all modern programming languages: without them, you would need to memorize a value's computer memory address. Just as it is easier for you to remember that the President of the United States lives in the White House than it is to remember its street address, it is also easier to remember a descriptive identifier than it is to remember a memory address.

There is an art to selecting appropriate identifiers. In Chapter 8, you will learn more about style issues in C++ programs.

Identifiers for C++ variables can include letters, numbers, and underscores, but must begin with a letter or underscore. No spaces or other special characters are allowed within a C++ variable name. Age, lastName, tax_2010, ready2go, salary, Salary, and SALARY are all valid identifiers. Note that salary, Salary, and SALARY could all be used within the same C++ function without conflict because C++ is case-sensitive. (However, using multiple identifiers whose only difference is the case of some of the letters would be confusing and is not recommended.) C++ programmers typically use all lowercase letters for variable names, or else capitalize only the first letter of each new word (after the first word) in a variable name, as in lastYearGross.

Keywords are also called reserved words.

> Beginning an identifier with a lowercase letter and capitalizing subsequent words within the identifier is a style known as camel casing. An identifier such as lastName resembles a camel because of the “hump” in the middle.

Every programming language contains a few vocabulary words, or keywords, that you need in order to use the language. A C++ keyword cannot be used as a variable name. Common C++