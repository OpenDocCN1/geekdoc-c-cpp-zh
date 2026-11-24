Don't use these functions in C++. In particular, `memset()` typically interferes with the guarantees offered by constructors.

# ## 27.5.3 An example: strcpy()

The definition of `strcpy()` is both famous and infamous as an example of the terse style that C (and C++) is capable of:

```
```cpp
char* strcpy(char* p, const char* q)
{
    while (*p++ = *q++);
    return p;
}
```
```

We leave to you the explanation of why this actually copies the C-style string `q` into `p`.

# ### TRY THIS

Is this implementation of `strcpy()` correct? Explain why.

If you can't explain why, we won't consider you a C programmer (however competent you are at programming in other languages). Every language has its own idioms, and this is one of C's.

# ## 27.5.4 A style issue

We have quietly taken sides in a long-standing, often furiously debated, and largely irrelevant style issue. We declare a pointer like this:

```
```cpp
char* p; // p is a pointer to a char
```
```

and not like this:

```
```cpp
char *p; /* p is something that you can dereference to get a char */
```
```

The placement of the whitespace is completely irrelevant to the compiler, but programmers care. Our style (common in C++) emphasizes the type of the variable being declared, whereas the other style (more common in C) emphasizes the use of the variable. Note that we don't recommend declaring many variables in a single declaration:

```
```cpp
char c, *p, a[177], *f(); /* legal, but confusing */
```
```