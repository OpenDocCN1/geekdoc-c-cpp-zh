# 2.11.2 MANIPULATING STRUCTS IN AN ARRAY WITH `MEMCPY`

In C programming, you may often encounter scenarios where you need to manipulate data within complex data structures, like arrays of structs. The `memcpy()` function proves to be a powerful tool for such operations. Let's delve into an illustrative example of a C program that reads and updates struct objects in an array using `memcpy`.

# Defining the Struct

Our example revolves around a `Student` struct, which consists of two attributes: an integer `id` and a character array `name`.

C:

```
typedef struct {
    int id;
    char name[50];
} Student;
```

Here, `typedef` allows us to use `Student` as a type name for our struct, facilitating a more readable and maintainable code.

# Creating an Array of Structs

Next, we create an array `students`, comprising four `Student` objects.

C: