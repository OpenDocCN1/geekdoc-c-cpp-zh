# SUMMARY

+   - A pointer is a variable whose value is the address of another variable. Like any variable or constant, you must declare a pointer before you can work with it.

+   - C++ pointers are easy and fun to learn. Some C++ tasks are performed more easily with pointers, and other C++ tasks, such as dynamic memory allocation, cannot be performed without them.

+   - A “pointer declaration” names a pointer variable and specifies the type of the object to which the variable points. A variable declared as a pointer holds a memory address.

+   - The size of a pointer is dependent upon the architecture of the computer a 32-bit computer uses 32-bit memory addresses consequently, a pointer on a 16-bit machine is 16 bits (2 bytes), on a 32 bit machine, a pointer would be 32 bits i.e. 4 bytes, On a 64-bit machine, a pointer would be 64 bits (8 bytes).

+   - Dynamic memory allocation is the ability to acquire blocks of memory for use by a program, while the program is executing, and then release those blocks back for use by some other task.

+   - Pointers can be declared that point to other pointers. In fact, there is no limit to levels of indirection for a pointer type variable.

+   - Pointer Initialization is the process of assigning address of a variable to pointer variable. Pointer variable contains address of variable of same data type

+   - The void type of pointer is a special type of pointer. In C++, void represents the absence of type. Therefore, void pointers are pointers that point to a value that has no type (and thus also an undetermined length and undetermined dereferencing properties).

# KNOWLEDGE CHECK

1. **What does the following statement mean?**

```
```
int (*fp)(char*)
```
```

+   a. pointer to a pointer

+   b. pointer to an array of chars

+   c. pointer to function taking a char* argument and returns an int

+   d. function taking a char* argument and returning a pointer to int