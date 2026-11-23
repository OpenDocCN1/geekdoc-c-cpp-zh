When you use the new keyword, memory is allocated on the heap. The following code creates a variable ptr on the stack initialized with nullptr, and then allocates memory on the heap to which ptr points:

```
int* ptr = nullptr;
ptr = new int;
```

This can also be written as a one-liner:

```
int* ptr = new int;
```

Figure 7-2 shows the state of memory after this code is executed. Notice that the variable ptr is still on the stack even though it points to memory on the heap. A pointer is just a variable and can live on either the stack or the heap, although this fact is easy to forget. Dynamic memory, however, is always allocated on the heap.

![](bbox=[0.56, 0.25, 0.93, 0.36])

> WARNING As a rule of thumb, every time you declare a pointer variable, you should immediately initialize it with either a proper pointer or nullptr. Don't leave it uninitialized!

The next example shows that pointers can exist both on the stack and on the heap:

```
int** handle = nullptr;
handle = new int*;
*handle = new int;
```

The preceding code first declares a pointer to a pointer to an integer as the variable handle. It then dynamically allocates enough memory to hold a pointer to an integer, storing the pointer to that new memory in handle. Next, that memory (*handle) is assigned a pointer to another section of dynamic memory that is big enough to hold the integer. Figure 7-3 shows the two levels of pointers with one pointer residing on the stack (handle) and the other residing on the heap (*handle).

![](bbox=[0.14, 0.68, 0.55, 0.82])

FIGURE 7-3