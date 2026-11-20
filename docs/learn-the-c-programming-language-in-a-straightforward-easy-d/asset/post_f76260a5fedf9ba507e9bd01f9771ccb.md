
customMessage(myMessage);
}

### 20.5 Function Overloads

Write a program that has two function overloads. The functions are called division, and both accept two parameters. They divide the parameters and return the result to themselves. The first function overload is of type int and has two parameters of types int. The second overload is of type double and accepts two parameters of type double. Invoke the appropriate overload in main, first by supplying integer arguments and then the double arguments. Observe different results.

```
#include <iostream>
#include <string>

int division(int x, int y)
{
    return x / y;
}
```

## CHAPTER 20 EXERCISES

```
double division(double x, double y)
{
    return x / y;
}

int main()
{
    std::cout << "Integer division: " << division(9, 2) << '\n';
    std::cout << "Floating point division: " << division(9.0, 2.0);
}
```

## CHAPTER 21

### Scope and Lifetime

When we declare a variable, its name is valid only inside some sections of the source code. And that section (part, portion, region) of the source code is called scope. It is the region of code in which the name can be accessed. There are different scopes:

### 21.1 Local Scope

When we declare a name inside a function, that name has a local scope. Its scope starts from the point of declaration till the end of the function block marked with }.

```
Example:
void myfunction()
{
    int x = 123; // Here begins the x's scope
} // and here it ends
```

Our variable x is declared inside a myfunction() body, and it has a local scope. We say that name x is local to myfunction(). It exists (can be accessed) only inside the function's scope and nowhere else.

### 21.2 Block Scope

The block-scope is a section of code marked by a block of code starting with { and ending with }. Example:

```
int main()
{
    int x = 123; // First x's scope begins here

    {
        int x = 456; // redefinition of x, second x's scope begins here
    } // block ends, second x's scope ends here
} // the first x resumes here
} // block ends, scope of first x ends here
```

There are other scopes as well, which we will cover later in the book. It is important to introduce the notion of scope at this point to explain the object's lifetime.

### 21.3 Lifetime

The lifetime of an object is the time an object spends in memory. The lifetime is determined by a so-called storage duration. There are different kinds of storage durations.

### 21.4 Automatic Storage Duration

The automatic storage duration is a duration where memory for an object is automatically allocated at the beginning of a block and deallocated when the code block ends. This is also called a stack memory; objects are allocated on the stack. In this case, the object's lifetime is determined by its scope. All local objects have this storage duration.

### 21.5 Dynamic Storage Duration

The dynamic storage duration is a duration where memory for an object is manually allocated and manually deallocated. This kind of storage is often referred to as heap memory. The user determines when the memory for an object will be allocated, and when it will be released. The lifetime of an object is not determined by a scope in which the object was defined. We do it through operator new and smart pointers. In modern C++, we should prefer the smart pointer facilities to operator new.

### 21.6 Static Storage Duration

When an object declaration is prepended with a static specifier, it means the storage for a static object is allocated when the program starts and deallocated when the program ends. There is only one instance of such objects, and (with a few exceptions) their lifetime ends when a program ends. They are objects we can access at any given time during the execution of a program. We will talk about static specifier and static initialization later in the book.

### 21.7 Operators new and delete

We can dynamically allocate and deallocate storage for our object and have pointers point to this newly allocated memory. The operator new allocates space for an object. The object is allocated on the free-store, often called heap or heap memory. The allocated memory must be deallocated using operator delete. It deallocates the memory previously allocated memory with an operator new. Example:

```
#include <iostream>
int main()
{
    int* p = new int;
    *p = 123;
    std::cout << "The pointed-to value is: " << *p;
    delete p;
}
```

This example allocates space for one integer on the free-store. Pointer p now points to the newly allocated memory for our integer. We can now assign a value to our newly allocated integer object by dereferencing a pointer. Finally, we free the memory by calling the operator delete.

## CHAPTER 21 SCOPE AND LIFETIME

If we want to allocate memory for an array, we use the operator new[]. To deallocate a memory allocated for an array, we use the operator delete[]. Pointers and arrays are similar and can often be used interchangeably. Pointers can be dereferenced by a subscript operator []. Example:

```
#include <iostream>
int main()
{
    int* p = new int[3];
    p[0] = 1;
    p[1] = 2;
    p[2] = 3;
    std::cout << "The values are: " << p[0] << ' ' << p[1] << ' ' << p[2];
    delete[] p;
}
```

This example allocates space for three integers, an array of three integers using operator new[]. Our pointer p now points at the first element in the array. Then, using a subscript operator [], we dereference and assign a value to each array element. Finally, we deallocate the memory using the operator delete[]. Remember: always delete what you new-ed and always delete[] what you new[]-ed.

Remember: prefer smart pointers to operator new. The lifetime of objects allocated on the free-store is not bound by a scope in which the objects were defined. We manually allocate and manually deallocate the memory for our object, thus controlling when the object gets created and when it gets destroyed.

## CHAPTER 22

### Exercises

### 22.1 Automatic Storage Duration

Write a program that defines two variables of type int with automatic storage duration (placed on the stack) inside the main function scope.

```
#include <iostream>

int main()
{
    int x = 123;
    int y = 456;
    std::cout << "The values with automatic storage durations are: " << x
    << " and " << y;
}
```

### 22.2 Dynamic Storage Duration

Write a program which defines a variable of type int* which points to an object with dynamic storage duration (placed on the heap):

```
#include <iostream>

int main()
{
    int* p = new int{ 123 };
    std::cout << "The value with a dynamic storage duration is: " << *p;
    delete p;
}
```

## CHAPTER 22 EXERCISES

### Explanation

In this example, the object p only points at the object with dynamic storage duration. The p object itself has an automatic storage duration. To delete the object on the heap, we need to use the delete operator.

### 22.3 Automatic and Dynamic Storage Durations

Write a program that defines a variable of type int called x, automatic storage duration, and a variable of type int* which points to an object with dynamic storage duration. Both variables are in the same scope:

```
#include <iostream>

int main()
{
    int x = 123; // automatic storage duration
    std::cout << "The value with an automatic storage duration is: " << x
    << '\n';
    int* p = new int{ x }; // allocate memory and copy the value from x to it
    std::cout << "The value with a dynamic storage duration is: " << *p <<
    '\n';
    delete p;
} // end of scope here
```

## CHAPTER 23

### Classes - Introduction

Class is a user-defined type. A class consists of members. The members are data members and member functions. A class can be described as data and some functionality on that data, wrapped into one. An instance of a class is called an object. To only declare a class name, we write:

```
class MyClass;
```

To define an empty class, we add a class body marked by braces {}:

```
class MyClass{};
```

To create an instance of the class, an object, we use:

```
class MyClass{};
int main()
{
    MyClass o;
}
```

### Explanation

We defined a class called MyClass. Then we created an object o of type MyClass. It is said that o is an object, a class instance.

## CHAPTER 23 CLASSES - INTRODUCTION

### 23.1 Data Member Fields

A class can have a set of some data in it. These are called member fields. Let us add one member field to our class and make it of type char:

```
class MyClass
{
    char c;
};
```

Now our class has one data member field of type char called c. Let us now add two more fields of type int and double:

```
class MyClass
{
    char c;
```
