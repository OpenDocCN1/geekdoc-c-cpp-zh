```
printChars( '\n', 1);
```

This illustrates the flexibility of the printChars function.

# Backwards Right Triangle Example

To further illustrate the combinatorial powers of functions, let's now develop a function that prints a "backwards" triangle. For example, a backwards triangle with five rows formed with stars would look like the following:

```
*****
****
***
**
*
```

Some analysis will yield a very similar function to printTriangle, but one that goes through the loop in the opposite order:

```
// Pre-conditions: c is a printable character and n >= 0.
// Post-conditions: A backward triangle design will be
// printed with the character c on n rows.
Void printBackTriangle(char c, int n) {
    int i;
    for (i=n; i>0; i--) {
        printChars(c, i);
        printf("\n");
    }
}
```

# Sideways Pyramid Example

Now, consider the problem of printing a sideways pyramid:

```
*
**
***
****
*****
******
*****
****
***
**
*
```

After we carefully examine this shape, a sideways pyramid of size 5, we see that it is really comprised of a regular triangle of size 5, followed by a backwards