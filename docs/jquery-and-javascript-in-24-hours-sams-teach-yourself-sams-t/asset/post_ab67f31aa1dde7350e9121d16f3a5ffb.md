
## Introduction

Congratulations! By reading this sentence, you are already 20 seconds closer to learning C++, one of the most important programming languages in the world.

If you continue for another 23 hours, 59 minutes, and 40 seconds, you will master the fundamentals of the C++ programming language. Twenty-four one-hour lessons cover important features such as managing I/O, creating loops and arrays, using object-oriented programming with templates, and creating C++ programs.

All of this has been organized into well-structured, easy-to-follow lessons. There are working projects that you create—complete with output and an analysis of the code—to illustrate the topics of the hour. Syntax examples are clearly marked for handy reference.

To help you become more proficient, each hour ends with a set of common questions and answers.

## Who Should Read This Book?

You don't need any previous experience in programming to learn C++ with this book. It starts with the basics and teaches you both the language and the concepts involved with programming C++. Whether you are just beginning or already have some experience programming, you will find that this book makes learning C++ fast and easy.

## Should I Learn C First?

No, you don't need to learn C first. C++ is a much more powerful and versatile language that was created by Bjarne Stroustrup as a successor to C. Learning C first can lead you into some programming habits that are more error-prone than what you'll do in C++. This book does not assume that readers are familiar with C.

## Why Should I Learn C++?

You could be learning a lot of other languages, but C++ is valuable to learn because it has stood the test of time and continues to be a popular choice for modern programming.

Despite being created in 1979, C++ is still being used for professional software today because of the power and flexibility of the language. There's even a new version of the language, called C++14, that makes it even more useful.

Because other languages such as Java were inspired by C++, learning the language can provide you insight into them, as well. Mastering C++ gives you portable skills that you can use on just about any platform on the market today, from desktop computers to Linux servers, mobile devices, videogame consoles, and mainframes.

## What If I Don't Want This Book?

I'm sorry you feel that way, but these things happen sometimes. Please reshelve this book with the front cover facing outward on an endcap with access to a lot of the store's foot traffic.

## Conventions Used in This Book

This book contains special elements as described here.

**NOTE**
These boxes provide additional information to the material you just read.

**CAUTION**
These boxes focus your attention on problems or side effects that can occur in specific situations.

**TIP**
These boxes give you tips and highlight information that can make your C++ programming more efficient and effective.

When you see this symbol, you know that what you see next will show the output from a code listing/example.

This book uses various typefaces:

- To help you distinguish C++ code from regular English, actual C++ code is typeset in a special monospace font.
- Placeholders—words or characters temporarily used to represent the real words or characters you would type in code—are typeset in italic monospace.
- New or important terms are typeset in italic.
- In the listings in this book, each real code line is numbered. If you see an unnumbered line in a listing, you'll know that the unnumbered line is really a continuation of the preceding numbered code line (some code lines are too long for the width of the book). In this case, you should type the two lines as one; do not divide them.

This page intentionally left blank

## HOUR 1 Writing Your First Program

### What You'll Learn in This Hour:

- How and why C++ was invented
- How to find a C++ compiler
- How to create and compile your first program
- How to link and run the program

### Using C++

In 1979, a Danish computer scientist at Bell Labs in the United States began work on an enhancement to the C programming language. Bjarne Stroustrup explained on his personal website that he wanted a language “in which I could write programs that were both efficient and elegant.”

A lot of other people wanted that too.

Stroustrup's creation, which he dubbed C++, has held a spot among the world's top programming languages for decades. Many programming trends have come and gone over the years, but this language remains a contemporary and useful choice for software development on desktop computers, servers, embedded devices like phones, and many other computing environments.

C++ is a portable language that works equally well on Microsoft Windows, Apple Mac OS, Linux, and UNIX systems. The best way to learn the language is to write programs without regard to the operating system the program runs on.

Sams Teach Yourself C++ in 24 Hours offers a hands-on introduction to the language that makes absolutely no assumptions about your operating system. The book can achieve this because it covers standard C++ (also called ANSI/ISO C++), the internationally agreed-upon version of the language, which is portable to any platform and development environment.

The code presented throughout the book is standard ANSI/ISO C++ and should work with any development environment for C++ that’s up-to-date.

New features that are introduced in C++14, the language's current version, also are covered. Popular C++ development environments support this version, which has 14 as part of its name because it was released in 2014.

C++ programs are developed by a set of tools that work together called the compiler and linker.

A compiler turns C++ programs into a form that can be run. The compiler translates a program from a human-readable form called source code into a machine-runnable form called machine code. The compiler produces an object file. From the object file, a linker builds an executable file that can be run.

There are several popular environments for C++ programming that you might have used before or know how to obtain. Some of these are GCC (the GNU Compiler Collection), Microsoft Visual Studio, NetBeans, and Embarcadero C++ Builder.

If you have an up-to-date C++ compiler on your system and know the basics of how to use it, you will have no trouble completing the programming projects in this book.

If you don't have a C++ compiler, don't know how to use a compiler, or don't know how to find one, relax. You can learn how to download and install an excellent free compiler, GCC, in Appendix D, “Using the MinGW C++ Compiler on Windows.” Do that now if you need a compiler before you proceed in this book.

Microsoft Visual Studio also supports C++ programming, and a free version called Visual Studio Community is available from the website www.visualstudio.com. Some guidance is offered in this book for people learning C++ with Visual Studio.

### Compiling and Linking the Source Code

Before you create your first C++ program later this hour, it's worthwhile to understand the process.

C++ programs begin as source code, which is just text typed into an editor such as Windows WordPad, Gedit, Emacs, or Vi. Although Microsoft Word and other word processors can save files as plain text, you should use a simpler editor for programming because you don't need all the formatting and presentation capabilities of a word processor. Source code consists of plain text with no special formatting.

> **NOTE**
> There's a free text editor for Windows called Notepad++ that provides excellent support for C++ programming. It includes features you'll come to appreciate as you get experience creating your own programs, such as code highlighting, which displays different elements of the language in different colors. You can download it from https://notepad-plus-plus.org.

The source code files you create for C++ can be given filenames ending with the extensions .cpp, .cxx, .cp, or .c. This book names all source code files with the .cpp extension, the most common choice for C++ programmers and the default for some compilers. Most C++ compilers don't care about the extension given to source code, but using .cpp consistently helps you identify source code files.

Source code is the human-readable form of a C++ program. It can't be run until it is compiled and linked.

After your source code is compiled, an object file is produced. This file is turned into an executable program by a linker.

C++ programs are created by linking together one or more object files with one or more libraries. A library is a collection of linkable files that provide useful functions and classes that you can rely on in your programs. A function is a block of code that performs a task, such as multiplying two numbers or displaying text. A class is the definition of a new type of data and related functions.

Here are the steps to create a C++ program:

- 1. Create a source code file with a text editor.
- 2. Use a compiler to convert the source code into an object file.
- 3. Use a linker to link the object file and any necessary libraries to produce an executable program.
- 4. Type the name of the executable to run it.

The GCC compiler can handle compiling and linking in a single step.

### Creating Your First Program

Now that you've been introduced to the process, it's time to create your first C++ program and give the compiler a test drive.

Launch the text editor you're using to create programs and open a new file. The first program that you create will display text on the screen.

Type the text of Listing 1.1 into the editor. Ignore the numbers along the left side of the listing and the colons that follow them—these are there simply for reference purposes in this book.

As you type, make sure to enter the punctuation on each line properly, such as the :: and << characters on line 5.

When you've finished, save the file as Motto.cpp.
