```
c.reset()
for i in range(init):
    c.click()
return c
```

Which objects are created in this program, and what are their lifetimes?

**Practice It** Now you can try these exercises at the end of the chapter: R9.15, R9.16.

# 9.11 Application: Writing a Fraction Class

We have worked with floating-point numbers throughout this book. But computers store binary values, so not all real numbers can be represented precisely. In applications where the precision of real numbers is important, we can use rational numbers to store exact values. This helps to reduce or eliminate round-off errors that can occur when performing arithmetic operations.

A rational number is a number that can be expressed as a ratio of two integers: 7/8. The top value is called the numerator and the bottom value, which cannot be zero, is called the denominator. In this section, we walk through the design and implementation of a Fraction class that models a rational number.

# 9.11.1 Fraction Class Design

As you learned in Section 9.3, the first step in designing a class is to specify its public interface. We want to use our rational numbers as we would use integers and floating-point values. Thus, our Fraction class must perform the following operations:

+   - Create a rational number.
+   - Access the numerator and denominator values, individually.
+   - Determine if the rational number is negative or zero.
+   - Perform normal mathematical operations on two rational numbers (addition, subtraction, multiplication, division, exponentiation).
+   - Logically compare two rational numbers.
+   - Produce a string representation of the rational number.

The objects of the Fraction class will be immutable because none of the operations modify the objects' instance variables. This is similar to the immutable int and float types used by Python.

![](bbox=[0.555, 0.795, 0.895, 0.915])

How much is 1/6 + 1/3? That's 1/6 + 2/6 = 3/6 = 1/2. The add method of the Fraction class makes this calculation for us.