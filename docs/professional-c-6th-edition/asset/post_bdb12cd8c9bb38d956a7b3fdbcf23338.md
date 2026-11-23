
This book is not a reference of every single class, member function, and function available in C++. The book C++17 Standard Library Quick Reference by Peter Van Weert and Marc Gregoire (Apress, 2019, ISBN: 978-1-4842-4923-9) is a condensed reference to all essential data structures, algorithms, and functions provided by the C++ Standard Library up until the C++17 standard.¹ Appendix B, “Annotated Bibliography,” lists a couple more references. Two excellent online references are:

- cppreference.com: You can use this reference online or download an offline version for use when you are not connected to the Internet.
- cplusplus.com/reference

When I refer to a “Standard Library Reference” in this book, I am referring to one of these detailed C++ references.

The following are additional excellent online resources:

- github.com/isocpp/CppCoreGuidelines: The C++ Core Guidelines are a collaborative effort led by Bjarne Stroustrup, inventor of the C++ language itself. They are the result of many person-years of discussion and design across a number of organizations. The aim of the guidelines is to help people to use modern C++ effectively. The guidelines are focused on relatively higher-level issues, such as interfaces, resource management, memory management, and concurrency.
- github.com/Microsoft/GSL: This is an implementation by Microsoft of the Guidelines Support Library (GSL) containing functions and types that are suggested for use by the C++ Core Guidelines. It’s a header-only library.
- isocpp.org/faq: This is a large collection of frequently asked C++ questions.
- stackoverflow.com: Search for answers to common programming questions—or ask your own questions.

## CONVENTIONS

To help you get the most from the text and keep track of what’s happening, a number of conventions are used throughout this book.

> WARNING Boxes like this one hold important, not-to-be-forgotten information that is directly relevant to the surrounding text.

> NOTE Tips, hints, tricks, and asides to the current discussion are placed in boxes like this one.

¹ At the time of this writing, an updated edition called C++23 Standard Library Quick Reference is being worked on, which is a similar condensed reference but includes all C++20 and C++23 features.

## WHAT YOU NEED TO USE THIS BOOK

All you need to use this book is a computer with a C++ compiler. This book focuses only on parts of C++ that have been standardized, and not on vendor-specific compiler extensions.

## Any C++ Compiler

You can use whichever C++ compiler you like. If you don't have a C++ compiler yet, you can download one for free. There are a lot of choices. For example, for Windows, you can download Microsoft Visual Studio Community Edition, which is free and includes Visual C++. For Linux, you can use GCC or Clang, which are also free.

The following two sections briefly explain how to use Visual C++ and GCC. Refer to the documentation that came with your compiler for more details.

## COMPILERS AND C++23 FEATURE SUPPORT

This book discusses new features introduced with the C++23 standard. At the time of this writing, no compilers were fully C++23-compliant yet. Some new features were only supported by some compilers and not others, while other features were not yet supported by any compiler. Compiler vendors are hard at work to catch up with all new features, and I'm sure it won't take long before there will be full C++23-compliant compilers available. You can keep track of which compiler supports which features at en.cppreference.com/w/cpp/compiler_support.

## COMPILERS AND C++ MODULE SUPPORT

At the time of this writing, not all compilers fully support modules yet; though all major compilers do, at least partially. This book uses modules everywhere. If your compiler does not yet support modules, you can convert modularized code to non-modularized code, as explained briefly in Chapter 11, “Modules, Header Files, and Miscellaneous Topics.”

## Example: Microsoft Visual C++ 2022

First, you need to create a project. Start Visual C++ 2022, and on the welcome screen, click the Create A New Project button. If the welcome screen is not shown, select File ➤ New ➤ Project. In the Create A New Project dialog, search for the Console App project template with tags C++, Windows, and Console, and click Next. Specify a name for the project and a location where to save it and click Create.

Once your new project is loaded, you can see a list of project files in the Solution Explorer. If this docking window is not visible, select View ➤ Solution Explorer. A newly created project will contain a file called <projectname>.cpp under the Source Files section in the Solution Explorer. You can start writing your C++ code in that .cpp file, or if you want to compile source code files from the downloading source archive for this book, select the <projectname>.cpp file in the Solution Explorer and delete it. You can add new files or existing files to a project by right-clicking the project name in the Solution Explorer and then selecting Add ➤ New Item or Add ➤ Existing Item.

At the time of this writing, Visual C++ 2022 does not yet automatically enable C++23 features. To enable C++23 features, in the Solution Explorer window, right-click your project and click Properties. In the Properties window, go to Configuration Properties ➤ General, set the C++ Language Standard option to ISO C++23 Standard or Preview - Features from the Latest C++ Working Draft, whichever is available in your version of Visual C++, and click OK.

Finally, select Build ➤ Build Solution to compile your code. When it compiles without errors, you can run it with Debug ➤ Start Debugging.

> **NOTE** Microsoft Visual C++ *has full support for modules, including the C++23 standard named module std.*

## Example: GCC

You can create your source code files with any text editor you prefer and save them to a directory. To compile your code, open a terminal and run the following command, specifying all your .cpp files that you want to compile:

```
g++ -std=c++2b -o <executable_name> <source1.cpp> [source2.cpp ...]
```

## Module Support

Support for modules in GCC is enabled with the `-fmodules-ts` option.

At the time of this writing, GCC does not yet support the C++23 standard named module `std`, introduced in Chapter 1. To make such code compile, you have to replace `import std;` declarations with `import` declarations of individual Standard Library headers. Once that is done, `import` declarations of Standard Library headers, such as the following, require you to precompile them:

```
import <iostream>;
```

Here is an example of precompiling `<iostream>`:

```
g++ -std=c++2b -fmodules-ts -xc++-system-header iostream
```

As an example, the `AirlineTicket` code from Chapter 1 uses modules. To compile it with GCC, first replace the use of `std::println()` with `std::cout` as GCC does not yet support `<print>` functionality at the time of this writing. After that, replace the `import` declarations with the appropriate `import` declarations, `<string>` and `<iostream>` for this example. You can find the adapted code in the Examples\Ch00\AirlineTicket directory in the downloadable source code archive.

Then, compile the two standard headers `<iostream>` and `<string>:`

```
g++ -std=c++2b -fmodules-ts -xc++-system-header iostream
g++ -std=c++2b -fmodules-ts -xc++-system-header string
```

Compile the module interface file:

```
g++ -std=c++2b -fmodules-ts -c -x c++ AirlineTicket.cppm
```

Finally, compile the application itself:

```
g++ -std=c++2b -fmodules-ts -o AirlineTicket AirlineTicket.cpp
AirlineTicketTest.cpp AirlineTicket.o
```

When it compiles without errors, you can run it as follows:

```
./AirlineTicket
```

> NOTE The process of compiling C++ code using C++ modules with GCC might change in the future. Also, support for the C++23 standard named module `std` will be added. In that case, please consult the GCC documentation for an updated procedure on how to compile such code.

## C++23's Support for Printing Ranges

Chapter 2, “Working with Strings and String Views,” explains that you can easily print the entire contents of Standard Library containers, such as `std::vector`, to the screen. This is a new feature since C++23 and not all compilers support this yet at the time of this writing.
