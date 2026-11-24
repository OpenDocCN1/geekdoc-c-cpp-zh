on floating-point numbers, two float values rarely are exactly equal. For example, consider the following code that uses two float variables named oneThird and x: oneThird = 1.0 / 3.0;
x = oneThird + oneThird + oneThird;

We would expect x to contain the value 1.0, but it probably doesn't. The first assignment statement stores an approximation of 1/3 into oneThird, perhaps 0.333333. The second statement stores a value like 0.999999 into x. If we now ask the computer to compare x with 1.0, the comparison yields false.

Instead of testing floating-point numbers for equality, we test for near equality. To do so, we compute the difference between the two numbers and test whether the result is less than some maximum allowable difference. For example, we often use comparisons like this: fabs(r - s) < 0.00001

where fabs is the floating-point absolute value function from the C++ standard library. The expression fabs(r - s) computes the absolute value of the difference between two float variables r and s. If the difference is less than 0.00001, the two numbers are close enough to call them equal.

# QUICK CHECK

![](bbox=[0.46, 0.58, 0.53, 0.63])

+   5.5.1 What are the C++ boolean operators that correspond to the logical operators AND, OR, and NOT? (p. 207)
+   5.5.2 Write an equivalent boolean expression for (a != b && c < d) that uses the operators == and >= and !. (p. 208)
+   5.5.3 Write a single assignment statement that corresponds to the following If statement (assuming that grade is type float and failed is type bool): (p. 209)
+   if (grade <= 50.0)
+       failed = true;
+   else
+       failed = false;
+   5.5.4 Which direction is a logical expression evaluated in in C++? (p. 211)