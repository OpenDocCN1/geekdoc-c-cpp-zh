save the modified buffers (possibly under a “recovered” name), while for other programs, users may find the default behavior acceptable, even if it is unpleasant.

Some memory bugs are more insidious. If you write past the end of an array in C++, your program will probably not crash at that point. However, if that array was on the stack, you may have written into a different variable or array, changing values that won’t show up until later in the program. Alternatively, if the array was on the free store, you could cause memory corruption in the free store, which will cause errors later when you attempt to allocate or free more memory dynamically.

Chapter 7, “Memory Management,” introduces some of the common memory errors from the perspective of what to avoid when you’re coding. This section discusses memory errors from the perspective of identifying problems in code that exhibits bugs. You should be familiar with the discussion in Chapter 7 before continuing with this section.

> WARNING Most, if not all, of the following memory problems can be avoided by using smart pointers instead of raw pointers.

# Categories of Memory Errors

To debug memory problems, you should be familiar with the types of errors that can occur. This section describes the major categories of memory errors. Each category lists different types of memory errors, including a small code example demonstrating each error, and a list of possible symptoms that you might observe. Note that a symptom is not the same thing as a bug: a symptom is an observable behavior caused by a bug.

# Memory-Freeing Errors

The following table summarizes five major errors that involve freeing memory:

| ERROR TYPE | SYMPTOMS | EXAMPLE |
| :--- | :--- | :--- |
| Memory leak | Process memory usage grows over time. Process runs more slowly over time. Eventually, depending on the OS, operations and system calls fail because of lack of memory. | void memoryLeak()
{
 int* p { new int[1000] };
 return; // Not freeing p
} |
| Using mismatched allocation and free operations | Does not usually cause a crash immediately. This type of error can cause memory corruption on some platforms, which might show up as a crash later in the program. Certain mismatches can also cause memory leaks. | void mismatchedFree()
{
 int* p1{(int*)malloc(sizeof(int))};
 int* p2{new int};
 int* p3{new int[1000]};
 delete p1; // Should use free()!
 delete[] p2; // Should use delete[]!
 free(p3); // Should use delete[]
} |