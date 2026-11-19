
null pointer. Stroustrup recommends the use of 0 rather than the macro NULL in C++ programs.

A pointer to a simple type uses exactly the amount of memory as a pointer to a large, complicated object. That size is usually the same as sizeof(int) on that machine.

The unary * operator, also known as the dereference operator, when applied to a non-null pointer, returns the object at the address stored by the pointer.

**CAUTION**

The symbol * is used in two different ways in connection with pointers:

- It can serve as a type modifier, in a pointer variable definition.
- It can be used as the dereference operator.

### EXAMPLE 1.27 src/pointers/pointerdemo/pointerdemo.cpp

```cpp
#include <QTextStream>

int main() {
    QTextStream cout(stdout);
    int x = 4;
    int *px = 0;                                       1
    px = &x;
    cout << "x = " << x
         << " *px = " << *px
         << " px = " << px
         << " &px = " << &px << endl;                  2
    x += 1;
    cout << "x = " << x
         << " *px = " << *px
         << " px = " << px << endl;
    *px = *px + 1;
    cout << "x = " << x
         << " *px = " << *px
         << " px = " << px << endl;
    return 0;
}
```

### Output:

```text
OOP> ./pointerdemo
x = 4 *px = 4 px = 0xbffff514 &px = 0xbffff510
x = 5 *px = 5 px = 0xbffff514
x = 6 *px = 6 px = 0xbffff514
OOP>
```

- 1 Type modifier
- 2 Unary dereference operator

When Example 1.27 is run at different times or on different machines, the memory addresses are likely to be different.

The variable x accesses its data *directly*, but the variable px accesses the same data *indirectly*. This is why the word *indirection* is often used to characterize the process of accessing data through a pointer. The relationship between the two variables, x and px, is illustrated in Figure 1.4.

![](img/12fdd2321a174fc4308428425c32fe0d_86_0.png)

FIGURE 1.4 Pointer Demo

Because whitespace is ignored by the compiler, the location of whitespace can help or confuse the reader. To improve readability and maintainability of C++ code that contains pointer declarations, we recommend that

- Each pointer has its own declaration.
- The asterisk is placed immediately to the right of the type name.

```cpp
T * ptr;
```

This declaration is unambiguous: `ptr` is a pointer to type `T`.

## 1.15.2 Operators new and delete

C++ has a mechanism that permits storage to be allocated dynamically at runtime. This means that the programmer does not need to anticipate the memory needs of a program in advance and make allowances for the maximum amount of memory that might be needed by the program. Dynamic allocation of storage at runtime is a powerful tool that helps to build programs that are efficient and flexible.

The new operator allocates storage from the heap (also known as dynamic storage) and returns a pointer to the newly allocated object. If for some reason it is not possible for the memory to be allocated, an exception is thrown. 30

The delete operator releases dynamically allocated memory and returns it to the heap. delete should be applied only to pointers returned by new, or to null pointers. Heap memory that is no longer needed should be released for reuse. Failure to do so can result in crippling memory leaks.

In general, the code that calls new should document, or be physically located near, the code that frees the memory. The goal is to keep memory management code as simple and reliable as possible.

Dereferencing a null, deleted, or uninitialized pointer causes a runtime error, usually a segmentation fault or, in Windows, a general protection fault (GPF). It is the responsibility of the programmer to make sure that this cannot happen. We will discuss techniques to ensure that such errors are avoided.

![](img/12fdd2321a174fc4308428425c32fe0d_87_0.png)

> **NOTE**
>
> The ability to manage memory gives the programmer great power. But with great power comes great responsibility.

The syntax of the new and delete operators is demonstrated in the code fragment shown in Example 1.28.

### EXAMPLE 1.28 src/pointers/newdelete/ndsyntax.cpp

```cpp
#include <iostream>
using namespace std;

int main() {
    int* ip = 0;                          1
    delete ip;                            2
    if (ip) cout << "non-null" << endl;
    else cout << "null" << endl;
    ip = new int;                         3
    int* jp = new int(13);                4
    /*...*/
    delete ip;                            5
    delete jp;
}
```

