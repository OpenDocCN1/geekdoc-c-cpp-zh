The output of the statement:

```
cout << "The tab character is represented as \\'\\t\\'," << endl;
```

is:

The tab character is represented as '\t'

Note that the single quote can also be printed without using the escape sequence. Therefore, the preceding statement is equivalent to the following output statement:

```
cout << "The tab character is represented as '\t'\" << endl;
```

The output of the statement:

```
cout << "The string \"Sunny\" contains five characters," << endl;
```

is:

The string "Sunny" contains five characters.

> NOTE The Web site accompanying this text contains the C++ program that shows the effect of the statements in Example 2-26. The program is named Example2_26.cpp.

To use cin and cout in a program, you must include a certain header file. The next section explains what this header file is, how to include a header file in a program, and why you need header files in a program. Chapter 3 will provide a detailed explanation of cin and cout.

# Preprocessor Directives

Only a small number of operations, such as arithmetic and assignment operations, are explicitly defined in C++. Many of the functions and symbols needed to run a C++ program are provided as a collection of libraries. Every library has a name and is referred to by a header file. For example, the descriptions of the functions needed to perform input/output (I/O) are contained in the header file iostream. Similarly, the descriptions of some very useful mathematical functions, such as power, absolute, and sine, are contained in the header file cmath. If you want to use I/O or math functions, you need to tell the computer where to find the necessary code. You use preprocessor directives and the names of header files to tell the computer the locations of the code provided in libraries. Preprocessor directives are processed by a program called a preprocessor.