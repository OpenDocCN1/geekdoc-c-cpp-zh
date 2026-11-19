and implement it in the implementation file as follows:

```
Rational::Rational(int numerator)
{
    this->numerator = numerator;
    this->denominator = 1;
}
```

Provided that the + operator is also overloaded (see Section 14.3), the following code

```
Rational r1(2, 3);
Rational r = r1 + 4; // Automatically converting 4 to Rational
cout << r << endl;
```

displays

![](bbox=[0.2, 0.32, 0.89, 0.35])

When C++ sees r1 + 4, it first checks to see if the + operator has been overloaded to add a Rational with an integer. Since no such function is defined, the system next searches for the + operator to add a Rational with another Rational. Since 4 is an integer, C++ uses the constructor that constructs a Rational object from an integer argument. In other words, C++ performs an automatic conversion to convert an integer to a Rational object. This automatic conversion is possible because the suitable constructor is available. Now two Rational objects are added using the overloaded + operator to return a new Rational object (14 / 3).
A class can define the conversion function to convert an object to a primitive type value or define a conversion constructor to convert a primitive type value to an object, but not both simultaneously in the class. If both are defined, the compiler will report an ambiguity error.

+   - 14.18 What should be the function signature for converting an object to the int type?
+   - 14.19 How do you convert a primitive type value to an object?
+   - 14.20 Can a class define the conversion function to convert an object to a primitive type value and define a conversion constructor to convert a primitive type value to an object simultaneously in the class?

# 14.11 Defining Nonmember Functions for Overloading Operators

> If an operator can be overloaded as a nonmember function, define it as a nonmember function to enable implicit type conversions.

C++ can perform certain type conversions automatically. You can define functions to enable conversions.
You can add a Rational object r1 with an integer like this:

```
r1 + 4
```

Can you add an integer with a Rational object r1 like this?

```
4 + r1
```

Naturally you would think the + operator is symmetric. However, it does not work, because the left operand is the calling object for the + operator and the left operand must be a Rational