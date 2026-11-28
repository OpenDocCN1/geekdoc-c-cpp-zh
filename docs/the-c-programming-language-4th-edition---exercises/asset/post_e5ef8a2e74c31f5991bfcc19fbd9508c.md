
## Exercises

> *You cannot learn bicycling*
> *from a correspondence course.*
> *– anon*

Exercises for Bjarne Stroustrup: *The C++ Programming Language (4th Edition)*. Addison-Wesley ISBN 978-0321563842.
Corrections, suggested improvements, and more exercises are welcome.
This version of the exercises is dated May 12, 2013.

### X.1 Introduction

You can argue that programming is an art, a craft, a science, or even a branch of mathematics. In any case, it involves some practical skills that cannot be learned simply by reading a book. The skills have to be learned by trying to apply the principles and techniques learned from books, articles, lectures, etc.

This “appendix” contains exercises for the readers of TC++PL. They are sorted by chapter and within a chapter roughly by difficulty. The exercises are mainly of the write-a-program variety. Always write enough code for a solution to be compiled and run with at least a few test cases.

The exercises vary considerably in difficulty, so they are marked with an estimate of their difficulty. The scale is exponential so that if a (*1) exercise takes you ten minutes, a (*2) might take an hour, and a (*3) might take a day. The time needed to write and test a program depends more on your experience than on the exercise itself. A (*1) exercise might take a day if you first have to get acquainted with a new computer system in order to run it. On the other hand, a (*5) exercise might be done in an hour by someone who happens to have the right collection of programs handy. Many of the exercises marked (*1) and (*2) can be thought of as similar to the drills that musicians, athletes, and learners of a new natural language do to prevent unfamiliarity with simple subtasks from impeding the performance of more challenging tasks. They are not intellectual challenges in their own right.

Any book on programming in C can be used as a source of extra exercises for Part II (The basics; Chapters 6-15). Any book on data structures and algorithms can be used as a source of exercises for Parts III (Abstraction Mechanisms; Chapters 16-29) and IV (The Standard Library; Chapters 30-44).

I place this collection of exercises on the web because

- I do want to add another 80 pages to an already thick book.
- I want to add more exercises over the years.
- I hope readers will suggest improvements and new exercises so that eventually the set of exercises will be massive – more extensive and useful than I could make it on my own.

I cannot promise the numbering of exercises to be stable as I add exercises. I plan for relative stability after an initial period of major changes, but for now expect details of numbering to change.

### X.2 The Structure of This Book

The exercises for this chapter focus on the history and philosophy of C++. They mostly aim at an understanding of the rationale behind C++ facilities. Do not attempt these until you have a basic understanding of C++.

- [1] (*1) What does (*2.5) mean for an exercise?
- [2] (*2) Briefly describe the design aims of C++ and comment on the extent to which C++ meets those.
- [3] (*4) Write an essay: What can a good programming language do for you and what can’t you expect it to help with?
- [4] (*1) What are the main programming styles supported by C++?
- [5] (*2.5) List five language features offered by the 1985 version of C++, five features added by C++98, and finally five new features added by C++11. In each case, order the features in order of importance and for each feature write a sentence describing its role in programming.
- [6] (*3) Describe the difference between dynamic (run-time) and static (compile-time) type checking and outline the strengths and weaknesses of each.
- [7] (*1.5) List the major components of the C++ standard library.
- [8] (*1.5) List five libraries that you would have liked to be part of the standard.
- [9] (*1) List three (or more) advantages from having a library as part of the standard.
- [10] (*3) List 20 major real-world C++ applications.
- [11] (*2) From §1.3 pick five suggestions that to you looks most likely to help improve your programming style.
- [12] (*2) Make a “top-ten list” of helpful design and programming rules. Hint: §X.2.

### X.3 A Tour of C++: The Basics

- [1] When first reading this chapter, keep a record of information that was new or surprising to you. Later, use that list to focus your further studies.
- [2] (*1) What does a compiler do? What does a linker do?
- [3] (*2) Get the “Hello, world!” program (§2.2.1) to run. This is not an exercise in programming. It is an exercise to test your use of your edit-compile-link-execute tool chain.
- [4] (*1) List three (or more) C++ compilers.
- [5] (*1) Write out a **bool**, a **char**, an **int**, a **double**, and a *string*.
- [6] (*1) Read in a **bool**, a **char**, an **int**, a **double**, and a *string*.
- [7] (*2) What is an invariant and what good might it do?

### X.4 A Tour of C++: Abstraction Mechanisms

- [1] When first reading this chapter, keep a record of information that was new or surprising to you. Later, use that list to focus your further studies.
- [2] (*2) Give five examples of concrete types that are built-in types in C++. Give five examples of concrete types that are not built-in types in C++.

