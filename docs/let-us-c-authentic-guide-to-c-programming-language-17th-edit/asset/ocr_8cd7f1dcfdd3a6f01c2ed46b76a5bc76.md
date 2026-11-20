And now an important question—why use #define at all? Suppose the constant 3.1428 appears many times in your program. Some day you may wish to change all these values with a more accurate 3.142857. For this you have to go through the program and manually change each occurrence of the constant. However, if you have defined PI in a #define directive, you only need to change the #define directive to:

```
# define PI 3.142857
```

Once done, the change will be made in all occurrences of PI during preprocessing. This convenience may not matter for small programs shown above, but with large programs, macro definitions are almost indispensable.

You may feel that the same purpose could have been served had we used a variable pi instead of a macro template PI. But for three reasons it would have been a bad idea.

Firstly, it is inefficient, since the compiler can generate faster and more compact code for constants than it can for variables. Secondly, using a variable for what is really a constant encourages sloppy thinking—if something never changes, it is hard to imagine it as a variable. And thirdly, there is always a danger that the variable may inadvertently get altered somewhere in the program. So it’s no longer a constant that you think it is.

Given below are some more sample #defines.

```
# define AND &&
# define ARANGE ( a > 25 AND a < 50 )
# define FOUND printf ( "The Yankee Doodle Virus\n" ) ;
```

# Macros with Arguments

The macros that we have used so far are called simple macros. Macros can have arguments, just as functions can. Here is a program that illustrates this fact.

```
# include <stdio.h>
# define AREA(x) ( 3.14 * x * x )
int main( )
{
    float r1 = 6.25, r2 = 2.5, a ;
    a = AREA ( r1 ) ;
```