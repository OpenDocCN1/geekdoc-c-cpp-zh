

    out[i] = in[i] + in[i + 1];
}

Here's a simple tree structure, where each tree node holds data of type PAYLOAD plus two subtrees.

```
struct foo
{
    PAYLOAD payload;
    struct foo *left;
    struct foo *right;
};
```

Now here's a function to null out both pointers in the left subtree.

```
void
null_left (struct foo *a)
{
    a->left->left = NULL;
    a->left->right = NULL;
}
```

Since *a and a->left have the same data type, they could legitimately alias (see Appendix B [Aliasing], page 217). Therefore, the compiled code for null_left must read a->left again from memory when executing the second assignment statement.

We can enable optimization, so that it does not need to read a->left again, by writing null_left in a less obvious way.

```
void
null_left (struct foo *a)
{
    struct foo *b = a->left;
    b->left = NULL;
    b->right = NULL;
}
```

A more elegant way to fix this is with restrict.

```
void
null_left (struct foo *restrict a)
{
    a->left->left = NULL;
    a->left->right = NULL;
}
```

Declaring a as restrict asserts that other pointers such as a->left will not point to the same memory space as a. Therefore, the memory location a->left->left cannot be the same memory as a->left. Knowing this, the compiled code may avoid reloading a->left for the second statement.

## 22 Functions

We have already presented many examples of functions, so if you’ve read this far, you basically understand the concept of a function. It is vital, nonetheless, to have a chapter in the manual that collects all the information about functions.

### 22.1 Function Definitions

We have already presented many examples of function definitions. To summarize the rules, a function definition looks like this:

```
returntype
functionname (param_declarations...)
{
body
}
```

The part before the open-brace is called the function header.

Write void as the returntype if the function does not return a value.

### 22.1.1 Function Parameter Variables

A function parameter variable is a local variable (see Section 20.5 [Local Variables], page 123) used within the function to store the value passed as an argument in a call to the function. Usually we say “function parameter” or “parameter” for short, not mentioning the fact that it’s a variable.

We declare these variables in the beginning of the function definition, in the parameter list. For example,

```
fib (int n)
```

has a parameter list with one function parameter n, which has type int.

Function parameter declarations differ from ordinary variable declarations in several ways:

- Inside the function definition header, commas separate parameter declarations, and each parameter needs a complete declaration including the type. For instance, if a function foo has two int parameters, write this:

```
foo (int a, int b)
```

You can share the common int between the two declarations:

```
foo (int a, b) /* Invalid! */
```

- A function parameter variable is initialized to whatever value is passed in the function call, so its declaration cannot specify an initial value.

- Writing an array type in a function parameter declaration has the effect of declaring it as a pointer. The size specified for the array has no effect at all, and we normally omit the size. Thus,

```
foo (int a[5])
foo (int a[])
foo (int *a)
```

are equivalent.

- The scope of the parameter variables is the entire function body, notwithstanding the fact that they are written in the function header, which is just outside the function body.

If a function has no parameters, it would be most natural for the list of parameters in its definition to be empty. But that, in C, has a special meaning for historical reasons: “Do not check that calls to this function have the right number of arguments.” Thus,

```
int
foo ()
{
    return 5;
}
```

```
int
bar (int x)
{
    return foo (x);
}
```

would not report a compilation error in passing x as an argument to foo. By contrast,

```
int
foo (void)
{
    return 5;
}
```

```
int
bar (int x)
{
    return foo (x);
}
```

would report an error because foo is supposed to receive no arguments.

### 22.1.2 Forward Function Declarations

The order of the function definitions in the source code makes no difference, except that each function needs to be defined or declared before code uses it.

The definition of a function also declares its name for the rest of the containing scope. But what if you want to call the function before its definition? To permit that, write a compatible declaration of the same function, before the first call. A declaration that prefigures a subsequent definition in this way is called a forward declaration. The function declaration can be at top level or within a block, and it applies until the end of the containing scope.

See Section 22.2 [Function Declarations], page 136, for more information about these declarations.

### 22.1.3 Static Functions

The keyword static in a function definition limits the visibility of the name to the current compilation module. (That’s the same thing static does in variable declarations; see Section 20.6 [File-Scope Variables], page 124). For instance, if one compilation module contains this code:

```
static int
foo (void)
{
  ...
}
```

then the code of that compilation module can call foo anywhere after the definition, but other compilation modules cannot refer to it at all.

To call foo before its definition, it needs a forward declaration, which should use static since the function definition does. For this function, it looks like this:

```
static int foo (void);
```

It is generally wise to use static on the definitions of functions that won’t be called from outside the same compilation module. This makes sure that calls are not added in other modules. If programmers decide to change the function’s calling convention, or understand all the consequences of its use, they will only have to check for calls in the same compilation module.

### 22.1.4 Arrays as Parameters

Arrays in C are not first-class objects: it is impossible to copy them. So they cannot be passed as arguments like other values. See Section 16.6 [Limitations of C Arrays], page 94. Rather, array parameters work in a special way.

### 22.1.4.1 Array parameters are pointers

Declaring a function parameter variable as an array really gives it a pointer type. C does this because an expression with array type, if used as an argument in a function call, is converted automatically to a pointer (to the zeroth element of the array). If you declare the corresponding parameter as an “array”, it will work correctly with the pointer value that really gets passed.

This relates to the fact that C does not check array bounds in access to elements of the array (see Section 16.1 [Accessing Array Elements], page 91).

For example, in this function,

```
void
clobber4 (int array[20])
{
  array[4] = 0;
}
```

the parameter array’s real type is int *; the specified length, 20, has no effect on the program. You can leave out the length and write this:

```
void
clobber4 (int array[])
{
array[4] = 0;
}
```

or write the parameter declaration explicitly as a pointer:

```
void
clobber4 (int *array)
{
    array[4] = 0;
}
```

They are all equivalent.

### 22.1.4.2 Passing array arguments

The function call passes this pointer by value, like all argument values in C. However, the result is paradoxical in that the array itself is passed by reference: its contents are treated as shared memory—shared between the caller and the called function, that is. When clobber4 assigns to element 4 of array, the effect is to alter element 4 of the array specified in the call.

```
#include <stdio.h> /* Defines NULL. */
#include <stdlib.h> /* Declares malloc. */
/* Defines EXIT_SUCCESS. */

int
main (void)
{
    int data[] = {1, 2, 3, 4, 5, 6};
    int i;

    /* Show the initial value of element 4. */
    for (i = 0; i < 6; i++)
        printf ("data[%d] = %d\n", i, data[i]);

    printf ("\n");

    clobber4 (data);

    /* Show that element 4 has been changed. */
    for (i = 0; i < 6; i++)
        printf ("data[%d] = %d\n", i, data[i]);

    printf ("\n");

    return EXIT_SUCCESS;
}
```

shows that data[4] has become zero after the call to clobber4.

The array data has 6 elements, but passing it to a function whose argument type is written as int [20] is not an error, because that really stands for int *. The pointer that

