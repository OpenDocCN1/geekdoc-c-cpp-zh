Notice the similarity between the right-hand side of Eq. (25.18) and the trapezoidal rule [Eq. (21.3)]. The connection between the two methods can be formally demonstrated by starting with the ordinary differential equation

```
\frac{dy}{dx} = f(x)
```

This equation can be solved for y by integration:

```
\int_{y_i}^{y_{i+1}} dy = \int_{x_i}^{x_{i+1}} f(x) dx \quad (25.19)
```

which yields

```
y_{i+1} - y_i = \int_{x_i}^{x_{i+1}} f(x) dx \quad (25.20)
```

or

```
y_{i+1} = y_i + \int_{x_i}^{x_{i+1}} f(x) dx \quad (25.21)
```

Now, recall from Chap. 21 that the trapezoidal rule [Eq. (21.33)] is defined as

```
\int_{x_i}^{x_{i+1}} f(x) dx \cong \frac{f(x_i) + f(x_{i+1})}{2} h \quad (25.22)
```

where h = x_{i+1} - x_i. Substituting Eq. (25.22) into Eq. (25.21) yields

```
y_{i+1} = y_i + \frac{f(x_i) + f(x_{i+1})}{2} h \quad (25.23)
```

which is equivalent to Eq. (25.18).

Because Eq. (25.23) is a direct expression of the trapezoidal rule, the local truncation error is given by [recall Eq. (21.6)]

```
E_t = -\frac{f''(\xi)}{12} h^3 \quad (25.24)
```

where \xi is between x_i and x_{i+1}. Thus, the method is second order because the second derivative of the ODE is zero when the true solution is a quadratic. In addition, the local and global errors are O(h^3) and O(h^2), respectively. Therefore, decreasing the step size decreases the error at a faster rate than for Euler's method. Figure 25.11, which shows the result of using Heun's method to solve the polynomial from Example 25.1 demonstrates this behavior.

# 25.2.2 The Midpoint (or Improved Polygon) Method

Figure 25.12 illustrates another simple modification of Euler's method. Called the midpoint method (or the improved polygon or the modified Euler), this technique uses Euler's method to predict a value of y at the midpoint of the interval (Fig. 25.12a):

```
y_{i+1/2} = y_i + f(x_i, y_i) \frac{h}{2} \quad (25.25)
```