```
1 errno = 0;
2 p2 = realloc(p, size);
3 if (p2 == NULL) {
4 if (errno == ENOMEM) {
5 free(p);
6 }
7 return;
8 }
```

However, this solution will not work on AIX and glibc, where errno is unchanged.

One obvious solution to this problem is to never allocate 0 bytes:

Click here to view code image

```
1 char *p2;
2 char *p = malloc(100);
3 ...
4 if ((nsize == 0) || (p2 = realloc(p, nsize)) == NULL) {
5 free(p);
6 p = NULL;
7 return NULL;
8 }
9 p = p2;
```

Such tests could be encapsulated in a wrapper for each memory function so that, for example, malloc_s(0) would always return a null pointer, realloc_s(p, 0) would always return a null pointer, and p will be unchanged. These wrappers could be used to provide portable behavior across multiple implementations.

# DR #400

The C Standard is continually amended through a defect-reporting process. At any given time, the standard consists of the base approved standard, any approved technical corrigenda, and the record of committee responses to defect reports.

Defect report 400, “realloc with size zero problems,” was the first defect opened against C11 and can be found in the record of responses on the WG14 Web site at www.open-std.org/jtc1/sc22/wg14/www/docs/dr_400.htm.

This defect is still open, but the proposed technical corrigendum is to make the following changes:

In Section 7.22.3, “Memory management functions,” paragraph 1, change

> If the size of the space requested is zero, the behavior is implementation-defined: either a null pointer is returned, .

to

> If the size of the space requested is zero, the behavior is implementation-defined: either a null pointer is returned to indicate an error, ...

This change is to clarify the original intent of the standard.

In Section 7.22.3.5, “The realloc function,” change the final sentence of paragraph 3 from

> If memory for the new object cannot be allocated, the old object is not deallocated and its value is unchanged.

to

> If size is nonzero and memory for the new object is not allocated, the old object is not deallocated. If size is zero and memory for the new object is not allocated, it is implementation-defined whether the old object is deallocated. If the old object is not deallocated, its value shall be unchanged.

This change makes existing implementations conforming.

In Section 7.22.3.5, change paragraph 4 from

> The realloc function returns a pointer to the new object (which may have the same value as a pointer to the old object), or a null pointer if the new object could not be allocated.

to

> The realloc function returns a pointer to the new object (which may have the same value as a pointer to the old object), or a null pointer if the new object has not been allocated.

This change, again, makes existing implementations conforming but allows implementations to return a null pointer for reasons other than that the new object could not be allocated.

Add to Section 7.31.12, “General utilities,” a new paragraph (paragraph 2):

> Invoking realloc with a size argument equal to zero is an obsolescent feature.