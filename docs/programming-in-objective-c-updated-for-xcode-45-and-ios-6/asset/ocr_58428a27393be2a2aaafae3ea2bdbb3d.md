# Chapter 12 The Preprocessor

tion. Note that when defining a name with arguments, no spaces are permitted between
the defined name and the left parenthesis of the argument list.

With the previous definition, you can write a statement such as the following:

```
if ( IS_LEAP_YEAR ( year ) )
...
```

This tests whether the value of year is a leap year. Or you could write this to test
whether the value of nextYear is a leap year:

```
if ( IS_LEAP_YEAR ( nextYear ) )
...
```

In the preceding statement, the definition for IS_LEAP_YEAR is directly substituted in-
side the if statement, with the argument nextYear replacing y wherever it appears in the
definition. So the compiler would actually see the if statement as follows:

```
if ( nextYear % 4 == 0 && nextYear % 100 != 0 || nextYear % 400 == 0 )
...
```

Definitions are frequently called macros. This terminology is more often applied to def-
initions that take one or more arguments.

This macro, called SQUARE, simply squares its argument:

```
#define SQUARE(x) x * x
```

Although the macro definition for SQUARE is straightforward, you must avoid an inter-
esting pitfall when defining macros. As we have described, the statement
y = SQUARE (v);
assigns the value of v to y. Think about would happen in the case of the following state-
ment:

```
y = SQUARE (v + 1);
```

This statement does not assign the value of (v + 1) to y, as you would expect. Be-
cause the preprocessor performs a literal text substitution of the argument into the macro
definition, the preceding expression is actually evaluated as follows:

```
y = v + 1 * v + 1;
```

This obviously does not produce the expected results. To handle this situation properly,
parentheses are needed in the definition of the SQUARE macro:

```
#define SQUARE(x) ((x) * (x))
```

Even though the previous definition might look strange, remember that the entire ex-
pression as given to the SQUARE macro is literally substituted wherever x appears in the
definition. With your new macro definition for SQUARE, the statement

```
y = SQUARE (v + 1);
```

is then correctly evaluated as