3. The first derivatives at the interior knots must be equal. The first derivative of Eq. (18.28) is

f(x) = 2ax + b

Therefore, the condition can be represented generally as

2a_{i-1}x_{i-1} + b_{i-1} = 2a_i x_{i-1} + b_i (18.33)

for i = 2 to n. This provides another n - 1 conditions for a total of 2n + n - 1 = 3n - 1. Because we have 3n unknowns, we are one condition short. Unless we have some additional information regarding the functions or their derivatives, we must make an arbitrary choice to successfully compute the constants. Although there are a number of different choices that can be made, we select the following:

4. Assume that the second derivative is zero at the first point. Because the second derivative of Eq. (18.28) is 2a_i, this condition can be expressed mathematically as

a_1 = 0 (18.34)

The visual interpretation of this condition is that the first two points will be connected by a straight line.

# EXAMPLE 18.9 Quadratic Splines

Problem Statement. Fit quadratic splines to the same data used in Example 18.8 (Table 18.1). Use the results to estimate the value at x = 5.

Solution. For the present problem, we have four data points and n = 3 intervals. Therefore, 3(3) = 9 unknowns must be determined. Equations (18.29) and (18.30) yield 2(3) - 2 = 4 conditions:

20.25a_1 + 4.5b_1 + c_1 = 1.0
20.25a_2 + 4.5b_2 + c_2 = 1.0
49a_2 + 7b_2 + c_2 = 2.5
49a_3 + 7b_3 + c_3 = 2.5

Passing the first and last functions through the initial and final values adds 2 more [Eq. (18.31)]:

9a_1 + 3b_1 + c_1 = 2.5

and [Eq. (18.32)]

81a_3 + 9b_3 + c_3 = 0.5

Continuity of derivatives creates an additional 3 - 1 = 2 [Eq. (18.33)]:

9a_1 + b_1 = 9a_2 + b_2
14a_2 + b_2 = 14a_3 + b_3

Finally, Eq. (18.34) specifies that a_1 = 0. Because this equation specifies a_1 exactly, the problem reduces to solving eight simultaneous equations. These conditions can be