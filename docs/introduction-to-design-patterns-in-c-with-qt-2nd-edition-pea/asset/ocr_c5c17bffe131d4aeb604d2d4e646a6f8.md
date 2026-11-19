+   3 Copy int (calls conversion ctor, too).
+   4 Conversion followed by assignment.
+   5 C-style typecast (deprecated).
+   6 Explicit temporary; also a C++ typecast.
+   7 Preferred ANSI-style typecast.
+   8 Implicit call to the conversion constructor.

In the main() function of Example 2.19, the Fraction variable frac is initialized with a single int. The matching constructor is the one-parameter version. Effectively, it converts the integer 8 to the fraction 8/1.

The prototype for a conversion constructor typically looks like this:

```
ClassA::ClassA(const ClassB& obj);
```

The conversion constructor for ClassA is automatically called when an object of that class is required, and when such an object can be created by that constructor from the value of ClassB that was supplied as an initializer or assigned value.

For example, if frac is a properly initialized Fraction as defined in Example 2.19, you can write the statement

```
frac = frac.times(19);
```

Because 19 is not a Fraction object (as required by the times() function definition), the compiler checks to see whether it can be converted to a Fraction. Because you have a conversion constructor, this is indeed possible.

Fraction::operator=() is not defined, so the compiler uses a default assignment operator that it supplied:

```
Fraction& operator=(const Fraction& fobj);
```

This assignment operator performs a memberwise assignment from each data member of fobj to the corresponding member of the host object.

So, that statement calls three Fraction member functions:

+   1. Fraction::operator=() to perform the assignment.
+   2. Fraction::times() to perform the multiplication.
+   3. Fraction::Fraction(19) to convert 19 from int to Fraction.