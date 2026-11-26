is reduced to a point. The statement

```
a = b = c;
```

should be read as «Set b equal to c, and, in turn, a equal to b». Indeed, as mentioned before, in C a logical or mathematical takes on the value that is obtained when it is evaluated. The expression b = c takes on the value received by the variable b, which in turn is assigned to a. Also note that in the multiple selection structure, the alternative condition (the last one checked) is the less probable. The statements comprised between lines 12 and 26 are repeated until delta takes on a value smaller than EPSILON. To achieve a better understanding of the algorithm, we also included the line 24. It causes the solution approximation to appear on screen as the iterations progress.

# Hands on 4.3 - Solving equations

![](bbox=[0.1, 0.43, 0.25, 0.48])

Use the bisection method with various approximations to solve some other equations. Start from different endpoints delimiting the interval I1 = (a, b). How does the number of necessary iterations vary as a function of the size I1 of the interval or as a function of the precision ε? What is the maximum precision possible?

There exist many equation solving algorithms. One of these is Newton's method. Let xn be an approximation of the equation solution (4.1). The successive approximation xn+1 is obtained by expanding f(x) in series up to the first order:

```
f(x_{n+1}) \simeq f(x_n) + f'(x_n)(x_{n+1} - x_n) = 0,
```

where f'(x) is the first derivative of f(x). The successive approximation is then obtained as following:

```
x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)}.
```

A solution is said to be found when |x_{n+1} - x_n| < ε. Newton's method converges faster than the bisection method, though the initial estimate must be rather good. If the derivative f'(x) is not known, the tangent method can be used. This method consists in approximating the derivative with the incremental ratio:

```
x_{n+1} = x_n - f(x_n) \frac{x_n - x_{n-1}}{f(x_n) - f(x_{n-1})}.
```