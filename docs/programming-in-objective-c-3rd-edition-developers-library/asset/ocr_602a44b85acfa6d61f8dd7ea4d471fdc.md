After the addition is performed, the fraction is reduced. The reduce message gets sent to the receiver of the add: message. So if your test program contains this line of code [aFraction add: bFraction]; then self will refer to aFraction when the add: method executes, and so that is the fraction that will be reduced.

# Allocating and Returning Objects from Methods

We noted that the add: method changes the value of the object that is receiving the message. Let's create a new version of add: that will instead make a new fraction to store the result of the addition. In this case, we need to return the new Fraction to the message sender. Here is the definition for the new add: method:

```
-(Fraction *) add: (Fraction *) f
{
    // To add two fractions:
    // a/b + c/d = ((a*d) + (b*c)) / (b * d)

    // result will store the result of the addition
    Fraction *result = [[Fraction alloc] init];

    result.numerator = numerator * f.denominator +
                       denominator * f.numerator;
    result.denominator = denominator * f.denominator;

    [result reduce];

    return result;
}
```

The first line of your method definition is this:

```
-(Fraction *) add: (Fraction *) f
```

It says that your add: method will return a Fraction object and that it will take one as its argument as well. The argument will be added to the receiver of the message, which is also a Fraction.

The method allocates and initializes a new Fraction object called result to store the result of the addition.

The method performs the addition as before, assigning the resulting numerator and denominator to your newly allocated Fraction object result. After reducing the result, you return its value to the sender with the return statement. Note that this time we don't want to reduce the receiver, since we're not changing it. Instead we want to reduce result, which is why the message is sent to that object this time around.

Realize that the memory occupied by the Fraction result that is allocated inside the add: method is returned and does not get released.You can't release it from the add: