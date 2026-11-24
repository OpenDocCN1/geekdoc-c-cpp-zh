# Example:

```
```c
main()
{
    int m, n;
    scanf("%d %d", &m, &n);
    float matrix [m] [n]; /* variable-length array */
    . . . . .
    . . . . .
}
```
```

We can specify the values of m and n at run time interactively thus creating the matrix with different size each time the program is run.

# Type Specification in Array Declaration

When we pass arrays as function arguments, we can qualify the dimension parameters with the keyword static. For example:

```
```c
void array (int x [ static 20 ])
{
    . . . . .
}
```
```

The qualifier static guarantees that the array x contains at least the specified number of elements.

# Flexible Arrays in Structures

When designing structures, C99 permits declaration of an array without specifying any size as the last member. This is referred to as a flexible array member. Example:

```
```c
struct find
{
    float x;
    int number;
    float list [ ]; /* flexible array */
};
```
```

# 8 FUNCTIONS IMPLEMENTATION

C99 has introduced some changes in the implementation of functions. They include:

+   - Removal of "default to int" rule
+   - Restriction of "implicit declaration"
+   - Restrictions on return statement
+   - Making functions inline

# Default to int Rule

In ANSI C, when the return type of a function is not specified, the return type is assumed to be int. For example,

```
```c
prod(int a, int b) /* return type is int by default */
{
    return (a*b);
}
```
```

is a valid definition. The return type is assumed to be int by default. The implicit int rule is not valid in C99. It requires an explicit mention of return type, even if the function returns an integer value. The above definition must be written as:

```
```c
int prod(int a, int b) /* explicit type specification */
{
    return (a*b);
}
```
```

Another place where we use implicit int rule is when we declare function parameters using qualifiers. For example, function definitions such as

```
```c
fun1( const a) /* a is int by default */
{
    . . . . .
}
```
```

and

```
```c
fun2 (register x, register y) /* x and y are int */
{
    . . . . .
}
```
```

are not acceptable in C99. The parameters a, x and y must be explicitly declared as int, like:

```
```c
const int a
const register x
```
```

# Explicit Function Declaration

Although prior explicit declaration of function is not technically required in ANSI C, it is required in C99 (like in C++).

# Restrictions on return Statement

In ANSI C, a non-void type function can include a return statement without including a value. For example, the following code is valid in ANSI C.

```
```c
float value (float x, float y)
{
    . . . . .
    return; /* no value included */
}
```
```

But, in C99, if a function is specified as returning a value, its return statement must have a return value specified with it. Therefore, the above definition is not valid in C99. The return statement for the above function may take one of the following forms: