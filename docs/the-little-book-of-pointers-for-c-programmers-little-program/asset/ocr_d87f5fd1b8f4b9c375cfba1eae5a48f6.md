# But this won't work:

```
MYSTRUCT *p;
void *v;
v = p + 3;
printf("v->a %d\n", q->a);   // This is incorrect
```

This, however, will work (because I explicitly cast v to point to MYSTRUCT, so the compiler now knows (since I've told it, using the cast) what data type it is working with:

```
printf("v->a %d\n", ((MYSTRUCT*)v)->a);
```

# Arrays of Structs May be Padded

Before we leave this subject, let's finally consider the implications of an array of structs in which the structs may not be completely 'filled' with data.

This would occur when some of the contiguous data fields contain data of different sizes as was the case in the version of MYSTRUCT that defined an int (4 bytes), followed by a double (8 bytes), then an int (4 bytes) then a long long int (8 bytes):

| A | A | A | A | \0 | \0 | \0 | \0 |
|---|---|---|---|---|---|---|---|
| B | B | B | B | B | B | B | B |
| C | C | C | C | \0 | \0 | \0 | \0 |
| D | D | D | D | D | D | D | D |

The memory between the 4-byte fields and the 8-byte fields that follow is unused. If I allocate memory using the calloc() function, this unused memory will be filled with zeros as shown above.

Let's consider how you might use pointer arithmetic to move through the memory used to store a struct in 4-byte increments. Here I'll use my generic pointer, v. I'll use this inside a for loop:

```
for (int i = 0; i < sizeof(MYSTRUCT) / sizeof(int); i++) {
    printf("v[%d]=%d\n", i, ((int*)v)[i]);
}
```

At each turn through the loop I need to increment v by the size of MYSTRUCT divided by the size of an int. While I am going to use the sizeof operator to calculate these sizes