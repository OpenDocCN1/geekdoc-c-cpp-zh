| ERROR TYPE | SYMPTOMS | EXAMPLE |
| :--- | :--- | :--- |
| Freeing stack memory | Technically a special case of freeing unallocated memory. Will usually cause a program crash. | `void freeStack()
{
    int x;
    int* p = &x;
    delete p; // BUG! Freeing stack memory
}` |

As you can see, some of the memory free errors do not cause immediate program termination. These bugs are more subtle, leading to problems later in the run of the program.

> > Most of the preceding problems can be avoided by using smart pointers instead of dumb pointers. Smart pointers are discussed in Chapter 21.

# # Memory Access Errors

The second category of memory errors involves the actual reading and writing of memory.

| ERROR TYPE | SYMPTOMS | EXAMPLE |
| :--- | :--- | :--- |
| Accessing Invalid Memory | Almost always causes program to crash immediately. | `void accessInvalid()
{
    int* p = reinterpret_cast<int*>(10000);
    *p = 5; // BUG! p is not a valid pointer.
}` |
| Accessing Freed Memory | Does not usually cause a program crash.
If the memory has been handed out in another allocation, can cause "strange" values to appear unexpectedly. | `void accessFreed()
{
    int* p1 = new int;
    delete p1;
    int* p2 = new int;
    *p1 = 5; // BUG! The memory pointed to
    // by p1 has been freed.
}` |