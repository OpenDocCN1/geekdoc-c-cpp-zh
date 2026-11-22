# 2.17 MEMORY MANAGEMENT

Memory management is a critical aspect of programming in C. Unlike some higher-level languages, C does not have a built-in garbage collector, so it's up to the programmer to allocate and deallocate memory as needed. This gives you a great deal of control, but also places a lot of responsibility on your shoulders to manage memory correctly.

# Dynamic Memory Allocation

In C, you can allocate memory at runtime using the `malloc`, `calloc`, `realloc`, and `free` functions, which are part of the C standard library. These functions allow you to request memory from the heap, which is a region of memory used for dynamic memory allocation.

+   - `malloc`: This function allocates a specified amount of memory and returns a pointer to the first byte of the allocated space, or NULL if there is an error.

C:

```
int *p = malloc(4 * sizeof(int)); // allocate memory for 4 integers
```

+   - `calloc`: This function works like `malloc`, but it also initializes the allocated memory to zero.

C:

```
int *p = calloc(4, sizeof(int)); // allocate memory for 4 integers and set them to zero
```