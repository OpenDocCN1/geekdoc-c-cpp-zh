The following is one possible way to implement `strlen`:

```
int strlen(char *str)
{
    int length = 0;
    while ((* str) != '\0')
    {
        length ++; // length does not include '\0'
        str ++;
    }
    return(length);
}
```

Section 4.7 explains that when calling a function, the argument `str` stores the address of the first array element. The sixth line increments an integer. The seventh line uses pointer arithmetic, as explained in Section 4.9. The `strlen` function ignores everything after `'\0'`. If the input `str` does not include `'\0'`, `while` does not end. The program keeps increasing `str` (line 7) until it is no longer a valid memory address. As a result, the program's behavior is undefined.

# ## 6.2 String Functions in C

In addition to `strlen`, C provides many functions for processing strings. All functions assume that `'\0'` is an element in the array. Below we introduce a few of these functions.

# ### 6.2.1 Copy: strcpy

This function copies a string into a pre-allocated memory region. This function takes two arguments: The first is the destination and the second is the source. Here is an example:

```
char src[] = {'H', 'e', 'l', 'l', 'o', '\0'}; // must contain '\0'
char dest[6]; // must be 6 or larger
strcpy(dest, src);
```

There are five characters in "Hello" but one element is needed for the null terminator `'\0'` - the destination's size needs to be six or larger. The `strcpy` function does not check whether the destination has enough space. You must ensure that there is enough space at the destination. If the destination does not have enough space, then the program has a serious security problem and may be vulnerable to "buffer overflow attacks". The function `strcpy` has this formula:

```
char *strcpy(char *restrict dest, const char *src);
```

Here `restrict` means `dest` is the only way to access the piece of memory because `src` and `dest` refer to two pieces of non-overlapping memory. Adding `restrict` allows the compiler to improve performance. The word `const` in front of `src` means that the `strcpy` function must not change the content through the pointer `src`.