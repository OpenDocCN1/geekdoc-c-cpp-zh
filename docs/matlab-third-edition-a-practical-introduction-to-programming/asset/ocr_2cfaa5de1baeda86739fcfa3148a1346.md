Symbolic Math Toolbox™ in MATLAB, are also introduced. (Note that this is a Toolbox and, as a result, may not be available universally.)

Solutions to sets of linear algebraic equations are important in many applications. To solve systems of equations using MATLAB, there are basically two methods, both of which will be covered in this chapter: using a matrix representation and using the solve function (which is part of Symbolic Math Toolbox™).

# 14.1 FITTING CURVES TO DATA

MATLAB has several curve fitting functions; Curve Fitting Toolbox™ has many more of these functions. Some of the simplest curves are polynomials of different degrees, which are described next.

# 14.1.1 Polynomials

Simple curves are polynomials of different degrees or orders. The degree is the integer of the highest exponent in the expression. For example:

+   a straight line is a first order (or degree 1) polynomial of the form ax + b, or, more explicitly, ax^1 + b

+   a quadratic is a second order (or degree 2) polynomial of the form ax^2+bx+c

+   a cubic (degree 3) is of the form ax^3+bx^2+cx+d.

MATLAB represents a polynomial as a row vector of coefficients. For example, the polynomial x^3 + 2x^2 - 4x + 3 would be represented by the vector [1 2 -4 3]. The polynomial 2x^4 - x^2 + 5 would be represented by [2 0 -1 0 5]; note the zero terms for x^3 and x^1.

The roots function in MATLAB can be used to find the roots of an equation represented by a polynomial. For example, for the mathematical function:

```
f(x) = 4x^3 - 2x^2 - 8x + 3
to solve the equation f(x) = 0:
>> roots([4 -2 -8 3])
ans =
-1.3660
1.5000
0.3660
```

The function polyval will evaluate a polynomial p at x; the form is polyval(p,x). For example, the polynomial 2x^2 + x + 4 is evaluated at x = 3, which yields