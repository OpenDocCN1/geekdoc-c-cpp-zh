# 6.6.1 Fixed-Point Iteration

The fixed-point-iteration approach (Sec. 6.1) can be modified to solve two simultaneous, nonlinear equations. This approach will be illustrated in the following example.

# EXAMPLE 6.11 Fixed-Point Iteration for a Nonlinear System

Problem Statement. Use fixed-point iteration to determine the roots of Eq. (6.19). Note that a correct pair of roots is x = 2 and y = 3. Initiate the computation with guesses of x = 1.5 and y = 3.5.

Solution. Equation (6.19a) can be solved for

```
x_{i+1} = \frac{10 - y_i^2}{y_i} \tag{E6.11.1}
```

and Eq. (6.19b) can be solved for

```
y_{i+1} = 57 - 3x_i y_i^2 \tag{E6.11.2}
```

Note that we will drop the subscripts for the remainder of the example.

On the basis of the initial guesses, Eq. (E6.11.1) can be used to determine a new value of x:

```
x = \frac{10 - (1.5)^2}{3.5} = 2.21429
```

This result and the initial value of y = 3.5 can be substituted into Eq. (E6.11.2) to determine a new value of y:

```
y = 57 - 3(2.21429)(3.5)^2 = -24.37516
```

Thus, the approach seems to be diverging. This behavior is even more pronounced on the second iteration:

```
x = \frac{10 - (2.21429)^2}{-24.37516} = -0.20910
```

```
y = 57 - 3(-0.20910)(-24.37516)^2 = 429.709
```

Obviously, the approach is deteriorating.

Now we will repeat the computation but with the original equations set up in a different format. For example, an alternative formulation of Eq. (6.19a) is

```
x = \sqrt{10 - xy}
```

and of Eq. (6.19b) is

```
y = \sqrt{\frac{57 - y}{3x}}
```

Now the results are more satisfactory:

```
x = \sqrt{10 - 1.5(3.5)} = 2.17945
```