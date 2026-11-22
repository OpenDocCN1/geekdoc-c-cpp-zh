# 14.1 DIRECT METHODS

These methods vary from simple brute force approaches to more elegant techniques that attempt to exploit the nature of the function. We will start our discussion with a brute force approach.

# 14.1.1 Random Search

A simple example of a brute force approach is the random search method. As the name implies, this method repeatedly evaluates the function at randomly selected values of the independent variables. If a sufficient number of samples are conducted, the optimum will eventually be located.

# EXAMPLE 14.1 Random Search Method

Problem Statement. Use a random number generator to locate the maximum of

```
f(x, y) = y - x - 2x^2 - 2xy - y^2 (E14.1.1)
```

in the domain bounded by x = -2 to 2 and y = 1 to 3. The domain is depicted in Fig. 14.2. Notice that a single maximum of 1.5 occurs at x = -1 and y = 1.5.

Solution. Random number generators typically generate values between 0 and 1. If we designate such a number as r, the following formula can be used to generate x values randomly within a range between x_l to x_u:

```
x = x_l + (x_u - x_l)r
```

For the present application, x_l = -2 and x_u = 2, and the formula is

```
x = -2 + (2 - (-2))r = -2 + 4r
```

This can be tested by substituting 0 and 1 to yield -2 and 2, respectively.

# FIGURE 14.2 Equation [E14.1.1] showing the maximum at x = -1 and y = 1.5.

![](bbox=[0.452, 0.675, 0.832, 0.925])