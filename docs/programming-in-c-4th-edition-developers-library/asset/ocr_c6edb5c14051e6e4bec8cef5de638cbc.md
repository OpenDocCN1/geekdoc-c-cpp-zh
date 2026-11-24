```
// Function to count the characters in a string - Pointer version

#include <stdio.h>

int stringLength (const char *string)
{
    const char *cptr = string;

    while ( *cptr )
        ++cptr;

    return cptr - string;
}

int main (void)
{
    int stringLength (const char *string);

    printf ("%i ", stringLength ("stringLength test"));
    printf ("%i ", stringLength (""));
    printf ("%i\n", stringLength ("complete"));

    return 0;
}
```

| Program 10.15 Output |
|---|
| 17 0 8 |

# ## Pointers to Functions

Of a slightly more advanced nature, but presented here for the sake of completeness, is the notion of a pointer to a function. When working with pointers to functions, the C compiler needs to know not only that the pointer variable points to a function, but also the type of value returned by that function as well as the number and types of its arguments. To declare a variable fnPtr to be of type “pointer to function that returns an int and that takes no arguments,” the declaration

```
int (*fnPtr) (void);
```

can be written. The parentheses around *fnPtr are required because otherwise the C compiler treats the preceding statement as the declaration of a function called fnPtr that returns a pointer to an int (because the function call operator () has higher precedence than the pointer indirection operator *). To set your function pointer pointing to a specific function, you simply assign