# Logical Negation

The unary exclamation point (!) is the logical negation operator. After the following line of code is executed, a has the value 0 if *expression* is true (non-zero), and the value 1 if *expression* is false (zero):

```
a = 1; expression;
```

# Assignment Operators

C provides the basic assignment operator:

```
a = b;
```

a is assigned the value of b. Of course, a must be something that is capable of being assigned to. Entities that you can assign to are called *lvalues* (because they can appear on the left side of the assignment operators). Here are some examples of lvalues:

```
/* set up */
float a;
float b[100];
float *c;
struct dailyTemperatures today;
struct dailyTemperatures *todayPtr;
c = &a;
today->ptr = &today;
```

```
/* legal lvalues */
a = 76;
b[0] = 76;
*c = 76;
today.high = 76;
today.ptr->high = 76;
```

Some things are not *lvalues*. You can't assign to an array name, the return value of a function, or any expression that does not refer to a memory location:

```
float a[100];
int x;
```

```
a = 76; // WRONG
*x = 76; // WRONG
GetTodayHigh() = 76; // WRONG
```

# Conversion and Casting

If the two sides of an assignment are of different variable types, the type of the right side is converted to the type of the left side. Conversions from shorter types to longer types or from integer types to floating-point types don't present a problem. Going the other