which simply defines the tag `S` for use in later declarations. Finally, there is the incomplete declaration

```
struct S;
```

which informs the compiler that `S` is a structure tag to be defined later.

+   4. abc is the structure tag, not the name of a variable, so the assignment statements are illegal.

+   5. abc is a type name, not the name of a variable, so the assignment statements are illegal.

+   6. Because x is stored in static memory, the initializer for c need not be given; the example below omits it.

```
struct {
    int     a;
    char    b[10];
    float   c;
} x = { 3, "hello" };
```

+   8. With 16 bit integers, two bytes are wasted, one after each character. With 32 bit integers, six are wasted. Note that space is lost after c in order to guarantee that the structure ends at the most stringent boundary. If this were not done, the next variable allocated might not begin at the proper boundary.

+   9. The following are all implementation dependent:
+   a. whether the fields are allocated right to left or left to right;
+   b. whether fields too large to fit in the remaining bits of a word begin there anyway and cross the boundary to the next word or begin in the next word;
+   c. whether signed or unsigned arithmetic is used for fields declared signed; and
+   d. the maximum size of an individual field.

+   10. One or the other of the following declarations will be correct, depending on whether the compiler allocates bit fields from left to right or from right to left.

```
struct FLOAT_FORMAT {
    unsigned int    sign:1;
    unsigned int    exponent:7;
    unsigned int    fraction:24;
};
```

```
struct FLOAT_FORMAT {
    unsigned int    fraction:24;
    unsigned int    exponent:7;
    unsigned int    sign:1;
};
```

+   12. It can either be 2 or -2, depending on whether the compiler uses signed or unsigned arithmetic.

+   13. A union is being used as if it were a structure. On a machine with 32 bit integers and floats, the second assignment will completely replace the value stored by the first, and the last assignment will replace the first eight bits of the value stored by the second. The integer and floating-point members therefore print as garbage, but the character prints correctly.