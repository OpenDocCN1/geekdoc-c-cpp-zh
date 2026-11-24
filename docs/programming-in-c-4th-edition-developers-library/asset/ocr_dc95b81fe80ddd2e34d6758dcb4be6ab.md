macro argument. Any double quotation marks or backslashes in the argument are preserved by the preprocessor. So

```
```
str ("hello")
```
```

produces

```
```
"\\"hello\\""
```
```

A more practical example of the use of the # operator might be in the following macro definition:

Click here to view code image

```
```
#define printint(var) printf ( # var " = %i\\n", var)
```
```

This macro is used to display the value of an integer variable. If count is an integer variable with a value of 100, the statement

```
```
printint (count);
```
```

is expanded into

Click here to view code image

```
```
printf ("count" " = %i\\n", count);
```
```

which, after string concatenation is performed on the two adjacent strings, becomes

Click here to view code image

```
```
printf ("count = %i\\n", count);
```
```

So the # operator gives you a means to create a character string out of a macro argument. Incidentally, a space between the # and the parameter name is optional.

# The ## Operator

This operator is used in macro definitions to join two tokens together. It is preceded (or followed) by the name of a parameter to the macro. The preprocessor takes the actual argument to the macro that is supplied when the macro is invoked and creates a single token out of that argument and whatever token follows (or precedes) the ##.

Suppose, for example, you have a list of variables x1 through x100. You can write a macro called printx that simply takes as its argument an integer value 1 through 100 and that displays the corresponding x variable as shown:

Click here to view code image

```
```
#define printx(n) printf ("%i\\n", x ## n)
```
```