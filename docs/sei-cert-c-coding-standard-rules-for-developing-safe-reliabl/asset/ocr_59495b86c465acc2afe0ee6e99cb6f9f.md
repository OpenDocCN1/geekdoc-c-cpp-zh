```
/* In b.c */
short i; /* UB 15 */
```

# ## 3.7.2 Compliant Solution (Incompatible Object Declarations)

This compliant solution has compatible declarations of the variable `i`:

```
/* In a.c */
extern int i;

int f(void) {
    return ++i;
}

/* In b.c */
int i;
```

# ## 3.7.3 Noncompliant Code Example (Incompatible Array Declarations)

In this noncompliant code example, the variable `a` is declared to have a pointer type in file `a.c` but defined to have an array type in file `b.c`. The two declarations are incompatible, resulting in undefined behavior 15. As before, accessing the object in function `f()` is undefined behavior 37 with the typical effect of triggering a hardware trap.

```
/* In a.c */
extern int *a; /* UB 15 */

int f(unsigned int i, int x) {
    int tmp = a[i]; /* UB 37: read access */
    a[i] = x; /* UB 37: write access */
    return tmp;
}

/* In b.c */
int a[] = { 1, 2, 3, 4 }; /* UB 15 */
```

# ## 3.7.4 Compliant Solution (Incompatible Array Declarations)

This compliant solution declares `a` as an array in `a.c` and `b.c`:

```
/* In a.c */
extern int a[];

int f(unsigned int i, int x) {
    int tmp = a[i];
    a[i] = x;
    return tmp;
}
```