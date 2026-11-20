
The first two lines were produced by the program, and the last line indicates how you can end the execution and close the command-line window. I won't show this last line of output from other console examples but it's always there.

## Program Comments

The first two lines in the program are comments. Comments are an important part of any program, but they're not executable code — they are there to help the human reader. The compiler ignores all comments. On any line of code, two successive slashes (//) that are not contained within a text string (you'll see what text strings are later) indicate that the rest of the line is a comment. You can see that several lines contain comments.

There's another form of comment bounded by /* and */. For example, the first line of the program could have been written:

```
/* Ex2_01.cpp */
```

A comment using // covers only the portion of the line following the two successive slashes, whereas the /* ... */ form defines whatever is enclosed between the /* and the */ as a comment, and this can span several lines. For example, you could write:

```
/*
Ex2_01.cpp
A Simple Program Example
*/
```

All four lines are comments and are ignored by the compiler. If you want to highlight some particular comment lines, you can embellish them:

```
//******************************************
* Ex2_01.cpp *
* A Simple Program Example *
******************************************/
```

As a rule, you should always comment your programs comprehensively. The comments should be sufficient for another programmer, or you at a later date, to understand the purpose of the code and how it works. I will often use more detailed comments in examples than you would in a production program.

## The #include Directive — Header Files

Following the comments, you have an #include directive:

```
#include <iostream>
```

This is called a directive because it directs the compiler to do something — in this case, to insert the contents of the file, iostream, that is identified between the angled brackets, <>, into the program source file before compilation. The iostream file is called a header file because it's invariably inserted in another source file. iostream is part of the standard C++ library and contains the definitions necessary to allow you to use input and output statements. If you hadn't included iostream into the program, it wouldn't compile, because you use output statements in the program that depend on definitions in this file. There are many different standard header files that cover a wide range of capabilities. You'll see more of them as you progress through the language facilities.

The name of the file to be inserted by an #include directive does not have to be written between angled brackets. It can be between double quotes, thus:

```
#include "iostream"
```

The difference between this and the preceding version is the places where the compiler will look for the file. If you write the header filename between double quotes, the compiler first searches the directory that contains the source file in which the directive appears. If the header file is not there, the compiler searches the directories containing the standard header files.

When the filename is enclosed between angled brackets, the compiler only searches the directories containing the standard header files. Thus, when you want to include a standard header in a source file, placing the name between angled brackets ensures it will be found more quickly. When you are including other header files, typically ones that you create yourself, place the name between double quotes; otherwise, the files will not be found at all.

An #include directive is one of several preprocessor directives, and I'll be introducing more of these as you need them. The editor highlights preprocessor directives in blue in the edit window. Preprocessor directives are commands executed by the preprocessor phase of compilation that executes before your code is compiled into object code, and they generally act on your source code in some way. They all start with the # character.

## Namespaces and the Using Declaration

As you saw in Chapter 1, the standard library is an extensive set of routines that carry out many common tasks, such as dealing with input and output and performing basic mathematical calculations. There are a large number of these routines as well as other kinds of things that have names in the standard library so it is possible that you might accidentally use a name for your own purposes that is already used in the library. A namespace is a mechanism for minimizing the risk of inadvertently using duplicate names. It does this by associating a given set of names, such as those from the standard library, with a sort of family name, which is the namespace name.

Every name that is defined in code within a namespace has the namespace name associated with it. The standard library facilities are defined within a namespace with the name std, so every item from the standard library has its own name, plus the namespace name, std, as a qualifier. The full names for cout and endl from the standard library are std::cout and std::endl; you saw these in action in Chapter 1. The two colons that separate the namespace name from the entity name form an operator called the scope resolution operator. I'll discuss other uses for this operator later in the book. Using full names in a program can make the code look a bit cluttered, so it would be nice to have the option to use simple names, unqualified by the namespace name, std. The two lines in our program following the #include directive for iostream make this possible:

```
using std::cout;
using std::endl;
```

These are using declarations. They tell the compiler that you intend to use the names cout and endl from the namespace std without specifying the namespace name. The compiler assumes that wherever you use cout subsequent to the first using declaration, you mean std::cout. The name cout represents the standard output stream that corresponds to the command line and the name endl represents the newline character and flushes the output buffer. You learn more about namespaces a little later in this chapter, including how you define your own namespaces.

> WARNING Be careful with using declarations in header files, especially when the header files are included into several other source files. In header files you should avoid placing using declarations at global scope because they will apply within any source file that includes the header file.

## The main() Function

The main() function in the example consists of the function header defining it as main() plus everything from the first opening brace, {, to the corresponding closing brace, }. The braces enclose the executable statements in the function, which are referred to collectively as the body of the function.

As you'll see, all functions consist of a header that defines (among other things) the function name, followed by the function body that consists of a number of program statements enclosed between braces. The body of a function may contain no statements at all, in which case, it doesn't do anything.

A function that doesn't do anything may seem somewhat superfluous, but when you're writing a large program, you may map out the complete program structure in functions initially, but omit the code for many of the functions, leaving them with empty or minimal bodies. Doing this means that you can compile and execute the whole program with all its functions at any time and add detailed coding for the functions incrementally.

## Program Statements

Each program statement in the body of main() is terminated with a semicolon. It's the semicolon that marks the end of a statement, not the end of a line. Consequently, you can spread a statement over several lines when this makes the code easier to follow, and several statements can appear in a single line. The program statement is the basic unit for defining what a program does. This is a bit like a sentence in a paragraph of text, where each sentence stands by itself in expressing an action or an idea, but relates to and combines with the other statements in the paragraph in expressing a more general concept. A statement is a self-contained definition of an action that the computer is to carry out, but that can be combined with other statements to define a more complex action or calculation.

The action of a function is always expressed by a number of statements, each ending with a semicolon. Take a look at the statements in the example just written, just to get a feel for how it works. I will discuss each type of statement later in this chapter.

The first statement in the body of main() is:

```
int apples, oranges; // Declare two integer variables
```

This defines two variables, apples and oranges. A variable is a named bit of computer memory that you use to store data, and a statement that introduces the names of one or more variables is called a variable declaration. The int keyword indicates that the variables with the names apples and oranges are to store values that are whole numbers, or integers. Whenever you introduce the name of a variable into a program, you always specify what kind of data it will store, and this is called the type of the variable.
