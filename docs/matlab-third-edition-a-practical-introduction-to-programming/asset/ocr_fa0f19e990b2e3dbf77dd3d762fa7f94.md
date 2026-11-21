MATLAB also has a built-in function exp(n), which returns the constant e^1.

MATLAB has many built-in trigonometric functions for sine, cosine, tangent, and so forth. For example, sin is the sine function in radians. The inverse, or arcsine in radians, is asin, the hyperbolic sine function in radians is sinh, and the inverse hyperbolic sine function is asinh. There are also functions that use degrees rather than radians: sind and asind. Similar variations exist for the other trigonometric functions.

# 1.4.4 Constants

Variables are used to store values that might change, or for which the values are not known ahead of time. Most languages also have the capacity to store constants, which are values that are known ahead of time and cannot possibly change. An example of a constant value would be pi, or τ, which is 3.14159... In MATLAB, there are functions that return some of these constant values, some of which include:

+   pi 3.14159...
+   i √-1
+   j √-1
+   inf infinity ∞
+   NaN stands for “not a number,” such as the result of 0/0.

# QUICK QUESTION!

There is no built-in constant for e (2.718), so how can that value be obtained in MATLAB?

```
>> exp(1)
ans =
2.7183
```

Answer Use the exponential function exp, or e^1 is equivalent to exp(1).

Note: don't confuse the value e with the e used in MATLAB to specify the exponent for scientific notation.

# 1.4.5 Random Numbers

When a program is being written to work with data, and the data are not yet available, it is often useful to test the program first by initializing the data variables to random numbers. Random numbers are also useful in simulations. There are several built-in functions in MATLAB that generate random numbers, some of which will be illustrated in this section.

Random number generators or functions are not truly random. Basically, the way it works is that the process starts with one number, which is