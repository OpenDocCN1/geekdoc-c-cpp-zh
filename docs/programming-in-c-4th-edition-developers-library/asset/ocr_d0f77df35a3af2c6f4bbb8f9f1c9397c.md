![](bbox=[0.11, 0.06, 0.39, 0.08])

```
#define IS_LOWER_CASE(x) ( ((x) >= 'a') && ((x) <= 'z') )
```

and thereby permits expressions such as

```
if ( IS_LOWER_CASE (c) )
...
```

to be written. You can even use this macro in a subsequent macro definition to convert an ASCII character from lowercase to uppercase, leaving any nonlowercase character unchanged:

![](bbox=[0.11, 0.27, 0.39, 0.29])

```
#define TO_UPPER(x) ( IS_LOWER_CASE (x) ? (x) - 'a' + 'A' :
(x) )
```

# The program loop

![](bbox=[0.11, 0.37, 0.39, 0.39])

```
while ( *string != '\0' )
{
	*string = TO_UPPER (*string);
	++string;
}
```

would sequence through the characters pointed to by string, converting any lowercase characters in the string to uppercase.5

5. There are a host of functions in the library for doing character tests and conversions. For example, islower and toupper serve the same purpose as the macros IS_LOWER_CASE and TO_UPPER. For more details, consult Appendix B, “The Standard C Library.”

# Variable Number of Arguments to Macros

A macro can be defined to take an indeterminate or variable number of arguments. This is specified to the preprocessor by putting three dots at the end of the argument list. The remaining arguments in the list are collectively referenced in the macro definition by the special identifier __VA_ARGS__. As an example, the following defines a macro called debugPrintf to take a variable number of arguments:

![](bbox=[0.11, 0.79, 0.39, 0.81])

```
#define debugPrintf(...) printf ("DEBUG: " __VA_ARGS__ );
```

Legitimate macro uses would include

![](bbox=[0.11, 0.88, 0.39, 0.9])

```
debugPrintf ("Hello world!\n");
```