- 1 Null pointer.
- 2 Has no effect at all—ip is still null.
- 3 Allocate space for an int.
- 4 Allocate and initialize.
- 5 Without this, we have a memory leak.

Null pointers are actually quite useful in programs. Even though it is a fatal runtime error to attempt to dereference a null pointer, it is perfectly legal to check to see if a pointer is null. For example, it is common practice for a function to search for an item in a container of pointers and, if the search is successful, return a pointer to that item. If the search is not successful, it still must return a pointer. In that case, returning a null pointer is a good choice. Of course, you must be careful to check the return value of such a function before dereferencing it to make sure it is not null. After a pointer has been deleted, assignment is the only legal operation that can be performed with it. We recommend immediately assigning the value 0 to a deleted pointer if no other choice is feasible.

![](img/12fdd2321a174fc4308428425c32fe0d_88_0.png)

> **NOTE**
>
> Qt, the Standard Library, and Boost.org each provide a variety of classes and functions to help manage and clean up heap memory. In addition to container classes, each library has one or more **smart pointer** class(es). A smart pointer is an object that stores and manages a pointer to a heap object. It behaves much like an ordinary pointer except that it automatically deletes the heap object at the appropriate time. Qt has QPointer, the standard library has std::auto_ptr, and Boost has a shared_ptr. Using one of these classes makes C++ memory management much easier and safer than it used to be.

## 1.15.3 Exercises: Pointers and Memory Access

- 1. Predict the output of Example 1.29.

### EXAMPLE 1.29 src/pointers/newdelete1/newdelete1.cpp

```cpp
#include <QTextStream>

int main() {
    QTextStream cout (stdout);
    const char tab = '\t';
    int n = 13;
    int* ip = new int(n + 3);
    double d = 3.14;
    double* dp = new double(d + 2.3);
    char c = 'K';
    char* cp = new char(c + 5);
    cout << *ip << tab << *dp << tab << *cp << endl;
    cout << *ip = ip;
    cout << ip << tab << ip2 << endl;
    *ip2 += 6;
    cout << *ip << endl;
    delete ip;
    cout << *ip2 << endl;
    cout << ip << tab << ip2 << endl;
    return 0;
}
```

Compile and run the code. Explain the output, especially the last two lines.

- 2. Modify Example 1.28 to do some arithmetic with the value pointed to by jp. Assign the result to the location in memory pointed to by ip, and print the result. Print out the values from different places in the program. Investigate how your compiler and runtime system react to placement of the output statements.

- 3. Read Chapter 21 and do experiments with the code examples.

## 1.16 Reference Variables

You observed earlier that an object (in the most general sense) is a contiguous region of storage. An **lvalue** is an expression that refers to an object. Examples of lvalues are variables, array cells, and dereferenced pointers. In essence, an lvalue is anything with a memory address that can be given a name. By contrast, temporary or constant expressions such as `i+1` or `3` are not lvalues.

In C++, a **reference** provides a mechanism for assigning an alternative name to an lvalue. References are especially useful for avoiding making copies when copying is costly or unnecessary, for example, when passing a large object as a parameter to a function. A reference must be initialized when it is declared, and the initializer must be an lvalue.

To create a reference to an object of type `SomeType`, a variable must be declared to be type `SomeType&`. For example:

```cpp
int n;
int& rn = n;
```

The ampersand `&` following the `int` indicates that `rn` is an **int reference**. The reference variable `rn` is an alias for the actual variable `n`. Note that the `&` is being used here as a type modifier in a declaration, rather than as an operator on an lvalue.

For its entire life, a reference variable will be an alias for the actual value that initialized it. This association cannot be revoked or transferred. For example:

```cpp
int a = 10, b = 20;
int& ra = a;       // ra is an alias for a
ra = b;            // this causes a to be assigned the value 20
```

```cpp
const int c = 45;       // c is a constant: its value is read-only.
const int& rc = c;      // legal but probably not very useful.
rc = 10;                // compiler error - const data may not be changed.
```

You have surely noticed that the use of the ampersand in this section might be confused with its use in the earlier section on pointers. To avoid confusion, just remember these two facts:

- 1. The address-of operator applies to an object and returns its address. Hence, it appears only on the right side of an assignment or in an initializing expression for a pointer variable.
