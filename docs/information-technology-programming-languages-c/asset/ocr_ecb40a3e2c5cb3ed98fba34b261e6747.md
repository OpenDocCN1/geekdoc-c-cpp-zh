(2.4) — frozen, set when the program has requested that the array object not be altered, reallocated, or freed.
— end note]

3 [Note: For the sake of exposition, the maintained data is presented here as:

+   (3.1) — strstmode, the attributes of the array object associated with the strstreambuf object;
+   (3.2) — int alsize, the suggested minimum size for a dynamic array object;
+   (3.3) — void* (*palloc)(size_t), points to the function to call to allocate a dynamic array object;
+   (3.4) — void (*pfree)(void*), points to the function to call to free a dynamic array object.
+   — end note]

4 Each object of class strstreambuf has a seekable area, delimited by the pointers seeklow and seekhigh. If gnext is a null pointer, the seekable area is undefined. Otherwise, seeklow equals gbeg and seekhigh is either pend, if pend is not a null pointer, or gend.

# D.6.1.1 strstreambuf constructors

```
explicit strstreambuf(streamsize alsize_arg = 0);
```

1 Effects: Constructs an object of class strstreambuf, initializing the base class with streambuf(). The postconditions of this function are indicated in Table 142.

Table 142 — strstreambuf(streamsize) effects

| Element | Value |
|---|---|
| strmode | dynamic |
| alsize | alsize_arg |
| palloc | a null pointer |
| pfree | a null pointer |

```
strstreambuf(void* (*palloc_arg)(size_t), void (*pfree_arg)(void*));
```

2 Effects: Constructs an object of class strstreambuf, initializing the base class with streambuf(). The postconditions of this function are indicated in Table 143.

Table 143 — strstreambuf(void* (*)(size_t), void (*)(void*)) effects

| Element | Value |
|---|---|
| strmode | dynamic |
| alsize | an unspecified value |
| palloc | palloc_arg |
| pfree | pfree_arg |

```
strstreambuf(char* gnext_arg, streamsize n, char* pbeg_arg = nullptr);
strstreambuf(signed char* gnext_arg, streamsize n,
signed char* pbeg_arg = nullptr);
strstreambuf(unsigned char* gnext_arg, streamsize n,
unsigned char* pbeg_arg = nullptr);
```

3 Effects: Constructs an object of class strstreambuf, initializing the base class with streambuf(). The postconditions of this function are indicated in Table 144.