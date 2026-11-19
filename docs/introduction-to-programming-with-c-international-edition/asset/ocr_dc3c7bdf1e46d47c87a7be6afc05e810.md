# delete operator

To explicitly free the memory created by the `new` operator, use the `delete` operator for the pointer. For example,

```
delete p;
```

# delete a dynamic array

The word `delete` is a keyword in C++. If the memory is allocated for an array, the `[]` symbol must be placed between the `delete` keyword and the pointer to array to release the memory properly. For example,

```
delete [] list;
```

# dangling pointers

After the memory pointed by a pointer is freed, the value of the pointer becomes undefined. Moreover, if some other pointer points to the same memory that was freed, this other pointer is also undefined. These undefined pointers are called *dangling pointers*. Don't apply the dereference operator `*` on dangling pointer. Doing so would cause serious errors.

# delete dynamic memory

> Caution
> Use the `delete` keyword only with the pointer that points to the memory created by the `new` operator. Otherwise, it may cause unexpected problems. For example, the following code is erroneous, because `p` does not point to a memory created using `new`.

```
int x = 10;
int* p = &x;
delete p; // This is wrong
```

You might inadvertently reassign a pointer before deleting the memory to which it points. Consider the following code:

```
1 int* p = new int;
2 *p = 45;
3 p = new int;
```

# memory leak

Line 1 declares a pointer assigned with a memory address for an `int` value, as shown in Figure 11.4a. Line 2 assigns 45 to the variable pointed by `p`, as shown in Figure 11.4b. Line 3 assigns a new memory address to `p`, as shown in Figure 11.4c. The original memory space that holds value 45 is not accessible, because it is not pointed to by any pointer. This memory cannot be accessed and cannot be deleted. This is a memory leak.

![](bbox=[0.35, 0.63, 0.75, 0.68])

(a) `int *p = new int;` allocates memory for an int value and assigns an address to p.

![](bbox=[0.35, 0.72, 0.75, 0.77])

(b) `*p = 45;` assigns 45 to the memory location pointed by p.

Memory at 0013FF60 is not referenced by any pointer. It is a leak.

![](bbox=[0.35, 0.86, 0.75, 0.91])

(c) `p = new int;` assigns a new address to p.

# FIGURE 11.4 Unreferenced memory space causes memory leak.