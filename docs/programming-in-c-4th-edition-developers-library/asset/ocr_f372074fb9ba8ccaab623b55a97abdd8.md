The portion of the define that reads

```
x ## n
```

says to take the tokens that occur before and after the ## (the letter x and the argument n, respectively) and make a single token out of them. So the call

```
printx (20);
```

is expanded into

```
printf ("%i\n", x20);
```

The printx macro can even use the previously defined printint macro to get the variable name as well as its value displayed:

Click here to view code image

```
#define printx(n) printint(x ## n)
```

The invocation

```
printx (10);
```

first expands into

```
printint (x10);
```

and then into

Click here to view code image

```
printf ("x10 " = %i\n", x10);
```

and finally into

```
printf ("x10 = %i\n", x10);
```

# The #include Statement

After you have programmed in C for a while, you will find yourself developing your own set of macros and functions that you will want to use in each of your programs. But instead of having to type these macros into each new program you write, the preprocessor enables you to collect all your definitions into a separate file and then include the file and all its macros and user-defined functions in your program, using the #include statement. These files normally end with the characters .h and are referred to as header or include files.

Suppose you are writing a series of programs for performing various metric conversions. You might want to set up some defines for all of the constants that you need to perform your conversions:

Click here to view code image

```
#define INCHES_PER_CENTIMETER 0.394
```