it got back from malloc in any way, because that null pointer by definition points nowhere. (“It cannot use a null pointer in any way” means that the program cannot use the * or [] operators on such a pointer value, or pass it to any function that expects a valid pointer.) A call to malloc, with an error check, typically looks something like this: int *ip = (int *)malloc(100 * sizeof(int));

```
if(ip == NULL)
{
printf("out of memory\n");
exit or return
}
```

After printing the error message, this code should return to its caller, or exit from the program entirely; it cannot proceed with the code that would have used ip.

Of course, in our examples so far, we’ve still limited ourselves to “fixed size” regions of memory, because we’ve been calling malloc with fixed arguments like 10 or 100. (Our call to getline is still limited to 100-character lines, or whatever number we set the linelen variable to; our ip variable still points at only 100 ints.) However, since the sizes are now values which can in principle be determined at run-time, we’ve at least moved beyond having to recompile the program (with a bigger array) to accommodate longer lines, and with a little more work, we could arrange that the “arrays” automatically grew to be as large as required. (For example, we could write something like getline which could read the longest input line actually seen).

# 12.2.2 Allocating memory with calloc

calloc is another memory allocation function that is normally used for requesting memory space at run time for storing derived data types such as arrays and structures. While malloc allocates a single block of storage space, calloc allocates multiple blocks of storage, each of the same size, and then sets all bytes to zero. The general form of calloc is:
ptr=(cast-type *)calloc(n, elem-size);