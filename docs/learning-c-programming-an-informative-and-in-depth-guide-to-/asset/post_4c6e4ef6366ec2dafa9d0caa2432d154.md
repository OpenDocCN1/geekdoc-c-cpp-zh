
a particular portion of a code, a specific feature, a specific source file, or any other location in a C program.

| Storage Class | Keyword | Lifetime | Visibility | Initial Value |
|---|---|---|---|---|
| Automatic | auto | Function Block | Local | Garbage |
| External | extern | Whole Program | Global | Zero |
| Static | static | Whole Program | Local | Zero |
| Register | register | Function Block | Local | Garbage |
| Mutable | mutable | Class | Local | Garbage |

The terms "visibility" and "scope" of a variable are quite similar; however, in a C program, every possible variable (within the scope) is not always visible (accessible). In this case, let us consider two variables with the same name, both of which are declared in two different scopes: one is available in the frame with the larger scope, but it is not usable because the variable proclaimed in the smaller scope has a greater priority in obtaining the variable asserted in the various inner block of code, and the other is an unavailable program to illustrate that a property is not visible even if it is declared in a block of code.

```c
#include <stdio.h> // has a header file
int main() // is a function that returns a value of type int.
{
    int scope = 10; // variable in the outer scope
    // This is the code contained inside the inner block of code.
    {
        float scope = 2.98; // and the inner scope
        printf("Inner block scope: %f\n", scope);
    }
    printf("Outer block scope: %d\n", scope);
    return 0;
}
```

## 9.3: Define Extent

The lifespan of an object or function is measured in terms of the time it takes to allocate memory to store it and the time it takes to free up the memory that was allocated. The laws of Extent and scope impact the method functions and data operations, and they are essential in the design of C-based applications.

The laws of scope impact how objects and data communicate, and they are important in designing C-based applications. This chapter investigates the different storage types responsible for controlling these attributes. The focus is on how scope and Extent control make it easier to write modular programs and, specifically, how it makes it easier to build multiple-file applications.

A function with the parameters int a and int b is called a function (int a, int b). {int val2 = 5; int val3 = 5;} statements. In this case, val2 is considered out of scope. statements.

> *The variables a, b, and Val are no longer relevant here*

## 9.4: Define Linkage

The word "identifier" is used in C, but the term "name" is used (both of which are what C++ adopts to formalize Linkage). A procedure known as Linkage may be used to make an identifier that has been declared in many contexts or even in the same scope multiple times, corresponding to almost the same product or function.

The relationship between a name and its scope is linked to, but separate from, its scope. The area of a translation unit where a name is visible is referred to as the scope of the name. If a name has a wide range (the same as a file in C and the same as a global namespace scope in C++), it is visible across the whole file. Whether or not that name has been granted external or internal linkage, its scope will stop after the translation unit.

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_161_0.png)

The name's entity may be referenced from another translation unit using a distinct declaration for that same name and from multiple scopes within the same translation unit using separate declarations if that name has external Linkage. If the name were to be given an internal linkage, such a declaration would represent a separate entity, even though it is using the same name, yet its entity might be referred to by different declarations inside the same translation unit if the name were to be given internal Linkage. Using a name that has no linkage to anything else means that it cannot be referenced from statements in different scopes, or even from declarations within the same translation unit. Parameters of procedures and local variables are two examples of such designations. There are differences in the specifics between C (in which only objects and functions, not types, are linked) and C++ and this simplified summary.

When linking languages, a prodigious deal of care must be taken since various languages embellish their outward symbols differently. When linking C++ and C code, a frequent approach is to use the extern "C" keyword.

## 9.5: Define Block scope of variables:

A block is a collection of statements in computer programming surrounded by the left and right guards, respectively. The C block, a frame that may have other blocks inside it, is where blocks may be nested. If you define a variable in a block, it is available inside the block and any inner sections of that component, but it is not usable outside the block itself.

```c
#include <stdio.h> // is a header file
int main()
{
    int a = 10, b = 20;
    printf("a = %d, b = %d\n", a, b);
    {
        int b = 30;
        printf("a = %d, b = %d\n", a, b);
    }
}
```

Variables a and b are defined and initialized with the values 10 and 20, respectively, at line number 5. Later on, a nested block is formed that prints the values of the variables. Because this is an inner block, elements a and b are available. The variable b is defined and initialized with the quantity 30 at the beginning of line 9. As a result, the outer variable 'a' will be increased by one, making a=10+1=11. However, the next line, b++, raises the internal variable b by one, making b = 30+1=31. The printf function is used to show these data. Later in the program, the constant inner b is likewise released from memory allocation after the inner block is made. As a result, the values of the outer elements a and b are printed in the final printf command.

```c
#include <stdio.h>
int main()
{
    int my_num = 7;
    {
        // add 10 to my_num
        my_num = my_num + 10;
        // or my_num += 10 - more succinctly
        printf("my_num is %d\n", my_num);
    }
    return 0;
}
```

In C, a part of the code is delimited by curly brackets. The curly brackets at the beginning and end of a block denote the beginning and completion of a block, respectively, in the code. Throughout the outer block, the integer variable my_num is initialized to the value 7. This variable is used by the main() method. There is an internal block that attempts to increase the value of the variable my_num by 10.

```c
int main()
{
    int my_num = 7;
    {
        int new_num = 10;
    }
    printf("new_num is %d\n", new_num); // this is line 9
    return 0;
}
```

This program's main() function has a variable named my_num, located in the outer block. The inner block also contains the initialization of another variable, new_num. This means that the outer block is nested inside the wider block.

In the outer block, we're attempting to access and output the value of the new_num variable from the inner block. The range of a variable determines the portions of a program from which other sections may access a variable. The situation in which a variable is defined determines the variable's scope.

# Chapter 10: Working with Files

When interacting with files, you must specify a connection of type file to do the job. This declaration is required for the file and the application to communicate with one another.

## 10.1 Opening and reading text file

We use the fopen() function previously discussed to create or open a file. It should go without saying that the first step is the most important. The first step in file handling is creating or opening a file. Having created the file, it may be accessed, updated, or removed throughout its existence.

The fundamental syntax for opening a file is as follows:

The function FILE *fopen(const char *filename, const char *mode) returns the reference to the file. This reference to the file is what creates the link between the file and the application; it is referred to as the file pointer variable. filename is the file's name in this case. The mode is referred to as the method used to open the document.

The following are the several ways in which the file may be opened:

- **Rb**: It is used to open a binary file in reading mode.
- **Wb**: This is used to open or create a binary file in writing mode.
- **Ab**: It is used to access a binary file in append mode.
- **rb+**: When we open a binary file, we may do it in both reading and writing mode.
- **wb+**: We may do it in both reading and writing modes when opening a binary file.
- **ab+**: We may do it in both reading and writing modes when opening a binary file.
