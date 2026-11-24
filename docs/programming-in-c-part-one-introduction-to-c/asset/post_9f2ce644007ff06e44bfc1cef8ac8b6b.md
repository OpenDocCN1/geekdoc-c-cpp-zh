
## Dynamic Memory Allocation

Dynamic memory allocation in C is a crucial aspect of programming, allowing flexibility in managing memory during runtime. It involves allocating memory on the heap using functions like **malloc** and freeing it when it is no longer needed using **free**. Let's delve into these concepts with examples to illustrate proper memory management techniques and potential pitfalls.

### *Memory Allocation with malloc:*

The **malloc** function is used to dynamically allocate memory on the heap. It takes the number of bytes to allocate as an argument and returns a pointer to the allocated memory.

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    // Allocate memory for an integer
    int *numPtr = (int *)malloc(sizeof(int));

    if (numPtr == NULL) {
        // Check if memory allocation is successful
        printf("Memory allocation failed\n");
        return 1; // Exit the program with an error code
    }

    // Assign a value to the dynamically allocated memory
    *numPtr = 42;

    // Use the allocated memory
    printf("Value: %d\n", *numPtr);

    // Free the allocated memory when done
    free(numPtr);

    return 0;
}
```

In this example, we allocate memory for an integer using **malloc**, assign a value to it, use the allocated memory, and finally free it using **free**.

### Memory Deallocation with free:

It’s crucial to free dynamically allocated memory when it’s no longer needed to prevent memory leaks. Failing to do so can lead to the gradual depletion of available memory.

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    // Allocate memory for a string
    char *str = (char *)malloc(20 * sizeof(char));

    if (str == NULL) {
        printf("Memory allocation failed\n");
        return 1;
    }

    // Assign a value to the dynamically allocated memory
    strcpy(str, "Dynamic Memory");

    // Use the allocated memory
    printf("String: %s\n", str);

    // Free the allocated memory when done
    free(str);

    // Attempting to access the freed memory can lead to undefined behavior
    // printf("String: %s\n", str); // Uncommenting this line would be unsafe

    return 0;
}
```

Here, we allocate memory for a string, assign a value, use the memory, and then free it. It's important to note that attempting to access the freed memory afterward can lead to undefined behavior, so always ensure that the memory is not used after being freed.

### Potential Pitfalls:

- 1. **Memory Leak**: If you forget to free dynamically allocated memory, it results in a memory leak. Over time, this can lead to increased memory consumption, slowing down the program or causing it to crash.
- 2. **Dangling Pointers**: Using a pointer after freeing the associated memory leads to dangling pointers. Accessing such pointers can result in unpredictable behavior, as demonstrated in the previous example.
- 3. **Fragmentation**: Frequent allocation and deallocation of memory can lead to fragmentation, where small, non-contiguous blocks of memory are scattered across the heap. This can impact performance and available memory.
- 4. **Not Checking for Allocation Failure**: Always check if memory allocation is successful. If malloc returns NULL, it means the allocation failed, and attempting to use the pointer could result in crashes.

In summary, dynamic memory allocation in C, utilizing **malloc** and **free**, provides flexibility but requires careful management. Always free allocated memory to prevent leaks, avoid using freed memory to prevent dangling pointers, and be aware of potential pitfalls like fragmentation and allocation failures. Understanding these concepts is crucial for writing efficient and robust C programs.

## Structures in C

Structures in C are a fundamental composite data type that allows you to group variables of different data types under a single name. This provides a way to organize and manage related pieces of information efficiently.

To declare a structure, you use the **struct** keyword, followed by the structure name and a list of variables inside curly braces. For instance:

```c
struct Student {
   char name[50];
   int age;
   float grade;
};
```

In this example, we've defined a structure named **Student** containing a character array for the name, an integer for the age, and a float for the grade.

You can then declare variables of this structure type:

```c
struct Student student1;
```

Now, you can access and modify the individual elements of the structure using the dot notation:

```c
strcpy(student1.name, "John Doe");
student1.age = 20;
student1.grade = 85.5;
```

Structures become even more powerful when used in arrays or as elements in other structures, leading to the concept of nested structures. Consider the following example:

```c
struct Point {
    int x;
    int y;
};

struct Rectangle {
    struct Point topLeft;
    struct Point bottomRight;
};
```

Here, we've defined a Point structure representing coordinates, and a Rectangle structure composed of two Point structures. This hierarchy allows for a more organized representation of complex data.

Now, let's explore a practical example of structures in action. Suppose you're developing a program to manage a library's book inventory. You could use a structure to represent each book:

```c
struct Book {
    int bookID;
    char title[100];
    char author[50];
    int year;
};
```

You can then create an array of books to organize your library:

```c
struct Book library[100];
```

This array holds 100 books, and you can easily access and manipulate each book's attributes. For example:

```c
library[0].bookID = 1;
strcpy(library[0].title, "The Catcher in the Rye");
strcpy(library[0].author, "J.D. Salinger");
library[0].year = 1951;
```

The versatility of structures extends to passing them as arguments to functions, allowing for modular and efficient code. Consider a function that prints information about a book:

```c
void printBook(struct Book b) {
    printf("ID: %d\nTitle: %s\nAuthor: %s\nYear: %d\n", b.bookID,
           b.title, b.author, b.year);
}
```

You can call this function with a book structure as an argument:

```c
printBook(library[0]);
```

Structures in C provide a powerful way to structure and organize data, making code more readable and maintainable. Whether representing simple entities or complex relationships, structures play a crucial role in C programming.

## Unions in C

In C programming, unions and structures are both compound data types that allow you to group variables of different types under a single name. However, they serve distinct purposes and exhibit notable differences. Let's delve into unions, explore their use cases, and contrast them with structures.

### *Introduction to Unions:*

A union is a composite data type that enables you to store different data types in the same memory location. Unlike structures, where each member has its own memory space, all members of a union share the same memory. This results in unions being particularly useful when you need to represent a single value that can be of different types at different times.

### *Declaration and Syntax:*

The syntax for declaring a union is similar to that of a structure:

```c
union ExampleUnion {
    int intValue;
    float floatValue;
    char stringValue[20];
};
```

In this example, the union **ExampleUnion** can hold an integer, a floating-point number, or a string, but only one of these at a time.

### *Use Cases of Unions:*

- 1. Memory Optimization: Unions are beneficial when you want to save memory by using the same storage space for different types. For instance, consider a situation where you need to represent a value that can be either an integer or a floating-point number. Using a union, you can efficiently store the value without allocating separate memory for each type.

```c
union Number {
    int intValue;
    float floatValue;
};

// Usage
union Number num;
num.intValue = 42;
printf("Value as integer: %d\n", num.intValue);

num.floatValue = 3.14;
printf("Value as float: %f\n", num.floatValue);
```

- 2. Tagged Unions: You can use unions to create tagged unions, where an additional variable indicates the type of data stored. This approach is useful in scenarios where the type of data needs to be explicitly known.