### X.5 A Tour of C++: Containers and Algorithms

- [1] When first reading this chapter, keep a record of information that was new or surprising to you. Later, use that list to focus your further studies.
- [2] (*1) List five standard-library containers.
- [3] (*1) List five standard-library algorithms.
- [4] (*1) List five standard-library headers.
- [5] (*1.5) Write a program that reads a name (a *string*) and an age (an **int**) from the standard input stream **cin**. Then output a message including the name and age to the standard output stream **cout**.
- [6] (*1.5) Redo §X.5[5], storing several (name, age) pairs in a class. Doing the reading and writing using the own >> and << operators.
- [7] (*2) Initialize a **vector<int>** with the elements **5**, **9**, **1**, **200**, and **0**. Print it. Sort it, and print it again.
- [8] (*1) Repeat §X.5[7] with a **vector<string>** initialized with "Kant", "Plato", "Aristotle", "Kierkegaard", and "Hume".
- [9] (*1) Open a file for writing (as an *ofstream*) and write a few hundred integers to it.
- [10] (*1) Open the file of integers from §X.5[9] for reading (as an *ifstream*) and read it.

### X.6 A Tour of C++: Concurrency and Utilities

- [1] When first reading this chapter, keep a record of information that was new or surprising to you. Later, use that list to focus your further studies.
- [2] (*1.5) Write a program with two *threads*: one that writes **hello** every second and one that writes **world** every second.
- [3] (*2) Time a loop. Write out the time in milliseconds. Do this for the default setting of your compiler and for a setting using an optimizer (e.g., -O2 or "release"). Be careful not to have the optimizer eliminate your whole loop as dead code because you did not use a result.
- [4] (*2) Repeat the histogram drawing example from §5.6.3 for a *normal_distribution* and **30** rows.
- [5] (*1.5) Use a `regex` to find all decimal numbers in a file.

### X.7 Types and Declarations

- [1] (*2) Get the “Hello, world!” program (§2.2.1) to run. This is not an exercise in programming. It is an exercise to test your use of your edit-compile-link-execute tool chain.
- [2] (*1) Write a program that prints `signed` if plain `char`s are signed on your implementation and `unsigned` otherwise.
- [3] (*1.5) Find 5 different C++ constructs for which the meaning is undefined (§6.1). (*1.5) Find 5 different C++ constructs for which the meaning is implementation-defined (§6.1).
- [4] (*1) Find 10 different examples of nonportable C++ code.
- [5] (*1) For each declaration in §6.3, do the following: If the declaration is not a definition, write a definition for it. If the declaration is a definition, write a declaration for it that is not also a definition.
- [6] (*1.5) Write a program that prints the sizes of the fundamental types, a few pointer types, and a few enumerations of your choice. Use the `sizeof` operator.
- [7] (*1.5) Write a program that prints out the letters ‘a’..‘z’ and the digits ‘0’..‘9’ and their integer values. Do the same for other printable characters. Do the same again but use hexadecimal notation.
- [8] (*2) What, on your system, are the largest and the smallest values of the following types: `bool`, `char`, `short`, `int`, `long`, `long long`, `float`, `double`, `long double`, `unsigned` and `unsigned long`.
- [9] (*1) What are the sizes (in number of chars) of the types mentioned in §X.7[8]?
- [10] (*1.5) What are the alignments (in number of `char`s) of the types mentioned in §X.7[8]?
- [11] (*2) Draw a graph of the integer and fundamental types where a type points to another if all values of the first can be represented as values of the second on every standards-conforming implementation. Draw the same graph for the types on your favorite implementation.
- [12] (*1) What is the longest local name you can use in a C++ program on your system? What is the longest external name you can use in a C++ program on your system? Are there any restrictions on the characters you can use in a name?
- [13] (*1.5) Write a loop that prints out the values 4, 5, 9, 17, 12 without using an array or a `vector`.

### X.8 Pointers, Arrays, and References

- [1] (*1) Write declarations for the following: a pointer to a character, an array of 10 integers, a reference to an array of 10 integers, a pointer to an array of character strings, a pointer to a pointer to a character, a constant integer, a pointer to a constant integer, and a constant pointer to an integer. Initialize each one.
- [2] (*1.5) What, on your system, are the restrictions on the pointer types `char*`, `int*`, and `void*`? For example, may an `int*` have an odd value? Hint: alignment.
- [3] (*1) Use an alias (`using`) to define the types `unsigned char`, `const unsigned char`, pointer to integer, pointer to pointer to `char`, pointer to array of `char`, array of 7 pointers to `int`, pointer to an array of 7 pointers to `int`, and array of 8 arrays of 7 pointers to `int`.
