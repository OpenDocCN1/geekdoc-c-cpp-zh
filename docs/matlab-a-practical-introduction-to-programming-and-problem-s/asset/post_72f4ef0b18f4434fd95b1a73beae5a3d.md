
![](img/bc8d48fdf2085fada03ec857f02d9145_484_0.png)

FIGURE 15.4 Subplot to show temperatures with curves of degrees 1, 2, and 3

be derived here; the derivations can be found in the MATLAB help browser by doing a search for “least squares.”

Least squares regression is implemented in the following in a function mylinfit that receives two vectors x and y, and returns the values of m and b. This is the same algorithm used by the polyfit function for a degree 1 polynomial, so it returns the same values.

```
mylinfit.m

function [m,b] = mylinfit(x,y)
% mylinfit implements a least squares regression for a
% straight line of the form y = mx+b
% Format: mylinfit(x,y)

n = length(x); % Assume y has same length
numerator = n * sum(x .* y) - sum(x)*sum(y);
denom = n * sum(x .^ 2) - (sum(x))^2;
m = numerator/denom;
b = mean(y) - m*mean(x);
end
```

![](img/bc8d48fdf2085fada03ec857f02d9145_485_0.png)

FIGURE 15.5 The line y = x and three data points

```
>> x = [-1 1 2];
>> y = [-1 0 3];
>> [m,b] = mylinfit(x,y)
m =
    1.2143
b =
   -0.1429
>> polyfit(x,y,1)
ans =
    1.2143   -0.1429
```

The least squares fit minimizes the sum of the squares of the differences between the actual data and the data predicted by the line. The "best" straight line in this case has been identified as y = 1.2143x – 0.1429.

If we did not know that was the best straight line, we might instead guess that the line that best fits the data is the line y = x. The plot is shown in Figure 15.5.

This straight line goes through one of the points, but "splits" the other two points, in that one is one unit below the line and the other one is above the line. So, it seems as if it fits the data well. However, we will compare this to the line found by polyfit and the function mylinfit.

Table 15.1 shows the x coordinates, y coordinates of the original points, y coordinates predicted by the line y = x, and the differences (data – predicted).

The sum of the differences squared is 0 + 1 + 1, or 2. According to the least squares algorithm, however, the values using the line y = 1.2143x – 0.1429 are shown in Table 15.2. The sum of the squares of these differences is 1.7857, which is better than (a smaller number than) the sum of the squares of the differences obtained for the straight line above. In fact, polyfit minimizes the sum of the squares.

| x | Data y | Predicted y | Difference |
|---|---|---|---|
| -1 | -1 | -1 | 0 |
| 1 | 0 | 1 | -1 |
| 2 | 3 | 2 | 1 |

| x | Data y | Predicted y | Difference |
|---|---|---|---|
| -1 | -1 | -1.3571 | 0.3571 |
| 1 | 0 | 1.0714 | -1.0714 |
| 2 | 3 | 2.2857 | 0.7143 |

For example, for the previous time and temperature vectors:

```
>> x = 2:6;
>> y = [65 67 72 71 63];
```

The interp1 function could be used to interpolate between the points; for example,

```
>> interp1(x,y,3.5)
ans =
   69.5000
```

```
>> interp1(x,y,2.5)
ans =
   66
```

To extrapolate using the linear interpolation method, which is the default, the strings 'linear' and 'extrap' would also be passed.

```
>> interp1(x,y,1,'linear','extrap')
ans =
   63
```

```
>> interp1(x,y,7,'linear','extrap')
ans =
   55
```

## 15.2 COMPLEX NUMBERS

A complex number is generally written in the form
z = a + bi

where a is called the real part of the number z, b is the imaginary part of z, and i is \(\sqrt{-1}\).

We have seen that in MATLAB both i and j are built-in functions that return \(\sqrt{-1}\) (so, they can be thought of as built-in constants). Complex numbers can be created using i or j, such as "5 + 2i" or "3 - 4j". The multiplication operator is not required between the value the imaginary part and the constant i or j.

> Note
> This is the way mathematicians usually write a complex number; in engineering it is often written as a + bj, where j = \(\sqrt{-1}\). A complex number is purely imaginary if it is of the form z = bi (in other words, if a is 0).

### QUICK QUESTION!

