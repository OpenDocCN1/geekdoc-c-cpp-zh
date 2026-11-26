# # Lesson 8. Pointers and References Explained

One of the biggest advantages of C++ is that it enables you to write high-level applications that are abstracted from the hardware as well as applications that work close to it. Indeed, C++ enables you to tweak the performance of an application on a bytes and bits level. Understanding how pointers and references work is one step toward being able to write programs that are effective in their consumption of system resources.

In this lesson, you find out

+   - What pointers are
+   - What the free store is
+   - How to use the operators `new` and `delete` to allocate and free memory
+   - How to write stable applications using pointers and dynamic allocation
+   - What references are
+   - Differences between pointer and references
+   - When to use pointers and when to use references

# ## What Is a Pointer?

A pointer is a variable that stores an address in memory. Just as a variable of type `int` is used to contain an integer value, a pointer variable is used to contain a memory address, as illustrated in Figure 8.1.

![](bbox=[0.24, 0.58, 0.85, 0.72])

Figure 8.1 Visualizing a pointer.

Thus, a pointer is a variable, and like all other variables, a pointer occupies space in memory (in the case of Figure 8.1, at address 0x101). What’s special about pointers is that the value contained in a pointer (in this case, 0x558) is interpreted as a memory address. So, a pointer is a special variable that *points to* a location in memory.

# ### Note

Memory locations are typically addressed using *hexadecimal* notation. This