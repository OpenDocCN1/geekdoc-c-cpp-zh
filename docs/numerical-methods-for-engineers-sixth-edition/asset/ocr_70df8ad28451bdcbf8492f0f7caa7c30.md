```
x_2 = \frac{1(10.4) - 1.1(10)}{1(2) - 2(1.1)} = 3
```

However, with the slight change of the coefficient \(a_{21}\) from 1.1 to 1.05, the result is changed dramatically to

```
x_1 = \frac{2(10) - 2(10.4)}{1(2) - 2(1.05)} = 8
x_2 = \frac{1(10.4) - 1.1(10)}{1(2) - 2(1.05)} = 1
```

Notice that the primary reason for the discrepancy between the two results is that the denominator represents the difference of two almost-equal numbers. As illustrated previously in Sec. 3.4.2, such differences are highly sensitive to slight variations in the numbers being manipulated.

At this point, you might suggest that substitution of the results into the original equations would alert you to the problem. Unfortunately, for ill-conditioned systems this is often not the case. Substitution of the erroneous values of \(x_1 = 8\) and \(x_2 = 1\) into Eqs. (E9.6.1) and (E9.6.2) yields

```
8 + 2(1) = 10 = 10
1.1(8) + 2(1) = 10.8 \cong 10.4
```

Therefore, although \(x_1 = 8\) and \(x_2 = 1\) is not the true solution to the original problem, the error check is close enough to possibly mislead you into believing that your solutions are adequate.

As was done previously in the section on graphical methods, a visual representative of ill-conditioning can be developed by plotting Eqs. (E9.6.1) and (E9.6.2) (recall Fig. 9.2). Because the slopes of the lines are almost equal, it is visually difficult to see exactly where they intersect. This visual difficulty is reflected quantitatively in the nebulous results of Example 9.6. We can mathematically characterize this situation by writing the two equations in general form:

```
a_{11}x_1 + a_{12}x_2 = b_1 \quad (9.24)
a_{21}x_1 + a_{22}x_2 = b_2 \quad (9.25)
```

Dividing Eq. (9.24) by \(a_{12}\) and Eq. (9.25) by \(a_{22}\) and rearranging yields alternative versions that are in the format of straight lines [\(x_2 = \text{(slope)} x_1 + \text{intercept}\)]:

```
x_2 = -\frac{a_{11}}{a_{12}}x_1 + \frac{b_1}{a_{12}}
x_2 = -\frac{a_{21}}{a_{22}}x_1 + \frac{b_2}{a_{22}}
```

Consequently, if the slopes are nearly equal,

```
\frac{a_{11}}{a_{12}} \cong \frac{a_{21}}{a_{22}}
```