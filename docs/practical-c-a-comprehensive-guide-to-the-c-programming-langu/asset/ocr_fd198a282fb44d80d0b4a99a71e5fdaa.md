# 3.4 LIST, SET, AND MAP

Unlike languages such as Python or Java, C does not provide built-in support for data structures like lists, sets, or maps. However, these data structures can be implemented in C using its fundamental building blocks, such as arrays for lists, and structures and pointers for sets and maps. In this chapter, we will explore how to implement and use these data structures in C.

# List

A list is a collection of elements with a specific order. In C, we can use an array to implement a list. Here's an example:

C:

```
```c
#include <stdio.h>

int main() {
    int list[5] = {1, 2, 3, 4, 5};
    for (int i = 0; i < 5; i++) {
        printf("%d ", list[i]);
    }
    return 0;
}
```
```

In this example, we declare an array of integers and initialize it with five elements. We then print out each element of the list.

# Set

A set is a collection of unique elements. In C, we can implement a set using an array along with some additional logic to ensure uniqueness. Here's a simple example: