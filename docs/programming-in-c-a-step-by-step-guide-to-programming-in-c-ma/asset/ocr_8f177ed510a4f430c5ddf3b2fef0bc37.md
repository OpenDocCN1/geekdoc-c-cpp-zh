you don't know what the dimension of the array should be. C has the facility of dynamic memory allocation. Using this, you can allocate the memory for your storage. The allocation is done at runtime. When your work is over, you can deallocate the memory. The allocation of memory is done using three functions: malloc, calloc, and realloc. These functions return the pointers to void, so it can be typecast to any data type, thus making the functions generic. These functions take the input as the size of memory requirement.

# Objectives:

After studying this unit, you should be able to:

+   - explain about the dynamic memory allocation
+   - implement dynamic memory allocation functions like -malloc, calloc and realloc
+   - explain the concept of linked lists
+   - discuss the different operations on linked lists

# 12.2 Dynamic Memory Allocation

The process of allocating memory at run time is known as Dynamic Memory Allocation. Although C does not inherently have this facility, there are four library routines known as “Memory Management Functions” that can be used for allocating and freeing memory during program execution. They are listed in Table 12.1. These functions help us build complex application programs that use the available memory intelligently.

Table 12.1: Functions used for Dynamic Memory allocations and its tasks