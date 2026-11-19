# 14.6 Overloading the Unary Operators

The unary + and - operators can be overloaded.

The + and - are unary operators. They can be overloaded, too. Since the unary operator operates on one operand that is the calling object itself, the unary function operator has no parameters.

Here is an example that overloads the - operator. Add the function header in Listing 14.1, Rational.h.

Rational operator-()

Implement the function in Listing 14.3, Rational.cpp.

```
Rational Rational::operator-()
{
   return Rational(-numerator, denominator);
}
```

Negating a Rational object is the same as negating its numerator (line 3). Line 4 returns the calling object. Note that the negating operator returns a new Rational. The calling object itself is not changed.

The following code

```
Rational r2(2, 3);
Rational r3 = -r2; // Negate r2
cout << "r2 is " << r2.toString() << endl;
cout << "r3 is " << r3.toString() << endl;
```

displays

![](bbox=[0.105, 0.52, 0.725, 0.575])

+   14.9 What should be the function signature for the unary + operator?

+   14.10 Why is the following implementation for the unary - operator wrong?

```
Rational Rational::operator-()
{
   numerator *= -1;
   return *this;
}
```

# 14.7 Overloading the ++ and -- Operators

The preincrement, predecrement, postincrement, and postdecrement operators can be overloaded.

The ++ and -- operators may be prefix or postfix. The prefix +var or -var first adds or subtracts 1 from the variable and then evaluates to the new value in the var. The postfix var++ or var-- adds or subtracts 1 from the variable, but evaluates to the old value in the var.

If the ++ and -- are implemented correctly, the following code

```
Rational r2(2, 3);
Rational r3 = ++r2; // Prefix increment
cout << "r3 is " << r3.toString() << endl;
cout << "r2 is " << r2.toString() << endl;
```