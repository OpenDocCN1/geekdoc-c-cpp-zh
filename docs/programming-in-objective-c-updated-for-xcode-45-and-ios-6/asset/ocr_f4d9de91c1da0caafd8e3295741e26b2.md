# The #define Statement 243

To make things even more interesting, a defined value can itself reference another defined value. So these two #define lines are perfectly valid:

```
#define PI 3.141592654
#define TWO_PI 2.0 * PI
```

The name TWO_PI is defined in terms of the previously defined name PI, thus obviating the need to spell out the value 3.141592654 again.

Reversing the order of the defines, as in this example, is also valid:

```
#define TWO_PI 2.0 * PI
#define PI 3.141592654
```

The rule is that you can reference other defined values in your definitions as long as everything is defined at the time the defined name is used in the program.

Good use of #defines often reduces the need for comments within the program.

Consider the following statement:

```
if ( year % 4 == 0 && year % 100 != 0 || year % 400 == 0 )
...
```

This expression tests whether the variable year is a leap year. Now consider the following #define statement and the subsequent if statement:

```
#define IS_LEAP_YEAR year % 4 == 0 && year % 100 != 0 \
|| year % 400 == 0
```

```
if ( IS_LEAP_YEAR )
...
```

Normally, the preprocessor assumes that a definition is contained on a single line of the program. If a second line is needed, the last character on the line must be a backslash character. This character signals a continuation to the preprocessor and is otherwise ignored. The same holds true for more than one continuation line; each line to be continued must end with a backslash character.

The preceding #if statement is far easier to understand than the one shown directly before it. No comment is needed because the statement is self-explanatory. Of course, the definition restricts you to testing the variable year to see whether it’s a leap year. It would be nice if you could write a definition to see whether any year were a leap year, not just the variable year. Actually, you can write a definition to take one or more arguments, which leads us to our next point of discussion.

IS_LEAP_YEAR can be defined to take one or more arguments, y, as follows:

```
#define IS_LEAP_YEAR(y) y % 4 == 0 && y % 100 != 0 \
|| y % 400 == 0
```

Unlike in a method definition, you do not define the type of the argument y here because you are merely performing a literal text substitution—you are not calling a func-