In a simple case, observe the type double 1.0 preceded by the (float) operator. The type assigned to the operator matches the destination float f. We will find other casts which look like this in Sections 6.14 and 6.20, but we're introducing the concept early on as it's a very common problem to come across. The syntax (int) turns a number following this operator into an int. Likewise int i = 0; double d = (double) i; is a way to cast an int into a double. However, this isn't always necessary.

Some conversions take place automatically as an implicit cast. In the above example we can use the following code without any problems.

```
int anotherInt = 1;
double anotherDouble = 0.9;
int yetAnotherInt = anotherInt * (int)anotherDouble;
Debug.Log("yetAnotherInt: " + yetAnotherInt);
double yetAnotherDouble = yetAnotherInt;
// this doesn't need a cast
Debug.Log("yetAnotherDouble: " + yetAnotherDouble);
```

Here we assign double d = a; where a is int 1, which we know isn't a double. This produces no errors. The same goes if we add another line float f = a;, in this case f is a float. These are called implicit casts. An integer value doesn't have a mantissa or an exponent. Both the double and float do have these two possibly large and important values. These two terms were explained at the end of Chapter 2.

When mashing a double into an int we lose the mantissa and exponent. By using an explicit cast, we can tell C# that we don't mind losing the data. This doesn't mean that an implicit cast will not lose any data either. An int can hold more significant values than a float. We can observe this with the following lines of code added to the Start() function.

```
int largeInt = 2147483647;
Debug.Log("largeInt: " + largeInt);
float largeFloat = largeInt;
Debug.Log("largeFloat: " + largeFloat);
int backAgain = (int)largeFloat;
Debug.Log("backAgain: " + backAgain);
```

This code produces the following console output, after a bit of cleaning up:

![](bbox=[0.25, 0.66, 0.75, 0.81])

When we start with the value 2147483647 assigned to int we're at one extreme of the integer value. This is the biggest number the int can hold, for reasons discussed in Section 3.11.1, but in short, it's because it's using only 32 bits to store this number.

If we cast this into largeFloat we can use an implicit cast, which converts the value from int to float. In this case, we see only 2.147484 followed by the exponent E+09, which tells us that the dot (.) is actually nine places over to the right.