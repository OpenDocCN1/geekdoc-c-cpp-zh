# 1

# Optimization problem tasks and how they arise

In this introductory chapter we look at the classes of problems for which we will discuss solution tools. We also consider the interrelationships between different problem classes as well as among the solution methods. This is quite general. R is only incidental to this chapter except for some examples. Here we write our list of things to do.

# 1.1 The general optimization problem

The general constrained optimization problem can be stated as follows.

```
Find x = argmin f(x)
such that
c(x) >= 0
```

Note that f() is a scalar function but x is a vector. There may or may not be constraints on the values of x, and these are expressed formally in the vector of functions c. While these functions are general, many problems have much simpler constraints, such as requirements that the values of x be no less than some lower bounds or no greater than some upper bounds as we shall discuss in the following text.

We have specified the problem as a minimization, but maximization problems can be transformed to minimizations by multiplying the objective function by -1. Note also that we have asked for the set of arguments x that minimize the objective, which essentially implies the global minimum. However, many – if not most – of the numerical methods in optimization are able to find only local minima