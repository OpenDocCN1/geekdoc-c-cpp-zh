object. Here, 4 is an integer, not a Rational object. C++ does not perform automatic conversion in this case. To circumvent this problem, take the following two steps:

+   1. Define and implement the following constructor, as discussed in the preceding section.

```
Rational(int numerator);
```

This constructor enables the integer to be converted to a Rational object.

+   2. Define the + operator as a nonmember function in the Rational.h header file as follows:

```
Rational operator+(const Rational& r1, const Rational& r2)
```

Implement the function in Rational.cpp as follows:

```
1 Rational operator+(const Rational& r1, const Rational& r2)
2 {
3   return r1.add(r2);
4 }
```

Automatic type conversion to the user-defined object also works for comparison operators (<, <=, ==, !=, >, >=).

Note that the examples for the operator< and operator+ are defined as member functions in Section 14.3. From now on, we will define them as nonmember functions.

# 14.21 Why defining a nonmember function for an operator is preferred?

# 14.12 The Rational Class with Overloaded Function Operators

This section revises the Rational class with overloaded function operators.

The preceding sections introduced how to overload function operators. The following points are worth noting:

+   Conversion functions from a class type to a primitive type or from a primitive type to a class type cannot both be defined in the same class. Doing so would cause ambiguity errors, because the compiler cannot decide which conversion to perform. Often converting from a primitive type to a class type is more useful. So, we will define our Rational class to support automatic conversion from a primitive type to the Rational type.

+   Most operators can be overloaded either as member or nonmember functions. However, the =, [], ->, and () operators must be overloaded as member functions and << and >> operators must be overloaded as nonmember functions.

+   If an operator (i.e., +, -, *, /, %, <, <=, ==, !=, >, and >=) can be implemented either as a member or nonmember function, it is better to overload it as a nonmember function to enable automatic type conversion with symmetric operands.

+   If you want the returned object to be used as an Lvalue (i.e., used on the left-hand side of the assignment statement), you need to define the function to return a reference. The augmented assignment operators +=, -=, *=, /=, and %=, the prefix ++ and -- operators, the subscript operator [], and the assignment operators = are Lvalue operators.

Listing 14.7 gives a new header file named RationalWithOperators.h for the Rational class with function operators. Lines 10–22 in the new file are the same as in Listing 14.1 Rational.h. The functions for augmented assignment operators (+=, -=, *=, /=), subscript operator [],