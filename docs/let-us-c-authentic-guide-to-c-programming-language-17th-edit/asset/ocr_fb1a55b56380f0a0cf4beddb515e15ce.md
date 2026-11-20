# Answer

A program is 'const correct' if it never changes (a more common term is mutates) a constant object.

# Question 62

What is the difference in the following declarations?

```
const char *p;
char *const p;
```

# Answer

There is no difference.

# Question 63

To free() we only pass the pointer to the block of memory that we want to deallocate. Then how does free() know how many bytes it should deallocate?

# Answer

In most implementations of malloc() the number of bytes allocated is stored adjacent to the allocated block. Hence, it is simple for free() to know how many bytes to deallocate.

# Question 64

Suppose we use realloc() to increase the allocated space for a 20-integer array to a 40-integer array. Will it increase the array space at the same location at which the array is present or will it try to find a different place for the bigger array?

# Answer

Both. If the first strategy fails then it adopts the second. If the first is successful it returns the same pointer that you passed to it otherwise it returns a different pointer for the newly allocated space.

# Question 65

When reallocating memory if any other pointers point into the same piece of memory do we have to readjust these other pointers or do they get readjusted automatically?

# Answer

If realloc() expands allocated memory at the same place then there is no need of readjustment of other pointers. However, if it allocates a