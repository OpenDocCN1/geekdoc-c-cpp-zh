$ax^2 + bx + c$. It means finding the values of a, b, and c that yield the best fit. Finding the best straight line that goes through data would mean finding the values of a and b in the equation $ax + b$. MATLAB has a function to do this called **polyfit**. The function **polyfit** fits the coefficients of the polynomial of the specified degree that best fits the data using a least squares algorithm. There are three arguments passed to the function: the vectors that represent the data and the degree of the desired polynomial. For example, to fit a straight line (degree 1) through the points representing temperatures, the call to the **polyfit** function would be

![](bbox=[0.54, 0.11, 0.9, 0.36])

# FIGURE 14.2 Sampled temperatures with straight line fit

```
>> polyfit(x,y,1)
ans =
 0.0000 67.6000
```

which says that the best straight line is of the form 0x + 67.6.

However, from the plot (shown in Figure 14.2), it looks like a quadratic would be a much better fit. The following would create the vectors and then fit a polynomial of degree 2 through the data points, storing the values in a vector called coefs.

```
>> x = 2:6;
>> y = [65 67 72 71 63];
>> coefs = polyfit(x,y,2)
coefs =
 -1.8571 14.8571 41.6000
```

This says that the polyfit function has determined that the best quadratic that fits these data points is -1.8571x^2 + 14.8571x + 41.6. So, the variable coefs now stores a coefficient vector that represents this polynomial.

The function **polyval** can then be used to evaluate the polynomial at specified values. For example, we could evaluate it at every value in the x vector:

```
>> curve = polyval(coefs,x)
curve =
 63.8857 69.4571 71.3143 69.4571 63.8857
```

This results in y values for each point in the x vector, and stores them in a vector called curve. Putting all of this together, the following script called polytemp