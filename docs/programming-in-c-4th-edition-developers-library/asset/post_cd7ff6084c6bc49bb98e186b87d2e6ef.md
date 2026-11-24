
```
if ( IS_LEAP_YEAR ( next_year ) )
...
```

to test whether the value of next_year were a leap year. In the preceding statement, the definition for IS_LEAP_YEAR would be directly substituted inside the if statement, with the argument next_year replacing y wherever it appeared in the definition. So the if statement would actually be seen by the compiler as

Click here to view code image

```
if ( next_year % 4 == 0 && next_year % 100 != 0 \
|| next_year % 400 == 0 )
...
```

In C, definitions are frequently called macros. This terminology is more often applied to definitions that take one or more arguments. An advantage of implementing something in C as a macro, as opposed to as a function, is that in a macro, the type of the argument is not important. For example, consider a macro called SQUARE that simply squares its argument. The definition

```
#define SQUARE( x ) x * x
```

enables you to subsequently write statements, such as

```
y = SQUARE ( v );
```

to assign the value of v^2 to y. The point to be made here is that v can be of type int, long, or float, for example, and the same macro can be used. If SQUARE were implemented as a function that took an int argument, for example, you couldn't use it to calculate the square of a double value. One consideration about macro definitions, which might be relevant to your application: Because macros are directly substituted into the program by the preprocessor, they inevitably use more memory space than an equivalently defined function. On the other hand, because a function takes time to call and to return, this overhead is avoided when a macro definition is used instead.

Although the macro definition for SQUARE is straightforward, there is an interesting pitfall to avoid when defining macros. As has been described, the statement

```
y = SQUARE ( v );
```

assigns the value of v^2 to y. What do you think would happen in the case of the statement

```
y = SQUARE ( v + 1 );
```

This statement does not assign the value of (v + 1)^2 to y as you would expect. Because the preprocessor performs a literal text substitution of the argument into the macro definition, the preceding expression would actually be evaluated as

```
y = v + 1 * v + 1;
```

which would obviously not produce the expected results. To handle this situation properly, parentheses are needed in the definition of the SQUARE macro:

Click here to view code image

```
#define SQUARE(x) ( (x) * (x) )
```

Even though the preceding definition might look strange, remember that it is the entire expression as given to the SQUARE macro that is literally substituted wherever x appears in the definition. With your new macro definition for SQUARE, the statement

```
y = SQUARE (v + 1);
```

is then correctly evaluated as

```
y = ( (v + 1) * (v + 1) );
```

The conditional expression operator can be particularly handy when defining macros. The following defines a macro called MAX that gives the maximum of two values:

Click here to view code image

```
#define MAX(a,b) ( (a) > (b) ? (a) : (b) )
```

This macro enables you to subsequently write statements such as

```
limit = MAX (x + y, minValue);
```

which would assign to limit the maximum of x + y and minValue. Parentheses were placed around the entire MAX definition to ensure that an expression such as

```
MAX (x, y) * 100
```

gets evaluated properly; and parentheses were individually placed around each argument to ensure that expressions such as

```
MAX (x & y, z)
```

get correctly evaluated. The bitwise AND operator has lower precedence than the > operator used in the macro. Without the parentheses in the macro definition, the > operator would be evaluated before the bitwise AND, producing the incorrect result.

The following macro tests if a character is a lowercase letter:

![](img/53cbcce157d8fbfeb3d05bfec667ca97_361_0.png)

```
#define IS_LOWER_CASE(x) ( ((x) >= 'a') && ((x) <= 'z') )
```

and thereby permits expressions such as

```
if ( IS_LOWER_CASE (c) )
...
```

to be written. You can even use this macro in a subsequent macro definition to convert an ASCII character from lowercase to uppercase, leaving any nonlowercase character unchanged:

![](img/53cbcce157d8fbfeb3d05bfec667ca97_361_1.png)

```
#define TO_UPPER(x) ( IS_LOWER_CASE (x) ? (x) - 'a' + 'A' : (x) )
```

## The program loop

![](img/53cbcce157d8fbfeb3d05bfec667ca97_361_2.png)

```
while ( *string != '\0' )
{
	*string = TO_UPPER (*string);
	++string;
}
```

would sequence through the characters pointed to by string, converting any lowercase characters in the string to uppercase.5

5. There are a host of functions in the library for doing character tests and conversions. For example, islower and toupper serve the same purpose as the macros IS_LOWER_CASE and TO_UPPER. For more details, consult Appendix B, “The Standard C Library.”

## Variable Number of Arguments to Macros

A macro can be defined to take an indeterminate or variable number of arguments. This is specified to the preprocessor by putting three dots at the end of the argument list. The remaining arguments in the list are collectively referenced in the macro definition by the special identifier __VA_ARGS__. As an example, the following defines a macro called debugPrintf to take a variable number of arguments:

![](img/53cbcce157d8fbfeb3d05bfec667ca97_361_3.png)

```
#define debugPrintf(...) printf ("DEBUG: " __VA_ARGS__ );
```

Legitimate macro uses would include

![](img/53cbcce157d8fbfeb3d05bfec667ca97_361_4.png)

```
debugPrintf ("Hello world!\n");
```

as well as

Click here to view code image

```
debugPrintf ("i = %i, j = %i\n", i, j);
```

In the first case, the output would be

```
DEBUG: Hello world!
```

And in the second case, if i had the value 100 and j the value 200, the output would be

```
DEBUG: i = 100, j = 200
```

The printf () call in the first case gets expanded into

Click here to view code image

```
printf ("DEBUG: " "Hello world!\n");
```

by the preprocessor, which also concatenates the adjacent character string constants together. So the final printf () call looks like this:

Click here to view code image

```
printf ("DEBUG: Hello world!\n");
```

## The # Operator

If you place a # in front of a parameter in a macro definition, the preprocessor creates a constant string out of the macro argument when the macro is invoked. For example, the definition

```
#define str(x) # x
```

causes the subsequent invocation

```
str (testing)
```

to be expanded into

```
"testing"
```

by the preprocessor. The printf () call

Click here to view code image

```
printf (str (Programming in C is fun.\n));
```

is therefore equivalent to

Click here to view code image

```
printf ("Programming in C is fun.\n");
```

The preprocessor literally inserts double quotation marks around the actual macro argument. Any double quotation marks or backslashes in the argument are preserved by the preprocessor. So

```
str ("hello")
```

produces

```
"\"hello\""
```

A more practical example of the use of the # operator might be in the following macro definition:

Click here to view code image

```
#define printint(var) printf ( # var " = %i\n", var)
```

This macro is used to display the value of an integer variable. If count is an integer variable with a value of 100, the statement

```
printint (count);
```

is expanded into

Click here to view code image

```
printf ("count" " = %i\n", count);
```

which, after string concatenation is performed on the two adjacent strings, becomes

Click here to view code image

```
printf ("count = %i\n", count);
```

So the # operator gives you a means to create a character string out of a macro argument. Incidentally, a space between the # and the parameter name is optional.

## The ## Operator

This operator is used in macro definitions to join two tokens together. It is preceded (or followed) by the name of a parameter to the macro. The preprocessor takes the actual argument to the macro that is supplied when the macro is invoked and creates a single token out of that argument and whatever token follows (or precedes) the ##.

Suppose, for example, you have a list of variables x1 through x100. You can write a macro called printx that simply takes as its argument an integer value 1 through 100 and that displays the corresponding x variable as shown:

Click here to view code image

```
#define printx(n) printf ("%i\n", x ## n)
```
