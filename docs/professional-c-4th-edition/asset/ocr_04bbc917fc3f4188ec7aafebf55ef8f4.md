The C++17 Standard Library also includes most of the C headers that are part of the C11 standard, but with new names.1 For example, you can access the functionality from the C <stdio.h> header by including <cstdio>, which also puts everything in the std namespace. C++17 has deprecated the use of the C headers <complex.h>, <cxxcomplex>, <tgmath.h>, and <ctgmath>. These headers don't contain any C functionality, and simply include equivalent functionality from other C++ headers (<complex> and <cmath>). The C headers <iso646.h>, <stdalign.h>, <stdbool.h>, and their <cxx> equivalents are useless in C++ as these define macros that are keywords in C++.

NOTE The use of any functionality provided by C headers is discouraged in favor of true C++ functionality.

A C++ programmer who wishes to claim language expertise is expected to be familiar with the Standard Library. You can save yourself immeasurable time and energy by incorporating Standard Library containers and algorithms into your programs instead of writing and debugging your own versions. Now is the time to master this Standard Library.

This first chapter on the Standard Library provides a general overview of the available functionality. The next few chapters go into more detail on several aspects of the Standard Library, including containers, iterators, generic algorithms, predefined function object classes, regular expressions, filesystem support, random number generation, and much more. I also discuss customizing and extending the library.

Despite the depth of material found in this and the following chapters, the Standard Library is too large for this book to cover exhaustively. You should read these chapters to learn about the Standard Library, but keep in mind that they don't mention every method and data member that the various classes provide, or show you the prototypes of every algorithm. Appendix C provides a summary of all the header files in the Standard Library. Consult a Standard Library Reference, such as the “C++ Standard Library Quick Reference” book, or the online resources http://www.cppreference.com/ or http://www.cplusplus.com/reference/, for a complete reference of all provided functionality.

# CODING PRINCIPLES

The Standard Library makes heavy use of the C++ features called templates and operator overloading.

# Use of Templates

Templates are used to allow generic programming. They make it possible to write code that can work with all kinds of objects, even objects unknown to the programmer when writing the code. The obligation of the programmer writing the template code is to specify the requirements of the classes that define these objects; for example, that they have an operator for comparison, or a copy constructor, or whatever is deemed appropriate, and then making sure the code that is written uses only those required capabilities. The obligation of the programmer creating the objects is to supply those operators and methods that the template writer requires.

*The C11 headers <stdatomic.h>, <stdnoreturn.h>, <threads.h>, and their <cxx> equivalents are not included in the C++ standard.