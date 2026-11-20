```
if ( [nameOne length] == YES )
{
// Do something with non-zero length string
}
```

The condition is false.

Recall that BOOL is actually an integer type and that YES is a defined constant with a value of one:

```
#define YES (BOOL)1
```

The length of the string in the preceding example is five. Five does not equal one. This is the proper way to write the preceding if statement:

```
// Correct
if ( [nameOne length] )
{
// Do something with non-zero length string
}
```

If you want to be more explicit, you can write:

```
// Also correct
if ( [nameOne length] != 0 )
{
// Do something with non-zero length string
}
```

# # Testing Objects for Equality

A common use of if statements is to check to see if two expressions are the same. This is simple and uncontroversial with primitive numeric types:

```
int b = ...;
int a = 9;
```

```
if ( a == b )
{
printf("The same\n" );
}
```

When b is set to 9, the expression in parentheses is true; otherwise, it is false.