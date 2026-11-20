
int main()
{
    struct person* personPtr, person1;
    personPtr = &person1;
    printf("Enter age: ");
    scanf_s("%d", &personPtr->age);
    printf("Enter weight: ");
    scanf_s("%f", &personPtr->weight);
    printf("Displaying:\n");
    printf("Age: %d\n", personPtr->age);
    printf("weight: %f", personPtr->weight);
    return 0;
}

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_111_0.png)

## 5.4: Advantages of Pointer

- A pointer simplifies code and increases efficiency; it is used to retrieve strings, trees, and other data types and is compatible with structures, arrays, and functions.
- Using the pointer, you may return several values from a function.
- It enables you to retrieve any memory address on the computer.

## 5.5: Usage of Pointer

There are several uses for pointers in the C programming language.

- 1) Dynamic memory allocation

In the C programming language, you may dynamically allocate memory by utilizing the malloc() and calloc() methods, which both employ the reference.

- 2) Functions, Arrays, and Structures

Pointers are extensively employed in functions, arrays, and structures in the C programming language. It simplifies the code and boosts performance.

### Address Of (&) Operator:

The address returned by the operator '&' is that of a variable. However, you must use %u to show a variable's address.

```
Example 8:
#include<stdio.h>
int main()
{
    int Var1 = 100;
    printf("value of number is %d, address of number is %u\n", Var1, &Var1);
    return 0;
}
```

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_112_0.png)

### NULL Pointer:

The NULL pointer is a pointer that is not allocated any value other than NULL. If there is no address to provide in the pointer at the point of declaration, you may use NULL. It will create a more effective strategy.

### Example 9:

```
#include<stdio.h>
int main()
{
int* p = NULL;
}
```

The pointer's value is 0. (zero) in most libraries.

### Example 10: A pointer program is used to swap two values without using the third variable.

```
#include<stdio.h>
int main()
{
int a = 10, b = 20, * p1 = &a, * p2 = &b;
printf("Before swap: *p1=%d *p2=%d", *p1, *p2);
*p1 = *p1 + *p2;
*p2 = *p1 - *p2;
*p1 = *p1 - *p2;
printf("\nAfter swap: *p1=%d *p2=%d", *p1, *p2);
return 0;
}
```

### Output:

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_113_0.png)

## 5.6: Reading complex Pointers

Numerous factors must be considered while reading complicated pointers in C. Let us examine the associativity and precedence of the operators used to manipulate pointers.

| Operator | Precedence | Associativity |
| :--- | :--- | :--- |
| (), [] | 1 | Left to right |
| *, identifier | 2 | Right to left |
| Data type | 3 | - |

You must bear in mind that, in this case.

- * (): This is a bracket operative for declaring and defining a function.
- * []: This operation is a subscript operator for arrays.
- * *: This is a pointer-based operator.
- * Identifier: This is the pointer's name. This will always be given precedence.
- * Data type: The variable's data type is specified to which the pointer is pointing. Additionally, it incorporates modifiers such as signed int, long, and so on.

### How to interpret the pointer: int (*p)[10]:

To interpret the pointer, it is necessary to understand that () & [] have equal priority. As a result, their associativity should be taken into account. Because associativity goes left to right, priority is given to ().

Within the bracket (), the pointer operator * and the pointer name (identifier) p are equivalent. As a result of their associativity being the right to left, the priority is given to p, and the second priority is given to *. Assign [] the third priority since the data type takes precedence. As a result, the pointer will appear as follows.

- char -> 4
- * -> 2
- p -> 1
- [10] -> 3

The pointer will be interpreted as p is a pointer to a ten-dimensional array of numbers.

### Example 11:

How should the following pointer be read?

```
int (*p)(int (*)[2], int (*)(void))
```

### Explanation:

This pointer will be viewed as p is a pointer to a function that takes the first argument as a pointer to a two-dimensional array of numbers of size two and the 2nd parameter as a pointer to a function with a void parameter and an integer return type.

## Chapter 6: Functions

### 6.1: About Functions

In C, you may decompose a big program into its fundamental building parts, referred to as functions. The function is composed of the collection of programming statements denoted by. Several times, a function may be called to ensure the C program’s reusability and modularity. In other terms, a program is created by a collection of functions. In other programming languages, the function is referred to as a process or subroutine.

### 6.2: Benefits of Functions in C

Following are some of the benefits of C functions.

- You may avoid repeatedly recreating the same logic/code in software by utilizing functions.
- You may call C functions as many times as you like inside a program and from any location within the program.
- When a huge C program is broken into numerous functions, you can simply follow it.
- The primary goal of C functions is reusability.
- However, in a C program, function calls are always overhead.

### 6.3: Function Aspects

A C function has three distinct characteristics.

- Function declaration

The definition of a function To inform the compiler of the given function arguments and return type function, a function must be defined globally in a C program before it may be used.

```
Syntax:
return_type function_name (argument list);
```

- Function call

Anywhere in the program may invoke a function. The argument list must be the same when calling and declaring functions. You must provide the same set of functions that the function definition specifies. Invocation of a function It is possible to invoke a function just about anywhere in the program. When calling a function and declaring a function, the argument lists cannot be different from one another. We must pass the very same variety of functions as the number of functions that were defined in the function definition.

```
Syntax:
function_name (argument_list)
```

- Function definition

This section includes the actual statements that will be performed. This is the most critical component over which the function has control when it is invoked. At this point, it's worth noting that the function can return just one value. Definition of the function It consists of the actual statements that will be performed by the program. Whenever the function is invoked, the control is transferred to the most significant component of the function. It is crucial to note that the task may only return a single value at this point.

```
Syntax:
return_type function_name (argument list)
{function body;}
```

### Function Syntax:

```
#include <stdio.h>

int main()
{
    return_type function_name(data_type parameter...)
    {
        //code to be executed
    }
}
```

### 6.4: Types of Functions

In C programming, there are two distinct kinds of functions:

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_118_0.png)

- Library Functions:

The term "library functions" refers to functions defined in C header files, like printf(), scanf(), puts(), gets(), ceil(), and floor().

- User-defined functions:

User-defined functions are functions that the C programmer creates in order to reuse them many times. It simplifies and optimizes the code of a large program.

### Return Value:

A C function may not always produce any value. If the function is not required to return any value, use void as the return type. Consider a basic C function that does not return any value.

### Example without return value:

```
#include <stdio.h>

int main()
{
    void hello();
    {
        printf("hello c\n");
    }
}
```

Output:
hello c

To output any value from a method, you must utilize any data type, including int, long, and char (among others). A function's return type is determined by the value that will be returned from it. Let's look at a basic C function that returns an integer value as a result of the function.

### Example with return value:

```
#include <stdio.h>

int main()
{
    int get();
    {
        return 10;
    }
}
```