Is the value of the expression "3i" the same as "3 * i"?

Answer: It depends on whether i has been used as a variable name or not. If i has been used as a variable (e.g., an iterator variable in a for loop), then the expression "3 * i" will use the defined value for the variable, and the result will not be a complex number. Therefore, it is a good idea when working with complex numbers to use ii or jj rather than just i or j. The expressions ii and jj always result in a complex number, regardless of whether i and j have been used as variables.

```
>> i = 5;
>> i
i =
   5
>> 3i
ans =
   0 + 3.0000i
```

MATLAB also has a function **complex** that will return a complex number. It receives two numbers, the real and imaginary parts in that order, or just one number, which is the real part (so the imaginary part would be 0). The following are examples of creating complex numbers in MATLAB:

```
>> z1 = 4 + 2i
z1 =
  4.0000 + 2.0000i

>> z2 = sqrt(-5)
z2 =
  0 + 2.2361i

>> z3 = complex(3,-3)
z3 =
  3.0000 - 3.0000i

>> z4 = 2 + 3j
z4 =
  2.0000 + 3.0000i

>> z5 = (-4) ^ (1/2)
ans =
  0.0000 + 2.0000i

>> myz = input('Enter a complex number: ')
Enter a complex number: 3 + 4i
myz =
  3.0000 + 4.0000i
```

Note that even when j is used in an expression, i is used in the result. MATLAB shows the type of the variables created here in the Workspace Window (or using **who**) as **double (complex)**. MATLAB has functions **real** and **imag** that return the real and imaginary parts of complex numbers.

```
>> real(z1)
ans =
  4
```

```
>> imag(z3)
ans =
  -3
```

In order to print a complex number, the disp function will display both parts automatically:

```
>> disp(z1)
  4.0000 + 2.0000i
```

The fprintf function will only print the real part unless both parts are printed separately:

```
>> fprintf('%f\n', z1)
4.000000
>> fprintf('%f %f\n', real(z1), imag(z1))
4.000000 2.000000
>> fprintf('%f + %fi\n', real(z1), imag(z1))
4.000000 + 2.000000
```

The function isreal returns logical 1 for true if there is no imaginary part of the argument, or logical 0 for false if the argument does have an imaginary part (even if it is 0). For example,

```
>> isreal(z1)
ans =
0
>> z6 = complex(3)
z6 =
  3
>> isreal(z6)
ans =
0
>> isreal(3.3)
ans =
1
```

For the preceding variable z6, even though it shows the answer as 3, it is really stored as 3 + 0i, and that is how it is displayed in the Workspace Window. Therefore, isreal returns logical false since it is stored as a complex number.

### 15.2.1 Equality for complex numbers

Two complex numbers are equal to each other if both their real parts and imaginary parts are equal. In MATLAB, the equality operator can be used.

```
>> z1 == z2
ans =
0
```

```
>> complex(0,4) == sqrt(-16)
ans =
1
```

### 15.2.2 Adding and subtracting complex numbers

For two complex numbers z1 = a + bi and z2 = c + di,

```
z1 + z2 = (a + c) + (b + d)i
```

```
z1 - z2 = (a - c) + (b - d)i
```

As an example, we will write a function in MATLAB to add two complex numbers together and return the resulting complex number.

### THE PROGRAMMING CONCEPT

In most cases, to add two complex numbers together you would have to separate the real and imaginary parts, and add them to return your result.

```
addcomp.m

function outc = addcomp( z1, z2)
% addcomp adds two complex numbers z1 and z2 &
% returns the result
% Adds the real and Imaginary parts separately
% Format: addcomp(z1,z2)

realpart = real( z1) + real( z2);
imagpart = imag( z1) + imag( z2);
outc = realpart + imagpart * 1i;
end
```

```
>> addcomp(3 + 4i, 2 - 3j)

ans =
5.0000 + 1.0000i
```

### THE EFFICIENT METHOD

MATLAB automatically does this to add two complex numbers together (or subtract).

```
addcomp2.m

function outc = addcomp2( z1, z2)
% addcomp2 adds two complex numbers z1 and z2 &
% returns the result
% Format: addcomp2( z1,z2)

outc = z1 + z2;
end
```

```
>> addcomp2(3 + 4i, 2 - 3j)

ans =
5.0000 + 1.0000i
```
