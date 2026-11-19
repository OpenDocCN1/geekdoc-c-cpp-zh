# 4.1 Introduction

The focus of this chapter is to introduce mathematical functions, characters, and string objects, and use them to develop programs.

The preceding chapters introduced fundamental programming techniques; you learned how to write simple programs to solve basic problems. This chapter introduces functions for performing common mathematical operations. You will learn how to create custom functions in Chapter 6.

Suppose you need to estimate the area enclosed by four cities, given the GPS locations (latitude and longitude) of these cities, as shown in the following diagram. How would you write a program to solve this problem? You will be able to write such a program after completing this chapter.

![](bbox=[0.35, 0.29, 0.82, 0.43])

Because strings are frequently used in programming, it is beneficial to introduce them early so that you can begin to use them to develop useful programs. This chapter gives a brief introduction to string objects; you will learn more about objects and strings in Chapter 10.

# 4.2 Mathematical Functions

C++ provides many useful functions in the cmath header for performing common mathematical functions.

A function is a group of statements that performs a specific task. You have already used the pow(a, b) function to compute a^b in Section 2.8.4, “Exponent Operations,” and the rand() function to generate a random number in Section 3.9, “Generating Random Numbers.” This section introduces other useful functions. They can be categorized as trigonometric functions, exponent functions, and service functions. Service functions include the rounding, min, max, and absolute functions.

# 4.2.1 Trigonometric Functions

C++ provides the following functions as shown in Table 4.1 for performing trigonometric functions in the cmath header:

| Function | Description |
|---|---|
| sin(radians) | Returns the trigonometric sine of an angle in radians. |
| cos(radians) | Returns the trigonometric cosine of an angle in radians |
| tan(radians) | Returns the trigonometric tangent of an angle in radians. |
| asin(a) | Returns the angle in radians for the inverse of sine. |
| acos(a) | Returns the angle in radians for the inverse of cosine. |
| atan(a) | Returns the angle in radians for the inverse of tangent. |