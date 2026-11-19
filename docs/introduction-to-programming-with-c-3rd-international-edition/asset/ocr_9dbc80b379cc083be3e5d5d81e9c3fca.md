application that uses the previous Rational class can continue to use this new Rational class without any modification.

# Sections 14.3-14.13

+   * 14.3 (The Circle class) Implement the relational operators (<, <=, ==, !=, >, >=) in the Circle class in Listing 10.9, CircleWithConstantMemberFunctions.h, to order the Circle objects according to their radii.

+   * 14.4 (The StackOfIntegers class) Implement Section 10.9, “Case Study: The StackOfIntegers Class,” defined the StackOfIntegers class. Implement the subscript operator [] in this class to access the elements via the [] operator.

+   ** 14.5 (Implement string operators) The string class in the C++ standard library supports the overloaded operators, as shown in Table 10.1. Implement the following operators: >>, ==, !=, >, >=, <<, >> in the MyString class in Programming Exercise 11.15.

+   ** 14.6 (Implement string operators) The string class in the C++ standard library supports the overloaded operators, as shown in Table 10.1. Implement the following operators: [], +, and += in the MyString class in Programming Exercise 11.14.

+   * 14.7 (Math: The Complex class) A complex number has the form a + bi, where a and b are real numbers and i is √-1. The numbers a and b are known as the real part and imaginary part of the complex number, respectively. You can perform addition, subtraction, multiplication, and division for complex numbers using the following formulas:

```
a + bi + c + di = (a + c) + (b + d)i
a + bi - (c + di) = (a - c) + (b - d)i
(a + bi) * (c + di) = (ac - bd) + (bc + ad)i
(a + bi) / (c + di) = (ac + bd) / (c^2 + d^2) + (bc - ad)i / (c^2 + d^2)
```

You can also obtain the absolute value for a complex number using the following formula:

```
|a + bi| = √(a^2 + b^2)
```

(A complex number can be interpreted as a point on a plane by identifying the (a, b) values as the coordinates of the point. The absolute value of the complex number corresponds to the distance of the point to the origin, as shown in Figure 14.2.)

![](bbox=[0.45, 0.72, 0.65, 0.88])

FIGURE 14.2 A complex number can be interpreted as a point in a plane.